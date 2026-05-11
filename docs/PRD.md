# Product Requirements Document (PRD)

**Project:** Recruit-AI — Recruitment Call Quality Assurance System
**Version:** 1.0
**Date:** 2026-05-11
**Status:** Draft

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [User Personas](#2-user-personas)
3. [User Stories](#3-user-stories)
4. [Functional Requirements](#4-functional-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Out of Scope](#6-out-of-scope)
7. [Acceptance Criteria](#7-acceptance-criteria)

---

## 1. Product Overview

Recruit-AI is a backend-driven quality assurance platform for recruitment call centers. The system connects to the UniTalk telephony platform via webhooks to ingest completed call events, downloads and stores recordings, transcribes audio using OpenAI Whisper, and runs AI-powered analysis comparing the transcript against a stored recruitment script. Results are surfaced to managers, QA analysts, and recruiters through a dashboard that provides call volume and quality metrics filterable by day, week, and month.

**Core value proposition:** Every call is automatically reviewed, scored, and archived — making 100% QA coverage achievable at zero marginal cost per call.

---

## 2. User Personas

### Persona 1: Recruiter / Agent
- **Who:** Front-line recruitment staff who conduct calls with candidates and clients
- **Goal:** Understand how their call quality is scored; improve adherence to the script
- **Pain points:** Delayed feedback; unclear scoring criteria; no way to revisit what was said
- **Key needs:** View own call scores; listen back to recordings; see which script phrases were missed

### Persona 2: Recruitment Manager
- **Who:** Team lead or department head overseeing a group of recruiters
- **Goal:** Monitor team performance; identify underperforming agents; track quality trends
- **Pain points:** No consolidated view of team quality; manual QA reports are slow and incomplete
- **Key needs:** Dashboard with volume and quality metrics by agent and time period; trend charts; flagged call alerts

### Persona 3: QA Analyst
- **Who:** Specialist responsible for calibrating quality standards and reviewing borderline calls
- **Goal:** Validate AI scores, override incorrect assessments, and refine scripts
- **Pain points:** Currently listens to every call manually; no tooling to prioritize reviews
- **Key needs:** Queue of flagged calls; ability to listen, read transcript, and override AI score; script management

---

## 3. User Stories

| ID | Persona | Story |
|---|---|---|
| US-01 | System | As the system, I receive a webhook from UniTalk when a call ends, so that I can begin processing without polling |
| US-02 | System | As the system, I download and store the call recording, so that it is available for transcription and playback |
| US-03 | System | As the system, I transcribe the recording and store the result, so that AI analysis can be performed |
| US-04 | System | As the system, I analyze the transcript against the active recruitment script and store a score, so that quality data is available without human effort |
| US-05 | Recruitment Manager | As a Recruitment Manager, I want to view a dashboard of call volume and quality scores filtered by day, week, or month, so that I can monitor team performance trends |
| US-06 | Recruitment Manager | As a Recruitment Manager, I want to see each recruiter's average quality score and call volume, so that I can identify top performers and those needing coaching |
| US-07 | QA Analyst | As a QA Analyst, I want to see a list of calls that scored below the quality threshold, so that I can prioritize my manual review queue |
| US-08 | QA Analyst | As a QA Analyst, I want to listen to a recording and read its transcript side-by-side, so that I can validate the AI score efficiently |
| US-09 | QA Analyst | As a QA Analyst, I want to create and update recruitment script templates, so that AI analysis uses the most current approved script |
| US-10 | Recruiter | As a Recruiter, I want to view my own call scores and see which phrases I missed, so that I can improve my script adherence |
| US-11 | Recruiter | As a Recruiter, I want to listen back to my own recordings, so that I can self-review my performance |
| US-12 | Recruitment Manager | As a Recruitment Manager, I want to export quality and volume data for a selected period, so that I can include it in performance reports |

---

## 4. Functional Requirements

### 4.1 Webhook Ingestion

| ID | Requirement |
|---|---|
| FR-01 | The system must expose a `POST /webhooks/unitalk` endpoint to receive call completion events from UniTalk |
| FR-02 | The endpoint must validate the webhook signature (HMAC or token-based) before processing the payload |
| FR-03 | The endpoint must respond with HTTP 200 within 200ms of receiving the request, regardless of processing time |
| FR-04 | The system must parse the webhook payload to extract: call ID, agent ID, start time, end time, duration, call direction, and recording download URL |
| FR-05 | The system must handle duplicate webhook deliveries idempotently (same call ID must not create duplicate records) |

### 4.2 Call Recording Storage

| ID | Requirement |
|---|---|
| FR-06 | The system must download the call recording from the URL provided in the webhook payload |
| FR-07 | The recording must be stored in object storage with a stable internal reference |
| FR-08 | The system must support generating time-limited pre-signed URLs for secure playback without exposing raw storage paths |
| FR-09 | The system must track download status and retry failed downloads with exponential backoff (up to 3 attempts) |

### 4.3 Audio Transcription

| ID | Requirement |
|---|---|
| FR-10 | The system must send each stored recording to OpenAI Whisper API for transcription after successful download |
| FR-11 | The system must store the full transcript text and timestamped segments linked to the call record |
| FR-12 | The system must detect and store the language of the call as identified by Whisper |
| FR-13 | The system must retry transcription on API failure using exponential backoff (up to 3 attempts) |
| FR-14 | The system must mark a call with status `transcription_failed` if all retries are exhausted, and surface it for manual review |

### 4.4 AI Script Compliance Analysis

| ID | Requirement |
|---|---|
| FR-15 | The system must compare each transcript against the recruitment script associated with the call's team or context |
| FR-16 | The analysis must produce an overall quality score (0–100) |
| FR-17 | The analysis must identify which required script phrases or topics were covered and which were missed |
| FR-18 | The analysis must include a sentiment indicator (positive / neutral / negative) for the overall conversation |
| FR-19 | The system must flag any call with an overall score below a configurable threshold (default: 70/100) |
| FR-20 | The system must store the raw AI response alongside structured analysis results for auditability |
| FR-21 | QA Analysts must be able to override the AI score with a manual score and a written rationale |

### 4.5 Dashboard — Quality and Volume Metrics

| ID | Requirement |
|---|---|
| FR-22 | The dashboard must display total call volume for the selected period (day / week / month) |
| FR-23 | The dashboard must display average quality score for the selected period |
| FR-24 | The dashboard must display pass/fail breakdown (calls above and below quality threshold) |
| FR-25 | The dashboard must display a time-series chart of call volume and average score over the selected period |
| FR-26 | The dashboard must allow filtering by individual agent/recruiter |
| FR-27 | The dashboard must allow filtering by call direction (inbound / outbound) |
| FR-28 | The dashboard must display a ranked list of agents by average quality score for the selected period |
| FR-29 | The dashboard must provide a list of flagged calls (below threshold) with agent name, date, duration, and score |

### 4.6 Script Management

| ID | Requirement |
|---|---|
| FR-30 | Authorized users must be able to create a new recruitment script with a name, version, and content |
| FR-31 | Scripts must support a list of required key phrases that the AI checks for coverage |
| FR-32 | The system must maintain version history for each script; analysis results must reference the script version used |
| FR-33 | Only one script version can be active per team/context at a time |

### 4.7 Call Detail View

| ID | Requirement |
|---|---|
| FR-34 | Users must be able to view a detail page for each call showing: metadata, playback player, full transcript, and analysis results |
| FR-35 | The transcript view must highlight covered and missed key phrases |
| FR-36 | The playback player must support seeking; optionally sync playback position with transcript |

---

## 5. Non-Functional Requirements

### Performance
- NFR-01: Webhook endpoint must respond within 200ms under normal load
- NFR-02: Full processing pipeline (download → transcribe → analyze) must complete within 5 minutes of call end for calls under 30 minutes
- NFR-03: Dashboard API must return aggregated data within 2 seconds

### Reliability
- NFR-04: Webhook ingestion must be idempotent; duplicate deliveries must not cause duplicate processing
- NFR-05: Failed pipeline steps must be retried automatically; unrecoverable failures must be surfaced for manual intervention
- NFR-06: System uptime must be ≥ 99.5% (excluding planned maintenance)

### Security
- NFR-07: Webhook requests must be authenticated via signature verification
- NFR-08: Call recordings must not be publicly accessible; access must require authenticated pre-signed URLs
- NFR-09: All data in transit must be encrypted (TLS 1.2+); data at rest must be encrypted
- NFR-10: Role-based access control must enforce that recruiters can only view their own calls

### Scalability
- NFR-11: The pipeline must use async queue-based processing to handle burst call volumes without data loss
- NFR-12: The system must support horizontal scaling of processing workers

### Compliance
- NFR-13: Call recordings and transcripts must support configurable retention periods for GDPR compliance
- NFR-14: The system must provide an audit log of access to call recordings

---

## 6. Out of Scope

- Live / real-time call transcription or monitoring
- Candidate-facing portal or candidate experience features
- Integration with ATS, CRM, or HRIS platforms (planned for future phase)
- Outbound dialer or call scheduling functionality
- Multi-language script compliance (initial version: English only)
- Mobile applications
- Video call support

---

## 7. Acceptance Criteria

### Webhook Ingestion
- [ ] A test webhook POST to `/webhooks/unitalk` with a valid signature creates a Call record and enqueues a processing job
- [ ] A duplicate webhook with the same call ID does not create a second Call record
- [ ] An invalid signature returns HTTP 401

### Recording Storage
- [ ] A recording is downloaded and stored within 60 seconds of job creation
- [ ] A pre-signed playback URL can be generated and expires after the configured TTL
- [ ] A failed download is retried up to 3 times before the call is marked `download_failed`

### Transcription
- [ ] A stored recording is successfully transcribed and the transcript is linked to the call
- [ ] The transcript includes timestamped segments

### AI Analysis
- [ ] An analysis result is created for each transcribed call containing a score (0–100), covered phrases, and missed phrases
- [ ] A call scoring below 70 is marked as flagged
- [ ] A QA Analyst can override the score and add a rationale

### Dashboard
- [ ] Dashboard shows correct call count and average score for day, week, and month filters
- [ ] Filtering by agent returns only that agent's calls
- [ ] Time-series chart reflects correct data points for the selected period

### Scripts
- [ ] A new script can be created with name, version, content, and required phrases
- [ ] Activating a new version deactivates the previous version
- [ ] Analysis results reference the script version that was active at the time of the call
