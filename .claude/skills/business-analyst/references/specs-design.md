# Specs Design Reference

## Table of Contents
1. [Spec Type Selector](#1-spec-type-selector)
2. [BRD — Business Requirements Document](#2-brd)
3. [SRS — Software Requirements Specification](#3-srs)
4. [FRS — Functional Requirements Specification](#4-frs)
5. [Solution Design Document](#5-solution-design-document)
6. [Component Design](#6-component-design)
7. [UI / UX Specification](#7-ui-ux-specification)
8. [Data Dictionary & Validation Rules](#8-data-dictionary)
9. [API Specification — REST](#9-rest-api-spec)
10. [API Specification — GraphQL](#10-graphql-api-spec)
11. [Event Specification — Kafka / Event-Driven](#11-kafka-event-spec)
12. [ERD & Database Schema](#12-erd-database-schema)
13. [FE-BFF-BE Integration Spec](#13-fe-bff-be-integration-spec)
14. [Analytics Integration Spec](#14-analytics-spec)

---

## 1. Spec Type Selector

| Stakeholder Audience | Question Being Answered | Spec Type |
|---|---|---|
| Business sponsor, executive | What business problem are we solving, and why? | BRD |
| Product + Engineering (all) | What must the system do? Complete functional + NFR picture | SRS |
| Engineering (functional detail) | How specifically does each feature behave? | FRS |
| Architecture + Engineering | How are we building it? System design decisions | Solution Design |
| Engineering (service/module) | How does this specific component work internally? | Component Design |
| Designer + Frontend | How does the UI look and behave? | UI/UX Spec |
| Data team + Engineering | What do each field mean, how are they validated? | Data Dictionary |
| Backend + Consumer teams | What are the API contracts? | REST / GraphQL API Spec |
| Integration teams | What events are produced/consumed, and what's the schema? | Kafka Event Spec |
| DBA + Engineering | What's the database structure? | ERD + Schema |
| Frontend + BFF + Backend | How do all three tiers talk to each other end-to-end? | FE-BFF-BE Integration Spec |
| Product + Analytics team | How are user behaviours instrumented? | Analytics Spec |

---

## 2. BRD — Business Requirements Document

**Purpose:** Why are we doing this? What business problem / opportunity? What are the business-level success criteria?

```markdown
# Business Requirements Document
**Project:** [Initiative Name]
**Version:** 1.0  **Date:** DD-MMM-YYYY  **Author:** [BA Name]
**Status:** Draft | Under Review | Approved

---

## 1. Executive Summary
[2–3 sentences: problem, proposed solution, expected outcome]

## 2. Business Context
**Problem / Opportunity:** [What pain point or opportunity is this addressing?]
**Business driver:** [Regulatory / revenue / cost / customer experience]
**Stakeholders affected:** [List business units / user groups]

## 3. Business Objectives (SMART)
| Objective | Metric | Baseline | Target | Timeline |
|---|---|---|---|---|

## 4. Scope
**In scope:** [What business capabilities / processes are included]
**Out of scope:** [What is explicitly excluded]
**Assumptions:** [Business assumptions made]
**Constraints:** [Regulatory, budget, timeline, technology]

## 5. Business Requirements
| BR-ID | Requirement | Priority (MoSCoW) | Rationale |
|---|---|---|---|
| BR-001 | | Must | |

## 6. Success Criteria
[How will we know the project succeeded? Measurable outcomes tied to BR-IDs]

## 7. Business Risks
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|

## 8. Dependencies
[Other initiatives, systems, or teams this depends on]

## 9. Approval
| Role | Name | Signature | Date |
|---|---|---|---|
```

---

## 3. SRS — Software Requirements Specification

**Purpose:** Complete specification of what the system must do — functional AND non-functional.

```markdown
# Software Requirements Specification
**System:** [System Name]  **Version:** 1.0  **Date:** DD-MMM-YYYY

---

## 1. Introduction
### 1.1 Purpose
### 1.2 Scope
### 1.3 Definitions & Acronyms
### 1.4 References (BRD version, architecture docs, API standards)

## 2. Overall Description
### 2.1 System Context [Mermaid context diagram]
### 2.2 User Classes & Characteristics
### 2.3 Operating Environment
### 2.4 Assumptions & Dependencies

## 3. Functional Requirements
| FR-ID | Feature | Description | Priority | Source (BR-ID) |
|---|---|---|---|---|
| FR-001 | | | Must | BR-001 |

[Group by feature area; include detailed behavior description below each group]

## 4. Non-Functional Requirements
| Category | NFR-ID | Requirement | Measurement |
|---|---|---|---|
| Performance | NFR-P01 | API p95 latency < 500ms | APM tracing |
| Availability | NFR-A01 | 99.9% uptime | Uptime monitoring |
| Security | NFR-S01 | All PII encrypted at rest | Security audit |
| Scalability | NFR-SC01 | Support 10x peak load | Load testing |
| Compliance | NFR-C01 | APRA CPG 234 compliant | Audit log |

## 5. External Interface Requirements
### 5.1 User Interfaces
### 5.2 System Interfaces [API contracts]
### 5.3 Communication Interfaces

## 6. Traceability Matrix
| BR-ID | FR-ID | Test Case ID | Status |
|---|---|---|---|
```

---

## 4. FRS — Functional Requirements Specification

**Purpose:** Detailed behavioural spec for a specific feature or module. Lives between SRS and component design.

```markdown
# Functional Requirements Specification
**Feature:** [Feature Name]  **FR-IDs covered:** FR-001 to FR-010
**Version:** 1.0  **Date:** DD-MMM-YYYY

---

## 1. Feature Overview
[1 paragraph description of the feature and its business purpose]

## 2. Actors
| Actor | Role | Access Level |
|---|---|---|

## 3. Use Cases
### UC-001 — [Use Case Name]
**Actor:** [Primary actor]
**Preconditions:** [System state before the use case starts]
**Main Flow:**
1. [Step 1]
2. [Step 2]

**Alternate Flows:**
- A1: [Condition] → [Steps]

**Exception Flows:**
- E1: [Error condition] → [System response]

**Postconditions:** [System state after successful completion]

## 4. Business Rules
| BR-ID | Rule | Source |
|---|---|---|

## 5. Acceptance Criteria (Given/When/Then)
[Full AC for each user story derived from this FRS]

## 6. Edge Cases & Error Handling
| Scenario | Input Condition | Expected System Behaviour | Error Code / Message |
|---|---|---|---|

## 7. Data Requirements
[Link to Data Dictionary — see Section 8]
```

---

## 5. Solution Design Document

**Purpose:** How are we building it? Architecture decisions, integration design, data design. Bridges requirements to engineering.

```markdown
# Solution Design Document
**Initiative:** [Name]  **Version:** 1.0  **Date:** DD-MMM-YYYY

---

## 1. Problem Summary
## 2. Solution Overview (2–3 sentences + architecture diagram)
## 3. Architecture Diagram [Mermaid flowchart]
## 4. Key Design Decisions
| Decision | Chosen Approach | Rationale | Alternatives Rejected |
|---|---|---|---|

## 5. Component / Service Design
| Service | Responsibility | Owner Team | New/Modified |
|---|---|---|---|

## 6. API Design Summary [→ full detail in API Spec]
| Endpoint | Method | Consumer | Purpose |
|---|---|---|---|

## 7. Event Design Summary [→ full detail in Kafka Event Spec]
| Topic | Producer | Consumer(s) | Trigger |
|---|---|---|---|

## 8. Data Design [→ full detail in ERD + Data Dictionary]
| Entity | New/Modified | Key Changes |
|---|---|---|

## 9. Non-Functional Requirements
## 10. Security Design
## 11. Deployment & Infrastructure
## 12. Rollback Plan
## 13. Open Items / Decisions Pending
```

---

## 6. Component Design

**Purpose:** Internal design of a single service or module. Audience: the engineering team building it.

```markdown
# Component Design — [Service Name]
**Version:** 1.0  **Owner Team:** [Team]

---

## 1. Purpose & Responsibilities
## 2. Internal Architecture [Mermaid — class/flowchart]
## 3. API Exposed [→ REST or GraphQL spec]
## 4. Events Produced / Consumed
## 5. Database Interactions [→ schema spec]
## 6. External Dependencies
## 7. Configuration & Feature Flags
## 8. Error Handling Strategy
## 9. Logging & Observability
| Log Level | When | Fields to Include |
|---|---|---|

## 10. Performance Considerations
## 11. Testing Requirements
| Test Type | Coverage Target | Tools |
|---|---|---|
```

---

## 7. UI / UX Specification

**Purpose:** How does the UI look and behave? Bridges design (Figma) to frontend engineering.

```markdown
# UI/UX Specification — [Screen / Feature Name]
**Figma link:** [URL]  **Version:** 1.0

---

## 1. Screen Overview
**Screen name:** | **Route/URL:** | **Access:** Public / Authenticated / Role-restricted

## 2. Layout & Components
| Component | Type | Content / Label | State Variants |
|---|---|---|---|
| Header | Static | "Link Offset Account" | — |
| Account selector | Dropdown | Fetched from GET /accounts | Loading / Loaded / Error |
| Submit button | Primary CTA | "Link Account" | Default / Disabled / Loading |

## 3. User Flows
[Mermaid flowchart — happy path + error paths on this screen]

## 4. State Definitions
| State | Trigger | UI Behaviour | API Call |
|---|---|---|---|
| Loading | Page load | Skeleton loader shown | GET /loan-accounts |
| Idle | Data loaded | Form visible, CTA enabled | — |
| Submitting | CTA clicked | Button spinner, form disabled | POST /link-requests |
| Success | 202 received | Success toast; redirect | — |
| Error | 4xx/5xx | Inline error message | — |

## 5. Field Specifications
| Field | Type | Validation | Error Message | Source |
|---|---|---|---|---|

## 6. Accessibility Requirements
- WCAG 2.1 AA minimum
- All interactive elements keyboard-navigable
- ARIA labels on all icon-only buttons

## 7. Responsive Behaviour
| Breakpoint | Layout Change |
|---|---|
| Mobile (<768px) | Single column; bottom sheet for account selector |
| Tablet (768–1024px) | Two-column layout |
| Desktop (>1024px) | Standard form layout |

## 8. Copy / Content
| Element | Content | Tone |
|---|---|---|
| Page title | "Link Offset Account" | Direct |
| Error — limit reached | "You've reached the maximum of 4 linked offset accounts." | Informative |
```

---

## 8. Data Dictionary & Validation Rules

**Purpose:** Single source of truth for what each field means and what values are valid.

```markdown
# Data Dictionary — [Domain / Feature]

| Field Name | Entity | Type | Nullable | Format / Constraints | Business Definition | Example |
|---|---|---|---|---|---|---|
| loan_id | LOAN_ACCOUNT | UUID | No | UUID v4 | Unique identifier for a loan account | `a1b2c3d4-...` |
| loan_amount | LOAN_ACCOUNT | Decimal(15,2) | No | > 0, ≤ 5,000,000 | Original approved loan amount in AUD | `450000.00` |
| status | LOAN_ACCOUNT | Enum | No | ACTIVE, CLOSED, ARREARS | Current operational state of the loan | `ACTIVE` |
| linked_at | OFFSET_LINK | Timestamp | Yes | ISO 8601, UTC | When the offset account was successfully linked | `2026-06-13T09:00:00Z` |

## Validation Rules

| Rule ID | Field(s) | Rule | Error Code | Error Message |
|---|---|---|---|---|
| VAL-001 | loan_id | Must exist in LOAN_ACCOUNT | LOAN_NOT_FOUND | "Loan account not found" |
| VAL-002 | loan_id | Status must be ACTIVE | LOAN_INACTIVE | "Cannot link offset to a closed or arrears loan" |
| VAL-003 | offset_id | Count of LINKED status for loan_id must be < 4 | MAX_OFFSET_EXCEEDED | "Maximum of 4 offset accounts allowed per loan" |
| VAL-004 | offset_id | Must not already be linked to this loan_id | ALREADY_LINKED | "This offset account is already linked" |
```

---

## 9. REST API Specification

**Format:** OpenAPI 3.0 style (markdown representation)

```markdown
# API Specification — [Service Name]
**Base URL:** `https://api.nab.com.au/v1`
**Auth:** OAuth2 Bearer token
**Content-Type:** `application/json`

---

## POST /offset-link-requests

**Purpose:** Initiate a request to link an offset account to a home loan.

**Request:**
```json
{
  "loanId": "string (UUID, required)",
  "offsetAccountId": "string (UUID, required)"
}
```

**Responses:**
| Code | Meaning | Body |
|---|---|---|
| 202 | Accepted — request queued for async processing | `{ "requestId": "uuid", "status": "PROCESSING", "estimatedCompletionMs": 5000 }` |
| 400 | Validation failure | `{ "code": "VAL-003", "message": "Maximum of 4 offset accounts allowed per loan" }` |
| 401 | Unauthorised | `{ "code": "UNAUTHORISED", "message": "Invalid or expired token" }` |
| 404 | Loan or account not found | `{ "code": "LOAN_NOT_FOUND", "message": "Loan account not found" }` |
| 409 | Already linked | `{ "code": "ALREADY_LINKED", "message": "This offset account is already linked" }` |
| 500 | Internal server error | `{ "code": "INTERNAL_ERROR", "message": "An unexpected error occurred", "traceId": "uuid" }` |

**SLA:** p95 < 200ms (before Kafka publish)

---

## GET /offset-link-requests/{requestId}

**Purpose:** Poll the status of a link request.

**Path params:** `requestId` — UUID returned from POST above

**Responses:**
| Code | Status | Body |
|---|---|---|
| 200 | PROCESSING | `{ "requestId": "...", "status": "PROCESSING" }` |
| 200 | COMPLETED | `{ "requestId": "...", "status": "COMPLETED", "linkedAt": "ISO8601" }` |
| 200 | FAILED | `{ "requestId": "...", "status": "FAILED", "failureReason": "CBS_TIMEOUT" }` |
| 404 | Not found | `{ "code": "REQUEST_NOT_FOUND" }` |
```

---

## 10. GraphQL API Specification

```markdown
# GraphQL Schema — [Feature]

## Types
```graphql
type OffsetLinkRequest {
  requestId: ID!
  loanId: ID!
  offsetAccountId: ID!
  status: LinkStatus!
  linkedAt: DateTime
  failureReason: String
}

enum LinkStatus {
  PROCESSING
  COMPLETED
  FAILED
}
```

## Mutations
```graphql
mutation LinkOffsetAccount($loanId: ID!, $offsetAccountId: ID!): OffsetLinkRequestResult!
```
**Resolver:** Calls `POST /offset-link-requests` on Business Service.  
**Auth:** Requires `offset:write` scope.

## Queries
```graphql
query GetLinkRequestStatus($requestId: ID!): OffsetLinkRequest
```
**Resolver:** Calls `GET /offset-link-requests/{requestId}`.

## Error Handling
GraphQL errors follow the `extensions.code` pattern:
```json
{ "errors": [{ "message": "...", "extensions": { "code": "VAL-003", "httpStatus": 400 } }] }
```
```

---

## 11. Kafka / Event-Driven Specification

```markdown
# Event Specification — [Domain]

## Event: `offset.link.requested`

**Topic:** `nab.home-loans.offset-link.requested.v1`  
**Producer:** Loan Origination Service  
**Consumers:** Core Banking System  
**Partitioning key:** `loanId` (ensures ordering per loan)  
**Retention:** 7 days  
**Schema registry:** Confluent Schema Registry  

**Payload schema:**
```json
{
  "eventId": "string (UUID, required) — idempotency key",
  "eventType": "offset.link.requested",
  "version": "1.0",
  "timestamp": "ISO 8601 UTC",
  "source": "loan-origination-service",
  "payload": {
    "requestId": "string (UUID)",
    "loanId": "string (UUID)",
    "offsetAccountId": "string (UUID)",
    "requestedBy": "string (customerId)",
    "requestedAt": "ISO 8601 UTC"
  },
  "metadata": {
    "correlationId": "string",
    "traceId": "string",
    "environment": "SIT|UAT|PROD"
  }
}
```

**Consumer SLA:** Process within 5 seconds of publication  
**Error handling:** Failed messages → `nab.home-loans.offset-link.dlq.v1`  
**DLQ handling:** Ops team reviews within 1 business hour; manual re-process or reject  

---

## Event: `offset.link.completed`

**Topic:** `nab.home-loans.offset-link.completed.v1`  
**Producer:** Core Banking System  
**Consumers:** Loan Origination Service, Notification Service  
**Payload:**
```json
{
  "eventId": "...", "eventType": "offset.link.completed", "version": "1.0",
  "payload": {
    "requestId": "...",
    "loanId": "...",
    "offsetAccountId": "...",
    "linkedAt": "ISO 8601"
  }
}
```
```

---

## 12. ERD & Database Schema

See `references/modeling-diagram.md` Section 4 for ERD Mermaid syntax.

**Schema definition format:**

```sql
-- OFFSET_LINK table
CREATE TABLE offset_link (
    link_id         UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    loan_id         UUID            NOT NULL REFERENCES loan_account(loan_id),
    offset_id       UUID            NOT NULL REFERENCES offset_account(offset_id),
    status          VARCHAR(20)     NOT NULL CHECK (status IN ('LINKED','UNLINKED','PENDING')),
    linked_at       TIMESTAMPTZ,
    unlinked_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_offset_link_active 
    ON offset_link(loan_id, offset_id) 
    WHERE status = 'LINKED';

CREATE INDEX idx_offset_link_loan ON offset_link(loan_id);
```

**Include in schema spec:**
- Table purpose + business entity it represents
- All columns with type, nullable, constraints, default
- All indexes with rationale (performance, uniqueness, partitioning)
- Foreign key relationships
- Partitioning strategy (if high-volume table)
- Archival/retention policy

---

## 13. FE-BFF-BE Integration Spec

**Purpose:** End-to-end contract showing how UI → BFF → Backend interact for a specific user action.

```markdown
# FE-BFF-BE Integration — Link Offset Account

## Flow Overview
[Mermaid sequenceDiagram — see references/modeling-diagram.md Section 3]

## Step-by-Step Contract

### Step 1: Mobile App → Apollo GraphQL
**Trigger:** User taps "Link Account" CTA  
**GraphQL mutation:** `LinkOffsetAccount(loanId, offsetAccountId)`  
**UI state:** Button enters loading state; form disabled

### Step 2: Apollo → Mobile BFF
**Resolver:** `linkOffsetAccount` resolver in BFF  
**BFF responsibility:** Validate JWT scope (`offset:write`), extract customerId from token, construct downstream request

### Step 3: Mobile BFF → Loan Origination Service
**Endpoint:** `POST /internal/v1/offset-link-requests`  
**Headers:** `X-Customer-ID`, `X-Correlation-ID`, `Authorization: Bearer {service-token}`  
**Body:** `{ "loanId": "...", "offsetAccountId": "..." }`

### Step 4: Response propagation (reverse)
| Layer | On 202 | On 400 | On 500 |
|---|---|---|---|
| LOS → BFF | Return requestId + PROCESSING | Return error body | Return 500 |
| BFF → Apollo | Wrap in GraphQL response | Wrap as GraphQL error | Wrap as GraphQL error |
| Apollo → Mobile | Return OffsetLinkRequest object | Return GraphQL error with extensions.code | Return generic error |
| Mobile UI | Show "processing" state, begin polling | Show inline field error | Show generic error toast |

## Polling Contract
- **Interval:** 2s, 4s, 8s (exponential backoff)  
- **Max attempts:** 5 (total ~30s)  
- **On COMPLETED:** Update UI; show success toast; refresh offset account list  
- **On FAILED or timeout:** Show "Something went wrong" + support contact
```

---

## 14. Analytics Integration Spec

```markdown
# Analytics Integration Specification — [Feature]

## Google Analytics 4 Events

### Event: `offset_account_linked`
**Trigger:** User successfully links an offset account (COMPLETED state received)

| Parameter | Type | Value | Description |
|---|---|---|---|
| event_name | string | `offset_account_linked` | GA4 event name |
| loan_type | string | `variable` / `fixed` | Loan product type |
| offset_count_after | number | 1–4 | Number of offsets after linking |
| method | string | `self_serve` / `banker` | How the link was initiated |
| session_id | string | GA session ID | For funnel analysis |

### Event: `offset_link_error`
| Parameter | Type | Value |
|---|---|---|
| event_name | string | `offset_link_error` |
| error_code | string | VAL-003, CBS_TIMEOUT, etc. |
| step | string | `validation` / `processing` |

---

## Adobe Analytics Events

### eVar / Prop mapping
| GA4 Event | AA Event | eVar | prop |
|---|---|---|---|
| `offset_account_linked` | `event25` | `eVar15=offset:linked` | `prop8=self_serve` |
| `offset_link_error` | `event26` | `eVar16=error:{code}` | — |

### Data Layer (Adobe / GTM)
```javascript
window.digitalData = {
  event: [{
    eventName: 'offset_account_linked',
    attributes: {
      loanType: 'variable',
      offsetCountAfter: 2,
      method: 'self_serve'
    }
  }]
};
```

**Implementation note:** Fire GA4 event via `gtag('event', ...)` and Adobe event via `s.tl()` in the same callback. Ensure `correlationId` is passed in both events for cross-platform analysis.
```
