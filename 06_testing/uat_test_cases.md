# UAT Test Cases — Bank Customer Onboarding Automation

This UAT test suite validates end-to-end onboarding flows, business rules (`BR-001`–`BR-011`), exception handling, access controls, customer notifications, auditability, and performance targets for a simulated retail bank scenario. All test data, vendor scores, and volume thresholds represent illustrative test definitions for portfolio and UAT readiness purposes.

---

## TC-001: Successful Low-Risk Digital Onboarding (Straight-Through Processing)

| Field | Details |
|---|---|
| **Test Case ID** | `TC-001` |
| **Requirement / Story Link** | `FR-001`, `FR-002`, `FR-003`, `FR-004`, `FR-006`, `FR-008`, `FR-010`, `NFR-002` / `US-001`, `US-002`, `US-003`, `US-005`, `US-007` (`BR-001`, `BR-002`, `BR-003`, `BR-004`) |
| **Module / Feature** | Digital Application Intake, Automated IDV/KYC & Core Account Provisioning |
| **Scenario / Objective** | Verify a valid, low-risk retail deposit application with clean identity/liveness checks and zero KYC hits completes account creation automatically without human intervention. |
| **Preconditions** | Application portal, mock/sandbox IDV/OCR and KYC screening services, and core banking provisioning API are available; applicant has no existing customer profile (`CIF`). |
| **Test Data** | Valid full name, `DOB` indicating age `>= 18`, valid residential address, verified email/mobile, legible unexpired ID and proof-of-address files, liveness `PASS`, mock `IDV_Confidence_Score = 92`, clean sanctions/PEP/watchlist response. |
| **Test Steps** | 1. Enter valid personal, address, and contact details in the digital onboarding form.<br>2. Upload valid ID and proof-of-address documents and complete the liveness check.<br>3. Submit the application and observe automated verification, screening, and account creation. |
| **Expected Result** | `Case_ID` is generated; IDV and KYC results are recorded as passed; core banking mock returns a new account/CIF reference; application status updates to `Active`; confirmation notification is dispatched without manual review queues. |
| **Postconditions** | Application is persisted in `Active` state with linked account ID; immutable audit log entries record submission, IDV/OCR, KYC screening, and account creation events. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, API response log, confirmation screenshot* |

---

## TC-002: Digital ID Verification Failure & Exception Routing

| Field | Details |
|---|---|
| **Test Case ID** | `TC-002` |
| **Requirement / Story Link** | `FR-002`, `FR-004`, `FR-005`, `FR-008` / `US-002`, `US-004`, `US-007` (`BR-003`, `BR-005`) |
| **Module / Feature** | Digital ID Verification, Retry Handling & Operations Exception Queue |
| **Scenario / Objective** | Verify an unreadable or manipulated ID triggers verification failure, guides document resubmission within allowed retries, and routes unresolved cases to Operations. |
| **Preconditions** | Applicant is at the identity verification step; Operations case management workbench is accessible. |
| **Test Data** | Applicant profile with a blurred/glare or altered ID image causing vendor verification failure (`IDV_Confidence_Score < 65` or failed authenticity). |
| **Test Steps** | 1. Upload the unreadable or manipulated ID document and submit the verification step.<br>2. Review the customer portal feedback and retry behavior across allowed attempts.<br>3. Inspect the resulting case in the Operations workbench. |
| **Expected Result** | Verification failure is recorded on the case; applicant receives clear resubmission instructions; after retry limit is reached or flagged, the case routes to the Operations exception queue with vendor failure details. |
| **Postconditions** | Case remains blocked from STP account creation; verification failure, retry count, and queue assignment are logged in the audit trail. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, portal retry screenshot, workbench queue view* |

---

## TC-003: KYC Watchlist / Sanctions / PEP Match & Compliance Review

| Field | Details |
|---|---|
| **Test Case ID** | `TC-003` |
| **Requirement / Story Link** | `FR-003`, `FR-005`, `FR-007`, `FR-009` / `US-003`, `US-006`, `US-008`, `US-010` (`BR-006`, `BR-007`, `BR-010`, `BR-011`) |
| **Module / Feature** | Automated KYC/AML Screening & Compliance Case Workbench |
| **Scenario / Objective** | Verify a sanctions, PEP, or watchlist match halts straight-through processing, routes to Compliance with evidence, and records an auditable approval or rejection decision. |
| **Preconditions** | Applicant completes intake and initial ID step; Compliance analyst/approver user accounts are active with appropriate RBAC permissions. |
| **Test Data** | Applicant data configured to trigger a sanctions, PEP, or watchlist hit in the screening test service, plus mandatory decision rationale text. |
| **Test Steps** | 1. Submit the application and allow automated KYC screening to execute.<br>2. Verify STP is halted and open the flagged case in the Compliance review UI.<br>3. Inspect screening hit details, supporting documents, and vendor output; record an `Approve` or `Reject` decision with rationale notes. |
| **Expected Result** | STP is halted; case appears in the Compliance queue with screening match details and documents; decision with rationale is saved and becomes immutable; customer rejection wording avoids internal AML/watchlist disclosure. |
| **Postconditions** | Compliance disposition, rationale, and timestamps are immutably stored in the audit log; account is provisioned only when applicable approval rules are satisfied. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, Compliance decision screen, audit log export* |

---

## TC-004: OCR Field Extraction Mismatch & Operations Correction

| Field | Details |
|---|---|
| **Test Case ID** | `TC-004` |
| **Requirement / Story Link** | `FR-004`, `FR-005`, `FR-007` / `US-002`, `US-004` (`BR-003`, `BR-011`) |
| **Module / Feature** | OCR Field Validation & Operations Exception Resolution |
| **Scenario / Objective** | Verify a mismatch between OCR-extracted date of birth and form-entered DOB is flagged for Operations review and can be corrected and reprocessed with auditability. |
| **Preconditions** | Operations analyst is logged into the case workbench; IDV/OCR service is active. |
| **Test Data** | Form input `DOB = 1994-03-15` paired with ID document OCR output `DOB = 1994-08-15` (or low-confidence field extraction) and an analyst correction reason note. |
| **Test Steps** | 1. Submit the application with conflicting form vs. ID date of birth.<br>2. Open the resulting exception case in the Operations workbench.<br>3. Review the highlighted mismatch, update the field value with a mandatory reason note, and reprocess the case. |
| **Expected Result** | System flags the field inconsistency/confidence issue; Operations workbench displays side-by-side values and allows field correction with a reason note; reprocessing advances the case cleanly. |
| **Postconditions** | Corrected field value, analyst `User_ID`, timestamp, and before/after values are recorded in the audit log. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, field diff screenshot, audit entry* |

---

## TC-005: Core Banking API Failure, Bounded Retry & Manual Work Item

| Field | Details |
|---|---|
| **Test Case ID** | `TC-005` |
| **Requirement / Story Link** | `FR-005`, `FR-006`, `FR-007`, `NFR-006` / `US-004`, `US-005`, `US-010` (`BR-002`, `BR-008`, `BR-011`) |
| **Module / Feature** | Core Banking API Provisioning, Idempotency & Fallback Queue |
| **Scenario / Objective** | Verify transient errors or timeouts on the core banking account creation API trigger bounded retries and create a manual work item with diagnostic details if failures persist. |
| **Preconditions** | Test case is approved for account provisioning; Core Banking mock API is configured to return `503` / timeout errors across retry attempts. |
| **Test Data** | Approved onboarding `Case_ID` with mapped core banking payload and idempotency key. |
| **Test Steps** | 1. Trigger core banking account provisioning for the approved case while the mock API returns timeout/`5xx` responses.<br>2. Observe retry execution across configured retry attempts.<br>3. Verify the resulting manual work item after retries are exhausted. |
| **Expected Result** | Orchestration executes bounded retries using the idempotency key; once retries fail, a manual work item is created for Operations/support containing error codes/details without duplicating the account. |
| **Postconditions** | Retry attempts, failure responses, and manual work item creation are logged in the audit trail; case awaits controlled resolution/replay. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, retry/error log, manual work item screenshot* |

---

## TC-006: Resumable Application & Saved Progress Persistence

| Field | Details |
|---|---|
| **Test Case ID** | `TC-006` |
| **Requirement / Story Link** | `FR-001`, `FR-008` / `US-001`, `US-007` |
| **Module / Feature** | Application Draft Persistence & Resume Flow |
| **Scenario / Objective** | Verify an applicant who exits a partially completed application can return later and resume from the last saved step with prior inputs intact. |
| **Preconditions** | Digital onboarding portal and draft/session persistence service are available. |
| **Test Data** | Partially entered personal details, address, and a sample uploaded document prior to submission. |
| **Test Steps** | 1. Enter partial application fields and upload a document on the onboarding form.<br>2. Close the browser/session without submitting.<br>3. Reopen the application via the resume link/session flow and complete the remaining steps. |
| **Expected Result** | Previously entered fields and uploaded document status are restored; applicant resumes at the last saved step and can submit the completed application. |
| **Postconditions** | Draft session transitions cleanly to a submitted application upon completion without data loss. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Session/Case ID, resume step screenshot* |

---

## TC-007: Role-Based Access Control (RBAC) Enforcement

| Field | Details |
|---|---|
| **Test Case ID** | `TC-007` |
| **Requirement / Story Link** | `FR-007`, `FR-009`, `NFR-001` / `US-006`, `US-008`, `US-010` (`BR-011`) |
| **Module / Feature** | Role-Based Access Control & Unauthorized Action Logging |
| **Scenario / Objective** | Verify a user with an Operations role attempting a Compliance-only action is blocked at both UI and API/backend levels, shown an error, and logged. |
| **Preconditions** | A flagged compliance case exists; test user holds an `Operations` role without `Compliance` approval permission. |
| **Test Data** | Authenticated `Operations` test user credentials, target compliance case ID, and restricted compliance disposition action/endpoint. |
| **Test Steps** | 1. Log in as the `Operations` user and navigate to a compliance-restricted case or action.<br>2. Attempt to execute a compliance-only approval/disposition action via UI or direct API call.<br>3. Check the system response and security/audit log. |
| **Expected Result** | Restricted action is denied (`403` / authorization block); user sees a clear access-denied message; the unauthorized attempt is recorded with user ID, role, resource, and timestamp. |
| **Postconditions** | Case status and compliance decision fields remain unchanged; security/audit entry captures the blocked attempt. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Error response/screenshot, security/audit log entry* |

---

## TC-008: Real-Time Status Notifications & Status Tracker Update

| Field | Details |
|---|---|
| **Test Case ID** | `TC-008` |
| **Requirement / Story Link** | `FR-008` / `US-007` (`BR-010`) |
| **Module / Feature** | Omnichannel Notifications & Applicant Status Tracker |
| **Scenario / Objective** | Verify status transitions send email/SMS notifications, record delivery status, and update the customer-facing status tracker accurately. |
| **Preconditions** | Active onboarding application exists with valid test email/SMS and status tracker access; notification mock/gateway is active. |
| **Test Data** | Test applicant contact details (email, mobile) and workflow status transitions (`Submitted`, `Action Required` / `In Review`, `Active`). |
| **Test Steps** | 1. Advance the test application through status milestones.<br>2. Inspect notification dispatch/delivery logs for email and SMS.<br>3. Open or refresh the applicant status tracker UI. |
| **Expected Result** | Notifications are sent for key status changes with delivery status recorded; status tracker UI displays the current stage and clear next steps without exposing internal compliance rules. |
| **Postconditions** | Notification delivery records are linked to the `Case_ID`; status tracker reflects the latest state. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, notification log, status tracker screenshot* |

---

## TC-009: Audit Log Completeness & Exportability

| Field | Details |
|---|---|
| **Test Case ID** | `TC-009` |
| **Requirement / Story Link** | `FR-007`, `NFR-005` / `US-004`, `US-006`, `US-010` (`BR-011`) |
| **Module / Feature** | Immutable Audit Trail & Log Export |
| **Scenario / Objective** | Verify the audit trail captures timestamped entries across verification, decisions, and account creation and supports structured export for authorized auditors. |
| **Preconditions** | Completed test case(s) exist with intake, IDV/OCR, KYC screening, reviewer action, and provisioning events; Auditor user is authenticated. |
| **Test Data** | Target `Case_ID`s, date range filter, and event-type filter. |
| **Test Steps** | 1. Open the audit log view as an authorized Auditor and filter by `Case_ID` and date range.<br>2. Verify presence of timestamps, actor/system IDs, and event details across critical stages.<br>3. Export the filtered audit records. |
| **Expected Result** | Audit log displays timestamped entries for all critical onboarding events with actor/system attribution and exports cleanly into a structured file. |
| **Postconditions** | Exported audit file is generated with complete event records; existing audit entries remain read-only/immutable. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case ID, exported audit file, audit screen screenshot* |

---

## TC-010: Proposed High-Volume Onboarding Surge & SLA Behavior

| Field | Details |
|---|---|
| **Test Case ID** | `TC-010` |
| **Requirement / Story Link** | `FR-003`, `FR-005`, `FR-006`, `NFR-002`, `NFR-003`, `NFR-004` / `US-003`, `US-005`, `US-012` |
| **Module / Feature** | Scalability, Queue Routing & Performance Under Load *(Proposed Test Definition)* |
| **Scenario / Objective** | Proposed test to verify the system handles a simulated `10x` onboarding volume surge over a defined test window while meeting low-risk STP SLA targets and queuing exceptions cleanly. |
| **Preconditions** | Performance/staging environment provisioned with synthetic test data and mocked external IDV/KYC/Core endpoints; baseline volume defined for the simulated bank. |
| **Test Data** | **Proposed load profile (simulated):** `10x` baseline submission rate over a `15-minute` sustained burst window (`80%` low-risk STP profiles, `20%` exception/flagged profiles). |
| **Test Steps** | 1. Execute the proposed `10x` synthetic application surge over the `15-minute` test window.<br>2. Measure low-risk end-to-end completion time, API error/retry behavior, and exception queue routing.<br>3. Collect response time, throughput, and availability metrics. |
| **Expected Result** | Low-risk applications complete within the target SLA (`< 5 minutes` end-to-end in test); exception/flagged cases route cleanly to review queues; system remains responsive without unhandled errors. |
| **Postconditions** | Performance test report and telemetry metrics are captured; exception items remain queued with intact audit logs. |
| **Actual Result** | *To be recorded during UAT/performance test execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Load test summary report, latency/queue metrics* |

---

## TC-011: Age Eligibility & Existing Customer Deduplication Check

| Field | Details |
|---|---|
| **Test Case ID** | `TC-011` |
| **Requirement / Story Link** | `FR-001`, `FR-006` / `US-001`, `US-005` (`BR-001`, `BR-002`) |
| **Module / Feature** | Eligibility Validation & Customer Deduplication |
| **Scenario / Objective** | Verify applicants below the minimum age requirement (`< 18`) are blocked from submission and applicants matching an existing customer profile are flagged before duplicate account creation. |
| **Preconditions** | Eligibility age rule (`>= 18`) and deduplication check against existing customer records are active. |
| **Test Data** | (a) Applicant `DOB` yielding age `17`; (b) Applicant identifiers (`ID + DOB`) matching an existing test customer profile. |
| **Test Steps** | 1. Attempt to submit an application with `DOB` indicating age `17`.<br>2. Submit a separate application using `ID + DOB` matching an existing customer record.<br>3. Inspect UI responses and system/audit logs for both attempts. |
| **Expected Result** | Underage application is blocked with an eligibility message and does not create an active case; duplicate customer match halts new account creation and routes to existing-customer guidance. |
| **Postconditions** | No duplicate customer or account record is created; eligibility block and deduplication check outcomes are logged. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case/session IDs, validation/dedupe screenshots* |

---

## TC-012: RFI Remediation, SLA Timer Pause & Escalation Routing

| Field | Details |
|---|---|
| **Test Case ID** | `TC-012` |
| **Requirement / Story Link** | `FR-005`, `FR-007`, `FR-008`, `FR-010` / `US-004`, `US-006`, `US-011`, `US-012` (`BR-009`, `BR-011`) |
| **Module / Feature** | Request for Information (RFI), SLA Timers & Escalation Routing |
| **Scenario / Objective** | Verify issuing an RFI pauses internal review SLA timers and triggers reminders/expiry on schedule, while an unworked review case breaching SLA triggers escalation routing. |
| **Preconditions** | Case workbench, RFI state/timer service, and queue SLA escalation rules are active in the test environment. |
| **Test Data** | (a) One active case placed in RFI state with simulated elapsed time across reminder and `7-day` expiry checkpoints; (b) One pending review case with simulated time passing SLA warning and breach thresholds. |
| **Test Steps** | 1. Issue an RFI on the first case and advance simulated clock/timer checkpoints through reminders and expiry without customer upload.<br>2. Advance simulated timer checkpoints on the second pending case past its SLA warning and breach thresholds.<br>3. Inspect case states, notifications, and audit/escalation logs. |
| **Expected Result** | RFI moves the case to waiting-on-customer while pausing internal review SLA, sends reminders, and marks unresolved cases expired after the configured window; SLA breach flags the case and routes/logs an escalation alert. |
| **Postconditions** | Final states (`Expired` / `Escalated`), timer events, and escalation notifications are recorded in the audit log. |
| **Actual Result** | *To be recorded during UAT execution* |
| **Status** | `Not Run` *(Options: `Not Run`, `Pass`, `Fail`, `Blocked`)* |
| **Tester / Date / Evidence** | Tester: *Unassigned* \| Date: *YYYY-MM-DD* \| Evidence: *Case IDs, timer/escalation logs, status screenshots* |

(End of UAT test cases)
