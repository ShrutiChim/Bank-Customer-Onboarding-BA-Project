# Current State — Customer Onboarding Process

## 1. Overview
This document captures the existing As-Is end-to-end process for onboarding a retail customer into the bank's core systems across digital and branch-assisted channels[cite: 21]. It maps actor responsibilities across six stages, highlights manual bottlenecks and quantitative friction points, and establishes a clear baseline for future-state automation[cite: 21].

## 2. Actors & Swimlane Responsibilities
- **Customer:** Initiates the application, provides personal details, uploads or submits identity and proof-of-address documents, responds to manual follow-ups or re-submissions, and receives activation or rejection notices[cite: 21].
- **Front-Line / Relationship Officer:** Assists walk-in branch applicants, collects physical/scanned documents, and helps resolve basic submission queries[cite: 21].
- **Onboarding Operations Team:** Reviews application completeness, manually checks document quality, performs initial internal/external lookups, re-keys data into the core banking system, and reconciles failed entries[cite: 21].
- **Compliance Team (KYC/AML):** Reviews flagged, medium-risk, or high-risk profiles, conducts sanctions/PEP/watchlist checks, requests additional remediation documents, and approves or rejects cases[cite: 21].
- **Core Banking System:** Stores customer and account records, runs field/account validations, and generates active account numbers once provisioned[cite: 21].
- **Third-Party Vendors (Limited / Ad-Hoc):** Used sporadically or manually for external bureau or watchlist lookups rather than automated real-time orchestration[cite: 21].

## 3. Current State Process Across 6 Stages

### Stage 1: Application Submission & Intake
1. A customer starts an application online or at a branch, entering basic personal information[cite: 21].
2. Digital forms or front-line branch staff request identity documents, proof of address, and supporting files, which are uploaded or scanned[cite: 21].
3. Submissions enter manual or email/queue-based intake without automated deduplication or real-time completeness validation[cite: 21].

### Stage 2: Document Validation & Verification
4. Operations receives a queue or email notification and manually checks whether required fields and attachments are present[cite: 21].
5. Operations staff visually inspect uploaded or scanned identity documents against a manual checklist without automated OCR extraction or liveness checks[cite: 21].
6. Unclear, incomplete, or mismatched documents are flagged and sent back to the customer for manual re-submission[cite: 21].

### Stage 3: KYC / AML Screening
7. Operations and/or compliance staff perform manual or semi-automated KYC checks by querying internal systems and running ad-hoc checks against external watchlists or bureaus[cite: 21].
8. Risk categorization is inconsistent because automated scoring rules and standardized screening thresholds are not uniformly enforced[cite: 21].

### Stage 4: Compliance Review & Remediation
9. Flagged, medium-risk, or higher-risk applications are routed to the compliance team for manual investigation[cite: 21].
10. Compliance officers manually follow up with applicants or operations for missing evidence or remediation steps, often over email or fragmented queues[cite: 21].

### Stage 5: Approval / Rejection & Core Banking Entry
11. Once compliance approves a case (or operations clears a standard case), operations manually re-types or copy-pastes customer details into the core banking system due to limited API integration[cite: 21].
12. Rejected applications are closed manually and communicated via standard follow-up or templated messages[cite: 21].
13. If core banking validation fails during account creation, operations must investigate and reconcile records manually before activating the account and notifying the customer[cite: 21].

### Stage 6: Escalation & SLA Tracking
14. Pending items, re-submissions, and compliance reviews rely on manual tracking and ad-hoc reminders rather than automated SLA timers or structured escalation tiers[cite: 21].
15. Delayed handoffs across queues create backlogs, unclear ownership, and weak audit trail visibility across stages[cite: 21].

## 4. Bottlenecks, Inefficiencies & Baseline Metrics

| Stage / Area | Key Inefficiency | Baseline Bottleneck Metric | Impact |
|---|---|---|---|
| **Stage 1: Intake** | Fragmented digital/branch capture, manual follow-ups, and limited status visibility[cite: 21] | **~48%** digital application completion rate (52% drop-off)[cite: 21] | Lost customer acquisition and higher drop-off rates[cite: 21] |
| **Stage 2: Doc Validation** | Manual visual inspection of scans/photos and back-and-forth re-submissions[cite: 21] | High rework loop on unclear/missing attachments | Slow turnaround and high manual review effort[cite: 21] |
| **Stage 3: KYC Screening** | Manual internal lookups and ad-hoc external watchlist/bureau checks[cite: 21] | **~0%** Straight-Through Processing (manual/semi-manual)[cite: 21] | Inconsistent screening speed and higher compliance risk[cite: 21] |
| **Stage 4: Compliance Review** | High volume of manual reviews for medium/high-risk cases via queues/email[cite: 21] | Multi-day queue backlogs; **unmeasured** SLA compliance | Delayed decisions and compliance bottlenecks[cite: 21] |
| **Stage 5: Core Provisioning** | Duplicate data re-entry / copy-paste into core banking and manual error reconciliation[cite: 21] | **~6.5%** data entry error rate; **5–7 business days** median activation[cite: 21] | Transcription errors, reconciliation rework, and slow activation[cite: 21] |
| **Stage 6: Escalation & Audit** | Email/queue handoffs, no single source of truth, and fragmented logs[cite: 21] | Fragmented records across disconnected tools | Weak auditability, higher operational cost, and lost context[cite: 21] |

## 5. Key Opportunities for Improvement
- **Automate Document & Identity Checks:** Introduce OCR data extraction, document checks, and digital identity/liveness verification to cut manual visual reviews[cite: 21].
- **Standardize & Automate KYC Screening:** Embed automated sanctions, PEP, and watchlist screening with clear risk rules to separate low-risk straight-through cases from exceptions[cite: 21].
- **Eliminate Duplicate Entry via Core Integration:** Connect front-end capture and orchestration to core banking APIs so verified data flows cleanly without manual re-keying or reconciliation[cite: 21].
- **Strengthen Workflow, SLA & Customer Visibility:** Implement structured task queues, SLA escalation rules, immutable audit logging, and real-time customer status updates[cite: 21].

(End of current state summary)[cite: 21]


