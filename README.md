# Recruit-AI

An automated recruitment call quality assurance system that ingests call data via webhooks, transcribes recordings, analyzes conversations against recruitment scripts using AI, and surfaces quality and volume metrics on a dashboard.

## Documentation

| Document | Description |
|---|---|
| [docs/BRD.md](docs/BRD.md) | Business Requirements Document — business goals, stakeholders, scope, and success criteria |
| [docs/PRD.md](docs/PRD.md) | Product Requirements Document — user stories, functional and non-functional requirements |
| [docs/SDD.md](docs/SDD.md) | Software Design Document — architecture, data models, API design, and processing pipeline |

## System Overview

```
UniTalk (calls) → Webhook Ingestion → Job Queue
                                          ↓
                               Download Recording → Object Storage
                                          ↓
                               Transcribe (Whisper) → Transcript Store
                                          ↓
                               AI Analysis vs Script → Analysis Results
                                          ↓
                               Dashboard API → Frontend Dashboard
```

## Project Status

> Documentation phase. Technology stack selection and implementation are in progress.
