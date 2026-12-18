# CareFlow: Hospital Incident Triage & Response Coordinator

[![Live demo](https://img.shields.io/badge/Live_demo-careflow--triage.vercel.app-1a1b27?logo=vercel&logoColor=7aa2f7)](https://careflow-triage.vercel.app)
[![Build and deploy](https://github.com/saurabyadav0027/careflow-triage/actions/workflows/deploy.yml/badge.svg)](https://github.com/saurabyadav0027/careflow-triage/actions/workflows/deploy.yml)
![React](https://img.shields.io/badge/React-18-1a1b27?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-1a1b27?logo=typescript&logoColor=3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-1a1b27?logo=tailwindcss&logoColor=38BDF8)

CareFlow is a dashboard for reporting and coordinating hospital incidents, such as a ventilator alarm, a patient fall, a medication error or a hazardous spill. Each incident gets a rule-based urgency score and an SLA countdown. Coordinators dispatch a responder, track the incident on a board, resolve it with a root cause and corrective action, and generate an SBAR shift-handover report.

- **Live demo:** https://careflow-triage.vercel.app
- **Demo video:** [3–5 minute walkthrough](https://drive.google.com/file/d/1I4dAGD1g-tJhufX0DSBrQobEZ3iATXyh/view?usp=sharing)
- **Author:** Saurabkumar Yadav (`saurabkumar.25bcs10244@sst.scaler.com`). Built as an end-term software project.

## Problem

In many hospitals, incident alerts travel through WhatsApp groups, whiteboards and phone calls. Urgent cases get buried, response times aren't tracked, and open issues are missed when shifts change.

## Who it's for

- **Triage and charge nurses:** log incidents quickly and get a consistent first priority
- **On-duty doctors and medical officers:** see an ordered queue of assigned cases
- **Biomedical engineers:** see equipment failures and their urgency
- **Quality and safety leads:** review root causes, response times and SLA compliance

## Features

### Intake and triage scoring
- Staff record the department, bed or location, category and description, then answer four questions: life-threatening hazard, unstable vitals, altered consciousness, and equipment criticality (none / auxiliary / life-support).
- A rule-based score (1–10) sets the priority and SLA: **P1** 15 min, **P2** 1 h, **P3** 4 h, **P4** 24 h. A life-threatening hazard or life-support equipment always means P1.
- Every score comes with a written rationale listing the rules that fired.
- Clinicians can override the priority, but must write a justification, and both the override and the computed baseline are recorded.

### Dispatch and workload
- Responder roster with role and status (`AVAILABLE`, `ON_CALL`, `ENGAGED`, `OFF_DUTY`).
- The dispatch dialog warns when a responder already has 2 or more active incidents.
- Dispatching updates the responder's workload, and resolving releases it.

### Guarded status changes and resolution
- Status changes go through a single validation function (`services/stateMachine.ts`) that returns the reason when a change isn't allowed.
- An incident can't be resolved without a root cause (`Equipment Wear`, `Human Protocol Error`, `Clinical Complication`, `External Infrastructure Failure`, `Supply Shortage`), corrective-action notes of at least 10 characters, and the name of the person signing off.
- Resolution records the time to resolve and whether the SLA was met. Resolved incidents are locked.
- Every change appends an entry (time, actor, old and new status, notes) to the incident's audit trail.

### SBAR shift handover
- Generates a Situation–Background–Assessment–Recommendation summary for morning, evening or night shifts: open incidents, open P1/P2 cases and SLA breaches.
- Copy it as Markdown, download a `.md` file, or print it.

### Board, list and analytics
- Kanban board by status, plus a filterable incident list (search, status, priority, department, category, breached-only).
- Live SLA countdowns that turn amber in the last 15 minutes and red once breached.
- Analytics: SLA compliance, current breaches, average resolution time, incidents by priority and department, and root-cause counts.

### Data
- Data is kept in the browser's localStorage under versioned keys, starting from a seed dataset.
- Reset to demo data, or export and import everything as JSON.

## Incident lifecycle

```mermaid
stateDiagram-v2
    [*] --> REPORTED: incident logged, score + SLA set
    REPORTED --> TRIAGED
    REPORTED --> DISPATCHED: responder assigned
    TRIAGED --> DISPATCHED
    DISPATCHED --> IN_PROGRESS
    DISPATCHED --> RESOLVED: root cause + action + sign-off
    IN_PROGRESS --> RESOLVED: root cause + action + sign-off
    REPORTED --> ESCALATED: reason required, priority set to P1
    TRIAGED --> ESCALATED
    DISPATCHED --> ESCALATED
    IN_PROGRESS --> ESCALATED
    ESCALATED --> DISPATCHED: re-dispatch
    ESCALATED --> IN_PROGRESS
    RESOLVED --> [*]
```

## Tech stack

- **React 18** with **TypeScript 5.6** in strict mode
- **Vite 5** for development and builds
- **Tailwind CSS 3** for styling, **lucide-react** for icons
- **localStorage** for persistence, with typed models and JSON import/export
- **Node's built-in test runner** (`node --test`)
- **GitHub Actions** builds and deploys to GitHub Pages on every push to `main`; the live demo is hosted on **Vercel**

## Project structure

```
src/
├── types/index.ts            domain models: Incident, Responder, TriageAssessment, AuditLogEntry, ShiftHandoverReport
├── services/
│   ├── triageEngine.ts       triage score, priority, SLA maths and countdown text
│   ├── stateMachine.ts       transition rules and audit entries
│   ├── handoverService.ts    SBAR report and Markdown export
│   └── storage.ts            localStorage load/save, seed fallback, JSON import/export
├── data/seedData.ts          starting incidents and responders
├── components/
│   ├── layout/               header, sidebar, toast
│   ├── incidents/            list, detail, new-incident, dispatch and resolve dialogs
│   ├── board/                Kanban board
│   ├── responders/           responder roster
│   ├── handover/             SBAR handover view
│   ├── analytics/            analytics dashboard
│   └── common/               priority and status badges, SLA timer
└── App.tsx                   application state and handlers
```

## Running locally

You need Node.js 18 or newer.

```bash
git clone https://github.com/saurabyadav0027/careflow-triage.git
cd careflow-triage
npm install
npm run dev        # http://localhost:5173
npm test           # unit tests
npm run build      # production build in dist/
npm run preview    # serve the production build
```

No API keys or environment variables are needed.

## Known limitations

- **Single browser:** data lives in localStorage, so it isn't shared between users or devices. Real use needs a backend with a shared database, logins and roles.
- **Sign-off is a typed name,** not a verified account, and the audit trail can be edited by anyone with access to the browser's storage.
- **The triage score is a simple weighted checklist** for demonstration. It is not a clinical protocol and must not be used for patient care.
- **Tests:** the 6 unit tests currently use copies of the scoring and transition functions rather than importing them. Moving to Vitest with direct imports is planned.
- **Escalated incidents** don't yet have their own column on the Kanban board.

## Roadmap

- Vitest tests that import the real services, plus component tests for the dialogs
- One reducer that sends every action through the transition rules
- A backend (database, authentication, server-side audit log) and real-time updates across screens
- Alerts when an SLA is about to be breached
- Accessibility pass on dialogs and colour-coded states
