# Business Requirements Document (BRD)
## Project: Bank Customer Onboarding Automation

---

## 1. Executive Summary & Strategic Alignment

### 1.1 Project Overview
This initiative modernizes retail customer onboarding for a simulated retail bank by automating manual, fragmented, and error-prone steps across intake, verification, screening, and account creation. It aligns with strategic priorities to grow digital acquisition, speed up deposit account activation, lower operational cost, and strengthen KYC/AML compliance.

### 1.2 Business Objectives & Target KPIs
- **BO-1 (Onboarding Speed):** Reduce average onboarding time by at least **60%** for retail deposit customers, targeting **under 5 minutes** for eligible low-risk Straight-Through Processing (STP) applications.
- **BO-2 (Conversion Rate):** Increase digital application completion rate by reducing mid-funnel abandonment and duplicate document requests.
- **BO-3 (Operational Efficiency):** Reduce manual processing hours for operations and compliance teams by **50%** via automated document/identity checks, screening, and API-driven provisioning.
- **BO-4 (Compliance & Auditability):** Enforce deterministic business rules, exception queues, SLA-driven escalations, and auditable KYC/AML decision trails to meet regulatory expectations.

### 1.3 Return on Investment (ROI) & Cost-Benefit Analysis
- **Cost Drivers:** Third-party IDV/OCR and KYC/AML vendor API licensing, middleware/orchestration setup, core banking API integration, case management UI configuration, and change/training rollout.
- **Financial & Operational Benefits:**
  - Lower cost-per-onboarded-account through STP automation and a target 50% reduction in manual review hours.
  - Higher revenue capture from improved digital application conversion and faster deposit account activation.
  - Reduced regulatory remediation exposure and manual data-entry reconciliation rework.
- **Payback & Measurement Cadence:** Tracked monthly post-launch against baseline onboarding cost, STP percentage, conversion lift, and manual hours saved (illustrative target payback within 12–18 months of full rollout).

### 1.4 Evidence & Methodology Transparency
This project uses a **simulated retail bank scenario** created for Business Analyst portfolio demonstration. No confidential bank data or real internal stakeholder interviews are claimed. All current-state timings, volumes, and vendor thresholds are either **assumptions**, **simulated stakeholder elicitation notes**, or **proposed targets** for illustration.

| Classification | Example in This Project | Basis / Note |
|---|---|---|
| **Assumed Baseline** | Manual onboarding takes ~5–7 days in the simulated current state | Illustrative scenario assumption; to be baselined via process mining/time study in a real engagement |
| **Simulated Stakeholder Input** | Operations notes frequent rework when ID photos are blurry or DOB mismatches form entry | Simulated elicitation finding representing common retail onboarding pain points |
| **Proposed Target** | Reduce low-risk STP onboarding cycle time and cut manual review effort | Target KPIs proposed for business case alignment; require SME & sponsor sign-off |
| **Validated Fact** | Regulatory AML/KYC programs require risk-based controls, record retention, and auditability | General banking compliance principles; exact rules depend on jurisdiction and bank policy |

---

## 2. Project Scope & Governance

### 2.1 In-Scope vs. Out-of-Scope
**In Scope:**
- End-to-end retail customer onboarding for standard deposit accounts across digital channels and branch-assisted capture.
- Integration with third-party digital ID verification (ID document + liveness/selfie + OCR) and KYC/AML screening providers (sanctions, PEP, watchlists, adverse media).
- Configurable rules engine for risk scoring, STP routing, exception handling, and SLA-bound escalations.
- Exception and case management workbench, customer Request for Information (RFI) flow, and role-based access control (RBAC).
- Automated population of core banking customer and account creation workflows via APIs with retry/fallback handling.
- Immutable audit logging for verification checks, overrides, escalations, and compliance decisions.

**Out of Scope:**
- Complex corporate or institutional onboarding flows for large enterprises (deferred to a later phase).
- Major core banking platform replacement or legacy core refactoring.
- New deposit, lending, or wealth product design beyond standard retail deposit accounts in this phase.

### 2.2 Stakeholder Matrix (RACI)

| Stakeholder / Role | Primary Responsibility in Initiative | R | A | C | I |
|---|---|---|---|---|
| **Head of Retail Banking** (Executive Sponsor) | Strategic alignment, funding approval, executive escalation | | **A** | **C** | **I** |
| **Head of Digital Channels** (Product Owner) | Product backlog priorities, conversion targets, release sign-off | **R** | **A** | **C** | **I** |
| **Business Analyst** (Project Lead) | Requirements elicitation, BRD/RTM/user stories/UAT, process design | **R** | | **C** | **I** |
| **Onboarding Operations Manager & Staff** | Document/OCR exception handling, core API fallback/reconciliation | **R** | | **C** | **I** |
| **Compliance Team (AML/KYC Officers & MLRO)** | Watchlist/PEP investigation, dual-control sign-off, regulatory rules | **R** | | **C** | **I** |
| **IT / Engineering (Core & Integration)** | API orchestration, vendor integration, security, deployment, UAT support | **R** | | **C** | **I** |
| **Customer Experience (UX/Product Design)** | Digital application journey, status tracker, RFI upload UX | | | **C** | **I** |
| **Third-Party Vendors (IDV & KYC Providers)** | Identity/liveness verification, OCR extraction, watchlist screening | **R** | | **C** | **I** |
| **Retail & SME Applicants** | Submit applications, complete IDV/RFI steps, receive status updates | | | | **I** |

### 2.3 Assumptions, Constraints, & Dependencies
- **Assumptions:** Third-party IDV and KYC screening providers will expose REST/JSON APIs with webhook or synchronous scoring responses; regulatory rules allow automated STP for verified low-risk retail applicants.
- **Constraints:** Must operate within existing bank security policies, regulatory data residency/privacy rules, and phased rollout timelines without disrupting live core banking operations.
- **Dependencies:**
  - Third-party ID verification and KYC screening providers under contract and sandboxed.
  - Core banking system APIs available with required endpoints for deduplication and customer/account creation.
  - Integration middleware or ESB available for orchestration, retries, and error logging.

---

## 3. Current vs. Future State Analysis

### 3.1 As-Is Process Summary
The existing onboarding process relies on manual handoffs across front-line staff, onboarding operations, compliance, and the core banking system. Applicants submit forms and upload or scan documents, followed by manual completeness and visual ID checks, manual internal/external lookups, compliance reviews for flagged profiles, manual re-entry or copy-paste into core banking, and manual reconciliation when core validations fail. This creates multi-day turnaround times, duplicate data entry, inconsistent risk decisions, and high rework.

### 3.2 To-Be Process Summary
The future-state workflow automates intake validation, biometric liveness and OCR document checks, real-time KYC/AML screening, and STP core banking provisioning for low-risk profiles. Exceptions route cleanly to Operations or Compliance queues with contextual evidence, RFI follow-ups, SLA escalations, and immutable audit logging. Visual process and sequence flows are maintained in `02_current_state/current_state_process.md`, `03_future_state/future_state_process.md`, and `07_diagrams/`.

### 3.3 Solution Evaluation Matrix (Decision Trail)
- **Cost / Effort:** `Low`, `Medium`, `High` (relative implementation and vendor/integration effort)
- **Risk / Complexity:** `Low`, `Medium`, `High` (integration, operational, and regulatory/change risk)
- **Value / Efficiency:** `Low`, `Medium`, `High` (cycle-time reduction, automation, and control strength)

| Option | Cost | Risk | Efficiency | Evaluation & Recommendation |
|---|---|---|---|---|
| **1. Process & SOP Standardization Only** | Low | Low | Low | Improves checklists and queue order, but manual re-entry and visual checks still cap speed and error reduction. *Not sufficient alone.* |
| **2. Phased / Hybrid Automation** | Medium | Medium | Medium–High | Automates intake, OCR/IDV, and core API provisioning with human-in-the-loop exceptions. *Recommended Phase 1 approach.* |
| **3. Full End-to-End Automation & Rules Orchestration** | High | High | High | Adds full automated risk tiering, SLA escalations, and broad automation across channels. *Target end-state after pilot validation.* |

### 3.4 Gap Analysis

| Dimension | Current State (As-Is) | Future State (To-Be) | Key Gap to Bridge |
|---|---|---|---|
| **Process & Workflow** | Manual queue/email handoffs; ad-hoc escalations | Rules-driven workflow with STP and SLA timers | Standardize state transitions, SLA thresholds, and escalation paths |
| **Identity & Docs** | Manual visual inspection of scans/photos; re-submission loops | Automated OCR extraction, field cross-check, and liveness scoring | Integrate IDV/OCR vendor APIs and define confidence cutoffs |
| **KYC & Compliance** | Manual lookups and fragmented compliance reviews | Automated sanctions/PEP/watchlist screening and risk tiering | Implement configurable risk rules, RFI flow, and dual control |
| **System & Data** | Manual re-keying into core banking; fragmented records | Idempotent API provisioning, retries, and 7-year audit log | Build middleware orchestration, field mappings, and dead-letter queue |
| **Skills & Readiness** | Manual data entry and checklist verification | Exception investigation, workbench triage, and rule governance | Train Ops/Compliance teams on workbench UI and new SOPs |

---

## 4. Detailed Functional Requirements

### 4.1 Core Functional Requirements
1. **FR-001:** Capture applicant personal details and documents via digital form and branch-assisted input.
2. **FR-002:** Integrate with third-party digital ID verification provider to verify identity (ID document + liveness/selfie).
3. **FR-003:** Perform automated KYC screening against sanctions, PEP, and watchlists.
4. **FR-004:** Extract key data from uploaded documents using OCR and validate required fields.
5. **FR-005:** Provide an exception and case management UI for operations and compliance to review flagged applications.
6. **FR-006:** Integrate with core banking system APIs to create customer records and accounts.
7. **FR-007:** Log audit trail entries for all verification checks, decisions, and data changes.
8. **FR-008:** Send real-time status notifications to customers (email/SMS/in-app) and provide status tracking.
9. **FR-009:** Provide role-based access control for operations and compliance users.
10. **FR-010:** Maintain a configurable rules engine for risk scoring and routing decisions.

### 4.2 Business Rules & Exception Governance
- **Eligibility & Deduplication:** Enforce minimum age requirements, validate document expiry/recency, and check existing customer records before creating duplicate profiles.
- **Verification & STP Thresholds:** Route low-risk cases with high identity/liveness confidence and clean KYC screening straight to account creation; route borderline or mismatched cases to Operations/Compliance queues.
- **Compliance & Escalation Rules:** Enforce heightened review and dual-control approval for high-risk/PEP profiles, pause internal SLAs during customer RFI waits with automated reminders/expiry, escalate SLA breaches to supervisors/MLRO, and prevent tipping off applicants during compliance rejections.
- **Exception Handling:** Handle unreadable/expired documents, low IDV confidence, OCR mismatches, fuzzy watchlist hits, PEP/high-risk flags, duplicate profiles, SLA breaches, and core banking API failures via structured exception queues, retries, and auditable overrides.

#### Business Rules Catalogue

| Rule ID | Business Rule | Source Type | Status |
|---|---|---|---|
| **BR-001** | Applicants must meet the minimum age requirement (e.g., $\ge 18$) for retail deposit account eligibility. | Simulated bank policy | Proposed |
| **BR-002** | System checks existing customer identifiers/records prior to creating a new profile to prevent duplicates. | Simulated bank policy / Core design | Proposed |
| **BR-003** | Uploaded ID and proof-of-address documents must be legible, unexpired, and consistent with applicant data. | Simulated bank policy | Proposed |
| **BR-004** | Illustrative IDV confidence score $\ge 85$ with passed liveness and clean screening qualifies for STP; `65–84` routes to Operations review. | Illustrative vendor threshold (Assumption) | Pending SME Validation |
| **BR-005** | Applications with low/failed verification (`< 65` or failed liveness) allow up to `2` self-service retries before exception routing. | Illustrative UX/risk assumption | Pending SME Validation |
| **BR-006** | Sanctions, PEP, or watchlist matches halt STP and route to Compliance for investigation and risk disposition. | Regulatory compliance principle (to validate) | Pending Compliance Sign-Off |
| **BR-007** | High-risk / PEP approvals require dual-control (maker-checker) sign-off prior to account activation. | Compliance control assumption | Pending Compliance Sign-Off |
| **BR-008** | Core banking API calls use idempotency keys and bounded retries; persistent failures route to a manual exception queue. | Technical/integration design assumption | Proposed |
| **BR-009** | Customer RFI requests pause internal review SLA timers and apply a defined response window (e.g., 7 days) before expiry. | Operational workflow assumption | Proposed |
| **BR-010** | Compliance rejections must not disclose internal AML/watchlist detection details to the applicant (anti-tipping-off). | Regulatory compliance principle | Pending Legal/Compliance Review |
| **BR-011** | All verification results, overrides, approvals, and API events are written to an append-only audit log with defined retention. | Regulatory & audit requirement | Proposed |

### 4.3 User Personas & Journeys
- **Retail / SME Applicant:** Starts an online or branch-assisted deposit application, completes ID/liveness/OCR checks, tracks real-time application status, uploads requested RFI items if prompted, and receives account activation confirmation.
- **Onboarding Operations Analyst:** Reviews document/OCR exceptions and core banking API error items in the case workbench, verifies against source documents, triggers RFIs or retries, and logs decisions.
- **Compliance / AML Officer & MLRO:** Investigates flagged sanctions/PEP/watchlist hits, requests remediation evidence, applies maker-checker approvals or rejections, and monitors SLA escalations.
- **Product Owner / System Admin:** Configures risk/routing thresholds, manages user roles/permissions, and reviews audit/performance reporting.

### 4.4 Prioritized Requirements (MoSCoW) & Acceptance Criteria
- **Must-Have (M):** `FR-001` through `FR-010`, core deduplication/eligibility rules, STP account creation, exception workbench, RBAC, and immutable audit logging.
- **Should-Have (S):** Automated customer RFI reminders/expiry timers, SLA breach escalation alerts, and dual-control maker-checker workflows for high-risk/PEP cases.
- **Could-Have (C):** Advanced OCR auto-correction suggestions and configurable multi-tier SLA dashboard widgets.
- **Won't-Have (W - Phase 1):** Corporate/enterprise multi-signatory onboarding, credit underwriting, and core banking replacement.

**Core Acceptance Criteria:**
- Automated low-risk onboarding completes without human intervention and creates an account in the core banking system.
- Operations and Compliance can review, request information, escalate, and approve/reject flagged cases using the case management UI with full auditability.
- Data exchanged with vendors and the core banking system is encrypted, and role-based access controls are enforced.

---

## 5. Non-Functional Requirements (NFRs)

### 5.1 Performance & Scalability
- **NFR-002 (Performance):** Low-risk onboarding flows should complete within **5 minutes** end-to-end under normal load.
- **NFR-003 (Scalability):** The solution must support growth to **10x** current monthly onboarding volume.

### 5.2 Security & Compliance
- **NFR-001 (Security):** All PII must be encrypted at rest and in transit, and the system must comply with applicable data protection and banking regulations.
- **NFR-005 (Auditability):** All decision logs must be retained for a configurable retention period (e.g., **7 years**).
- **Access & Controls:** Enforce RBAC (`FR-009`), segregation of duties/dual control for sensitive approvals, and anti-tipping-off safeguards on compliance rejections.

### 5.3 Availability & Disaster Recovery
- **NFR-004 (Availability):** Target availability for core onboarding services is **99.9%** (excluding planned maintenance).
- **NFR-006 (Maintainability):** System modules should be modular with clear interfaces to support vendor replacement, alongside automated API retry/fallback handling for transient outages.

---

## 6. Data, Integration, & Technical Architecture

### 6.1 Data Requirements
- Store customer identifiers, verified document metadata, OCR outputs, KYC screening results and risk scores, case actions, and audit logs.
- Store sensitive identity documents in a secure document store with restricted access and time-to-live (TTL) controls for temporary artifacts.
- Maintain a single source of truth across onboarding orchestration and core banking records to prevent duplicate data entry and reconciliation drift.

### 6.2 System Integrations
- **Digital & Branch Channels:** Submit applicant data, documents, liveness captures, RFI responses, and status updates.
- **Third-Party IDV & OCR Provider:** Validate identity documents and biometric liveness, return confidence scores, and extract structured document fields.
- **Third-Party KYC / AML Screening Provider:** Screen applicants against sanctions, PEP, and watchlist sources (plus credit bureau checks where required).
- **Core Banking System & Middleware/ESB:** Execute customer deduplication checks and API calls to create customer and account records with retry and fallback handling.

---

## 7. Risk Management & Change Readiness

### 7.1 Risk Register

| Risk ID | Risk Category & Description | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|---|
| **R-001** | **Vendor Accuracy Risk:** ID/KYC providers produce false positives or false negatives impacting onboarding decisions. | Medium | High | Run vendor proof-of-concept (POC) and accuracy benchmarking; tune thresholds and keep human review for exceptions. |
| **R-002** | **Integration Risk:** Core banking APIs lack required automation or experience timeouts/errors, causing manual fallbacks. | Medium | High | Define fallback manual workflows, idempotent calls, retry logic, and dead-letter handling for API failures. |
| **R-003** | **Regulatory Risk:** Regulators require additional evidence, dual control, or proof-of-process for automated checks. | Medium | High | Engage compliance and legal early to validate controls, dual approvals, anti-tipping-off rules, and 7-year audit logs. |
| **R-004** | **Data Privacy & Security Risk:** Breach or improper handling of PII/documents causes fines or reputational harm. | Low | High | Enforce encryption at rest and in transit, RBAC, document store access controls/TTL, and regular security testing. |

### 7.2 Change Management & Training
- Conduct role-based training and SOP walkthroughs for branch staff, Operations analysts, and Compliance/AML officers prior to launch.
- Communicate clear status expectations and self-service RFI instructions to customers across digital and branch channels.
- Support hypercare and phased rollout (digital channel pilot first, followed by branch-assisted onboarding and broader rollout).

---

## 8. Appendices & Sign-Off

### 8.1 Glossary
- **AML:** Anti-Money Laundering.
- **CIF:** Customer Information File in the core banking system.
- **KYC:** Know Your Customer.
- **MLRO:** Money Laundering Reporting Officer.
- **OCR:** Optical Character Recognition used to extract text from identity/address documents.
- **PEP:** Politically Exposed Person.
- **PII:** Personally Identifiable Information.
- **RBAC:** Role-Based Access Control.
- **RFI:** Request for Information sent to an applicant when additional verification evidence is needed.
- **RTM:** Requirements Traceability Matrix.
- **STP:** Straight-Through Processing (automated end-to-end processing without manual intervention).

### 8.2 Traceability Matrix (RTM)
Maintained in `04_requirements/RTM.md`, tracing **Business Objectives (`BO-1`–`BO-4`)** and **Business Rules (`BR-001`–`BR-011`)** to **Functional Requirements (`FR-001`–`FR-010`)**, **Agile User Stories (`05_user_stories/user_stories.md`)**, and **UAT Test Cases (`06_testing/uat_test_cases.md`)**.

### 8.3 Formal Approval Block

| Role | Name | Signature / Approval | Date |
|---|---|---|---|
| **Executive Sponsor** (Head of Retail Banking) | | | |
| **Product Owner** (Head of Digital Channels) | | | |
| **Business Analyst** (Project Lead) | | | |
| **Onboarding Operations Lead** | | | |
| **Compliance / AML Lead** | | | |
| **IT / Core Integration Lead** | | | |

(End of BRD)
