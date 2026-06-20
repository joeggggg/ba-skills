# Requirements Traceability Matrix — Reference Guide

## Table of Contents
1. [Why Traceability Matters in Banking](#1-why-traceability)
2. [RTM Layer Definitions](#2-layer-definitions)
3. [Building the RTM from Scratch](#3-build-from-scratch)
4. [Extending an Existing Matrix](#4-extend)
5. [Gap Analysis Technique](#5-gap-analysis)
6. [Worked Example — NAB Digital Home Loans](#6-worked-example)
7. [Jira Implementation Guide](#7-jira)
8. [RTM Quality Checklist](#8-quality-checklist)

---

## 1. Why Traceability Matters in Banking

In regulated banking environments, requirements traceability is not optional — it is a compliance and audit control:

- **Regulatory audit:** APRA CPS 234, ASIC RG 255, and AML/CTF compliance all require evidence that regulatory requirements are implemented and tested
- **Change impact:** When a business rule changes, traceability identifies every story, AC, and test that needs updating — preventing silent regressions
- **Sign-off governance:** Release management and UAT sign-off require confirmation that all stated business objectives have test evidence
- **Defect root cause:** A defect traceable to a missing or ambiguous AC surfaces a process gap, not just a development mistake

---

## 2. RTM Layer Definitions

| Layer | ID prefix | Definition | Owner |
|---|---|---|---|
| **Business Objective** | OBJ-xxx | High-level outcome the initiative must achieve — measurable and time-bound | Product Manager / Sponsor |
| **Business Capability** | CAP-xxx | What the system must be able to do to enable the objective | Business Analyst |
| **Epic** | EP-xxx | A body of work delivering one or more capabilities — sized for a release or quarter | Product Owner |
| **User Story** | US-xxx | A deliverable unit of value traceable to a capability | Business Analyst / PO |
| **Business Rule** | BR-xxx | A constraint, policy, or calculation rule that governs system behaviour | Business Analyst |
| **Acceptance Criterion** | AC-xxx | A testable condition that defines story completion | Business Analyst / QA |
| **Test Case** | TC-xxx | A specific test execution with inputs, steps, and expected result | QA Engineer |
| **Defect** | DEF-xxx | A test failure linked to a specific AC and story | QA Engineer |

### Layer Relationships
- One OBJ → one or more CAPs
- One CAP → one or more Epics
- One Epic → one or more Stories
- One Story → one or more Business Rules
- One Story → one or more ACs
- One AC → one or more Test Cases
- One Test Case → zero or more Defects

---

## 3. Building the RTM from Scratch

### Step 1 — Establish Business Objectives

Extract objectives from: project charter, initiative brief, OKRs, or the "so that" clauses of epics. Format each as:
```
OBJ-001: [Reduce | Increase | Enable | Ensure] [measurable outcome] by [date or release]
```
Example: `OBJ-001: Reduce branch dependency for home loan applicants by 40% in FY26`

**Minimum objective set for any initiative:**
- At least 1 business outcome objective
- At least 1 regulatory or compliance objective (banking context)
- At least 1 operational efficiency or SLA objective

### Step 2 — Map Capabilities

For each objective, ask: "What must the system be capable of doing to achieve this?"
One capability per answer. Use noun-verb format:
```
CAP-001: Self-service document upload
CAP-002: Real-time identity verification
```

### Step 3 — Link Epics to Capabilities

Map existing epics to capabilities. If an epic doesn't link to a capability, it either needs a new capability defined or it's out of scope.

### Step 4 — Link Stories to Epics (and verify traceability to OBJ)

For each story: trace upward to confirm it serves at least one objective. A story that doesn't serve any objective is a candidate for descoping.

### Step 5 — Extract Business Rules

Read each story's ACs and description. Any "always", "must", "only when", "never", or conditional logic is a business rule. Extract it:
```
BR-001: A card can only be issued after biometric verification succeeds with match rate > 99.5%
BR-002: Card issuance is blocked if the account has a freeze flag
```

### Step 6 — Map ACs to Stories and Business Rules

Each Given/When/Then scenario should map to one or more business rules. If an AC doesn't correspond to any business rule, the rule is implied and should be made explicit.

### Step 7 — Link Test Cases

Once QA creates test cases, link TC-xxx to AC-xxx. The RTM is complete only when every AC has at least one test case.

---

## 4. Extending an Existing Matrix

When Joe provides an existing RTM and new items (new stories, change request additions, or test cases):

1. Identify which layer the new items belong to
2. Trace upward — confirm new stories link to existing OBJs/CAPs or flag if new objective needed
3. Trace downward — add placeholder TC-xxx for ACs that now need testing
4. Update Coverage Summary with new totals
5. Flag any pre-existing gaps that the new items reveal (e.g., a new story exposes a missing BR that was always there)

---

## 5. Gap Analysis Technique

### Coverage Heatmap Model

For each objective, score coverage across layers:

| OBJ | Stories | Business Rules | ACs | Test Cases | Defects | Health |
|---|---|---|---|---|---|---|
| OBJ-001 | 5 | 8 | 22 | 18 | 2 | ⚠️ 4 ACs untested |
| OBJ-002 | 2 | 3 | 6 | 0 | 0 | ❌ No test coverage |
| OBJ-003 | 0 | 0 | 0 | 0 | 0 | ❌ No stories mapped |

### Gap Categories

| Gap type | Definition | Severity |
|---|---|---|
| **Orphan story** | Story with no OBJ/CAP link | 🔴 Critical — block sprint planning |
| **Uncovered objective** | OBJ with no stories | 🔴 Critical — scope gap |
| **Untested AC** | AC with no TC | 🟡 Major — block release sign-off |
| **Implicit business rule** | Logic in AC not extracted to BR | 🟡 Major — audit risk |
| **Defect without closure** | DEF linked to AC with no resolution | 🟡 Major — regression risk |
| **Missing NFR trace** | No performance/security/compliance AC | 🟢 Minor but banking-critical |

### Regulatory Gap Priority

In a banking context, any gap at the OBJ or CAP layer for regulatory objectives (AML, KYC, PCI, privacy) is automatically **Critical** regardless of story count, because missing test evidence = audit finding.

---

## 6. Worked Example — NAB Digital Home Loans (DA Form Feature)

### Business Objectives
```
OBJ-001: Enable applicants to complete the DA Form digitally without branch visits (FY25 Q2)
OBJ-002: Comply with NCCP Act obligations for loan disclosure at application stage
OBJ-003: Reduce DA Form processing time from 3 days to same-day (FY25 Q2)
```

### Partial RTM

| OBJ | CAP | Epic | Story | BR | AC | TC | Status |
|---|---|---|---|---|---|---|---|
| OBJ-001 | CAP-001: Digital form completion | EP-001: DA Form digitisation | US-001: Customer completes DA Form online | BR-001: All mandatory fields required before submission | AC-001-SC1 (happy path) | TC-DA-001 | ✅ |
| OBJ-001 | CAP-001 | EP-001 | US-001 | BR-002: Form auto-saves every 30 seconds | AC-001-SC2 (auto-save) | TC-DA-002 | ✅ |
| OBJ-001 | CAP-001 | EP-001 | US-002: Resume incomplete form | BR-003: Draft retained for 30 days | AC-002-SC1 | TC-DA-003 | ✅ |
| OBJ-002 | CAP-002: Disclosure delivery | EP-001 | US-003: Customer receives NCCP disclosure at submission | BR-004: Disclosure sent within 10 minutes of submission | AC-003-SC1 | — | ❌ No TC |
| OBJ-003 | CAP-003: Processor workflow | EP-002: Back-office intake | US-004: Processor receives completed form in queue | BR-005: Intake queue sorted by submission time | AC-004-SC1 | TC-DA-005 | ✅ |
| OBJ-003 | CAP-003 | EP-002 | US-005: Processor approves/rejects intake | BR-006: Rejection must include reason code | — | — | ❌ No AC or TC |

### Gap Report (from above)
- **OBJ-002** (regulatory): US-003 has AC but no test case → 🔴 Critical — blocks release
- **US-005**: No AC defined → 🔴 Critical — story cannot be tested or accepted
- **OBJ-003 coverage**: 1 of 2 stories has gaps → ⚠️ SLA objective partially at risk

---

## 7. Jira Implementation Guide

### Field Mapping

| RTM Layer | Jira artefact | Implementation |
|---|---|---|
| OBJ | Epic `[OBJ-xxx]` label | Add to epic description heading |
| CAP | Epic label | `label: CAP-xxx` |
| BR | Story label | `label: BR-xxx` in story labels field |
| AC | Story acceptance criteria field | Header format: `AC-xxx-SC1: Given...` |
| TC | Jira Test (Zephyr or Xray) | Link via "tested by" relationship |
| Defect | Bug issue type | Link via "relates to" + `label: AC-xxx` |
| Regulatory source | Story label | `[APRA]` `[NCCP]` `[AML]` `[PCI]` `[APP]` |
| Change request origin | Story label | `[CR-xxx]` |

### Jira JQL for Gap Detection

```
# Stories with no epic link (orphan stories)
project = HOMELOAN AND issuetype = Story AND "Epic Link" is EMPTY

# Stories with no test case linked
project = HOMELOAN AND issuetype = Story AND issueFunction not in linkedIssuesOf("issuetype = Test")

# Regulatory stories with no test coverage
project = HOMELOAN AND issuetype = Story AND labels in (APRA, NCCP, AML, PCI) AND issueFunction not in linkedIssuesOf("issuetype = Test")
```

---

## 8. RTM Quality Checklist

Before submitting the RTM for release sign-off:

- [ ] Every OBJ has at least 2 stories mapped
- [ ] Every regulatory OBJ has test cases with pass/fail evidence
- [ ] No orphan stories (all stories link to an OBJ)
- [ ] Every AC has a corresponding TC (or explicit deferral with owner + date)
- [ ] All open defects are linked to an AC and have a resolution target
- [ ] Business rules are explicitly stated (not implied from AC wording)
- [ ] RTM version and date is recorded at top of document
- [ ] Change request additions are tagged with `[CR-xxx]` throughout
