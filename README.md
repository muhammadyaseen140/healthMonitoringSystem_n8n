# CarePulse: AI Patient Risk Assessment & Alerting

CarePulse is an end-to-end clinical risk assessment pipeline. A web intake form collects patient details and vital signs, an **n8n** workflow validates and enriches the data, an **OpenAI** model scores the patient's risk, and the right care team is alerted by **Gmail** or **Slack** according to severity. Every assessment is logged to **Google Sheets**, and a structured report is returned to the form in seconds.

> **Disclaimer:** CarePulse is a demonstration project. It is **not a medical device** and must not be used for real clinical decisions or with real patient data. Its output supports, and never replaces, professional clinical judgement.

---

## Table of contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Tech stack](#tech-stack)
4. [How the workflow works](#how-the-workflow-works)
5. [Risk levels and alert routing](#risk-levels-and-alert-routing)
6. [Getting started](#getting-started)
7. [Configuration](#configuration)
8. [API contract](#api-contract)
9. [Testing](#testing)
10. [Security and privacy](#security-and-privacy)
11. [Troubleshooting](#troubleshooting)
12. [Project structure](#project-structure)
13. [Roadmap](#roadmap)
14. [License](#license)

---

## Features

- **Professional intake form** with demo data buttons, client-side and server-side validation, and a printable risk report.
- **Instant risk report** with risk score, AI confidence, vitals colour-coded as Normal / Watch / Critical, recommended actions and clinical narrative.
- **Hybrid assessment:** deterministic rule-based checks on vital signs run first, then an AI model assesses the full clinical picture.
- **Severity-based alerting:** CRITICAL (email + Slack), HIGH, MEDIUM, low-confidence and error alerts each get a dedicated HTML email.
- **Confidence gate:** results below 65% AI confidence are diverted to a manual review path instead of being trusted.
- **Fail-safe error handling:** if the AI call fails, the patient is *never* marked low risk. The case is escalated for immediate manual review.
- **Rate limiting:** a maximum of 5 requests per patient per 10 minutes, with a clean `429` response.
- **Prompt-injection hardening:** user text is sanitised and isolated inside `<patient_data>` tags, and the model is told to treat it as data only.
- **Audit trail:** every assessment is written to Google Sheets with timestamps, risk data and notification status.

---

## Architecture

```mermaid
flowchart LR
    A[Patient intake form<br/>Flask app] -->|POST /submit| B[Webhook]
    B --> C{Rate limit<br/>5 / patient / 10 min}
    C -- blocked --> R429[Respond 429]
    C -- allowed --> D[Validate & sanitise]
    D --> E[Clinical enrichment<br/>ward, age, vital thresholds]
    E --> F[Build AI prompt]
    F --> G[LLM chain<br/>OpenAI + structured parser]
    G -- success --> H[Merge]
    G -- failure --> X[Handle AI error]
    H --> I{Confidence gate<br/>above 65%?}
    I -- no --> LC[Handle low confidence]
    I -- yes --> S{Switch by risk level}
    S --> CR[CRITICAL]
    S --> HI[HIGH]
    S --> ME[MEDIUM]
    S --> LO[LOW]
    CR & HI & ME & LO & LC & X --> N[Email / Slack alerts]
    N --> AU[Audit logger]
    AU --> GS[(Google Sheets)]
    GS --> RB[Build response]
    RB --> RW[Respond to webhook]
    RW --> A
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Web app | Python 3, Flask, vanilla HTML/CSS/JavaScript |
| Orchestration | n8n (self-hosted) |
| AI | OpenAI `gpt-4o-mini` through the n8n Basic LLM Chain and Structured Output Parser |
| Notifications | Gmail, Slack |
| Audit storage | Google Sheets |

---

## How the workflow works

The workflow is organised into six stages.

| Step | Stage | What it does |
|---|---|---|
| 01 | **Patient data ingestion** | Webhook receives the payload, applies the rate limit, validates required fields and ranges, sanitises input and generates a unique `processingId`. |
| 02 | **AI risk assessment engine** | Enriches the data with department, escalation level, high-risk conditions, age category and rule-based critical vital flags. Builds a structured prompt and calls the model with retries and a timeout. |
| 03 | **Risk routing** | The confidence gate sends uncertain results to manual review. Everything else is routed by risk level. |
| 04 | **Risk handlers** | One handler per outcome builds the email subject, HTML body, optional Slack message, priority and SLA. |
| 05 | **Multi-channel alert delivery** | Gmail for every alert type, plus Slack for CRITICAL. Delivery nodes continue on failure so auditing always runs. |
| 06 | **Audit, response** | The audit logger records the outcome in Google Sheets. A final node builds the response and returns it to the form. |

### Rule-based critical vital checks

These run before the AI and are passed to it as context.

| Vital | Critical when |
|---|---|
| Oxygen saturation (SpO2) | below 90% |
| Heart rate | above 130 or below 40 bpm |
| Temperature | above 39.5 °C or below 35.0 °C |
| Blood pressure | systolic 180+ or diastolic 120+ (crisis), systolic below 90 (hypotension) |
| Respiratory rate | above 30 or below 8 per minute |
| Glucose | above 300 or below 70 mg/dL |

Two or more critical flags set the pre-assessment to `HIGH_SUSPICION`, one flag to `ELEVATED`, none to `NORMAL`.

> These thresholds are for demonstration only. Have them reviewed by qualified clinicians before any real use.

---

## Risk levels and alert routing

| Risk level | Score | Notification | Target response (SLA) |
|---|---|---|---|
| CRITICAL | 80 to 100 | Email + Slack | 15 min |
| HIGH | 60 to 79 | Email | 60 min |
| MEDIUM | 40 to 59 | Email | 240 min |
| LOW | 0 to 39 | None (logged only) | n/a |
| LOW CONFIDENCE | any | Email, marked URGENT if the AI suggested HIGH or CRITICAL | 120 min (30 min if urgent) |
| ERROR (AI failed) | n/a | Email, manual review required | 30 min |

Alert emails go to the address entered in the form **and** to the ward team resolved from the ward name (for example ICU, CCU, Emergency, Cardiology).

---

## Getting started

### Prerequisites

- Python 3.9 or newer
- A running n8n instance (self-hosted)
- An OpenAI API key with available credit
- Gmail, Slack and Google Sheets credentials configured in n8n

### 1. Set up the web app

```bash
git clone <your-repository-url>
cd carepulse

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install flask requests
python app.py
```

Open <http://127.0.0.1:5000>.

### 2. Set up the n8n workflow

1. Import the workflow JSON (see [Project structure](#project-structure)).
2. Create and select credentials for **OpenAI**, **Gmail**, **Slack** and **Google Sheets** on the relevant nodes.
3. On the **OpenAI Chat Model** node use model `gpt-4o-mini`, temperature `0.1` to `0.2` and timeout `45000` ms.
4. In the **Structured Output Parser**, keep the JSON example aligned with the 13 fields listed in [API contract](#api-contract).
5. Create the audit Google Sheet with these columns: `Processing ID`, `Patient ID`, `Patient Name`, `Age`, `Gender`, `Ward`, `Doctor`, `Risk Level`, `Risk Score`, `Confidence`, `Alert Type`, `Assessment Time`, `Parse Error`.
6. Replace every placeholder address (for example `icu-team@hospital.com`) in the enrichment node with real team addresses, or with your own test addresses while testing.

### 3. Choose test or production mode

| Mode | Webhook URL | Notes |
|---|---|---|
| Test | `http://localhost:5678/webhook-test/health-leads` | Click **Listen for test event** before every submit. Rate limiting does not persist. Make sure no test data is pinned on the webhook node. |
| Production | `http://localhost:5678/webhook/health-leads` | Activate the workflow. Required for rate limiting to work. |

---

## Configuration

The web app reads these environment variables.

| Variable | Default | Description |
|---|---|---|
| `WORKFLOW_URL` | `http://localhost:5678/webhook-test/health-leads` | Webhook URL of the assessment workflow |
| `REQUEST_TIMEOUT` | `90` | Seconds to wait for the workflow |
| `HOST` | `127.0.0.1` | Bind address |
| `PORT` | `5000` | Bind port |
| `FLASK_DEBUG` | `0` | Set to `1` for debug mode |

Example:

```bash
WORKFLOW_URL=http://localhost:5678/webhook/health-leads python app.py
```

---

## API contract

### Request: `POST /submit`

```json
{
  "patientId": "P1004",
  "patientName": "Jane Doe",
  "age": 34,
  "gender": "Female",
  "ward": "ICU",
  "attendingDoctor": "Dr. Sarah Khan",
  "vitals": {
    "heartRate": 98,
    "bloodPressure": "135/88",
    "oxygenLevel": 94,
    "temperature": 38.2,
    "respiratoryRate": 20,
    "glucoseLevel": 160
  },
  "symptoms": ["Fever", "cough"],
  "medicalHistory": ["Diabetes"],
  "currentMedications": ["Metformin"],
  "notifyEmails": "doctor@example.com"
}
```

Required: `patientId`, `patientName`, `age`, `gender`. The server also validates vital ranges, the blood pressure format and the email address.

### AI output schema (13 fields)

`riskLevel`, `riskScore`, `confidence`, `primaryConcerns`, `clinicalFindings`, `immediateActions`, `monitoringParameters`, `estimatedTimeToIntervention`, `clinicalNarrative`, `flaggedVitals`, `differentialConsiderations`, `recommendedSpecialties`, `medicationAlerts`.

### Response

```json
{
  "success": true,
  "result": {
    "processingId": "PR-1797266777804-80Q0XG",
    "patient": { "id": "P1004", "name": "Jane Doe", "ward": "ICU" },
    "assessment": {
      "riskLevel": "MEDIUM",
      "riskScore": 55,
      "confidence": 0.85,
      "narrative": "..."
    },
    "vitals": { "heartRate": 98 },
    "criticalVitalFlags": [],
    "notification": { "emailRequested": true, "slackRequested": false, "slaMinutes": 240 },
    "needsManualReview": false
  }
}
```

### Error responses

| Status | Meaning |
|---|---|
| `400` | Validation failed (the message explains which field) |
| `429` | Rate limit reached for this patient |
| `502` | Assessment service unavailable or returned an empty response |
| `504` | The workflow took too long |

---

## Testing

The form includes four demo buttons (Low, Medium, High, Critical) that fill the form with sample data. Each button generates a new random Patient ID.

Suggested test cases:

| Case | How | Expected |
|---|---|---|
| Normal flow | Click a demo button and submit | Report card with the matching risk badge and an alert email (except LOW) |
| Critical flow | Use the Critical demo | Email and Slack alert, rule-based flags listed |
| Rate limit | Submit the **same Patient ID** 6 times in 10 minutes (production mode) | The 6th request returns `429` and the form shows a clear message |
| Low confidence | Submit very sparse data | Manual review banner and a low-confidence email |
| AI failure | Temporarily break the OpenAI credential | `ERROR` path: manual review banner and error email |
| Validation | Enter an invalid blood pressure such as `abc` | Rejected with a clear message |

> AI output varies slightly between runs. Cases near a score boundary (for example 59 and 60) can land on either side, so a demo button is a guide to the expected level, not a guarantee.

---

## Security and privacy

- **Use dummy data only.** Do not enter real patient information into a test system.
- Add **authentication and access control** to the web app and the webhook before any production use.
- Patient data is sent to an external AI provider. Review your privacy policy, data-processing agreements and applicable regulations (for example HIPAA or GDPR) first.
- All free text is sanitised, and every value is HTML-escaped before it is placed in an email or the report page.
- Use real, verified recipient addresses in production. Placeholder domains may belong to someone else.
- Keep API keys and credentials in n8n credentials or environment variables. Never commit them.
- The audit sheet contains patient data. Restrict access to it.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Form shows "assessment service is currently unavailable" | n8n is not running, or in test mode **Listen for test event** was not clicked |
| Same old data appears on every submit | Test data is **pinned** on the webhook node. Unpin it |
| `Request timed out` in the OpenAI node | Timeout set too low. Use `45000` ms |
| `Single '}' in template` error | Remove any JSON format block from the prompt. The Structured Output Parser adds it automatically |
| Everything routes to the ERROR path | Check the OpenAI credential, billing or quota, and the model name |
| Rate limit never triggers | The workflow is not **Active**, or the form uses a new random Patient ID each time |
| Report card has no vitals or recommendations | The response node returns the raw spreadsheet row. Add the **Build Response** node before **Respond to Webhook** |
| Audit logger runs twice for CRITICAL | Chain the nodes (email, then Slack, then audit) instead of connecting both to the audit logger |
| Alert email not received | Check the Gmail credential, spam folder and the recipient address |

---

## Project structure

```text
carepulse/
├── app.py                 # Flask web app: intake form, validation, report UI
├── workflow/
│   └── carepulse.json     # Exported n8n workflow (add after export)
├── docs/
│   └── screenshots/       # UI and workflow screenshots (optional)
└── README.md
```

To export the workflow, open it in n8n and use **Download** from the workflow menu. Remove credentials and any real email addresses before committing the file.

---

## Roadmap

- Authentication and role-based access for the intake form
- Lab results and additional clinical data in the assessment
- Trend tracking per patient across repeated assessments
- Delivery confirmation and bounce handling for alert emails
- Escalation if an alert is not acknowledged within its SLA
- Dashboard built on top of the audit sheet
- Automated tests and a CI pipeline

---

## License

Add a license of your choice (for example MIT) before publishing this repository.
