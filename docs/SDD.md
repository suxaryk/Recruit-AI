# Software Design Document (SDD)

**Project:** Recruit-AI — Recruitment Call Quality Assurance System
**Version:** 1.0
**Date:** 2026-05-11
**Status:** Draft

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architecture](#2-architecture)
3. [Component Design](#3-component-design)
4. [Data Models](#4-data-models)
5. [API Design](#5-api-design)
6. [Processing Pipeline](#6-processing-pipeline)
7. [UniTalk Webhook Integration](#7-unitalk-webhook-integration)
8. [AI Analysis Design](#8-ai-analysis-design)
9. [Security Design](#9-security-design)
10. [Error Handling and Retry Strategy](#10-error-handling-and-retry-strategy)
11. [Deployment Architecture](#11-deployment-architecture)
12. [Open Decisions](#12-open-decisions)

---

## 1. System Overview

Recruit-AI processes recruitment calls end-to-end: from receiving a call completion event via UniTalk webhook, through recording storage and transcription, to AI analysis and dashboard presentation. The system is designed as a set of loosely coupled services communicating through a job queue, ensuring that the critical webhook ingestion path is never blocked by slow downstream processing.

```
┌─────────────────────────────────────────────────────────────────┐
│                         UniTalk Platform                        │
└────────────────────────────┬────────────────────────────────────┘
                             │ POST /webhooks/unitalk
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Webhook Ingestion Service                     │
│  • Validate signature                                           │
│  • Persist Call record (status: pending)                        │
│  • Enqueue processing job                                       │
│  • Return HTTP 200 immediately                                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                          Job Queue                              │
└───────┬──────────────────────────────────────────┬─────────────┘
        │                                          │
        ▼                                          │
┌───────────────────┐                             │
│ Recording Worker  │                             │
│  Download audio   │                             │
│  Upload to storage│                             │
└────────┬──────────┘                             │
         │                                        │
         ▼                                        │
┌───────────────────┐                             │
│ Transcription     │                             │
│ Worker            │                             │
│  OpenAI Whisper   │                             │
│  Store transcript │                             │
└────────┬──────────┘                             │
         │                                        │
         ▼                                        │
┌───────────────────┐                             │
│ Analysis Worker   │                             │
│  Load script      │                             │
│  AI comparison    │                             │
│  Store result     │                             │
└────────┬──────────┘                             │
         │                                        │
         ▼                                        │
┌─────────────────────────────────────────────────────────────────┐
│                    Persistent Data Store                        │
│           (Calls, Transcripts, Analyses, Scripts)               │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Dashboard API                             │
│              REST endpoints for frontend queries                │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Frontend Dashboard                          │
│       Volume charts · Quality scores · Flagged calls            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Architecture

### Style

- **Event-driven pipeline**: Webhook triggers an asynchronous multi-step pipeline via a job queue. Each step (download, transcribe, analyze) is an independent worker that can be scaled horizontally.
- **REST API**: The Dashboard API exposes read-heavy endpoints for aggregated data. Write operations are handled exclusively by pipeline workers.
- **Separation of concerns**: The webhook ingestion service has a single responsibility — accept, validate, persist, enqueue — and never blocks on downstream work.

### Key Design Decisions

| Decision | Rationale |
|---|---|
| Async queue-based processing | Ensures webhook endpoint always responds in <200ms; decouples steps for independent scaling and retry |
| Idempotent processing keyed on `unitalk_call_id` | Prevents duplicate records from repeated webhook deliveries |
| Pre-signed URLs for recording access | Keeps recordings out of public access without requiring the API to proxy audio streams |
| Structured AI output | AI responses are parsed into structured fields (score, phrases_hit, phrases_missed) stored alongside the raw response for auditability |
| Script versioning | Analysis results reference the exact script version active at processing time, preserving historical accuracy |

---

## 3. Component Design

### 3.1 Webhook Ingestion Service

**Responsibility:** Receive and validate UniTalk webhook POST, persist a Call record, enqueue a job, return HTTP 200.

**Critical constraint:** Must return a response within 200ms. No external I/O allowed in the request path beyond writing the Call record to the database.

**Inputs:** HTTP POST from UniTalk with JSON payload and signature header
**Outputs:** HTTP 200, Call record in DB (status: `pending`), job on queue

**Steps:**
1. Parse `X-UniTalk-Signature` header (or equivalent) and validate against shared secret
2. Parse payload; extract required fields
3. Check if `unitalk_call_id` already exists — if yes, return 200 (idempotent no-op)
4. Insert Call record with status `pending`
5. Enqueue `process_call` job with `call_id`
6. Return HTTP 200

---

### 3.2 Job Queue

**Responsibility:** Reliable async job delivery between ingestion and processing workers.

- Jobs are durable (persisted, not in-memory)
- Supports delayed retries with configurable backoff
- Supports dead-letter queue for exhausted retries
- Technology: TBD (see [Open Decisions](#12-open-decisions))

**Job types:**
- `process_call(call_id)` — triggers the full pipeline for a call

---

### 3.3 Recording Worker

**Responsibility:** Download audio from the URL in the Call record and upload to object storage.

**Steps:**
1. Fetch Call record; get recording download URL
2. Stream download from UniTalk URL
3. Upload to object storage under a deterministic key: `recordings/{call_id}.{ext}`
4. Update Call record: set `recording_storage_key`, status → `recording_stored`
5. Enqueue next step: `transcribe_call(call_id)`

---

### 3.4 Transcription Worker

**Responsibility:** Send the stored audio to OpenAI Whisper and store the resulting transcript.

**Steps:**
1. Fetch Call record; get `recording_storage_key`
2. Download audio from object storage (or pass signed URL to Whisper)
3. Call OpenAI Whisper API (`whisper-1` model or `whisper-large-v3` for higher accuracy)
4. Parse response: extract `text` (full transcript), `segments` (timestamped), `language`
5. Insert Transcript record linked to call
6. Update Call status → `transcribed`
7. Enqueue next step: `analyze_call(call_id)`

**Whisper request parameters:**
- `model`: `whisper-1` (default) or configurable
- `response_format`: `verbose_json` (to get segments with timestamps)
- `language`: optional; can be left unset for auto-detection

---

### 3.5 Analysis Worker

**Responsibility:** Load the active script, call the AI analysis function, store the result.

**Steps:**
1. Fetch Transcript and active RecruitmentScript
2. Build analysis prompt (see [Section 8](#8-ai-analysis-design))
3. Call AI provider API
4. Parse structured response into an AnalysisResult record
5. Determine if call is flagged (score < threshold)
6. Update Call status → `analyzed` (or `flagged`)

---

### 3.6 Dashboard API

**Responsibility:** Serve aggregated metrics to the frontend.

- Read-only endpoints against the persistent data store
- Supports filtering by date range, agent, and call direction
- Aggregations: count, average, min/max score, pass/fail split
- Time-series queries grouped by day, week, or month

---

### 3.7 Frontend Dashboard

**Responsibility:** Present metrics visually to managers, QA analysts, and recruiters.

- Summary cards: total calls, average score, flagged count
- Time-series chart: volume and average score over selected period
- Agent leaderboard / ranking table
- Flagged calls list with drill-down to call detail
- Call detail view: metadata + audio player + transcript + analysis results

---

## 4. Data Models

### 4.1 Agent

Represents a recruiter/agent who makes or receives calls.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `unitalk_agent_id` | String | External identifier from UniTalk |
| `name` | String | Full name |
| `email` | String | Email address |
| `team` | String | Team or department |
| `created_at` | Timestamp | Record creation time |

---

### 4.2 Call

Core entity representing a single call event.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `unitalk_call_id` | String (unique) | UniTalk's call identifier; used for idempotency |
| `agent_id` | UUID → Agent | FK to Agent |
| `direction` | Enum | `inbound` or `outbound` |
| `started_at` | Timestamp | Call start time (from UniTalk) |
| `ended_at` | Timestamp | Call end time |
| `duration_seconds` | Integer | Call duration in seconds |
| `recording_download_url` | String | Original URL from UniTalk webhook |
| `recording_storage_key` | String | Path in object storage (set after download) |
| `status` | Enum | `pending` → `recording_stored` → `transcribed` → `analyzed` / `flagged` / `*_failed` |
| `created_at` | Timestamp | When the webhook was received |
| `updated_at` | Timestamp | Last status update |

---

### 4.3 Recording

Metadata about the stored audio file (optional separate table or embedded in Call).

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `call_id` | UUID → Call | FK to Call |
| `storage_key` | String | Object storage path |
| `file_size_bytes` | Integer | Size of stored file |
| `audio_format` | String | e.g., `mp3`, `wav`, `ogg` |
| `created_at` | Timestamp | When stored |

---

### 4.4 Transcript

The text output of the transcription service.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `call_id` | UUID → Call | FK to Call (unique) |
| `full_text` | Text | Complete transcript |
| `segments` | JSON | Array of `{start, end, text}` objects |
| `language` | String | Detected language code (e.g., `en`) |
| `model_used` | String | Whisper model name |
| `created_at` | Timestamp | When transcribed |

---

### 4.5 RecruitmentScript

Template defining what recruiters should say.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `name` | String | Script name |
| `version` | String | Semantic version (e.g., `1.0`, `2.1`) |
| `content` | Text | Full script text |
| `key_phrases` | JSON | Array of required phrases/topics for AI to check |
| `is_active` | Boolean | Only one version active per context at a time |
| `team` | String | Optional: team or context this script applies to |
| `created_at` | Timestamp | When created |
| `created_by` | UUID → User | Who created this version |

---

### 4.6 AnalysisResult

The output of the AI analysis for a call.

| Field | Type | Description |
|---|---|---|
| `id` | UUID | Primary key |
| `call_id` | UUID → Call | FK to Call (unique) |
| `script_id` | UUID → RecruitmentScript | Script version used for this analysis |
| `overall_score` | Integer (0–100) | AI-generated quality score |
| `key_phrases_hit` | JSON | Array of required phrases that were covered |
| `key_phrases_missed` | JSON | Array of required phrases that were not covered |
| `sentiment` | Enum | `positive`, `neutral`, `negative` |
| `is_flagged` | Boolean | True if score < configured threshold |
| `raw_ai_response` | Text | Full AI response for auditability |
| `manual_override_score` | Integer | QA Analyst override score (nullable) |
| `manual_override_rationale` | Text | Rationale for override (nullable) |
| `overridden_by` | UUID → User | Who performed the override (nullable) |
| `created_at` | Timestamp | When analysis was created |

---

## 5. API Design

All API endpoints use JSON. Authentication is required (method TBD — JWT or API key).

### 5.1 Webhook Endpoint

```
POST /webhooks/unitalk
```
- **Auth:** Signature header validation (not user auth)
- **Request body:** UniTalk call completion payload
- **Response:** `200 OK` with empty body (always, if signature is valid)
- **Error:** `401 Unauthorized` if signature invalid

---

### 5.2 Calls

```
GET /api/calls
```
Query params: `agent_id`, `from_date`, `to_date`, `direction`, `status`, `flagged`, `page`, `limit`
Response: Paginated list of Call records with summary fields

```
GET /api/calls/{call_id}
```
Response: Full Call detail including Recording metadata, Transcript, and AnalysisResult

```
PATCH /api/calls/{call_id}/analysis
```
Body: `{ "manual_score": 85, "rationale": "..." }`
Auth: QA Analyst role required
Response: Updated AnalysisResult

---

### 5.3 Dashboard

```
GET /api/dashboard/summary
```
Query params: `period` (day|week|month), `from_date`, `agent_id`
Response:
```json
{
  "total_calls": 142,
  "avg_quality_score": 76.3,
  "flagged_calls": 12,
  "pass_count": 130,
  "fail_count": 12
}
```

```
GET /api/dashboard/trends
```
Query params: `period` (day|week|month), `from_date`, `to_date`, `agent_id`
Response: Array of `{ date, call_count, avg_score }` for time-series charts

```
GET /api/dashboard/agents
```
Query params: `period`, `from_date`, `to_date`
Response: Ranked list of agents with `{ agent_id, name, call_count, avg_score, flagged_count }`

---

### 5.4 Scripts

```
GET /api/scripts
```
Response: List of all scripts (all versions)

```
GET /api/scripts/{script_id}
```
Response: Single script detail

```
POST /api/scripts
```
Body: `{ "name", "version", "content", "key_phrases": [...], "team" }`
Auth: QA Analyst or Manager role
Response: Created script

```
PATCH /api/scripts/{script_id}/activate
```
Auth: QA Analyst or Manager role
Response: Activates this version; deactivates previous active version for the same team

---

### 5.5 Recordings

```
GET /api/calls/{call_id}/recording-url
```
Response: `{ "url": "<pre-signed URL>", "expires_at": "..." }`
Auth: Agent can only access own calls; Manager/QA can access any

---

### 5.6 Agents

```
GET /api/agents
```
Response: List of agents

```
GET /api/agents/{agent_id}
```
Response: Agent profile

---

## 6. Processing Pipeline

### State Machine for a Call

```
pending
  │
  ├─(download ok)──→ recording_stored
  │                        │
  │                        ├─(transcribe ok)──→ transcribed
  │                        │                        │
  │                        │                        ├─(analyze ok, score ≥ threshold)──→ analyzed
  │                        │                        ├─(analyze ok, score < threshold)──→ flagged
  │                        │                        └─(analyze fail, retries exhausted)──→ analysis_failed
  │                        └─(transcribe fail, retries exhausted)──→ transcription_failed
  └─(download fail, retries exhausted)──→ download_failed
```

### Retry Policy

| Step | Max Retries | Backoff |
|---|---|---|
| Recording download | 3 | 30s, 60s, 120s |
| Whisper transcription | 3 | 30s, 60s, 120s |
| AI analysis | 3 | 30s, 60s, 120s |

Failed jobs after max retries go to a dead-letter queue and create an alert.

---

## 7. UniTalk Webhook Integration

### Expected Webhook Payload

```json
{
  "call_id": "unitalk-abc123",
  "agent_id": "agent-456",
  "direction": "outbound",
  "started_at": "2026-05-11T09:00:00Z",
  "ended_at": "2026-05-11T09:08:34Z",
  "duration_seconds": 514,
  "recording_url": "https://storage.unitalk.cloud/recordings/abc123.mp3",
  "status": "completed"
}
```

> Note: The exact payload structure must be confirmed against the UniTalk API documentation. The above represents the expected minimum fields.

### Signature Verification

UniTalk signs webhook requests using HMAC-SHA256. The system must:
1. Read the signature from the `X-UniTalk-Signature` request header
2. Compute `HMAC-SHA256(secret_key, request_body)`
3. Compare (constant-time) with the provided signature
4. Reject requests that fail verification with HTTP 401

---

## 8. AI Analysis Design

### Analysis Prompt Structure

The analysis worker constructs a structured prompt containing:

1. **System instructions** — role definition (QA evaluator), output format requirement
2. **Script** — full text of the active recruitment script + list of required key phrases
3. **Transcript** — full call transcript
4. **Task** — score the call, identify covered/missed phrases, assess sentiment

### Expected AI Output Schema

The AI is instructed to return a JSON object:

```json
{
  "overall_score": 82,
  "key_phrases_hit": ["introduction with name", "vacancy description", "salary range mentioned"],
  "key_phrases_missed": ["availability check", "next steps explained"],
  "sentiment": "positive",
  "reasoning": "The recruiter covered most required topics but skipped the availability check and did not clearly explain next steps."
}
```

### Design Principles

- Use structured output mode (JSON response format) to ensure parseable results
- Include a fallback parser that extracts fields from unstructured output if JSON parsing fails
- Store raw AI response alongside parsed fields; always preserve the raw response for audit
- Score threshold for flagging (default 70) must be configurable via environment variable or admin setting
- The analysis prompt and key phrase list are derived from the RecruitmentScript record; changes to the script automatically apply to future calls

---

## 9. Security Design

### Webhook Security
- HMAC signature verification on every request (see Section 7)
- Webhook secret stored in environment variables / secrets manager, never in code

### Recording Access Control
- Recordings stored in private object storage (no public access)
- Playback via time-limited pre-signed URLs (default TTL: 1 hour)
- Pre-signed URL generation requires authenticated API call with appropriate role

### API Authentication
- All API endpoints (except webhook receiver) require authentication
- Role-based access:
  - **Recruiter**: read own calls and recordings only
  - **Manager**: read all calls for their team; view dashboard
  - **QA Analyst**: read all calls; override scores; manage scripts
  - **Admin**: full access

### Data Protection
- TLS 1.2+ required for all external connections
- Encryption at rest for database and object storage
- PII in transcripts (candidate names, phone numbers) subject to configured retention policy
- Configurable data retention: auto-delete recordings and transcripts after N days

### Audit Logging
- All access to recordings logged (user, timestamp, call ID)
- All score overrides logged with user and rationale
- Webhook events logged with arrival timestamp and processing outcome

---

## 10. Error Handling and Retry Strategy

### Idempotency
- Processing is keyed on `unitalk_call_id`
- Before processing, check if a record for this call_id already exists
- If it exists and is already processed, skip and return success
- Database unique constraint on `unitalk_call_id` as a safety net

### Dead Letter Queue
- Jobs that fail all retry attempts are moved to a dead-letter queue
- An alert is generated (email / Slack / monitoring) for each DLQ entry
- DLQ entries can be manually retried via admin tooling after root cause investigation

### Partial Failure Handling
- If transcription succeeds but analysis fails, re-queuing analysis only (no re-transcription)
- Status field on Call enables resuming the pipeline from the correct step

### API Error Responses

```json
{
  "error": "not_found",
  "message": "Call not found",
  "request_id": "req-xyz"
}
```

Standard HTTP status codes: 400 (bad request), 401 (unauthorized), 403 (forbidden), 404 (not found), 422 (validation error), 429 (rate limited), 500 (internal error)

---

## 11. Deployment Architecture

### Services

| Service | Role |
|---|---|
| `api` | REST API server (webhook ingestion + dashboard API) |
| `worker` | Pipeline job processor (recording, transcription, analysis) |
| `db` | Persistent relational data store |
| `queue` | Job queue broker |
| `storage` | Object storage for recordings (S3-compatible) |

### Containerization

All services run as Docker containers. A `docker-compose.yml` is provided for local development. Production deployment targets a container orchestration platform (TBD).

### Environment Configuration

All secrets and environment-specific values are provided via environment variables:
- `UNITALK_WEBHOOK_SECRET` — HMAC signing secret
- `OPENAI_API_KEY` — Whisper API key
- `AI_ANALYSIS_API_KEY` — AI analysis provider key
- `STORAGE_BUCKET` — Object storage bucket name
- `DATABASE_URL` — Database connection string
- `QUEUE_URL` — Job queue connection string
- `QUALITY_SCORE_THRESHOLD` — Flagging threshold (default: 70)

### Scalability

- `worker` service scales horizontally by running multiple replicas; queue broker handles distribution
- `api` service is stateless and scales horizontally behind a load balancer
- `db` scales vertically initially; read replicas added when dashboard query load warrants it

---

## 12. Open Decisions

| # | Decision | Options | Notes |
|---|---|---|---|
| OD-01 | Backend language and framework | Python/FastAPI, Python/Django, Node.js/Express, Go/Gin | TBD by engineering team |
| OD-02 | Database | PostgreSQL, MySQL, MongoDB | Relational DB strongly recommended for dashboard aggregation queries |
| OD-03 | Job queue technology | Celery + Redis, BullMQ (Node), RabbitMQ, AWS SQS | Should match backend language choice |
| OD-04 | Object storage | AWS S3, GCS, Azure Blob, MinIO (self-hosted) | S3-compatible API recommended for portability |
| OD-05 | AI analysis provider | Anthropic Claude, OpenAI GPT-4, local LLM | Whisper confirmed for transcription; analysis provider TBD |
| OD-06 | Frontend framework | React, Vue, Next.js, server-rendered | TBD based on team preference |
| OD-07 | Deployment platform | AWS ECS/EKS, GCP Cloud Run, Azure ACI, self-hosted K8s | TBD based on infrastructure preference |
| OD-08 | UniTalk webhook exact schema | — | Must be confirmed with UniTalk API documentation before implementation |
