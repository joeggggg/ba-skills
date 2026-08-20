---
name: solution-design-standardizer
description: Formulate, standardize, and author production-grade Solution Design Documents (SDD), System Analysis specifications, RCA, Gap Analysis, contract-first API/Event specs, single-source Data Dictionaries, and User Stories + INVEST AC. Establishes a 3-tier deliverable framework (Small, Medium, Large) and restructures team wiki/repository documentation architecture. Use when designing solutions, authoring specs, standardizing SA deliverables, or creating solution design templates for engineering teams.
---

# Solution Design & System Analysis Standardizer

> **Purpose**: A comprehensive framework and specification engine to formulate, standardize, author, and structure production-grade Solution Design Documents (SDD), System Analysis specifications, Root Cause Analysis (RCA), Gap Analysis, API/Event contracts, Data Dictionaries, and User Stories with INVEST acceptance criteria.

> **Upstream input (brownfield/onboarding scope)**: When the change touches a module that hasn't been documented yet, don't reconstruct current-state from scratch inside the SDD — run [`system-reverse-engineering`](../system-reverse-engineering/SKILL.md) first and reference its As-Is Architecture Primer as the Current-State input to §3.2 below. This skill governs the *deliverable*; that one governs the *discovery*.

---

## 1. Core Principles

1. **Templates & Fillable Skeletons, Not Unstructured Essays**. Every analysis artifact follows an explicit, standardized structure so reviewers can inspect deliverables against a known bar.
2. **Scale Package to Change Size (Tiered Governance)**. Small config changes require minimal checklists; complex cross-system changes require full architectural packages.
3. **One Artifact, One Owner, One Single Source of Truth**. Never duplicate data definitions across documents. The **Data Dictionary** is the *only* place field definitions live; the SDD references it.
4. **Diagram-First Specification**. State machines, integration topologies, sequence flows, and process models are rendered as Mermaid.js diagrams.
5. **Contract-First API & Event Design**. In modern distributed architecture, the interface contract *is* the product. Write the API/Event specification first; reference it inside user stories.
6. **Traceability from Policy to Test Case**. Trace every system rule back to a business policy or RCA, and forward to an acceptance criteria test case.
7. **Non-Functional Requirements (NFRs) First**. Latency SLAs, audit trails, security/PII controls, and failover mechanics are day-one architectural constraints.

---

## 2. 3-Tier Change Packaging Framework

Before authoring, classify the change to select the required deliverable package:

| Tier | Change Scope & Definition | Required Deliverable Package | Timebox Target |
|---|---|---|---|
| **Tier 1 (Small)** | Single module, no integration boundary crossed, pure parameter/config change, no schema change. | **Impact Analysis Checklist** (§3.8) | <0.5 Day |
| **Tier 2 (Medium)** | Single module, ≤1 integration boundary, rule/config spec, schema delta, no regulatory sign-off. | **Gap Analysis** + **SDD Light** + **Data Dictionary Deltas** + **User Stories / AC** | 1–2 Days |
| **Tier 3 (Large)** | Multi-module, new integration boundaries, new data entities, or regulatory/compliance impact. | **Full Package**: RCA (if problem-driven) → Current/To-Be State → 4-Dim Gap Analysis → Full SDD → Data Dictionary → API/Event Spec → User Stories/AC → Impact Matrix | 3–5 Days |

---

## 3. Template Scaffolds & Specifications

### 3.1 Root Cause Analysis (RCA)
*Use when a change originates from a defect, production incident, or business problem statement.*

```markdown
# Root Cause Analysis (RCA) — [Incident / Problem Title]

## 1. Problem Statement
- **Observed Symptom**: [Exact failure behavior]
- **Affected Population**: [Impacted users, products, or channels]
- **Quantified Business Impact**: [Financial loss, SLA breach, error rate %]

## 2. Timeline of Events
- `YYYY-MM-DD HH:MM` — Incident triggered / defect introduced.
- `YYYY-MM-DD HH:MM` — Detected by monitoring / customer report.

## 3. Investigation & Root Cause (5 Whys)
1. *Why did X fail?* -> Because Y occurred.
2. *Why did Y occur?* -> Because Z was missing.
3. *Why was Z missing?* -> Because root cause R was present.

- **Proximate Cause**: [Immediate technical trigger]
- **Root Cause**: [Systemic architectural or process gap]

## 4. Corrective & Preventive Action (CAPA)
- **Immediate Corrective Action**: [Hotfix or workaround scope]
- **Preventive Action**: [Long-term fix feeding Solution Design Document]
```

---

### 3.2 Current-State vs To-Be State Analysis

```markdown
## Current vs. To-Be State Analysis

### Current-State Architecture & Flow
[Insert Mermaid Sequence Diagram or Flowchart of current behavior — pull directly from the `system-reverse-engineering` As-Is Architecture Primer §5.1 when one exists for this module; cite the Primer instead of re-deriving]

- **Current Pain Points**: [Tied directly to steps in current flow]

### To-Be Proposed Architecture & Flow
[Insert Mermaid Sequence Diagram or Flowchart of proposed behavior]

- **Delta Summary**: [Key changes: new API calls, altered data flow, removed manual steps]
```

---

### 3.3 4-Dimension MECE Gap Analysis

Force completeness across four dimensions:

| Dimension | Current State | To-Be State | Identified Gap | Severity / Priority | Proposed Resolution |
|---|---|---|---|---|---|
| **1. Business Process** | Manual maker-checker | Automated decision engine | Automated approval workflow missing | **High** | Introduce Camunda rule evaluation |
| **2. System & Integration** | Sync REST call (Timeout 2s) | Async Kafka Event Bus | Sync timeout under peak load | **Critical** | Switch to Kafka `loan.approved` event |
| **3. Data & Schema** | Field `applicant_name` | Split into `first_name`, `last_name` | Database column migration needed | **Medium** | Add migration script & DDL delta |
| **4. Policy & Compliance** | No audit log for risk score | APRA/ASIC mandatory audit log | Scoring decision log missing | **High** | Implement decision audit table |

---

### 3.4 Solution Design Document (SDD) Structure

```markdown
# Solution Design Document (SDD) — [Feature / System Name]

## 1. Executive Summary & Context
- **Document Status**: DRAFT / REVIEW / APPROVED
- **Author / Analyst**: [Name]
- **Target Tier**: Tier 2 (Medium) / Tier 3 (Large)
- **System Context Diagram**: [Insert C4 Mermaid Diagram]

## 2. Architectural Decision Records (ADR)
| ADR # | Decision | Alternatives Considered | Rationale & Trade-offs | Status |
|---|---|---|---|---|
| `ADR-01` | Use Kafka async event instead of sync REST | Sync REST API call | Avoids origination gateway timeouts | Approved |

## 3. Detailed Component Architecture
- **Component A (e.g. Risk Engine)**: [Changes required]
- **Component B (e.g. Core Banking)**: [Changes required]

## 4. Interface Contracts (Contract-First)
- Reference to section 3.6 API & Event Specification.

## 5. Non-Functional Requirements (NFR Matrix)
| NFR Domain | Requirement / SLA | Architectural Control / Design Strategy | Verification Method |
|---|---|---|---|
| **Performance / Latency** | Decision Response < 800ms (P99) | Redis cache for credit bureau scores | Load test via JMeter |
| **Security & PII** | Encrypt PII at rest (AES-256) | Vault key management & column encryption | Security Audit |
| **Auditability** | 100% decision logs retained 7 years | Immutable audit log table + S3 archive | Compliance Check |
```

---

### 3.5 Single-Source Data Dictionary

*The single source of truth for all field definitions, types, and validation rules.*

| Entity Name | Attribute / Field Name | Data Type | Mandatory / Nullable | Validation Rules / Range | Enum Values | Description & Business Rules |
|---|---|---|---|---|---|---|
| `CreditApp` | `application_id` | UUID | Mandatory | Standard UUID v4 | N/A | Unique application identifier |
| `CreditApp` | `risk_grade` | String | Nullable | Max length 5 | `A`, `B`, `C`, `D`, `REJECT` | Calculated risk grade from decision engine |
| `CreditApp` | `approved_amount` | Decimal(15,2) | Conditional | > 0 AND <= RequestedAmount | N/A | Approved credit limit in local currency |

---

### 3.6 Contract-First API & Event Specification

```markdown
## API & Event Interface Specification

### Endpoint / Topic: `POST /v1/credit-decision` (Sync REST)

#### Request Headers
- `Content-Type: application/json`
- `X-Correlation-ID: String (Mandatory)`

#### Request Payload Schema
```json
{
  "applicationId": "123e4567-e89b-12d3-a456-426614174000",
  "applicant": {
    "nationalId": "0123456789",
    "monthlyIncome": 25000000.00
  },
  "requestedAmount": 100000000.00
}
```

#### Response Payload Schema (200 OK)
```json
{
  "decisionId": "dec-987654321",
  "applicationId": "123e4567-e89b-12d3-a456-426614174000",
  "decisionStatus": "APPROVED",
  "approvedAmount": 80000000.00,
  "riskGrade": "A",
  "processedAt": "2026-08-21T10:15:30Z"
}
```

#### Error Handling Matrix
| HTTP Status | Error Code | Description / Root Trigger | Action / Retry Strategy |
|---|---|---|---|
| `400 Bad Request` | `ERR_INVALID_PAYLOAD` | Missing mandatory field | Client fix payload |
| `422 Unprocessable` | `ERR_BUREAU_UNAVAILABLE` | External Credit Bureau timeout | Client retry with backoff |
```

---

### 3.7 User Stories & Acceptance Criteria (INVEST + Given/When/Then)

```markdown
## User Stories & Acceptance Criteria

### Story US-001: Credit Decision Evaluation
**As a** Credit Risk System,
**I want to** evaluate applicant financial data against decisioning matrices,
**So that** I can approve or reject credit applications automatically within SLA.

#### Acceptance Criteria (Given / When / Then)

```gherkin
Scenario 1: Applicant meets Tier-A criteria for instant approval
  Given an applicant with monthly income >= 20,000,000 VND
  And a clean credit bureau record with no active defaults
  When the Origination Gateway submits a POST /v1/credit-decision request
  Then the system returns 200 OK with decisionStatus = "APPROVED"
  And approvedAmount is set to requestedAmount
  And a credit.decision.computed event is published to Kafka

Scenario 2: Bureau service timeout fallback
  Given the external Credit Bureau service is unresponsive (>3000ms)
  When a credit decision request is processed
  Then the system returns 422 Unprocessable Entity with errorCode = "ERR_BUREAU_UNAVAILABLE"
  And the application state is updated to "MANUAL_REVIEW_PENDING"
```
```

---

### 3.8 Impact Analysis & Checklist

```markdown
## Pre-Deployment Impact Analysis Checklist

- [ ] **Database Impact**: Schema migrations tested? DB lock risks evaluated?
- [ ] **API Backward Compatibility**: Non-breaking changes confirmed?
- [ ] **Downstream Consumers**: Notified of new events / payload deltas?
- [ ] **Monitoring & Alerts**: Log tracing & Prometheus metrics configured?
- [ ] **Rollback Strategy**: Tested zero-downtime rollback script available?
```

---

## 4. Documentation Architecture & Organization

Structure team wiki / Confluence spaces for sustainable deliverable management:

```
Space: [Product Group - e.g., Credit Risk]
├── 01-Architecture-Overview/
│   ├── As-Is-Topology-Map.md
│   └── System-Interface-Register.md
├── 02-Data-Dictionary/
│   └── Master-Data-Dictionary.md
├── 03-Solution-Designs/
│   ├── 2026-Q3/
│   │   ├── SDD-CRED-101-Instant-Approval-Engine.md
│   │   └── SDD-CRED-102-Kafka-Event-Migration.md
└── 04-Standards-and-Templates/
    ├── SDD-Template-Tier2.md
    └── SDD-Template-Tier3.md
```

---

## 5. Quality Review Gate (Lead Analyst & Architect Checklist)

Before releasing a specification for engineering estimation or implementation, verify:
- [ ] Deliverable package matches the change tier (Tier 1 / 2 / 3).
- [ ] All process and integration flows rendered as valid Mermaid diagrams.
- [ ] Data definitions exist **only** in the Data Dictionary (no inline duplication).
- [ ] Contract-First API/Event specs defined before user stories.
- [ ] All acceptance criteria written in Given/When/Then (Gherkin) format.
- [ ] NFRs (latency, security, audit) defined with verifiable test metrics.
