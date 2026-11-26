# Problem Statement — Bank Customer Onboarding Automation

## 1. Business Context
The bank operates in a highly regulated financial environment and has experienced steady growth across retail and SME customer segments. With rising competition from fintech startups and digital-first banks, customer expectations for fast, frictionless digital onboarding have increased significantly. Currently, the onboarding lifecycle relies on fragmented handoffs across front-line branch staff, onboarding operations, compliance officers, and core banking systems—resulting in multi-day activation delays, inconsistent applicant experiences, and high operational overhead.

The bank's strategic priorities are to accelerate digital customer acquisition, reduce time-to-activation for retail deposit accounts, enforce strict KYC/AML regulatory compliance, and lower operational risk and unit processing costs.

## 2. Problem Statement
The existing customer onboarding process is manual, fragmented, and prone to duplicate data entry and verification bottlenecks:
- **Customer Friction & Drop-Off:** Applicants experience 5–7 day activation waits, opaque status tracking, and repeated requests for documents, leading to high application abandonment.
- **Manual Operations & Re-Entry:** Onboarding operations teams manually inspect identity documents and re-key applicant data into the core banking system, causing transcription errors and manual reconciliation rework.
- **Compliance & Escalation Bottlenecks:** KYC/AML screening (sanctions, PEP, and adverse media checks) and high-risk escalations rely on ad-hoc lookups and email queues without standardized SLA tracking or dual-control governance.
- **Weak Auditability:** Disconnected tools make end-to-end decision traceability difficult during regulatory audits.

## 3. Project Objectives
- **BO-1 (Cycle Time Reduction):** Reduce median end-to-end onboarding time from application submission to account activation by at least **60%** (targeting **under 5 minutes** for Straight-Through Processing low-risk applications).
- **BO-2 (Verification Automation):** Automate document OCR extraction, biometric liveness verification, and real-time KYC/AML screening to eliminate manual checks on **70%+** of applications.
- **BO-3 (Single-Source Data Accuracy):** Eliminate duplicate manual data entry via idempotent Core Banking API provisioning.
- **BO-4 (Regulatory & Escalation Governance):** Enforce deterministic business rules (`BR-001`–`BR-012`), structured exception handling (`EX-001`–`EX-008`), SLA-bound escalations (Operations, L1 Compliance, Senior AML, and MLRO dual control), and immutable 7-year audit logs.
- **BO-5 (Conversion & CX Improvement):** Improve digital application completion rates through real-time status tracking and self-service Request for Information (RFI) workflows.

## 4. Stakeholders
- **Executive Sponsor:** Head of Retail Banking.
- **Product Owner:** Head of Digital Channels.
- **Business Analyst:** Project Lead (BA).
- **Operations Team:** Onboarding Operations Manager and Document Review Analysts.
- **Compliance Team:** L1 Compliance Analysts, Senior AML/KYC Officers, and Money Laundering Reporting Officer (MLRO).
- **IT / Engineering:** Core Banking, Middleware/Orchestration, and InfoSec Teams.
- **Vendor Partners:** Third-Party Digital IDV/OCR and KYC/AML Screening Providers.
- **Customer Experience:** UX/Product Designers.
- **End Users:** Retail Deposit Applicants (Digital and Branch-Assisted Channels).

## 5. Scope

### In Scope
- End-to-end 6-stage retail customer onboarding for standard deposit accounts across digital (web/mobile) and branch-assisted channels (Application Submission, Document Validation, KYC/AML Verification, Compliance Review, Approval/Rejection, and SLA Escalation).
- Integration with third-party Digital ID Verification (OCR + biometric liveness) and KYC/AML screening APIs (Sanctions, PEP, Adverse Media).
- Configurable business rules engine, exception management workbench, and customer RFI portal with automated reminders and expiry.
- Automated CIF and account creation via Core Banking REST APIs with retry and dead-letter handling.
- Immutable audit trail logging for all automated scores, overrides, and compliance decisions.

### Out of Scope
- Complex corporate/institutional onboarding flows for large enterprises (deferred to Phase 2).
- Core banking platform replacement or legacy database refactoring.
- Lending, credit card, or wealth product underwriting workflows in Phase 1.

## 6. Expected Benefits
- **Higher Customer Conversion:** Faster activation and transparent status updates reduce mid-funnel abandonment.
- **Lower Operational Cost:** Straight-Through Processing (STP) frees operations and compliance staff to focus exclusively on true medium/high-risk exceptions.
- **Stronger Regulatory Posture:** Standardized risk scoring, maker-checker PEP sign-offs, anti-tipping-off controls, and 7-year immutable audit trails reduce compliance exposure.
- **Improved Data Integrity:** Single-source capture eliminates core banking transcription mismatches.

## 7. Success Metrics (KPIs)
| Metric | Current Baseline | Target State | Linked Objective |
|---|---|---|---|
| **Median Time-to-Activation (STP)** | 5–7 Business Days | **< 5 Minutes** (-60%+ overall average) | BO-1 |
| **Straight-Through Processing (STP) Rate** | ~0% (Fully Manual) | **>= 70%** of low-risk applications | BO-2 |
| **Digital Application Completion Rate** | 48% | **>= 68%** (+20 percentage points) | BO-5 |
| **Manual Operations Hours Saved** | 0 hrs/month | **>= 50%** reduction in manual review hours| BO-2, BO-3 |
| **Core Banking Data Entry Error Rate** | ~6.5% | **< 0.5%** via API mapping | BO-3 |
| **SLA Compliance on Escalated Cases** | Unmeasured | **>= 98%** adjudicated within queue SLA | BO-4 |
