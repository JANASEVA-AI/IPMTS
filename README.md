JANASEVA AI
Intelligent Petition Management and Tracking System
A unified platform for tracking citizen petitions from submission to resolution.
Project	Details
Team	TEAM YUVA
Domain	Smart Governance and Public Services
Track	Software and Artificial Intelligence
Project status	Proposed hackathon prototype
Demonstration data	Fictional petitions and documents
1. Project Overview
JANASEVA AI is an AI-assisted web application designed for government departments, local administrative offices and public service agencies. It helps staff register citizen petitions, assign them to responsible officials, monitor progress and maintain a complete history of actions.

Each petition receives a unique reference number that connects its document, assigned official, latest status, pending duration and previous updates. The system uses optical character recognition (OCR) and text classification to assist staff with document intake. Authorised officials retain responsibility for administrative decisions.
2. Problem Statement and Problem Fit
Public offices receive petitions concerning land records, public services, welfare schemes and other citizen concerns. When records are maintained across paper files and separate systems, staff may struggle to find the current status after a petition has been assigned.
Operational challenge	JANASEVA AI's proposed response
Difficult to locate petitions and supporting documents	Unique reference number and searchable records
Limited visibility after allocation	Assigned official and latest status in one dashboard
Delays and repeated follow-ups	Pending-age indicators and configurable reminders
Scattered records of past actions	Timestamped history of assignments and status changes
Repetitive document reading and categorisation	OCR and AI category suggestions with staff review
The platform can be adapted to the procedures, service categories and languages of different public offices.
3. Key Features
- Petition registration — Upload a PDF, scan or photograph and capture the required petition details.
- OCR-assisted data entry — Extract readable text and allow staff to correct inaccurate or incomplete fields.
- AI category suggestion — Suggest a category from petition text for staff to review and approve.
- Unique petition ID — Provide a consistent reference for retrieval and follow-up.
- Assignment and reassignment — Allow authorised administrators to transfer responsibility while preserving the history.
- Official workspace — Display assigned petitions and allow authorised status updates and remarks.
- Management dashboard — Show status, category distribution, official workloads, pending duration and overdue petitions.
- Search and filters — Find petitions by reference number, petitioner name, location, subject or status, subject to access permissions.
- Audit history — Record important changes with timestamps and the identity of the responsible user.
- Optional citizen notifications — Provide basic status updates through approved SMS arrangements in a future phase.
4. System Architecture
The following diagram shows the proposed architecture.
```mermaid
flowchart TD
    U["Office staff / administrators / officials"] --> F["React and TypeScript interface"]
    F --> B["FastAPI backend"]
    B --> A["Authentication and permissions"]
    A --> W["Petition workflow"]
    W --> O["PaddleOCR and text classifier"]
    O --> R["Staff review"]
    R --> W
    W --> D[("PostgreSQL")]
    W --> S["Protected document storage"]
    D --> M["Dashboard and reporting"]
    M --> F
```
Component	Responsibility
Web interface	Document intake, review, search and dashboards
Backend API	Validation, authentication, permission checks and workflow rules
Document processing	OCR and category suggestions
Workflow service	Registration, assignment, status transitions and audit history
Database	Persistent petition records, users, assignments and events
Document storage	Controlled storage and retrieval of uploaded documents
Reporting	Status counts, pending duration and official workload
5. Workflow
```mermaid
flowchart TD
    A["Receive and upload petition"] --> B["Extract text and suggest category"]
    B --> C{"Staff verify details"}
    C -->|Correction required| D["Edit extracted fields"]
    D --> C
    C -->|Approved| E["Register unique petition ID"]
    E --> F["Administrator assigns official"]
    F --> G["Official records progress"]
    G --> H{"Ready for closure?"}
    H -->|No| G
    H -->|Yes| I["Authorised official records disposal"]
    F --> J["Monitor pending age and workload"]
    G --> J
    I --> K["Retain complete history"]
```
Petition status lifecycle
```mermaid
stateDiagram-v2
    state "Received" as Received
    state "Allocated" as Allocated
    state "Under Enquiry" as Enquiry
    state "Action Taken" as Action
    state "Disposed" as Disposed
    [*] --> Received
    Received --> Allocated
    Allocated --> Enquiry
    Enquiry --> Action
    Action --> Disposed
    Disposed --> [*]
```
Reassignment preserves the petition ID, original registration date and previous assignment records.
6. Technical Depth
Document intelligence
1. Validate the uploaded file type and size.
2. Extract readable text using OCR.
3. Normalise the text and suggest a petition category using an NLP text classifier.
4. Present extracted fields, the suggested category and the original document to staff.
5. Save the reviewed values after staff approval.
If OCR cannot read a document reliably, staff can manually enter the necessary details. The classifier is a proposed component. Its model, training dataset and measured accuracy must be established during development.
Workflow consistency
Status updates and their corresponding history entries should be written within the same PostgreSQL transaction. If either write fails, the transaction rolls back. Unique constraints protect petition references, while backend permission checks restrict changes to authorised users.
Monitoring logic
The dashboard calculates the pending duration from the original registration timestamp.
Pending days = days since registration

Overdue = petition remains open
          AND pending days exceed the configured office threshold
The threshold can differ by category or office. Reassignment does not reset the pending duration.
Proposed data model
Entity	Example fields
users	id, name, role, active
petitions	id, reference, category, subject, petitioner_details, registered_at, status
documents	id, petition_id, storage_reference, file_type
assignments	id, petition_id, official_id, assigned_by, assigned_at, ended_at
status_history	id, petition_id, previous_status, new_status, remarks, changed_by, changed_at
categories	id, name, pending_threshold_days
audit_events	id, actor_id, action, petition_id, occurred_at
The final schema and access rules must be validated during implementation.
7. Proposed Technology Stack
Layer	Technologies
Frontend	React, TypeScript, Tailwind CSS
Backend	Python, FastAPI
Database	PostgreSQL
OCR	PaddleOCR
AI/NLP	Text classification
Analytics and charts	Pandas, Plotly
Development and deployment	VS Code, Git, GitHub, Postman, Docker
8. User Roles and Access
Role	Permissions
Administrator	Manage users, configure categories and pending thresholds, assign or reassign petitions, view management reports
Office staff	Register petitions, upload documents, review AI suggestions, search records and monitor pending cases
Concerned official	View authorised assigned petitions, update progress and record actions, close cases when authorised
Citizen (future extension)	Receive limited, approved updates through verified channels
9. Proposed API Contract
Illustrative endpoints for the planned FastAPI backend.
Method	Endpoint	Purpose
POST	/api/v1/auth/login	Authenticate an authorised user
POST	/api/v1/petitions	Register a reviewed petition
GET	/api/v1/petitions	Search and filter accessible petitions
GET	/api/v1/petitions/{id}	Retrieve petition details
POST	/api/v1/documents/extract	Request OCR and category assistance
POST	/api/v1/petitions/{id}/assign	Assign or reassign a petition
PATCH	/api/v1/petitions/{id}/status	Record an authorised status change
GET	/api/v1/petitions/{id}/history	Retrieve permitted assignment and status history
GET	/api/v1/dashboard/summary	Retrieve permitted workload and status statistics
These routes describe the design and are subject to change during development.
10. Demo Scenario
Use fictional petition JS-0042 for a land record correction.
Day	Event
Day 1	Staff register the petition after correcting a field extracted from a blurred scan.
Day 2	An administrator assigns Officer A.
Day 6	An administrator transfers the petition to Officer B.
Day 9	Officer B requests a survey report.
The dashboard should show the case as Under Enquiry, display its current officer and show eight elapsed days since registration. Searching for JS-0042 should reveal both assignments and the complete status history.
11. Expected Impact and Evaluation
Target	Proposed measurement
100% traceability of registered demo petitions	Retrieve each demo record using its unique reference
20–30% reduction in manual follow-up time	Compare time taken for equivalent status enquiries using the existing workflow and JANASEVA AI
Earlier identification of overdue petitions	Check that open cases exceeding the configured threshold are surfaced
Zero lost updates during the tested reassignment and save scenarios	Verify that status and history remain consistent after controlled failures
These are proposed pilot targets. No completed field trial or independently measured accuracy, speed or impact is claimed.
Benefits
- Citizens — Clearer information about petition progress and potentially fewer repeat visits.
- Office staff — Reduced manual searching and easier case follow-up.
- Administrators — Better oversight of assignments, pending work and disposal progress.
12. Security, Privacy and Responsible AI
The prototype demonstration uses dummy documents and fictional personal information.

The proposed safeguards include authenticated accounts, server-side role-based authorisation, secure document storage, restricted access to sensitive fields, database backups and timestamped audit records. Production secrets should remain outside source control.

Only authorised staff may allocate, reject or dispose of a petition. AI suggestions must remain reviewable and correctable. Any live deployment involving citizen information requires department approval, validated retention rules, access reviews and security testing.
13. Development Roadmap
Phase	Planned deliverables
1. Core records	Registration, document upload, unique references, search, fictional dataset
2. Workflow	Role-based login, assignment and reassignment, status updates, history
3. Dashboard	Pending-age indicators, workload statistics, responsive views
4. AI assistance	OCR, category suggestions, correction and review
5. Validation and pilot	Functional tests, permission tests, OCR evaluation and approved pilot measurements
Scalability
Service categories, status rules, deadlines and supported languages can be configured for different agencies. English document processing is the initial baseline, with Tamil and other regional languages considered through separate testing and staff review.
14. Local Development
The recommended prerequisites are Node.js, Python, PostgreSQL and Docker.

Only the presentation and proposal were available when this README was prepared. Exact installation commands, dependency versions, environment variables, migration commands and launch instructions should be added once the implementation repository is available.

Use a local test database and fictional records for development. Do not commit credentials, real citizen documents or personal information to GitHub.
15. Team
TEAM YUVA
Member	Role
Santhosh M	Team Leader
Yuvathilagan K	Member 1
Jennifer G	Member 2
Dineshkumar K	Member 3
Vinotha B	Member 4
JANASEVA AI aims to make citizen petition handling transparent, traceable and accountable through digital workflows and responsible AI assistance.
# JANASEVA AI — Intelligent Petition Management and Tracking System

> **Team:** TEAM YUVA • **Domain:** Smart Governance and Public Services • **Track:** Software and Artificial Intelligence • **Status:** Working Full-Stack Prototype (Fictional Demo Data)

---

## 1. Project Overview
**JANASEVA AI** is a full-stack administrative governance platform enabling government offices to register citizen petitions, digitize supporting documents via **PaddleOCR**, assist categorization using a modular **Scikit-learn TF-IDF** classifier, allocate and transfer cases across officials with immutable assignment history, track SLA pending durations accurately, and monitor office-wide operations through role-based dashboards and audit logs.

---

## 2. Problem Statement
Public administrative offices receive hundreds of citizen petitions monthly across land records, welfare schemes, civic services, and certificates. When records are maintained across disconnected registers or paper files, staff struggle to answer:
- Where a petition currently stands in the office workflow.
- Which official is currently responsible for it (and who handled it previously).
- What remarks or enquiry updates were recorded earlier.
- How many days the petition has remained pending and whether it has breached its category SLA threshold.

---

## 3. Proposed Solution
| Operational Challenge | JANASEVA AI Implementation |
|---|---|
| Locating petitions & scans | Backend-generated unique `JS-YYYY-NNNNNN` references, searchable records, private document storage |
| Limited visibility post-allocation | Real-time official assignment tracking, immutable reassignment history, and official workspace |
| Unnoticed delays | Server-side pending duration (`Current Date - Original Registration Date`) and category-configurable overdue alerts |
| Scattered action history | Transactional `status_history`, `assignments`, and `audit_events` rendered as a chronological timeline |
| Repetitive manual intake | Modular PaddleOCR text extraction + TF-IDF category suggestions requiring explicit staff verification |

---

## 4. Key Features (Implemented)
- **Role-Based Authentication & RBAC**: JWT access tokens + rotating SHA-256 refresh tokens, Argon2 password hashing (`pwdlib[argon2]`), server-side role enforcement for `Administrator`, `Office Staff`, and `Concerned Official`.
- **OCR-Assisted Petition Intake**: Upload PDF, JPG, JPEG, or PNG documents (validated by extension, MIME, magic bytes, and size), run PaddleOCR + structured field extraction, preview the original document side-by-side, correct extracted values, and register a unique petition reference.
- **Modular AI Category Suggestion**: TF-IDF + Logistic Regression classifier trained on a labeled demonstration dataset with explicit `trained_model`, `rule_based_fallback`, `uncertain`, and `unclassified` attribution. Staff retain final authority.
- **Controlled Workflow & Timeline Engine**: Database-driven `workflow_transitions`, atomic status + history transactions, and chronological timelines.
- **Assignment & Reassignment Preservation**: Reassignments close the prior assignment (`ended_at`), retain all previous officers, and never reset the original `registered_at` pending duration.
- **Dynamic Dashboards, Reports & CSV Export**: Live aggregations, Recharts analytics, category SLA monitoring, and formula-sanitized CSV export.
- **Internal Notification Centre & Audit Trail**: In-app alerts on registration, assignment, reassignment, and status changes, plus immutable audit logging.

---

## 5. System Architecture
```mermaid
flowchart TD
    U["Administrator / Office Staff / Concerned Official"] --> F["React 18 + TypeScript + Vite SPA"]
    F -->|REST /api/v1 + JWT| B["FastAPI Backend"]
    B --> A["Auth, Rate Limiting & Server-Side RBAC"]
    A --> S["Domain Services & Workflow Engine"]
    S --> O["Modular OCR (PaddleOCR + PyMuPDF)"]
    S --> AI["Modular NLP Classifier (TF-IDF + Logistic Regression)"]
    S --> ST["Private Storage Abstraction (Local / S3-ready)"]
    S --> DB[("PostgreSQL + Alembic Migrations")]
```

Further details are documented in [ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## 6. Technology Stack
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, React Hook Form, Zod, Recharts, Lucide React, Axios, Framer Motion
- **Backend**: Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, PyJWT, `pwdlib[argon2]`, `slowapi`, Pytest
- **Database**: PostgreSQL 16 (primary production/Docker target; SQLite supported for isolated test execution)
- **AI & Document Processing**: PaddleOCR, PaddlePaddle, PyMuPDF, Pillow, Scikit-learn, Pandas, NumPy
- **Testing & Deployment**: Pytest, Vitest + React Testing Library, Playwright, Docker, Docker Compose

---

## 7. Module Descriptions
1. **Authentication & RBAC** (`backend/app/api/v1/auth.py`, `users.py`): Login, token rotation, logout, password reset/change, user provisioning & deactivation.
2. **Main Dashboard & Reports** (`dashboard.py`, `reports.py`): Live KPI cards, monthly trends, category/status/workload charts, overdue alerts, and CSV export.
3. **Petition Registration** (`petitions.py`, `RegisterPetitionPage.tsx`): Guided upload -> OCR review -> AI suggestion -> verified submission.
4. **OCR Document Intelligence** (`backend/app/ocr/`): `BaseOCREngine`, `PaddleOCREngine`, magic-byte validator, structured regex field extractor, failure-safe manual fallback.
5. **AI Classification** (`backend/app/ai/`): `BasePetitionClassifier`, text normalizer, `TfidfPetitionClassifier` with confidence thresholds and transparent fallback modes.
6. **Petition Management & Details** (`PetitionListPage.tsx`, `PetitionDetailsPage.tsx`): Debounced search, multi-filter table, inline document preview, timeline, and role-gated actions.
7. **Assignment & Official Workspace** (`assignments`, `OfficialDashboardPage.tsx`): Allocation, transfer with history preservation, and official-scoped caseload views.
8. **Workflow, Notifications, Audit & Settings** (`workflow_service.py`, `notifications.py`, `audit.py`, `settings.py`): Configurable transitions, internal alerts, audit logs, and evaluation reference controls.

---

## 8. Database Design
The normalized relational schema (`users`, `categories`, `petitions`, `petition_sequences`, `documents`, `assignments`, `status_history`, `workflow_transitions`, `audit_events`, `notifications`, `refresh_tokens`, `password_reset_tokens`, `system_settings`) is defined in `backend/app/models/` and versioned with Alembic (`backend/migrations/`). See [DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md).

---

## 9. Application Workflow
1. **Intake**: Staff uploads a petition scan/PDF, triggers OCR, reviews and edits extracted fields, and reviews the AI-suggested category.
2. **Registration**: Backend atomically generates `JS-YYYY-NNNNNN` and writes initial `status_history` (`Registered`) and `audit_events`.
3. **Allocation**: Administrator assigns an active Concerned Official (`Assigned`).
4. **Enquiry & Reassignment**: If transferred, prior `assignments.ended_at` is timestamped and a new assignment row is created without altering `registered_at`.
5. **Progress & Disposal**: Concerned Official records enquiry updates (`Under Enquiry`, `Awaiting Documents`, `Ready for Closure`) and authorized staff/officials record closure (`Resolved` / `Rejected`).

---

## 10. AI and OCR Architecture
- **OCR**: `PaddleOCREngine` rasterizes PDFs with PyMuPDF and processes images via PaddleOCR. If OCR models are unavailable or an image is unreadable, it never fabricates text—it preserves the uploaded file and notifies staff to enter fields manually.
- **Classification**: `TfidfPetitionClassifier` trains on `backend/app/ai/data/training_petitions.csv` (80 labeled fictional samples across 8 categories). Predictions explicitly report `trained_model`, `rule_based_fallback`, `uncertain`, or `unclassified`. No production accuracy is claimed without field evaluation.

---

## 11. Security Considerations
- Server-side RBAC on every endpoint; Concerned Officials are scoped strictly to currently assigned petitions.
- Private document storage outside public web roots; streaming requires authenticated authorization.
- Environment secrets excluded from version control (`.env.example` provides placeholders only).
- **Prototype Disclaimer**: Not certified for live government deployment without formal security audit, privacy approval, retention rules, and TLS infrastructure. See [SECURITY.md](docs/SECURITY.md).

---

## 12. Installation & Local Development Setup

### Prerequisites
- Python 3.12+ (`uv` recommended)
- Node.js 20+ and npm
- PostgreSQL 16 (or Docker Desktop with Docker Compose)

### Environment Configuration
```bash
cp .env.example .env
# Edit .env with strong database passwords and a 64+ char JWT_SECRET_KEY
```

### Option A: Docker Compose (Recommended Full Stack with PostgreSQL)
```bash
docker compose up --build -d
# Apply seed data inside the running backend container:
docker compose exec backend python /app/scripts/seed_demo.py
```
- Frontend: `http://localhost:5173`
- Backend API & Swagger Docs: `http://localhost:8000/docs`

### Option B: Local Development Setup
**Backend:**
```bash
cd backend
uv venv .venv --python 3.12
uv pip install --python .venv/Scripts/python.exe -r requirements.txt
# Ensure DATABASE_URL in .env points to your PostgreSQL instance
.venv/Scripts/alembic upgrade head
.venv/Scripts/python ../scripts/seed_demo.py
.venv/Scripts/uvicorn app.main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

---

## 13. Demo Data & Scenario (`JS-2026-000042`)
Run `python scripts/seed_demo.py` (use `--reset` to re-seed cleanly) to create 7 fictional accounts, 8 categories, and 42 fictional petitions including the required Day 9 scenario **`JS-2026-000042`** (*Land Record Correction*):
- **Status**: `Under Enquiry` • **Current Official**: Officer B • **Elapsed Pending**: `8 days` (via controlled `demo_reference_date`) • **Assignment History**: Officer A (Day 2 → Day 6) and Officer B (Day 6 → active).

### Local Development Demo Accounts (Fictional Only)
| Role | Email | Password |
|---|---|---|
| Administrator | `admin@janaseva.demo` | `Janaseva@2026!` |
| Office Staff 1 | `staff1@janaseva.demo` | `Janaseva@2026!` |
| Office Staff 2 | `staff2@janaseva.demo` | `Janaseva@2026!` |
| Concerned Official A | `official.a@janaseva.demo` | `Janaseva@2026!` |
| Concerned Official B | `official.b@janaseva.demo` | `Janaseva@2026!` |
| Concerned Official C | `official.c@janaseva.demo` | `Janaseva@2026!` |
| Concerned Official D | `official.d@janaseva.demo` | `Janaseva@2026!` |

---

## 14. Testing Instructions
See [TESTING.md](docs/TESTING.md):
- **Backend (Pytest)**: `cd backend && .venv/Scripts/pytest -v`
- **Frontend (Vitest)**: `cd frontend && npm test`
- **E2E (Playwright)**: `cd frontend && npx playwright test`

---

## 15. API Documentation
Full endpoint reference in [API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md) and interactive OpenAPI docs at `http://localhost:8000/docs`.

---

## 16. Screenshots
Screenshots of the running application (Login, Administrator Dashboard, Petition List, `JS-2026-000042` Petition Details, Registration with AI Suggestion, and Official Workspace) are captured during E2E verification.

---

## 17. Known Limitations & Future Enhancements
### Known Limitations (Current Prototype)
- OCR accuracy on heavily degraded handwritten scans depends on local PaddleOCR model weights and scan quality; manual verification is always required.
- Classification is trained on an 80-sample demonstration dataset and is strictly advisory.
- External SMS/email citizen notification gateways are intentionally deferred until approved departmental provider credentials are configured.

### Proposed Future Enhancements
- S3-compatible private object storage backend implementation (`S3StorageBackend`).
- Multilingual transformer-based petition classification (e.g., Tamil and regional languages).
- Asynchronous task queue (Celery / Redis) for bulk multi-page OCR batch ingestion.
- Citizen self-service status lookup portal with OTP-verified SMS updates.

---

## 18. Team Information
**TEAM YUVA**
- **Santhosh M** — Team Leader
- **Yuvathilagan K** — Member 1
- **Jennifer G** — Member 2
- **Dineshkumar K** — Member 3
- **Vinotha B** — Member 4
