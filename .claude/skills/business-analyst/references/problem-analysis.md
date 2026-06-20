# Problem Analysis & Structuring Reference

## Table of Contents
1. [Framework Selection Guide](#1-framework-selection-guide)
2. [MECE Principle](#2-mece-principle)
3. [5 Whys](#3-5-whys)
4. [DMAIC](#4-dmaic)
5. [8D Problem Solving](#5-8d-problem-solving)
6. [SMART Goals](#6-smart-goals)
7. [BACCM Framework](#7-baccm-framework)
8. [Framework Synergies & Combinations](#8-synergies)

---

## 1. Framework Selection Guide

| Problem Type | Recommended Primary | Supporting | When to escalate |
|---|---|---|---|
| "Something went wrong once" | 5 Whys | SMART for fix goals | If root cause has systemic depth → 8D |
| Recurring quality / process failure | 8D | 5 Whys + DMAIC D1-D4 | If data-driven measurement needed → DMAIC |
| Process inefficiency with data | DMAIC | SIPOC + MECE | If multiple root causes → add 8D |
| Strategic gap / transformation | BACCM | MECE + Three Horizons | — |
| Requirements scope / analysis | MECE | INVEST + SMART | — |
| Goal setting / KPI definition | SMART | MECE | If change program → BACCM |

---

## 2. MECE Principle

**Mutually Exclusive, Collectively Exhaustive** — the foundation of all structured BA thinking.

- **Mutually Exclusive**: No overlap between categories. If an item fits two buckets, the structure is wrong.
- **Collectively Exhaustive**: Nothing is left out. Every case falls into exactly one bucket.

### Issue Tree Structure
```
Problem Statement
├── Category A (distinct, no overlap with B or C)
│   ├── Sub-issue A1
│   └── Sub-issue A2
├── Category B
│   ├── Sub-issue B1
│   └── Sub-issue B2
└── Category C
    └── Sub-issue C1
```

### Banking Application — MECE Issue Trees

**Example: "Why are home loan approval rates declining?"**
```
Approval rate decline
├── Demand-side factors
│   ├── Applicant quality (DTI ratio, credit score distribution)
│   └── Application volume (marketing, economic conditions)
├── Process-side factors
│   ├── Manual assessment bottlenecks
│   ├── Document verification delays
│   └── System downtime / errors
└── Policy-side factors
    ├── Internal credit policy tightening
    └── Regulatory / macroprudential changes
```

### MECE for Requirements Scope
Use MECE to categorize features into non-overlapping domains before writing stories:
- Authentication / Identity
- Transaction Processing
- Notifications & Communication
- Reporting & Analytics
- Integration & APIs

---

## 3. Five Whys

**Best for:** Quick root cause analysis on a single, well-defined problem. Takes 5–15 minutes.

**Process:**
1. State the problem clearly and specifically
2. Ask "Why did this happen?" → answer factually
3. Ask "Why did THAT happen?" → repeat 5 times
4. The 5th answer is typically the root cause (systemic or process-level)
5. Define a corrective action that addresses the root cause, not the symptom

### Banking Example
**Problem:** Customer received an incorrect home loan repayment amount in their statement.

| Why # | Question | Answer |
|---|---|---|
| Why 1 | Why was the amount wrong? | The repayment calculation used an outdated interest rate |
| Why 2 | Why was the rate outdated? | The rate change notification from treasury wasn't applied to the calculation engine |
| Why 3 | Why wasn't it applied? | The rate update process is manual — a batch job triggers only weekly |
| Why 4 | Why is it a weekly batch? | The system doesn't support real-time rate feeds from the treasury system |
| Why 5 | Why doesn't it support real-time feeds? | The integration was built in 2018 and predates the current API standard |

**Root Cause:** Legacy integration architecture with no real-time feed capability.
**Corrective Action:** Spike to design real-time rate integration; interim: daily batch as stopgap.

---

## 4. DMAIC

**Best for:** Data-driven process improvement. Used when you have measurable inputs/outputs and want a systematic approach.

| Phase | Key Questions | BA Activities | Outputs |
|---|---|---|---|
| **Define** | What's the problem? Who's affected? What's the goal? | SIPOC map, problem statement, project charter | Scoped problem statement, SMART goal |
| **Measure** | What does the data say? What's the current baseline? | Process metrics, data collection plan, baseline measurement | Current state metrics, baseline dashboard |
| **Analyze** | What are the root causes? | Fishbone diagram, 5 Whys, data analysis, MECE issue tree | Validated root causes, prioritized cause list |
| **Improve** | What solutions address the root causes? | Solution design, prototyping, pilot testing | Implemented improvement, test results |
| **Control** | How do we sustain the improvement? | KPI dashboard, monitoring plan, SOP updates | Control chart, updated SOPs, handover docs |

### Banking Example — Loan Approval Process
| Phase | Application |
|---|---|
| Define | "Reduce average loan approval time from 4hrs to 40min for 80% of standard applications within Q3" |
| Measure | Track stage-by-stage durations via Jira workflow; baseline = 4hrs avg, 68% > 3hrs |
| Analyze | 5 Whys reveals: manual data entry at credit check step = 47% of total time |
| Improve | Automate credit bureau API call; pre-fill from existing customer profile |
| Control | Dashboard monitoring P95 approval time weekly; SLA alert if > 60min |

---

## 5. 8D Problem Solving

**Best for:** Serious quality failures, compliance incidents, customer-impacting defects. Requires cross-functional team.

| Discipline | Name | Description | BA Role |
|---|---|---|---|
| D0 | Prepare | Assess if 8D is needed; form the team | Define scope and team |
| D1 | Team Formation | Assemble cross-functional team | Facilitate team charter |
| D2 | Problem Description | Define the problem with 5W2H | Write precise problem statement |
| D3 | Containment Action | Stop the bleeding immediately | Document interim fix, verify it works |
| D4 | Root Cause Analysis | Identify verified root cause | 5 Whys, Fishbone, data analysis |
| D5 | Corrective Actions | Choose permanent fix | Define and validate solution options |
| D6 | Implementation | Implement and verify the fix | Update requirements, test, confirm |
| D7 | Prevent Recurrence | Update SOPs, training, systems | Process documentation update |
| D8 | Closure | Recognize team; close the report | Final report, lessons learned |

### 5W2H Problem Definition (D2)
| Question | Example (AML false alert spike) |
|---|---|
| **Who** is affected? | Operations team, compliance officers, 500 false alerts/week |
| **What** is the problem? | AML system generating false positive alerts at 3x normal rate |
| **Where** does it occur? | Transaction monitoring module, specifically for SME accounts |
| **When** did it start? | Since May 15, coinciding with new rule set deployment |
| **Why** is it significant? | Regulatory obligation to investigate every alert; team is overwhelmed |
| **How** is it detected? | Daily alert volume dashboard breached threshold |
| **How many** incidents? | ~500 false alerts/week vs. baseline of 165/week |

---

## 6. SMART Goals

**Best for:** Setting measurable targets for any improvement, project, or OKR.

| Dimension | Test | Weak | Strong |
|---|---|---|---|
| **Specific** | What exactly? | "Improve customer satisfaction" | "Reduce home loan application abandonment rate" |
| **Measurable** | How will we know? | "Reduce complaints" | "Reduce from 34% to < 20%" |
| **Achievable** | Is it realistic? | "Zero abandonment rate" | "20% reduction in 2 sprints" |
| **Relevant** | Does it matter? | "Track page views" | "Drives conversion and NPS for Priority Segment" |
| **Time-bound** | By when? | "Soon" | "By 30-Jun-2026 (end of Q2)" |

**SMART Goal Template:**
> *Achieve [specific outcome] from [baseline] to [target] by [date], as measured by [metric/system].*

**Example:** *Achieve a home loan application completion rate of ≥ 80% (up from 66%) by 30-Jun-2026, as measured by the digital funnel dashboard in Amplitude.*

---

## 7. BACCM Framework

**Best for:** Planning and governing complex business analysis or transformation programs.

| Element | Focus | Key Questions |
|---|---|---|
| **B**enefits | What value will be realized? | What measurable outcomes justify this change? Who benefits and how? |
| **A**pproach | How will we get there? | What methods, phases, and governance are needed? |
| **C**apabilities | What must exist? | What people, process, and technology changes are required? |
| **C**hange | What transitions must occur? | How will people and systems move from current to future state? |
| **M**easurement | How will we know? | What KPIs confirm the benefits are being realized? |

### Banking Application — Core Banking Modernization
| Element | Example |
|---|---|
| Benefits | 40% reduction in transaction processing time; ability to support real-time payments (NPP/PayTo) |
| Approach | 3-phase migration: API layer first, then data migration, then decommission legacy |
| Capabilities | New cloud-native core (Thought Machine/Mambu), API gateway, DevOps pipeline |
| Change | 200 staff retraining; 12-month parallel-run period; customer communication plan |
| Measurement | P99 transaction latency, uptime SLA, staff adoption rate, customer NPS |

---

## 8. Framework Synergies & Combinations

### Scenario: Loan Process Bottleneck
- **DMAIC** (Define → Measure) to baseline the problem
- **5 Whys** (Analyze phase) to find root cause
- **SMART** to set the improvement target
- **INVEST** to write the implementing user stories

### Scenario: Compliance Failure (e.g., AML false alerts)
- **8D** as the primary governance structure
- **5 Whys** for D4 root cause
- **MECE** to exhaustively categorize causes (people / process / technology / policy)
- **SMART** for D5 corrective action targets

### Scenario: New Product Feature Prioritization
- **MECE** to structure feature categories (no overlap)
- **JTBD** to validate each feature addresses a real customer job
- **INVEST** to slice features into deliverable stories
- **BACCM** to confirm the initiative has justified benefits and measurable outcomes

### MECE as Foundation
Apply MECE to every analysis output regardless of the primary framework. It ensures:
- No double-counting in impact analysis
- No gaps in requirements coverage
- No overlapping root causes in 5 Whys / 8D outputs
- No redundancy in business case benefit categories
