# Legal Intake Orchestrator

**Problem:** Law firms processing 10,000+ monthly client inquiries often require ~15 minutes of manual triage per case for classification, validation, and draft generation.

**Solution:** An autonomous multi-agent AI orchestrator built on the Google Gemini 2.5 Flash API that automates intake processing, cutting the manual triage workflow down to just 5 seconds per case.

---

## Key Features

### 🤖 Multi-Agent AI Orchestrator
- **RecordsWrangler Agent** – Generates HIPAA-compliant medical records requests.
- **Scheduling Agent** – Coordinates intake appointments.
- **Status Agent** – Handles case status inquiries.

### ✅ Automated Validation Loop
- **Confidence Threshold**: Designed a validation loop that requires at least 85% model confidence before accepting an AI-generated action.
- **Auto-Retry Mechanism**: Automatically retries with structured feedback to prevent hallucinated outputs and ensure high accuracy.

### 🎯 Multi-Provider Handling
- Automatically detects when multiple providers (3-7+) are mentioned in a single inquiry.
- Generates individualized, provider-specific request drafts while maintaining timeline and incident context.

### ⚡ Batch Processing
- Safely processes parallel requests, scaling to analyze 20+ concurrent inquiries reliably in ~40 seconds.

---

## Tech Stack
- **Backend:** Python, Flask
- **Frontend:** React, Tailwind CSS
- **AI/LLM:** Google Gemini 2.5 Flash API

---

## Performance Metrics
- **Efficiency Gain:** Reduced triage time from 15 minutes to ~5 seconds per case.
- **Quality Assurance:** Maintains ≥85% confidence threshold to guarantee output validity.
- **Throughput:** Scalable to handle 10,000+ monthly inquiries autonomously.
