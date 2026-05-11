# Business Requirements Document (BRD)

**Project:** Recruit-AI — Recruitment Call Quality Assurance System
**Version:** 1.0
**Date:** 2026-05-11
**Status:** Draft

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Business Problem](#2-business-problem)
3. [Business Objectives](#3-business-objectives)
4. [Stakeholders](#4-stakeholders)
5. [Scope](#5-scope)
6. [Business Requirements](#6-business-requirements)
7. [Success Criteria and KPIs](#7-success-criteria-and-kpis)
8. [Assumptions and Constraints](#8-assumptions-and-constraints)
9. [Risks](#9-risks)

---

## 1. Executive Summary

Recruit-AI is an automated quality assurance system for recruitment teams. It captures call data from the UniTalk telephony platform via webhooks, stores and transcribes call recordings, analyzes conversations against defined recruitment scripts using AI, and presents quality and volume metrics on a management dashboard. The goal is to replace slow, inconsistent manual QA processes with a scalable, data-driven approach.

---

## 2. Business Problem

Recruitment teams make a high volume of outbound and inbound calls daily. Ensuring that recruiters follow approved scripts, maintain professional tone, and cover required talking points is critical for candidate experience and compliance. Currently:

- **Manual QA is a bottleneck.** QA analysts can only review a small fraction of calls, leaving most calls unmonitored.
- **Feedback is delayed.** Recruiters receive quality feedback days or weeks after a call, reducing its impact.
- **Consistency is low.** Different QA analysts apply different standards when scoring calls.
- **No visibility at scale.** Management cannot track call quality trends by agent, team, or time period without significant manual effort.
- **Script adherence is unknown.** There is no systematic way to verify whether recruiters follow the approved recruitment script.

---

## 3. Business Objectives

| # | Objective |
|---|---|
| BO-01 | Automate the capture and archival of all recruitment call recordings |
| BO-02 | Eliminate manual transcription effort by automating speech-to-text conversion |
| BO-03 | Provide consistent, AI-driven quality scores for every call against the recruitment script |
| BO-04 | Give management real-time visibility into call volume and quality trends |
| BO-05 | Reduce average QA review time per call from hours to minutes |
| BO-06 | Enable data-driven coaching and performance management for recruiters |

---

## 4. Stakeholders

| Role | Interest | Influence |
|---|---|---|
| **Recruitment Manager** | Team performance visibility, script compliance, coaching data | High |
| **QA Analyst** | Calibrated scoring, ability to review flagged calls, override AI scores | High |
| **Recruiter / Agent** | Understand own performance, receive timely feedback | Medium |
| **IT / Operations** | System reliability, security, infrastructure costs | Medium |
| **Legal / Compliance** | Data retention policies, GDPR compliance, PII handling | High |
| **Product Owner** | Feature prioritization, roadmap alignment | High |

---

## 5. Scope

### In Scope

- Receiving call event data from UniTalk via HTTP webhooks
- Downloading and storing call recordings in object storage
- Automatically transcribing call recordings using a speech-to-text service
- Analyzing transcripts against defined recruitment scripts using AI
- Scoring calls on key criteria (script adherence, key phrase coverage, tone)
- Flagging calls that fall below a configurable quality threshold
- Providing a dashboard showing call volume and quality metrics, filterable by day, week, and month
- Managing recruitment script templates (create, update, version)

### Out of Scope

- Live / real-time call monitoring or transcription
- Candidate-facing features or candidate portal
- Integration with CRM, ATS, or HR systems (future phase)
- Outbound auto-dialer functionality
- Recruiter scheduling or shift management
- Custom voice analysis beyond transcription (e.g., acoustic sentiment analysis)

---

## 6. Business Requirements

| ID | Requirement | Priority |
|---|---|---|
| BR-01 | The system must receive call event notifications from UniTalk in real time via webhooks | Must Have |
| BR-02 | The system must store a record of every call including metadata (agent, duration, timestamp, direction) | Must Have |
| BR-03 | The system must download and persistently store call recording audio files | Must Have |
| BR-04 | The system must automatically transcribe call recordings after the call ends | Must Have |
| BR-05 | The system must analyze each transcript against the applicable recruitment script | Must Have |
| BR-06 | The system must produce a quality score for each call | Must Have |
| BR-07 | The system must identify which required script phrases were covered and which were missed | Must Have |
| BR-08 | The system must flag calls that score below a configurable quality threshold | Must Have |
| BR-09 | The system must present a dashboard showing call volume and quality metrics | Must Have |
| BR-10 | The dashboard must support filtering by day, week, and month | Must Have |
| BR-11 | The dashboard must display metrics broken down by individual recruiter/agent | Should Have |
| BR-12 | Authorized users must be able to create, update, and version recruitment scripts | Must Have |
| BR-13 | QA Analysts must be able to listen to call recordings from within the system | Should Have |
| BR-14 | The system must support multiple concurrent webhook events without data loss | Must Have |
| BR-15 | All call data and recordings must be stored securely with access controls | Must Have |

---

## 7. Success Criteria and KPIs

| KPI | Target |
|---|---|
| Transcription accuracy (Word Error Rate) | < 10% WER |
| Time from call end to analysis complete | < 5 minutes |
| Percentage of calls analyzed (vs. total received) | > 99% |
| Dashboard page load time | < 2 seconds |
| QA analyst manual review time saved | > 70% reduction vs. baseline |
| System uptime | > 99.5% |
| Webhook processing success rate | > 99.9% |

---

## 8. Assumptions and Constraints

### Assumptions

- UniTalk provides a webhook that fires when a call ends and includes a URL to download the recording
- UniTalk webhook payloads include sufficient metadata (agent ID, call ID, duration, direction, timestamps)
- Call recordings are in a common audio format compatible with the transcription service (e.g., MP3, WAV, OGG)
- The recruitment team will provide and maintain script templates
- Average call duration is between 2 and 30 minutes, suitable for batch transcription
- The system will be deployed in a cloud environment with access to object storage

### Constraints

- Call recordings may contain PII (candidate names, contact details) — storage and processing must comply with applicable data protection regulations (e.g., GDPR)
- Data retention periods for recordings and transcripts must be configurable to meet legal requirements
- The system must not introduce more than 200ms of latency to the webhook response path
- Budget constraints may limit the choice of AI/transcription provider

---

## 9. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Transcription accuracy is insufficient for non-native English speakers or noisy calls | Medium | High | Evaluate Whisper large model; allow manual transcript correction |
| AI analysis produces inconsistent or hallucinated scores | Medium | High | Design structured prompts; include confidence scores; allow QA override |
| UniTalk webhook format changes without notice | Low | High | Version webhook handler; add payload validation with clear error logging |
| Storage costs grow beyond budget as call volume scales | Medium | Medium | Implement configurable retention policy; compress audio files |
| Processing pipeline backlog during high call volume periods | Low | High | Use queue-based async processing with horizontal scaling |
| GDPR non-compliance due to improper PII handling | Low | Critical | Conduct privacy impact assessment; implement encryption, access control, and retention policies before go-live |
