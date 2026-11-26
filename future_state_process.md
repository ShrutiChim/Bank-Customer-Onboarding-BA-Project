# Future State — Customer Onboarding Process

## 1. Vision
Design a streamlined, largely automated onboarding workflow that reduces manual effort, accelerates account activation, and ensures auditable compliance while delivering a frictionless customer experience across digital and branch-assisted channels[cite: 22].

## 2. Actors & Swimlane Responsibilities
- **Customer:** Initiates the application digitally or in-branch, submits personal details, uploads identity and proof-of-address documents, completes biometric selfie/liveness verification, responds to self-service Request for Information (RFI) prompts when needed, and receives real-time status updates and account credentials[cite: 22].
- **Front-Line / Relationship Officer:** Assists branch walk-in applicants using guided tablet/portal capture with the same real-time validation and orchestration rules[cite: 22].
- **Workflow & Data Orchestration Engine:** Enforces business rules (`BR-001`–`BR-012`), executes deduplication, coordinates vendor APIs, routes low-risk applications via Straight-Through Processing (STP), manages exception queues (`EX-001`–`EX-008`), enforces SLA escalation timers, and writes immutable audit logs[cite: 22].
- **Third-Party IDV/OCR & KYC/AML Vendors:** Perform automated document OCR extraction, authenticity and biometric liveness checks (`IDV_Score`), and real-time screening against sanctions, PEP, adverse media, and credit bureau lists[cite: 22].
- **Onboarding Operations Team:** Reviews document/OCR confidence exceptions (`EX-001`–`EX-003`) and core banking API integration fallbacks (`EX-006`) via a consolidated case workbench[cite: 22].
- **Compliance Team (L1 Compliance, Senior AML & MLRO):** Investigates fuzzy or confirmed KYC/AML matches (`EX-004`–`EX-005`), issues RFIs, enforces dual-control sign-off for PEP/high-risk approvals, and records auditable disposition notes[cite: 22].
- **Core Banking System:** Validates deduplication checks and creates the Customer Information File (CIF) and active deposit account via idempotent REST APIs[cite: 22].

## 3. Key Automation Components
- **Digital ID Verification (Photo ID + Liveness):** Integrated directly into the application flow to validate identity authenticity and return a real-time confidence score[cite: 22].
- **Automated Document Intake with OCR & Validation:** Extracts key applicant fields (name, DOB, document number, expiry, address) and cross-validates them against form inputs[cite: 22].
- **Automated KYC/AML Screening:** Runs real-time checks against sanctions, PEP, and adverse media lists (and credit bureau where required) with configurable risk tiering[cite: 22].
- **Data Orchestration Layer:** Maps verified customer attributes and transmits payloads to the core banking system via idempotent APIs with automated retries[cite: 22].
- **Workflow Engine & Exception Workbench:** Automates task routing, human-in-the-loop remediation (`RFI`), SLA countdowns, multi-tier escalations, and 7-year audit trail logging[cite: 22].

## 4. Future-State Step-by-Step Process (8 Stages)

### Stage 1: Application Initiation & Pre-Validation
1. Customer begins the application in the digital channel or at a branch[cite: 22].
2. Personal data is captured via validated form fields (enforcing minimum age $\ge 18$, `BR-001`) and optionally pre-filled using existing customer identifiers, while an automated deduplication check queries the core banking system (`BR-002`)[cite: 22].

### Stage 2: Digital Identity & Liveness Verification
3. Customer uploads government ID and proof-of-address documents and completes a selfie/liveness check[cite: 22].
4. The third-party IDV vendor evaluates biometric liveness and document authenticity, returning an `IDV_Confidence_Score` (`BR-004`–`BR-006`)[cite: 22].

### Stage 3: Automated OCR Extraction & Document Validation
5. The system automatically extracts document data via OCR and cross-validates extracted fields and document validity/expiry dates against form entries (`BR-003`)[cite: 22].
6. Applications meeting confidence and data-match thresholds (`IDV_Score >= 85`, zero mismatches) advance automatically; low-confidence or expired uploads trigger instant resubmission prompts (up to 2 retries) or route to operations (`EX-001`–`EX-003`)[cite: 22].

### Stage 4: Automated KYC/AML Screening & Risk Scoring
7. Real-time automated KYC screening runs against sanctions, PEP, and adverse media lists (and credit bureau checks if required)[cite: 22].
8. The rules engine assigns a risk tier (`LOW`, `MEDIUM`, or `HIGH`), immediately freezing STP and generating an exception workflow for any watchlist or PEP flags (`BR-007`–`BR-008`)[cite: 22].

### Stage 5: Straight-Through Processing (STP) Core Banking Provisioning
9. Low-risk applications with verified identity and zero screening hits proceed automatically (`BR-009`)[cite: 22].
10. The orchestration layer maps captured data and calls the core banking API (with an idempotency key and up to 3 automated retries) to create the customer record (`CIF`) and deposit account[cite: 22].

### Stage 6: Operations Exception Handling & Remediation
11. For non-AML exceptions (such as borderline `65–84` IDV scores, OCR field mismatches, or persistent core API timeouts `EX-006`), the workflow routes the case to onboarding operations with contextual data, suggested remediation steps, and required documents[cite: 22].
12. Operations analysts verify against source images, trigger customer RFIs (`7-day` auto-expiry, `BR-010`), or replay failed API payloads once resolved[cite: 22].

### Stage 7: Compliance Review & SLA-Driven Escalation
13. Compliance officers review flagged KYC/AML cases via a dedicated UI showing hit comparisons, supporting documents, and vendor reports[cite: 22].
14. Analysts record structured decisions (`APPROVE`, `REJECT`, or `ESCALATE`) and attach remediation notes—requiring Senior AML + MLRO dual control for PEP/high-risk approvals (`BR-008`) and automated SLA breach escalations (`4h` Ops, `24h` L1 Compliance, `48h` High-Risk/MLRO)—with every action logged immutably in the audit trail (`BR-012`)[cite: 22].

### Stage 8: Account Activation & Customer Provisioning
15. Once the account is created and validated in the core banking system, real-time notifications (SMS, email, and in-app status updates) are sent to the customer and account credentials are provisioned[cite: 22].
16. Rejected applications receive standardized closure notices adhering to anti-tipping-off compliance rules (`BR-011`)[cite: 22].

## 5. Bottleneck Elimination & Target Performance Metrics

| Onboarding Stage | Current State Bottleneck | Future State Solution | Target Metric |
|---|---|---|---|
| **Stage 1: Intake & Dedupe** | Manual queue intake and ~52% mid-funnel drop-off | Validated digital/branch capture + instant CIF deduplication | **>= 68%** application completion rate (+20 pts) |
| **Stage 2–3: IDV & OCR** | Manual visual inspection and slow document rework loops | Automated biometric liveness + OCR cross-validation (`IDV_Score >= 85`) | **>= 85%** auto-verified without manual touch |
| **Stage 4: KYC/AML Screening** | Ad-hoc manual lookups and inconsistent risk decisions | Real-time Sanctions/PEP/Adverse Media API + deterministic rules engine | **100%** screened in real time with auditable risk scores |
| **Stage 5: Core Provisioning** | Manual copy-paste re-entry (~6.5% error rate; 5–7 days) | Idempotent Core Banking API mapping with automated retries | **< 5 minutes** STP activation; **< 0.5%** data error rate |
| **Stage 6–7: Ops, Compliance & SLA** | Unstructured email queues and unmeasured review delays | Consolidated workbench, RFI portal, dual-control & SLA escalation timers | **>= 50%** reduction in manual hours; **>= 98%** SLA adherence |
| **Stage 8: Activation & Audit** | Fragmented records and delayed customer follow-ups | Automated omnichannel provisioning + 7-year immutable audit log | **100%** end-to-end decision traceability |

## 6. Benefits of Future State
- **Accelerated Onboarding:** Significantly reduced end-to-end onboarding time (under 5 minutes for low-risk STP customers, and hours instead of days for exceptions)[cite: 22].
- **Lower Operational Cost:** Automated intake, OCR, screening, and core provisioning cut manual processing hours by 50%+[cite: 22].
- **Stronger Compliance & Auditability:** Consistent KYC/AML screening, dual-control PEP approvals, SLA escalations, and an immutable 7-year audit trail reduce regulatory risk[cite: 22].
- **Superior Customer Experience:** Faster account activation, transparent real-time status tracking, and self-service RFI uploads minimize manual follow-ups and abandonment[cite: 22].

## 7. Implementation Considerations
- **Vendor Selection & Benchmarking:** Conduct proof-of-concept (POC) accuracy, latency, and false-positive benchmarking to validate third-party IDV/OCR and KYC/AML providers for regulatory acceptance[cite: 22].
- **Resilient Exception & Fallback Design:** Build robust error handling, dead-letter retry queues for core banking API timeouts, and human-in-the-loop workflows for borderline verification scores[cite: 22].
- **Data Security & Privacy:** Enforce end-to-end encryption in transit (TLS 1.2+) and at rest (AES-256), strict role-based access control (RBAC), and compliant PII retention policies[cite: 22].
- **Phased Rollout Strategy:** Execute a controlled pilot on the digital deposit channel first, validate STP and SLA metrics, and follow with branch-assisted onboarding rollout[cite: 22].

(End of future state summary)[cite: 22]

