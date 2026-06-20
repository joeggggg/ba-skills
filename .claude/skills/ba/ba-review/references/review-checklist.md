# BA Artifact Review Checklists

## Table of Contents
1. [Universal Review Principles](#1-universal)
2. [User Story Checklist](#2-user-story)
3. [Acceptance Criteria Checklist](#3-ac)
4. [BRD / FRD / SRS Checklist](#4-brd-frd-srs)
5. [API Requirement Spec Checklist](#5-api-spec)
6. [Process Flow Checklist](#6-process-flow)
7. [Change Request Checklist](#7-change-request)
8. [Epic + Story Set Checklist](#8-epic-decomposition)
9. [Common Anti-Patterns](#9-anti-patterns)

---

## 1. Universal Review Principles

Apply to every artifact regardless of type:

| Check | Pass criterion |
|---|---|
| **Unambiguous** | Every statement has exactly one valid interpretation |
| **Complete** | All actors, triggers, data, rules, and outcomes are named |
| **Consistent** | No contradictions with other stories, ACs, or stated constraints |
| **Traceable** | Links to a business objective, epic, or regulatory requirement |
| **Testable** | A QA engineer could write a test without asking the author |
| **Feasible** | Technically achievable within the stated constraints |
| **Banking-appropriate** | Includes or references NFRs for audit, security, and compliance |

---

## 2. User Story Checklist

### Structure
- [ ] Uses `As a [specific role] / I want [action] / So that [business value]` format
- [ ] Role is specific enough to distinguish actors (not just "user" or "customer")
- [ ] "I want" clause is a business need, not an implementation prescription
- [ ] "So that" clause states measurable business value — not a technical outcome

### INVEST Validation
- [ ] **I**ndependent — no hard dependency on another specific story to be built first
- [ ] **N**egotiable — doesn't prescribe how to build it (UI specifics belong in ACs, not the story)
- [ ] **V**aluable — the story alone delivers value without needing 3 other stories to complete
- [ ] **E**stimable — team can size it; no unresolved unknowns that would prevent estimation
- [ ] **S**mall — completable in one sprint; if not, split it
- [ ] **T**estable — at least one testable AC exists before grooming

### Content Quality
- [ ] No passive voice or vague verbs ("should", "might", "could")
- [ ] No undefined acronyms or system names without context
- [ ] At least one acceptance criterion (happy path) defined
- [ ] At least one error/failure scenario defined or flagged
- [ ] Non-functional considerations mentioned (or explicitly deferred to NFR checklist)

### Common Story Anti-Patterns
| Anti-pattern | Example | Fix |
|---|---|---|
| Technical story | "As a dev, I want the API to return JSON" | Reframe from the business user perspective |
| Multi-job story | "As a customer, I want to apply, upload docs, and track status" | Split into 3 stories |
| Solution-prescribing story | "I want a dropdown with 5 options" | "I want to select my preferred contact method" |
| Value-free story | "As an admin, I want a dashboard" | Define what decision or outcome the dashboard enables |

---

## 3. Acceptance Criteria Checklist

### Coverage
- [ ] Happy path — primary success scenario present
- [ ] At least 1 failure/error scenario (e.g., system error, invalid input, timeout)
- [ ] At least 1 boundary/edge case (limits, zero values, max payload, concurrent requests)
- [ ] At least 1 NFR scenario (performance, security, accessibility, or audit)

### Quality per Scenario
- [ ] Each AC has a single, specific observable outcome (not compound outcomes in one Then)
- [ ] No "and" conditions in Given that hide prerequisite stories
- [ ] No "should" — use "is", "displays", "returns", "records"
- [ ] Outcome is observable by a human or automated test — not internal state only
- [ ] No undefined field names, status codes, or system names

### Banking-Specific NFR AC Triggers
For every story in digital banking, check if any of these need an AC:
- [ ] Response time SLA (e.g., "API responds in < 2s at 95th percentile")
- [ ] Session timeout / re-authentication after inactivity
- [ ] Audit log entry for the transaction or state change
- [ ] PII masking in logs and error messages
- [ ] Idempotency on payment or state-changing endpoints
- [ ] Concurrent request behaviour (duplicate prevention)
- [ ] Customer notification or communication trigger

### Testability Smell Test
For each AC, ask: "Could a QA engineer who has never met Joe write a test from this AC alone?"
- If Yes → passes
- If No → flag as Critical (Untestable)

---

## 4. BRD / FRD / SRS Checklist

### Document Structure
- [ ] Scope statement present — what's in and explicitly what's out
- [ ] Stakeholder register or actors list present
- [ ] Business objectives stated and numbered
- [ ] Assumptions and constraints section present and populated
- [ ] Glossary of terms present for domain-specific or system-specific language

### Requirements Quality
- [ ] Every requirement has a unique ID (e.g., REQ-001, BR-042)
- [ ] Every requirement is traceable to a business objective
- [ ] No "TBD" or "to be confirmed" without an owner and deadline
- [ ] No requirements that are actually design decisions (push to SDD)
- [ ] Conflicting requirements flagged or resolved with decision rationale

### Completeness
- [ ] All actors (users, systems, external parties) named and described
- [ ] All trigger events named (what initiates each workflow)
- [ ] All data entities and key fields named
- [ ] All business rules explicitly stated (not embedded in process descriptions)
- [ ] Success criteria stated for each objective (how will we know we've succeeded?)
- [ ] Out-of-scope items explicitly listed (prevents scope creep disputes)

### Banking Additions
- [ ] Regulatory requirements cited (APRA, ASIC, AML/CTF Act, APPs, PCI-DSS) where applicable
- [ ] Audit and reporting requirements stated
- [ ] Data retention requirements stated
- [ ] Rollback / fallback behaviour defined for critical paths

---

## 5. API Requirement Spec Checklist

### Endpoint Definition
- [ ] HTTP method and path defined for every operation
- [ ] Request headers specified (Authorization, Content-Type, correlation ID)
- [ ] Request body schema defined with field names, types, and constraints
- [ ] Response body schema defined for success (200/201) and all error states
- [ ] HTTP status codes listed for every response state (200, 201, 400, 401, 403, 404, 409, 500)
- [ ] All error responses include a machine-readable error code and human-readable message

### Business Rule Coverage
- [ ] All validation rules stated per field (required, format, range, allowed values)
- [ ] Business rules stated for acceptance/rejection logic
- [ ] Idempotency requirement stated for non-GET operations
- [ ] Retry behaviour and expected outcomes defined

### Non-Functional
- [ ] Response time SLA defined per endpoint (e.g., P95 < 2s)
- [ ] Rate limiting rules stated
- [ ] Authentication scheme specified (OAuth2, API key, mTLS)
- [ ] PII fields identified and masking/encryption requirements stated
- [ ] Versioning strategy stated (URL path, header-based)

### Banking-Specific
- [ ] Payment APIs: idempotency key pattern defined; duplicate prevention logic stated
- [ ] Account APIs: masking of account numbers in responses
- [ ] All endpoints: request/response logged with correlation ID for audit
- [ ] All error codes aligned to APAC banking standard error taxonomy (where applicable)

---

## 6. Process Flow Checklist

### Coverage
- [ ] Happy path (primary flow) fully defined end-to-end
- [ ] All exception paths defined (what happens when each step fails)
- [ ] All decision points have exhaustive branches (no "else" left undefined)
- [ ] All actors clearly assigned per step (no ambiguous "system does...")

### Completeness
- [ ] Start trigger explicitly defined (what event initiates this process)
- [ ] End state(s) explicitly defined (what does "done" look like in every outcome)
- [ ] All handoffs between actors/systems explicitly marked
- [ ] All wait states / async points marked (who waits, for how long, what triggers resumption)
- [ ] All business rules embedded in decision points are extractable and named

### Banking Context
- [ ] All payment flows include duplicate/idempotency gate
- [ ] All customer-facing flows include communication step (email/SMS/push)
- [ ] Regulatory hold points identified (KYC check, AML screening, fraud scoring)
- [ ] Escalation path defined for manual review or exception handling
- [ ] Audit event defined for every state change

---

## 7. Change Request Checklist

### Problem Statement
- [ ] Business problem or opportunity clearly articulated (not just the solution)
- [ ] Impact of not making the change stated
- [ ] Regulatory or operational deadline identified (if any)

### Impact Assessment
- [ ] Scope delta: adds / modifies / removes itemised
- [ ] All impacted user stories / ACs identified by ID
- [ ] Technical systems impacted listed
- [ ] Effort estimate provided (story points or days)
- [ ] Schedule impact assessed (None / Delayed by N weeks)
- [ ] Budget impact assessed
- [ ] Regression testing scope assessed

### Governance
- [ ] Change request ID assigned
- [ ] Requestor and BA owner named
- [ ] CCB submission package complete
- [ ] Stakeholder communication plan noted

---

## 8. Epic + Story Set Checklist

### Epic Level
- [ ] Epic has a clear business objective that all stories contribute to
- [ ] Acceptance criteria defined at epic level (what does "epic done" look like?)
- [ ] All key actors identified in the epic
- [ ] Scope boundaries stated (what is explicitly out of scope for this epic)

### Story Coverage
- [ ] Each story is traceable to the parent epic objective
- [ ] No story duplicates another within the epic
- [ ] Stories cover happy path, error scenarios, and admin/ops scenarios (not just user-facing)
- [ ] All stories are INVEST-valid (use User Story checklist per story)
- [ ] Stories are ordered or dependency-mapped (which must come first?)

### Gap Detection
- [ ] Integration stories exist for every external system touched
- [ ] Notification/communication stories exist for every customer-facing state change
- [ ] Analytics/instrumentation stories exist if business outcomes will be measured
- [ ] Data migration or seeding stories exist if new data model introduced

---

## 9. Common Anti-Patterns (All Artifact Types)

| Anti-pattern | Detection signal | Fix |
|---|---|---|
| **Gold plating** | Artifact describes UI/UX decisions not asked for | Defer implementation detail to design team |
| **Implied actor** | "The system" does something — which system? | Name the system: "Payment Gateway", "CBS", "Notification Service" |
| **Orphaned requirement** | No link to a business objective or epic | Add traceability tag |
| **Passive voice hiding responsibility** | "Documents will be uploaded" | "The customer uploads documents via the mobile app" |
| **Vague NFR** | "The system should be fast / secure / scalable" | Quantify: time, RPS, encryption standard |
| **Missing undo** | No rollback or cancellation flow | Add cancellation/refund/reversal scenario |
| **Over-specified solution** | AC describes UI components or DB schema | Rewrite to observable outcomes |
| **Happy-path only** | Zero error scenarios in AC set | Mandate at least 1 failure AC per story |
| **Missing actor** | No operations/admin flow for a feature | Add ops/admin stories for management, monitoring, reporting |
| **Untestable business rule** | "Appropriate fee will be applied" | Specify: fee table, formula, or reference to business rule document |
