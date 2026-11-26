# Current State — Customer Onboarding Process

## 1. Overview
This document captures the existing As-Is end-to-end process for onboarding a retail customer into the bank's core systems across digital and branch-assisted channels. It maps actor responsibilities across six stages, highlights manual bottlenecks and quantitative friction points, and establishes a clear baseline for future-state automation.

## 2. Actors & Swimlane Responsibilities
- **Customer:** Initiates the application, provides personal details, uploads or submits identity and proof-of-address documents, responds to manual follow-ups or re-submissions, and receives activation or rejection notices.
- **Front-Line / Relationship Officer:** Assists walk-in branch applicants, collects physical/scanned documents, and helps resolve basic submission queries.
- **Onboarding Operations Team:** Reviews application completeness, manually checks document quality, performs initial internal/external lookups, re-keys data into the core banking system, and reconciles failed entries.
- **Compliance Team (KYC/AML):** Reviews flagged, medium-risk, or high-risk profiles, conducts sanctions/PEP/watchlist checks, requests additional remediation documents, and approves or rejects cases.
- **Core Banking System:** Stores customer and account records, runs field/account validations, and generates active account numbers once provisioned.
- **Third-Party Vendors (Limited / Ad-Hoc):** Used sporadically or manually for external bureau or watchlist lookups rather than automated real-time orchestration.

## 3. Current State Process Across 6 Stages

### Stage 1: Application Submission & Intake
1. A customer starts an application online or at a branch, entering basic personal information.
2. Digital forms or front-line branch staff request identity documents, proof of address, and supporting files, which are uploaded or scanned.
3. Submissions enter manual or email/queue-based intake without automated deduplication or real-time completeness validation.

### Stage 2: Document Validation & Verification
4. Operations receives a queue or email notification and manually checks whether required fields and attachments are present.
5. Operations staff visually inspect uploaded or scanned identity documents against a manual checklist without automated OCR extraction or liveness checks.
6. Unclear, incomplete, or mismatched documents are flagged and sent back to the customer for manual re-submission.

### Stage 3: KYC / AML Screening
7. Operations and/or compliance staff perform manual or semi-automated KYC checks by querying internal systems and running ad-hoc checks against external watchlists or bureaus.
8. Risk categorization is inconsistent because automated scoring rules and standardized screening thresholds are not uniformly enforced.

### Stage 4: Compliance Review & Remediation
9. Flagged, medium-risk, or higher-risk applications are routed to the compliance team for manual investigation.
10. Compliance officers manually follow up with applicants or operations for missing evidence or remediation steps, often over email or fragmented queues.

### Stage 5: Approval / Rejection & Core Banking Entry
11. Once compliance approves a case (or operations clears a standard case), operations manually re-types or copy-pastes customer details into the core banking system due to limited API integration.
12. Rejected applications are closed manually and communicated via standard follow-up or templated messages.
13. If core banking validation fails during account creation, operations must investigate and reconcile records manually before activating the account and notifying the customer.

### Stage 6: Escalation & SLA Tracking
14. Pending items, re-submissions, and compliance reviews rely on manual tracking and ad-hoc reminders rather than automated SLA timers or structured escalation tiers.
15. Delayed handoffs across queues create backlogs, unclear ownership, and weak audit trail visibility across stages.

## 4. Bottlenecks, Inefficiencies & Baseline Metrics

| Stage / Area | Key Inefficiency | Baseline Bottleneck Metric | Impact |
|---|---|---|---|
| **Stage 1: Intake** | Fragmented digital/branch capture, manual follow-ups, and limited status visibility | **~48%** digital application completion rate (52% drop-off) | Lost customer acquisition and higher drop-off rates |
| **Stage 2: Doc Validation** | Manual visual inspection of scans/photos and back-and-forth re-submissions | High rework loop on unclear/missing attachments | Slow turnaround and high manual review effort |
| **Stage 3: KYC Screening** | Manual internal lookups and ad-hoc external watchlist/bureau checks | **~0%** Straight-Through Processing (manual/semi-manual) | Inconsistent screening speed and higher compliance risk |
| **Stage 4: Compliance Review** | High volume of manual reviews for medium/high-risk cases via queues/email | Multi-day queue backlogs; **unmeasured** SLA compliance | Delayed decisions and compliance bottlenecks |
| **Stage 5: Core Provisioning** | Duplicate data re-entry / copy-paste into core banking and manual error reconciliation | **~6.5%** data entry error rate; **5–7 business days** median activation | Transcription errors, reconciliation rework, and slow activation |
| **Stage 6: Escalation & Audit** | Email/queue handoffs, no single source of truth, and fragmented logs | Fragmented records across disconnected tools | Weak auditability, higher operational cost, and lost context |

## 5. Key Opportunities for Improvement
- **Automate Document & Identity Checks:** Introduce OCR data extraction, document checks, and digital identity/liveness verification to cut manual visual reviews.
- **Standardize & Automate KYC Screening:** Embed automated sanctions, PEP, and watchlist screening with clear risk rules to separate low-risk straight-through cases from exceptions.
- **Eliminate Duplicate Entry via Core Integration:** Connect front-end capture and orchestration to core banking APIs so verified data flows cleanly without manual re-keying or reconciliation.
- **Strengthen Workflow, SLA & Customer Visibility:** Implement structured task queues, SLA escalation rules, immutable audit logging, and real-time customer status updates.

(End of current state summary)


