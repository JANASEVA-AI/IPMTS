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
