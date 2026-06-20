# Delivery Planning Reference

## Table of Contents
1. [Initiative Scope Definition](#1-initiative-scope-definition)
2. [Work Breakdown Structure (WBS)](#2-work-breakdown-structure)
3. [Epic → Feature → Story → AC Decomposition](#3-decomposition)
4. [Gantt Chart Construction](#4-gantt-chart)
5. [Dependency Mapping & Sequencing](#5-dependency-mapping)
6. [Effort Estimation](#6-effort-estimation)
7. [Stakeholder List & Engagement Plan](#7-stakeholder-engagement)
8. [RAID Log](#8-raid-log)
9. [Decision Log](#9-decision-log)
10. [Worked Example — Offset Account Self-Service](#10-worked-example)

---

## 1. Initiative Scope Definition

Before any planning, establish the initiative boundary. Scope creep starts from a vague charter.

```markdown
# Initiative Scope — [Initiative Name]
**Date:** DD-MMM-YYYY  **Initiative Lead:** [Name]  **BA:** Joe

## Problem / Opportunity Statement
[1–2 sentences: what pain or opportunity is this initiative addressing?]

## Business Objectives (SMART)
| Objective | Metric | Baseline | Target | Deadline |
|---|---|---|---|---|

## Scope Boundary
| In Scope | Out of Scope |
|---|---|
| Customer self-service offset account linking | Unlinked account management (separate initiative) |
| Mobile app (iOS + Android) | Web banking (Phase 2) |
| NAB retail customers | Business banking customers |

## Delivery Model
☐ Waterfall (single delivery)  ☐ Agile (iterative releases)  ☐ Phased (multiple releases)

## High-Level Phases
| Phase | Scope | Target Date |
|---|---|---|

## Success Criteria
[How will we declare this initiative "done"? Measurable outcomes, not features]

## Assumptions
## Constraints
## Dependencies on Other Teams / Systems
```

---

## 2. Work Breakdown Structure (WBS)

Decompose the initiative into deliverables, then into work packages. WBS is deliverable-oriented, not activity-oriented.

**WBS structure:**

```
1.0 Initiative: Offset Account Self-Service
├── 1.1 Discovery & Design
│   ├── 1.1.1 Current state analysis (reverse engineering)
│   ├── 1.1.2 Solution design & architecture decision
│   ├── 1.1.3 API spec + event spec
│   └── 1.1.4 UI/UX design (Figma)
├── 1.2 Infrastructure & Foundation
│   ├── 1.2.1 Kafka topic provisioning
│   ├── 1.2.2 DB schema migration
│   └── 1.2.3 Feature flag configuration (LaunchDarkly)
├── 1.3 Backend Development
│   ├── 1.3.1 Loan Origination Service — link request endpoint
│   ├── 1.3.2 Kafka producer (link.requested event)
│   ├── 1.3.3 Link status polling endpoint
│   └── 1.3.4 CBS Kafka consumer
├── 1.4 Frontend Development
│   ├── 1.4.1 Mobile BFF — GraphQL resolver
│   ├── 1.4.2 Mobile App — Link Account UI
│   └── 1.4.3 Push notification integration
├── 1.5 Testing
│   ├── 1.5.1 Unit testing (per service, 80% coverage)
│   ├── 1.5.2 Integration testing (SIT)
│   ├── 1.5.3 UAT (with business stakeholders)
│   └── 1.5.4 Performance testing (load + soak)
└── 1.6 Release
    ├── 1.6.1 Production deployment
    ├── 1.6.2 Go-live comms
    └── 1.6.3 Hypercare (2 weeks post-launch)
```

**WBS rules:**
- Each work package should be estimatable (1 team, defined output, completable in 1–10 days)
- Each level should be 100% — the children decompose the parent completely
- Avoid activities (verbs) at high levels — describe deliverables (nouns)
- Link WBS codes to Jira Epics / Features for traceability

---

## 3. Epic → Feature → Story → AC Decomposition

### Decomposition Hierarchy

```
Initiative
└── Epic (business capability, weeks to months)
    └── Feature (functional grouping, 1–2 sprints)
        └── User Story (independently deliverable, 1 sprint)
            └── Acceptance Criteria (testable conditions, Given/When/Then)
                └── Tasks (engineering breakdown, hours)
```

### Epic Definition
```markdown
**Epic:** [Business Capability Name]
**Epic ID:** E-001
**Business Value:** [Why does this epic exist? Link to business objective]
**Target Completion:** [Sprint N / DD-MMM-YYYY]
**Features contained:**
- F-001: [Feature name]
- F-002: [Feature name]
**Epic-level AC (definition of done):**
- [ ] All features delivered and accepted in UAT
- [ ] Analytics events firing in production
- [ ] Support team trained
```

### Feature Definition
```markdown
**Feature:** [Feature Name]
**Feature ID:** F-001  **Parent Epic:** E-001
**Description:** [What business functionality does this feature deliver?]
**Acceptance (feature-level):** [High-level conditions for feature completion]
**Stories:**
- US-001: [Story title]
- US-002: [Story title]
```

### User Story + AC Template
```markdown
**Story ID:** US-001  **Feature:** F-001  **Sprint:** Sprint 3
**Story Points:** [1/2/3/5/8/13]
**Priority:** Must / Should / Could

## User Story
As a **[NAB retail customer]**,
I want to **[link one of my offset accounts to my home loan via the mobile app]**,
So that **[my offset balance reduces the interest I pay without needing to call the bank]**.

## INVEST Check
- [ ] Independent — can be built and tested without US-002
- [ ] Negotiable — UI can vary; core behaviour is fixed
- [ ] Valuable — direct customer benefit (interest savings)
- [ ] Estimable — team has enough information to point
- [ ] Small — completable in one sprint
- [ ] Testable — all AC are objectively verifiable

## Acceptance Criteria

**AC-001 — Happy path: successful link**
- **Given** I have at least one offset account not yet linked to this loan, and the loan has fewer than 4 linked accounts
- **When** I select the offset account and tap "Link Account"
- **Then** a 202 response is returned with requestId and status PROCESSING
- **And** the UI shows a "processing" state with a spinner

**AC-002 — Polling resolution**
- **Given** a link request is in PROCESSING state
- **When** the CBS processes the link (within 10 seconds)
- **Then** the status endpoint returns COMPLETED
- **And** the UI shows a success confirmation and updates the offset account list

**AC-003 — Max offset limit**
- **Given** my loan already has 4 linked offset accounts
- **When** I attempt to link a fifth
- **Then** the API returns 400 with error code VAL-003
- **And** the UI shows: "You've reached the maximum of 4 linked offset accounts."

**AC-004 — Already linked**
- **Given** an offset account is already linked to this loan
- **When** I attempt to link it again
- **Then** the API returns 409 with error code ALREADY_LINKED
- **And** the UI shows an appropriate error message

**AC-005 — CBS failure**
- **Given** a link request is submitted
- **When** CBS returns an error or times out (>30 seconds)
- **Then** the status endpoint returns FAILED with failureReason: CBS_TIMEOUT
- **And** the UI shows: "Something went wrong. Please try again or contact us."

## Non-Functional Requirements
- Link request API: p95 latency < 200ms (before Kafka publish)
- Status polling: p95 latency < 100ms
- Kafka event delivery: < 5 seconds end-to-end to CBS consumer

## Dependencies
- CBS Kafka consumer (US-003) must be deployed before E2E testing
- Kafka topic provisioned in all environments (Infra task INF-001)
```

### DoR & DoD

**Definition of Ready (before pulling into sprint):**
- [ ] Story written in agreed format (As a / I want / So that)
- [ ] At least 3 AC in Given/When/Then format
- [ ] Story pointed by the team
- [ ] Dependencies identified and resolved or tracked
- [ ] Design (Figma) approved if UI-facing
- [ ] API spec available for backend stories

**Definition of Done (before marking complete):**
- [ ] All AC pass in SIT
- [ ] Unit test coverage ≥ 80%
- [ ] PR reviewed and merged to main
- [ ] Feature flag configured (if applicable)
- [ ] Analytics events verified firing in non-prod
- [ ] No P1/P2 defects outstanding

---

## 4. Gantt Chart Construction

Use `gantt` Mermaid syntax. See `references/modeling-diagram.md` Section 6 for full syntax.

**Planning principles:**
- Start with milestones (hard dates: UAT start, prod deploy, regulatory deadline)
- Work backwards to identify sprint start dates
- Group by workstream (Discovery / Backend / Frontend / Testing / Release)
- Mark critical path items with `crit`
- Use `after taskId` for explicit dependencies

**Sprint allocation pattern (2-week sprints):**
| Sprint | Typical Focus |
|---|---|
| S1 | Foundation: infrastructure, data model, framework |
| S2 | Core feature: happy path only |
| S3 | Edge cases, error handling, integration hardening |
| S4 | Testing, performance, bug fixes |
| S5 | UAT support, final fixes |
| Release | Production deployment + hypercare |

---

## 5. Dependency Mapping & Sequencing

**Dependency types:**
| Type | Description | Example |
|---|---|---|
| **FS** (Finish-to-Start) | B cannot start until A is done | Kafka topic must be provisioned before producer can be deployed |
| **SS** (Start-to-Start) | B cannot start until A has started | Frontend and backend development can start together |
| **FF** (Finish-to-Finish) | B cannot finish until A is done | UAT cannot close until all P1 defects are fixed |
| **SF** (Start-to-Finish) | Rare; avoid in agile delivery | — |

**Dependency matrix:**

| Task | Depends On | Type | Risk if delayed |
|---|---|---|---|
| Backend: Kafka producer | Kafka topic provisioned | FS | High |
| E2E testing | CBS consumer deployed in SIT | FS | Critical |
| Mobile UI | API spec finalized | SS | Medium |
| Performance test | Happy path fully deployed | FS | Medium |

**Sequencing principles:**
- Sequence to expose integration risks early (integration tests before performance tests)
- Infrastructure dependencies (Kafka, DB, feature flags) must be provisioned in Sprint 1
- Defer purely cosmetic/UX polish to final sprints
- Plan CBS dependencies with extra buffer (legacy systems = unpredictable lead times)

---

## 6. Effort Estimation

### Estimation Techniques

| Technique | When to Use | How |
|---|---|---|
| **Planning Poker** | Sprint-level story estimation | Team assigns Fibonacci points; discuss outliers |
| **T-shirt sizing** | Early initiative sizing | XS/S/M/L/XL buckets; convert to sprints |
| **Reference story** | Calibrating new work | Compare to a known story team has delivered |
| **3-point estimate** | High-uncertainty items | (Optimistic + 4×Most Likely + Pessimistic) / 6 |

### T-Shirt to Sprint Conversion (NAB team baseline)
| Size | Story Points | Sprints (1 team) |
|---|---|---|
| XS | 1–3 | < 0.5 |
| S | 5–8 | 0.5–1 |
| M | 13–20 | 1–1.5 |
| L | 21–40 | 2–3 |
| XL | 40+ | 3+ (split!) |

### Estimation Checklist (per story)
- [ ] Dev effort included?
- [ ] Test effort included (unit + integration)?
- [ ] BA effort (spec, AC, UAT support) included?
- [ ] Infra / DevOps effort included?
- [ ] Security review included?
- [ ] Dependency wait time included (CBS API, partner teams)?
- [ ] Risk buffer included? (recommend 20% for integration-heavy work)

### Initiative-Level Estimation Summary
```markdown
| Workstream | Estimated Effort | Confidence |
|---|---|---|
| Discovery & Design | 2 weeks | High |
| Backend (LOS + CBS) | 4 sprints | Medium |
| Frontend (Mobile) | 3 sprints | Medium |
| Testing (SIT + UAT) | 2 sprints | High |
| Release & Hypercare | 1 sprint | High |
| **Total** | **~12 weeks** | **±20%** |
```

---

## 7. Stakeholder List & Engagement Plan

### Stakeholder Identification

| Stakeholder | Role | Interest | Influence | Engagement Strategy |
|---|---|---|---|---|
| Product Owner | Owns roadmap + backlog | High | High | Weekly 1:1; all decisions |
| Engineering Lead | Technical delivery | High | High | Daily standup; design reviews |
| CBS Liaison | Core banking integration | Medium | High | Fortnightly; dependency tracking |
| Operations | Post-launch support | Medium | Medium | Monthly; training + runbook |
| Compliance / Risk | Regulatory sign-off | Low | High | Milestone reviews; regulatory checklist |
| End Customers | Using the feature | High | Low | UAT panel; usability testing |
| Marketing | Comms + go-live | Low | Low | Go-live brief only |

### Engagement Plan

| Activity | Audience | Frequency | Owner | Channel |
|---|---|---|---|---|
| Sprint review | All stakeholders | Fortnightly | Scrum Master | Zoom + Confluence |
| BA sync | PO + Tech Lead | Weekly | Joe | Teams |
| Steering update | Executive sponsor | Monthly | PM | Slide deck |
| UAT kick-off | Business stakeholders | Once | BA | Workshop |
| Go-live comms | All | Once | Marketing + BA | Email + Confluence |
| Hypercare check-in | Operations + PO | Daily (2 weeks) | BA + Tech | Teams |

---

## 8. RAID Log

**RAID = Risks, Assumptions, Issues, Dependencies**

```markdown
# RAID Log — [Initiative Name]
**Last updated:** DD-MMM-YYYY  **Owner:** Joe

## Risks
| ID | Risk | Likelihood | Impact | Rating | Mitigation | Owner | Due |
|---|---|---|---|---|---|---|---|
| R-001 | CBS API unavailable in SIT environment | Medium | High | High | Confirm SIT CBS access with CBS team by Sprint 1 | CBS Liaison | DD-MMM |
| R-002 | Mobile app review delay (App Store) | Low | High | Medium | Submit 2 weeks before launch date | Mobile Lead | DD-MMM |
| R-003 | Kafka throughput insufficient for peak load | Low | Medium | Low | Load test at 10x average volume in Sprint 4 | Tech Lead | DD-MMM |

## Assumptions
| ID | Assumption | If Wrong | Owner | Validate By |
|---|---|---|---|---|
| A-001 | CBS exposes required Kafka topics in SIT | Significant delay; need alternative integration approach | CBS Liaison | Sprint 1 end |
| A-002 | Max 4 offset accounts business rule is confirmed | Re-spec data validation rules | Product Owner | DD-MMM |
| A-003 | LaunchDarkly available in all environments | Feature flag approach needs rework | DevOps | Sprint 1 |

## Issues
| ID | Issue | Description | Impact | Status | Action | Owner | Due |
|---|---|---|---|---|---|---|---|
| I-001 | CBS SIT environment down | CBS SIT unavailable since DD-MMM | Blocking E2E testing | Open | Escalate to CBS team + PM | CBS Liaison | DD-MMM |

## Dependencies
| ID | Dependency | Type | Owner | Status | Due Date | Impact if Late |
|---|---|---|---|---|---|---|
| D-001 | Kafka topic provisioning | Internal (DevOps) | DevOps Lead | Not started | Sprint 1 Day 1 | Blocks backend development |
| D-002 | CBS Kafka consumer deployment | External (CBS team) | CBS Liaison | In progress | Sprint 2 | Blocks E2E testing |
| D-003 | Figma UI designs approved | Internal (Design) | Product Designer | Draft | Sprint 1 end | Blocks frontend Sprint 2 |
```

---

## 9. Decision Log

```markdown
# Decision Log — [Initiative Name]
**Last updated:** DD-MMM-YYYY

| D-ID | Date | Decision | Rationale | Options Considered | Made By | Status |
|---|---|---|---|---|---|---|
| DEC-001 | 13-Jun-2026 | Use async Kafka for offset link (not sync REST to CBS) | CBS latency 2–8s unacceptable for mobile UX; Kafka decouples and improves resilience | Sync REST / Async Kafka / Webhook | Tech Lead + BA | Final |
| DEC-002 | 13-Jun-2026 | Polling over WebSocket for link status | WebSocket adds infra complexity not justified for <10s flow | Polling / WebSocket / Server-Sent Events | Tech Lead + PO | Final |
| DEC-003 | 15-Jun-2026 | Phase 2: push notification (not Phase 1) | Push notification requires additional infra; Phase 1 scope already ambitious | Both in Phase 1 / Phase 2 only | PO | Final |
| DEC-004 | TBD | Max 4 offset accounts limit — confirm with Product | Business rule found in DB config, not documented in spec | 4 / 5 / unlimited (with risk review) | PO + Risk | Pending |
```

---

## 10. Worked Example — Offset Account Self-Service (NAB)

**Initiative:** Enable NAB retail customers to link offset accounts to home loans via the mobile app without calling the bank.

**Decomposition summary:**
- **Epic E-001:** Offset Account Self-Service
  - **F-001:** Link Offset Account (Sprint 2–3)
    - US-001: Link request submission
    - US-002: Link status polling
    - US-003: Success confirmation UI
  - **F-002:** Error Handling & Edge Cases (Sprint 3)
    - US-004: Max limit enforcement
    - US-005: CBS failure handling
    - US-006: Already-linked prevention
  - **F-003:** Analytics & Observability (Sprint 4)
    - US-007: GA4 events
    - US-008: Adobe Analytics events
    - US-009: Splunk dashboards

**Gantt (high level):**
```mermaid
gantt
    title Offset Account Self-Service
    dateFormat YYYY-MM-DD
    section Discovery
    Current state + Solution design  :done, 2026-06-01, 10d
    API + Event specs                :done, 2026-06-11, 5d
    section Sprint 1
    Kafka infra + DB schema          :s1a, 2026-06-22, 10d
    LOS link endpoint                :s1b, 2026-06-22, 10d
    section Sprint 2
    Kafka producer + status API      :s2a, 2026-07-06, 10d
    Mobile BFF resolver              :s2b, 2026-07-06, 10d
    CBS Kafka consumer               :crit, s2c, 2026-07-06, 10d
    section Sprint 3
    Mobile UI + error handling       :s3a, 2026-07-20, 10d
    E2E integration testing (SIT)    :s3b, after s2c, 10d
    section Sprint 4
    UAT                              :s4a, 2026-08-03, 10d
    Analytics + observability        :s4b, 2026-08-03, 10d
    section Release
    Production deployment            :milestone, m1, 2026-08-17, 0d
    Hypercare                        :hc, 2026-08-17, 10d
```

**RAID highlights:**
- R-001 (Critical): CBS SIT access — validate by Sprint 1 end
- D-002 (Blocking): CBS consumer deployment — external dependency, on critical path
- DEC-001: Async Kafka chosen over sync REST — document and socialise with CBS team
