# Bank Customer Onboarding Process Improvement

## 1. Project Overview
This Business Analyst portfolio project documents an end-to-end initiative to modernize and automate retail customer onboarding for a simulated retail bank. The artifacts in this repository capture the current-state analysis, future-state workflow design, business requirements with a sourced Business Rules Catalogue, exception and escalation governance, a Requirements Traceability Matrix (RTM), Agile user stories, UAT test cases, and supporting diagrams.

### Evidence & Methodology Transparency
This project uses a **simulated retail bank scenario** created for Business Analyst portfolio demonstration. No confidential bank data or real internal stakeholder interviews are claimed. All current-state timings, volumes, and vendor thresholds are explicitly categorized as **assumptions**, **simulated stakeholder elicitation notes**, or **proposed targets**.

| Classification | Example in This Project | Basis / Note |
|---|---|---|
| **Assumed Baseline** | Manual onboarding takes ~5–7 days in the simulated current state | Illustrative scenario assumption; to be baselined via process mining/time study in a real engagement |
| **Simulated Stakeholder Input** | Operations notes frequent rework when ID photos are blurry or DOB mismatches form entry | Simulated elicitation finding representing common retail onboarding pain points |
| **Proposed Target** | Reduce low-risk STP onboarding cycle time and cut manual review effort | Target KPIs proposed for business case alignment; require SME & sponsor sign-off |
| **Validated Fact** | Regulatory AML/KYC programs require risk-based controls, record retention, and auditability | General banking compliance principles; exact rules depend on jurisdiction and bank policy |

## 2. Business Problem
In the simulated current state, the bank's onboarding process is manual, fragmented, and error-prone, leading to high customer abandonment, high operational cost, and compliance audit risk. The initiative aims to reduce average onboarding time by at least 60%, automate identity verification and KYC/AML screening, and improve data accuracy and auditability.

- **Example 1:** Analyzed the simulated bank customer onboarding process to identify inefficiencies in manual KYC verification, duplicate core banking data entry, and unstandardized exception handoffs.
- **Example 2:** Designed an automated future-state workflow introducing OCR/liveness identity verification, real-time sanctions/PEP screening, SLA-driven compliance escalations, and API-driven core banking provisioning.

## 3. Current State Analysis
The current onboarding flow contains multiple manual handoffs between front-line staff, onboarding operations, compliance, and core banking. Key inefficiencies include duplicate data re-entry across systems, manual visual document verification, ad-hoc watchlist lookups, email/queue-based bottlenecks, and multi-day processing times (~5–7 days).

## 4. Future State Solution
The proposed future state introduces a governed onboarding workflow spanning intake, document/identity validation, KYC/AML screening, compliance review, approval/rejection, and SLA escalation:
- Digital ID verification (biometric liveness check and automated OCR data extraction)
- Automated KYC/AML screening (real-time sanctions, PEP, and adverse media watchlists)
- Configurable business rules engine (`BR-001` to `BR-011`) for Straight-Through Processing (STP) and risk tiering
- Structured exception handling (`EX-001` to `EX-008`) and SLA-bound escalation workflows (Operations, L1 Compliance, Senior AML, and MLRO dual control)
- Idempotent API-driven integration with the core banking system for automated CIF and account creation

### Solution Evaluation Summary (Decision Trail)
- **Cost / Effort:** `Low`, `Medium`, `High` (relative implementation and vendor/integration effort)
- **Risk / Complexity:** `Low`, `Medium`, `High` (integration, operational, and regulatory/change risk)
- **Value / Efficiency:** `Low`, `Medium`, `High` (cycle-time reduction, automation, and control strength)

| Option | Cost | Risk | Efficiency | Evaluation & Recommendation |
|---|---|---|---|---|
| **1. Process & SOP Standardization Only** | Low | Low | Low | Improves checklists and queue order, but manual re-entry and visual checks still cap speed and error reduction. *Not sufficient alone.* |
| **2. Phased / Hybrid Automation** | Medium | Medium | Medium–High | Automates intake, OCR/IDV, and core API provisioning with human-in-the-loop exceptions. *Recommended Phase 1 approach.* |
| **3. Full End-to-End Automation & Rules Orchestration** | High | High | High | Adds full automated risk tiering, SLA escalations, and broad automation across channels. *Target end-state after pilot validation.* |

## 5. Artifacts Created
- **Business Requirements Document (BRD)** — `04_requirements/BRD.md` (Executive Alignment, Decision Trail, Functional/Non-Functional Requirements, Sourced Business Rules Catalogue, and Risk Register)
- **Requirements Traceability Matrix (RTM)** — `04_requirements/RTM.md` (End-to-end mapping across Business Objectives, Business Rules, FRs, User Stories, and UAT Cases)
- **Current and Future State Process Flows** — `02_current_state/current_state_process.md`, `03_future_state/future_state_process.md`
- **Agile User Stories** — `05_user_stories/user_stories.md` (12 user stories with Gherkin acceptance criteria covering STP, RFI remediation, RBAC, and SLA escalations)
- **UAT Test Cases** — `06_testing/uat_test_cases.md` (14 test cases covering happy paths, boundary scores, dual control, and API retries)
- **Problem Statement** — `01_problem_statement/problem_statement.md`
- **Diagrams** — `07_diagrams/` (Current-state, future-state, and system sequence diagrams)

## 6. Tools Used
- **Business analysis and documentation:** Markdown
- **Diagram tools:** Mermaid.js / draw.io / Lucidchart
- **Implementation:** Third-party IDV/OCR & KYC/AML screening vendors, Core banking REST APIs
- **Dev tools:** Git, VS Code

## 7. Process Flow Diagrams
Recruiters and stakeholders prefer visuals — below are the landscape-oriented process and integration diagrams included in `07_diagrams/`.

## 8. Current State
![Current State](07_diagrams/current_state_process.png)

## 9. Future State
![Future State](07_diagrams/future_state_process.png)

## 10. Additional Snapshots
- **System Integration Sequence Diagram:** ![System Sequence Diagram](07_diagrams/system_sequence_diagram.png)
- **BRD Excerpt (`04_requirements/BRD.md`):** Covers `FR-001`–`FR-010`, `NFR-001`–`NFR-006`, Business Rules (`BR-001`–`BR-011`), and Exception Governance (`EX-001`–`EX-008`).
- **User Stories Excerpt (`05_user_stories/user_stories.md`):** Covers `US-001`–`US-012`, including customer RFI remediation and MLRO dual-control sign-off.

## 11. How to use this repo
- Review `01_problem_statement/problem_statement.md` and `04_requirements/BRD.md` for business rationale, methodology transparency, rules, and exception handling.
- Check `04_requirements/RTM.md` to trace every business objective down to functional requirements and UAT coverage.
- Use `05_user_stories/user_stories.md` as the basis for sprint planning and backlog creation.
- Use `06_testing/uat_test_cases.md` to validate acceptance criteria, boundary thresholds, and compliance controls during UAT.
- Refer to `07_diagrams/` for visual walkthroughs of the As-Is, To-Be, and API integration flows.

## 12. Next steps
- Add vendor POC evaluation scorecards and SLA benchmarks for IDV and KYC providers.
- Expand `07_diagrams/` with an Entity-Relationship Diagram (ERD) for onboarding case and audit log tables.
- Create a phased rollout roadmap and sprint release plan tied to the BRD and RTM.

(End of README)