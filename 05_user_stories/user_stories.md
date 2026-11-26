# User Stories — Bank Customer Onboarding Automation

This backlog defines 12 Agile user stories for the retail bank customer onboarding initiative, written with structured metadata, specific personas, Gherkin acceptance criteria, business rules, exception paths, and system constraints. All thresholds, SLAs, and rules in this simulated retail bank scenario are illustrative/proposed and subject to SME, Compliance, and Legal validation prior to production release.

---

## Business Rules Catalogue (`BR-001`–`BR-011`)

The full governance context for these rules is maintained in `04_requirements/BRD.md` (Section 4.2) and cross-referenced in `04_requirements/RTM.md`.

| Rule ID | Business Rule | Source Type | Status | Linked Stories |
|---|---|---|---|---|
| **BR-001** | Applicants must meet the minimum age requirement (e.g., >= 18) for retail deposit account eligibility. | Simulated bank policy | Proposed | `US-001` |
| **BR-002** | System checks existing customer identifiers/records prior to creating a new profile to prevent duplicates. | Simulated bank policy / Core design | Proposed | `US-001`, `US-005` |
| **BR-003** | Uploaded ID and proof-of-address documents must be legible, unexpired, and consistent with applicant data. | Simulated bank policy | Proposed | `US-002`, `US-004` |
| **BR-004** | Illustrative IDV confidence score >= 85 with passed liveness and clean screening qualifies for STP; `65–84` routes to Operations review. | Illustrative vendor threshold (Assumption) | Pending SME Validation | `US-002` |
| **BR-005** | Applications with low/failed verification (`< 65` or failed liveness) allow up to `2` self-service retries before exception routing. | Illustrative UX/risk assumption | Pending SME Validation | `US-002` |
| **BR-006** | Sanctions, PEP, or watchlist matches halt STP and route to Compliance for investigation and risk disposition. | Regulatory compliance principle (to validate) | Pending Compliance Sign-Off | `US-003`, `US-006` |
| **BR-007** | High-risk / PEP approvals require dual-control (maker-checker) sign-off prior to account activation. | Compliance control assumption | Pending Compliance Sign-Off | `US-003`, `US-006` |
| **BR-008** | Core banking API calls use idempotency keys and bounded retries; persistent failures route to a manual exception queue. | Technical/integration design assumption | Proposed | `US-005` |
| **BR-009** | Customer RFI requests pause internal review SLA timers and apply a defined response window (e.g., 7 days) before expiry. | Operational workflow assumption | Proposed | `US-011` |
| **BR-010** | Compliance rejections must not disclose internal AML/watchlist detection details to the applicant (anti-tipping-off). | Regulatory compliance principle | Pending Legal/Compliance Review | `US-003`, `US-006`, `US-007` |
| **BR-011** | All verification results, overrides, approvals, and API events are written to an append-only audit log with defined retention. | Regulatory & audit requirement | Proposed | `US-004`, `US-006`, `US-010`, `US-012` |

---

## US-001: Digital & Branch Application Submission with Resumable Progress
- **Epic / Feature:** Stage 1 — Application Intake & Pre-Validation (`FR-001`)
- **Priority & Story Points:** Must-Have (M) | 5 Story Points

**Core Narrative:**  
As a **prospective retail deposit applicant**, I want to **complete and save an online or branch-assisted account application with required personal fields and document uploads**, so that **I can submit my onboarding request quickly and resume later without losing progress**.

**Preconditions & Assumptions:**
- **Preconditions:** Application channel (web, mobile, or branch tablet) is accessible and session token is initialized.
- **Assumptions:** Applicant has valid personal details and digital/scanned copies of identity and proof-of-address documents.

**Acceptance Criteria (Gherkin):**
- **Given** a prospective applicant is on the onboarding application form, **When** they enter required personal fields (full name, date of birth, residential address, email, and mobile number) and upload ID and proof-of-address files, **Then** the system validates required inputs and allows submission with a generated `Case_ID`.
- **Given** an applicant partially completes the form and exits or disconnects, **When** they return using their saved session/verification link, **Then** previously entered data and uploaded files are restored at the last completed step.

**Business Rules & Validations:**
- Mandatory fields (`Full_Name`, `DOB`, `Address`, `Mobile`, `Email`, `ID_Doc`, `POA_Doc`) cannot be left blank on submission.
- Applicant age calculated from `DOB` must be >= 18 years (`BR-001`); email and mobile formats must pass standard syntax/OTP checks.
- Duplicate customer records must be checked against existing profiles (`BR-002`).

**Edge Cases & Exception Handling:**
- **Underage Applicant (`Age < 18`):** Block submission and display a clear eligibility message without creating an active onboarding case.
- **Unsupported File Format or Oversized Upload:** Reject invalid file types/sizes inline before upload completes and prompt a valid file.
- **Duplicate Customer Record:** Flag matching `ID + DOB` against existing customer profiles (`EX-007`) and route to existing customer guidance.

**Non-Functional Requirements:**
- Form step transitions and save-draft actions must respond in `< 1.5 seconds` under normal load; PII fields must be encrypted in transit (TLS) and at rest.

**Dependencies & Attachments:**
- **Dependencies:** Core banking deduplication check endpoint; secure document storage service (`BR-001`, `BR-002`).
- **Artifacts:** Onboarding intake form schema, field validation rules, and channel wireframes.

---

## US-002: Automated Digital ID & Liveness Verification
- **Epic / Feature:** Stage 2 — Identity & Biometric Verification (`FR-002`, `FR-004`)
- **Priority & Story Points:** Must-Have (M) | 8 Story Points

**Core Narrative:**  
As an **onboarding operations analyst**, I want **identity document checks, OCR field extraction, and biometric liveness verification to run automatically upon document submission with clear pass/exception outcomes**, so that **low-risk applicants advance quickly while exceptions surface with structured evidence**.

**Preconditions & Assumptions:**
- **Preconditions:** Applicant has uploaded identity/address documents and completed a live selfie capture in `US-001`.
- **Assumptions:** Third-party IDV/OCR vendor API is provisioned with configured confidence thresholds (`BR-004`, `BR-005`).

**Acceptance Criteria (Gherkin):**
- **Given** an applicant submits identity documents and a liveness capture, **When** the orchestration service calls the IDV/OCR provider, **Then** the system records the verification status, `IDV_Confidence_Score`, liveness result, and extracted OCR fields on the case.
- **Given** `IDV_Confidence_Score >= 85`, liveness passes, and extracted fields match form inputs within tolerance, **When** verification completes, **Then** the case advances automatically to KYC screening.
- **Given** verification fails or falls below the straight-through threshold, **When** the response is processed, **Then** the system triggers the appropriate retry or exception workflow (`EX-001`–`EX-003`).

**Business Rules & Validations:**
- Uploaded ID and proof-of-address documents must be legible, unexpired, and consistent with applicant data (`BR-003`).
- Illustrative `IDV_Score >= 85` with passed liveness and valid non-expired document advances automatically; `65–84` or OCR mismatch routes to Operations review (`BR-004`).
- Maximum of `2` automated self-service resubmissions allowed for unreadable or low-score captures before exception routing (`BR-005`).

**Edge Cases & Exception Handling:**
- **Blurry/Glare ID or Spoofed Liveness (`Score < 65`):** Prompt applicant for re-capture up to 2 times; route to Operations/branch review after retry cap is reached.
- **IDV Vendor Timeout / `5xx` Error:** Retry transient failure per policy and log error code without silently marking the applicant as failed.

**Non-Functional Requirements:**
- IDV + OCR verification response should complete within `< 10 seconds` for standard payloads; raw selfie/ID access restricted by role with TTL cleanup on temporary artifacts.

**Dependencies & Attachments:**
- **Dependencies:** `US-001`; Third-party IDV & OCR REST API integration (`BR-003`, `BR-004`, `BR-005`).
- **Artifacts:** IDV score-band routing table and OCR-to-application field mapping specification.

---

## US-003: Automated Real-Time KYC/AML Screening & Risk Tiering
- **Epic / Feature:** Stage 3–4 — KYC/AML Screening & Risk Classification (`FR-003`, `FR-010`)
- **Priority & Story Points:** Must-Have (M) | 8 Story Points

**Core Narrative:**  
As a **compliance officer**, I want **verified applicant data to be screened automatically against sanctions, PEP, adverse media, and watchlist sources with a calculated risk rating**, so that **regulatory risk is assessed consistently and flagged cases route cleanly for compliance review**.

**Preconditions & Assumptions:**
- **Preconditions:** Application has passed intake and initial document/identity checks (`US-001`, `US-002`).
- **Assumptions:** Screening provider returns structured match scores, hit categories, and source list metadata.

**Acceptance Criteria (Gherkin):**
- **Given** an application reaches the KYC screening stage, **When** applicant attributes are sent to the screening service, **Then** screening results, match scores, and calculated risk rating (`LOW`, `MEDIUM`, `HIGH`) are stored on the case.
- **Given** a low-risk result with zero watchlist/PEP hits is returned, **When** risk rules evaluate the case, **Then** the application is eligible for automated core banking provisioning.
- **Given** a fuzzy or confirmed sanctions, PEP, or watchlist match is returned, **When** risk rules evaluate the case, **Then** straight-through processing is halted and a flagged review case is created for Compliance (`EX-004`, `EX-005`).

**Business Rules & Validations:**
- Sanctions, PEP, or watchlist matches halt STP and route to Compliance for investigation and risk disposition (`BR-006`).
- High-risk / PEP approvals require dual-control (maker-checker) sign-off prior to account activation (`BR-007`).
- Screening alerts and compliance rejections must enforce anti-tipping-off controls so sensitive detection details are never disclosed to the applicant (`BR-010`).

**Edge Cases & Exception Handling:**
- **Fuzzy Name Match (`70%–89%` Similarity):** Flag as medium/exception hit (`EX-004`) for L1 Compliance analyst adjudication rather than auto-rejecting.
- **Screening API Unavailable:** Hold case in `KYC_SCREENING` with automated retry and alert ops/integration support rather than bypassing compliance checks.

**Non-Functional Requirements:**
- Automated screening calls must execute over encrypted channels with complete request/response metadata logged for auditability.

**Dependencies & Attachments:**
- **Dependencies:** `US-002`; KYC/AML screening provider API and risk-tiering rules configuration (`BR-006`, `BR-007`, `BR-010`).
- **Artifacts:** Risk tier threshold matrix and sanctions/PEP hit disposition codes.

---

## US-004: Consolidated Operations Case Management Workbench
- **Epic / Feature:** Stage 6 — Operations Exception Handling (`FR-004`, `FR-005`, `FR-007`)
- **Priority & Story Points:** Must-Have (M) | 5 Story Points

**Core Narrative:**  
As an **onboarding operations analyst**, I want to **view applicant details, OCR vs. form comparisons, IDV scores, and recommended actions in a single case management screen**, so that **I can resolve document and data exceptions quickly and accurately**.

**Preconditions & Assumptions:**
- **Preconditions:** Analyst is authenticated with an active Operations role; an exception case exists in the queue.
- **Assumptions:** Case workbench aggregates data from intake, IDV/OCR, and workflow services.

**Acceptance Criteria (Gherkin):**
- **Given** an operations analyst opens a flagged document or OCR exception case, **When** the case detail view loads, **Then** it displays applicant data, uploaded images, OCR confidence scores, and recommended next actions.
- **Given** an analyst corrects an OCR field mismatch or requests additional documentation, **When** the action is submitted with a mandatory reason note, **Then** the case updates its status and records `User_ID`, timestamp, and before/after values in the audit log.

**Business Rules & Validations:**
- Document legibility, validity, and field consistency must be verified before clearing document exceptions (`BR-003`).
- Field overrides and status transitions require a non-empty disposition note and valid reason code (`EX-001`–`EX-003`), written to the append-only audit log (`BR-011`).
- Analysts can escalate compliance-sensitive hits to the Compliance queue rather than clearing them unilaterally.

**Edge Cases & Exception Handling:**
- **Concurrent Analyst Access:** Lock or warn if another analyst is actively modifying the same case to prevent conflicting updates.
- **Missing Document Preview:** Display a clear load error and retry option if the document viewer fails to fetch an image.

**Non-Functional Requirements:**
- Case workbench screens should load within `< 2 seconds` and enforce session timeout and audit logging on every view/edit.

**Dependencies & Attachments:**
- **Dependencies:** `US-002`, `US-008`; Case management UI and audit logging service (`BR-003`, `BR-011`).
- **Artifacts:** Operations exception workbench wireframe and reason-code lookup list.

---

## US-005: Automated Core Banking Account Creation via API
- **Epic / Feature:** Stage 5 & 8 — Core Banking Provisioning (`FR-006`, `FR-007`)
- **Priority & Story Points:** Must-Have (M) | 8 Story Points

**Core Narrative:**  
As an **onboarding operations lead**, I want **verified applicant attributes to be mapped and sent automatically to the core banking system to create the customer and deposit account**, so that **approved onboarding completes without duplicate manual data entry or reconciliation rework**.

**Preconditions & Assumptions:**
- **Preconditions:** Application is approved (either via low-risk STP rules or authorized Compliance/Operations approval).
- **Assumptions:** Core banking REST API endpoints for customer (`CIF`) and account creation are available and mapped.

**Acceptance Criteria (Gherkin):**
- **Given** an application is approved for provisioning, **When** the orchestration engine maps verified fields to the core banking payload and invokes the API, **Then** a customer and deposit account record is created and the returned account/CIF identifier is saved to the case.
- **Given** the core banking API returns a transient error or timeout, **When** the call fails, **Then** the system retries according to policy and, if failures persist, creates a manual work item with error details (`EX-006`).

**Business Rules & Validations:**
- Deduplication checks must confirm no duplicate customer record is created (`BR-002`).
- Every core banking creation call must use an idempotency key and bounded retries, routing persistent failures to a manual exception queue (`BR-008`).

**Edge Cases & Exception Handling:**
- **Persistent API Timeout / `5xx` After Retries:** Route to IT/Operations dead-letter/fallback queue (`EX-006`) with full diagnostic payload for controlled replay.
- **Core Validation Rejection (e.g., Invalid Product/Branch Code):** Halt activation, log exact error code, and notify integration/operations support.

**Non-Functional Requirements:**
- Low-risk end-to-end onboarding (including API provisioning) should complete within `< 5 minutes` under normal load; API payloads must use encrypted transport.

**Dependencies & Attachments:**
- **Dependencies:** `US-003` or `US-006`; Core banking account creation API and middleware retry queue (`BR-002`, `BR-008`).
- **Artifacts:** Core banking field mapping table, idempotency specification, and retry policy.

---

## US-006: Compliance Review & Dual-Control Decisioning for Flagged Cases
- **Epic / Feature:** Stage 7 — Compliance & AML Review (`FR-005`, `FR-007`, `FR-009`)
- **Priority & Story Points:** Must-Have (M) | 8 Story Points

**Core Narrative:**  
As a **compliance officer**, I want to **review flagged KYC/AML cases alongside screening hit details, supporting documents, and vendor reports to approve, reject, or request remediation**, so that **high-risk and regulatory cases are governed with clear accountability**.

**Preconditions & Assumptions:**
- **Preconditions:** Case is routed to Compliance review due to watchlist, PEP, or elevated risk flags (`US-003`).
- **Assumptions:** Role permissions distinguish standard compliance analysts from senior/MLRO approvers where dual control applies.

**Acceptance Criteria (Gherkin):**
- **Given** a compliance officer opens a flagged KYC case, **When** the review panel loads, **Then** all screening hits, match details, supporting documents, and vendor reports are displayed clearly.
- **Given** a compliance officer records an approval, rejection, or remediation request with rationale, **When** the decision is saved, **Then** the decision is persisted with user identity and timestamp and becomes immutable once finalized.

**Business Rules & Validations:**
- Sanctions, PEP, or watchlist matches require structured compliance investigation and risk disposition (`BR-006`).
- High-risk / PEP approvals require dual-control (maker-checker) sign-off prior to account activation (`BR-007`).
- Compliance rejections must enforce anti-tipping-off controls so internal AML/watchlist details are never disclosed to the applicant (`BR-010`).
- Finalized decisions must be written to the append-only audit log (`BR-011`).

**Edge Cases & Exception Handling:**
- **Missing Rationale on Decision:** Block submission until a decision reason/note is entered.
- **Unauthorized Single-User Finalization on Dual-Control Case:** Prevent activation until the second required approver signs off.

**Non-Functional Requirements:**
- Decision records must be immutable once committed and retained per regulatory audit requirements.

**Dependencies & Attachments:**
- **Dependencies:** `US-003`, `US-008`; Compliance review UI and dual-control workflow rules (`BR-006`, `BR-007`, `BR-010`, `BR-011`).
- **Artifacts:** Compliance disposition matrix, dual-control approval rules, and rejection notice templates.

---

## US-007: Real-Time Applicant Status Notifications & Tracking
- **Epic / Feature:** Stage 8 — Customer Communication & Status Visibility (`FR-008`)
- **Priority & Story Points:** Should-Have (S) | 3 Story Points

**Core Narrative:**  
As a **retail deposit applicant**, I want to **receive timely email, SMS, or in-app notifications and view a clear status tracker**, so that **I know where my application stands and what action, if any, is required next**.

**Preconditions & Assumptions:**
- **Preconditions:** Applicant has a valid `Case_ID` and contact details (email, mobile, or portal session).
- **Assumptions:** Messaging gateway (email/SMS/push/in-app) is integrated with workflow state events.

**Acceptance Criteria (Gherkin):**
- **Given** an application transitions across key milestones (submitted, under review, action required, approved/active, or closed), **When** the state change event is emitted, **Then** a corresponding notification is dispatched and its delivery status is logged.
- **Given** an applicant opens the application status view, **When** the page loads, **Then** it displays the current stage, clear next steps, and any pending customer actions.

**Business Rules & Validations:**
- Customer-facing messages and closure notices must never disclose internal AML/sanctions watchlist hit logic (`BR-010`).
- Duplicate notifications for the same state event should be suppressed via event deduplication.

**Edge Cases & Exception Handling:**
- **SMS or Email Delivery Failure:** Record failed delivery status and allow retry/fallback channel without blocking the underlying application workflow.
- **Stale Status View:** Refresh status reliably on page load/poll so applicants see up-to-date milestones.

**Non-Functional Requirements:**
- Status notifications should be dispatched promptly after state transitions with delivery tracking stored for support visibility.

**Dependencies & Attachments:**
- **Dependencies:** `US-001`, `US-005`; Notification service and status tracker UI (`BR-010`).
- **Artifacts:** Customer state notification matrix and approved message templates.

---

## US-008: Role-Based Access Control (RBAC) & Permission Enforcement
- **Epic / Feature:** Cross-Cutting Security & Governance (`FR-007`, `FR-009`)
- **Priority & Story Points:** Must-Have (M) | 5 Story Points

**Core Narrative:**  
As a **compliance officer**, I want **role-based access control enforced across onboarding screens and actions**, so that **sensitive customer data and compliance approvals are restricted to authorized personnel**.

**Preconditions & Assumptions:**
- **Preconditions:** Identity/authentication provider issues authenticated user sessions and role claims.
- **Assumptions:** Role definitions map cleanly to onboarding tasks (intake/ops review, compliance/MLRO review, rule/admin config, audit read).

**Acceptance Criteria (Gherkin):**
- **Given** an authenticated user with a specific role accesses the onboarding system, **When** they navigate to screens or invoke actions, **Then** access is granted only to permissions assigned to their role.
- **Given** a user attempts a restricted action outside their role permissions (such as an operations user attempting a compliance-only approval), **When** the request is evaluated, **Then** the action is blocked, an authorization error is shown, and the attempt is logged.

**Business Rules & Validations:**
- Least-privilege access applies across UI routes and backend/API endpoints—hiding a button in the UI is not sufficient without backend enforcement.
- All blocked or unauthorized access attempts must be recorded with user ID, role, target resource, and timestamp.

**Edge Cases & Exception Handling:**
- **Expired or Missing Role Token:** Reject request cleanly, force re-authentication or show access denied message, and log the event.
- **Role Change Mid-Session:** Apply updated permissions promptly on subsequent requests/actions.

**Non-Functional Requirements:**
- Authorization checks must execute on every protected request with negligible latency overhead and zero leakage of restricted PII.

**Dependencies & Attachments:**
- **Dependencies:** Authentication/SSO integration and case/admin service endpoints.
- **Artifacts:** RBAC permission matrix across Operations, Compliance, Admin, and Auditor roles.

---

## US-009: Configurable Risk Scoring & Routing Rules Engine
- **Epic / Feature:** Stage 3–4 — Configurable Policy & Rules Governance (`FR-010`)
- **Priority & Story Points:** Should-Have (S) | 5 Story Points

**Core Narrative:**  
As a **digital channels product owner**, I want to **configure risk thresholds, routing conditions, and STP parameters through an admin interface without code deployments**, so that **the bank can adapt onboarding policies quickly as risk and volume conditions evolve**.

**Preconditions & Assumptions:**
- **Preconditions:** User holds authorized rule-configuration permissions (`US-008`).
- **Assumptions:** Rules engine evaluates versioned rule sets at runtime for new/active onboarding evaluations.

**Acceptance Criteria (Gherkin):**
- **Given** an authorized product owner opens the rules configuration interface, **When** they update a risk threshold or routing rule and save, **Then** the new rule version is stored and applied to subsequent evaluations without redeploying application code.
- **Given** a rule change is saved or activated, **When** versioning is recorded, **Then** the system retains previous versions, effective timestamps, and the acting user's identity.

**Business Rules & Validations:**
- Boundary conditions (e.g., inclusive/exclusive score cutoffs) must be explicitly validated when saving rule changes.
- In-flight cases should either complete under their captured rule snapshot or follow documented transition rules so audit history remains consistent.

**Edge Cases & Exception Handling:**
- **Invalid Threshold Range or Conflicting Rule Logic:** Block save with a clear validation error before overwriting active rules.
- **Rollout Mistake:** Allow reverting to a prior versioned rule set with an audit entry.

**Non-Functional Requirements:**
- Rule updates must be versioned and auditable; rule evaluation must remain fast under peak onboarding load.

**Dependencies & Attachments:**
- **Dependencies:** `US-003`, `US-008`; Rules engine service and admin configuration UI.
- **Artifacts:** Risk & routing rules specification and version history schema.

---

## US-010: End-to-End Immutable Audit Trail & Exportable Logs
- **Epic / Feature:** Cross-Cutting Compliance & Auditability (`FR-007`)
- **Priority & Story Points:** Must-Have (M) | 5 Story Points

**Core Narrative:**  
As a **compliance auditor**, I want to **access a complete, timestamped, and immutable audit trail of all onboarding events, verifications, overrides, and decisions with export support**, so that **I can verify regulatory compliance and investigate cases during audits**.

**Preconditions & Assumptions:**
- **Preconditions:** Audit logging service is connected to onboarding intake, IDV/OCR, KYC screening, case workbench, and core banking integration events.
- **Assumptions:** Audit retention window is configured according to regulatory policy.

**Acceptance Criteria (Gherkin):**
- **Given** onboarding events occur (application submission, IDV/OCR results, KYC screening, analyst/compliance decisions, escalations, and API provisioning), **When** each event is processed, **Then** a timestamped audit entry with actor/system identity, case reference, and event details is persisted.
- **Given** an authorized auditor filters audit logs by date range, case ID, or event type and requests an export, **When** the export completes, **Then** matching records are provided in a structured, exportable format for the configured retention window.

**Business Rules & Validations:**
- All verification results, overrides, approvals, and API events must be written to an append-only audit log with defined retention (`BR-011`).
- Exported logs must respect role/masking rules for sensitive fields where required.

**Edge Cases & Exception Handling:**
- **Large Export Query:** Handle large date ranges gracefully (e.g., async export or clear pagination/limit guidance) without crashing the UI.
- **Audit Log Write Failure:** Treat audit persistence failure as a critical system error and alert engineering immediately.

**Non-Functional Requirements:**
- Logs must be retained for the configured retention period and remain searchable/exportable reliably.

**Dependencies & Attachments:**
- **Dependencies:** `US-001` through `US-008`; Append-only audit store and export service (`BR-011`).
- **Artifacts:** Audit event catalog, retention policy mapping, and export format specification.

---

## US-011: Request for Information (RFI) Remediation, Reminders & Auto-Expiry
- **Epic / Feature:** Stage 6–7 — Exception Remediation & SLA Lifecycle (`FR-005`, `FR-008`, `FR-010`)
- **Priority & Story Points:** Should-Have (S) | 5 Story Points

**Core Narrative:**  
As an **operations or compliance analyst**, I want to **request missing or clearer documents/information (RFI) from an applicant with automated reminders and expiry handling**, so that **incomplete cases do not stall queues indefinitely**.

**Preconditions & Assumptions:**
- **Preconditions:** An active case is under Operations or Compliance review (`US-004`, `US-006`) and requires additional customer input.
- **Assumptions:** Applicant can upload requested items through a guided link/portal and receive reminders.

**Acceptance Criteria (Gherkin):**
- **Given** an analyst triggers an RFI requesting specific documents or details, **When** the RFI is issued, **Then** the applicant is notified with clear instructions and the case moves to a waiting-on-customer state while pausing internal review SLA timers.
- **Given** a case remains awaiting customer RFI response without submission, **When** reminder or expiry thresholds are reached (e.g., Day 3/Day 6 reminders and Day 7 expiry), **Then** reminders are sent and unresolved cases transition to expired after the configured window.

**Business Rules & Validations:**
- Customer RFI requests pause internal review SLA timers and apply a defined response window (e.g., 7 days) before expiry (`BR-009`).
- Expired cases without response lock further late uploads on that expired request and notify the applicant.

**Edge Cases & Exception Handling:**
- **Applicant Uploads Requested File Just Before Expiry:** Transition case back to the appropriate review queue and resume SLA tracking.
- **Wrong or Unreadable RFI Attachment:** Allow analyst to issue a follow-up RFI within the active window or close/reject per policy.

**Non-Functional Requirements:**
- Scheduled reminder and expiry jobs must run reliably with idempotent execution so duplicate notices are not sent.

**Dependencies & Attachments:**
- **Dependencies:** `US-004`, `US-006`, `US-007`; RFI workflow state, scheduler/timer service, and upload endpoint (`BR-009`).
- **Artifacts:** RFI document checklist, SLA pause/resume rules, and reminder/expiry templates.

---

## US-012: SLA Breach Alerts & Multi-Tier Escalation Routing
- **Epic / Feature:** Stage 7 — SLA Governance & Escalation (`FR-005`, `FR-007`, `FR-009`, `FR-010`)
- **Priority & Story Points:** Should-Have (S) | 5 Story Points

**Core Narrative:**  
As a **compliance or operations team lead**, I want **automated SLA warning alerts and escalation routing when pending review cases approach or breach SLA targets**, so that **time-sensitive and high-risk onboarding cases are addressed before bottlenecks become compliance breaches**.

**Preconditions & Assumptions:**
- **Preconditions:** Active review queues have configured SLA targets and escalation recipients (`US-009`).
- **Assumptions:** Workflow timer service tracks elapsed active review time per queue.

**Acceptance Criteria (Gherkin):**
- **Given** a case in an active review queue reaches its warning threshold (e.g., 75% of queue SLA), **When** the timer evaluates the case, **Then** a warning alert is sent to the assigned analyst/queue owner.
- **Given** a case breaches its target SLA without disposition, **When** SLA breach occurs, **Then** the system flags the case as breached, logs the escalation event, and routes/escalates visibility to the designated supervisor or MLRO (`EX-008`).

**Business Rules & Validations:**
- Escalation tiers must reflect queue criticality (e.g., shorter turnaround for API/ops queues and dedicated escalation paths for compliance/high-risk queues).
- All SLA warnings, breaches, and reassignments must be recorded in the append-only audit log (`BR-011`).

**Edge Cases & Exception Handling:**
- **Escalation Target Unavailable or Out of Office:** Route to backup/queue lead group so escalations do not get stuck on a single inactive inbox.
- **Case Resolved Right at SLA Boundary:** Prevent false breach escalation once a valid disposition is committed.

**Non-Functional Requirements:**
- SLA evaluation checks must run reliably without drifting under peak queue volumes.

**Dependencies & Attachments:**
- **Dependencies:** `US-004`, `US-006`, `US-010`, `US-011`; Workflow SLA timer and escalation routing service (`BR-011`).
- **Artifacts:** Queue SLA and escalation matrix (`4h` Ops, `24h` L1 Compliance, `48h` High-Risk/MLRO, `2h` Core API failure).

(End of user stories)
