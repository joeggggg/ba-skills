# Change Management & PICC Reference

## Table of Contents
1. [PICC — Perform Integrated Change Control](#1-picc)
2. [BA Role in PICC](#2-ba-role-in-picc)
3. [Impact Analysis Framework](#3-impact-analysis-framework)
4. [Change Request Template (CCB Package)](#4-change-request-template)
5. [Stakeholder Communication Plan](#5-stakeholder-communication)
6. [Change Impact Sizing Guide](#6-sizing-guide)

---

## 1. PICC — Perform Integrated Change Control

**Definition:** The PMBOK process for reviewing, approving, and managing all changes to the project scope, schedule, budget, and deliverables. Every change must go through PICC to prevent uncontrolled scope creep.

**Key roles:**
| Role | Responsibility |
|---|---|
| **Change Control Board (CCB)** | Reviews and approves/rejects/defers change requests |
| **Project Manager** | Owns the PICC process; facilitates the CCB |
| **Business Analyst** | Elicits, analyses, and documents the impact of every change request |
| **Stakeholders** | Submit change requests; receive decisions |

**PICC process flow:**
```
Change Request Submitted
        ↓
BA: Elicit & clarify the request
        ↓
BA: Perform Impact Analysis (scope, process, tech, timeline, budget)
        ↓
BA: Document requirements delta
        ↓
CCB: Review & decide (Approve / Reject / Defer)
        ↓
BA: Communicate decision to stakeholders
        ↓
If approved: BA updates all project artifacts
        ↓
Maintain traceability & audit trail
```

---

## 2. BA Role in PICC

### 2.1 Change Request Elicitation

The BA is the first point of contact for most change requests. Before formalizing anything, the BA must understand the underlying need — not just the surface request.

**Elicitation questions:**
- "What business problem are you trying to solve with this change?"
- "What happens if we don't make this change?"
- "When do you need this? Is there a regulatory or operational deadline driving this?"
- "Have you considered any alternative solutions?"
- "Who else is affected by this change?"

**Preliminary feasibility check:**
- Does this align with the current project scope and objectives?
- Is there a quick win that partially addresses the need without full scope change?
- Does this duplicate or conflict with existing requirements?

### 2.2 Impact Analysis (BA Core Deliverable)

See Section 3 below for the full framework.

### 2.3 Requirements Documentation Update

If the change is approved:
- Update all impacted user stories / AC
- Create new stories for new scope
- Mark deprecated stories as cancelled (not deleted — maintain the audit trail)
- Update the BRD or Functional Specification if one exists
- Update the requirements traceability matrix (RTM)
- Tag all new requirements with the change request ID (e.g., `[CR-042]`)

### 2.4 Stakeholder Communication

See Section 5 for communication plan template.

---

## 3. Impact Analysis Framework

The BA must assess impact across all dimensions before the CCB meeting. Use this as a structured checklist.

### 3.1 Scope Impact

| Question | Yes/No | Detail |
|---|---|---|
| Does this add new functionality? | | |
| Does this modify existing functionality? | | |
| Does this remove existing functionality? | | |
| Does this change any current user story or AC? | | |
| Does this create new user stories? | | |

### 3.2 Business Process Impact

| Question | Affected areas |
|---|---|
| Which existing workflows are affected? | |
| Which business rules change? | |
| Which downstream processes are impacted? | |
| Which departments or teams are affected? | |
| Does this require SOPs or training material updates? | |

### 3.3 Technical Impact

| Dimension | Impact assessment |
|---|---|
| System components affected | |
| Database / data model changes | |
| API contracts to be modified | |
| Integration touchpoints impacted | |
| Testing effort (regression scope) | |
| Infrastructure / environment changes | |
| Security / compliance implications | |

### 3.4 Project Triple Constraint

| Constraint | Impact |
|---|---|
| **Schedule** | Estimated additional sprint/days; revised delivery date |
| **Budget** | Estimated cost (dev effort + test + infra + comms) |
| **Resources** | Additional roles needed; capacity impact on current team |
| **Quality / Risk** | New risks introduced; quality concerns |

### 3.5 Stakeholder Impact

| Stakeholder Group | How they're affected | Communication needed |
|---|---|---|
| End users | | |
| Operations team | | |
| Compliance / risk | | |
| External partners / vendors | | |
| Other product squads | | |

---

## 4. Change Request Template (CCB Package)

```markdown
# Change Request — [CR-XXX]

**Date:** DD-MMM-YYYY
**Requested by:** [Name / Team]
**BA Owner:** Joe
**Status:** Pending CCB Review

---

## 1. Change Description
[Clear, jargon-free description of what is being requested and why]

## 2. Business Justification
**Problem/Opportunity:** [What is the underlying need?]
**Business impact if not actioned:** [Risk or missed opportunity]
**Regulatory / compliance driver:** [If applicable]

## 3. Scope Impact
**Adds:** [List new user stories / functionality]
**Modifies:** [List impacted existing stories with story ID]
**Removes:** [List deprecated functionality]

## 4. Technical Impact Summary
**Systems affected:** [List]
**Estimated development effort:** [Story points or days]
**Regression testing scope:** [High / Medium / Low — and rationale]
**Deployment complexity:** [Simple / Moderate / Complex]

## 5. Schedule Impact
**Estimated effort:** X sprint(s) / Y days
**Impact on current release date:** [None / Delayed by N weeks]
**Proposed delivery date:** DD-MMM-YYYY

## 6. Budget Impact
**Estimated cost:** $X (development) + $Y (testing) + $Z (other)
**Budget available:** [Yes / Requires approval]

## 7. Risk Assessment
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| | | | |

## 8. Dependencies
[Other stories, squads, systems, or external parties this change depends on]

## 9. Recommendation
☐ Approve — proceed as described
☐ Approve with conditions — [specify conditions]
☐ Defer — revisit in [next release / Q3 planning]
☐ Reject — [rationale]

## 10. CCB Decision
**Decision:** [Approved / Rejected / Deferred]
**Date:** DD-MMM-YYYY
**Decision rationale:** [Brief notes]
**Conditions:** [If any]
```

---

## 5. Stakeholder Communication Plan

### Before CCB
| Stakeholder | What to communicate | Channel | Timing |
|---|---|---|---|
| Requestor | Confirmation of CR receipt + expected CCB timeline | Email | Within 24 hours of submission |
| Product Owner | Impact summary + recommendation | 1:1 meeting | Before CCB |
| Dev Lead | Technical impact assessment for input | Slack / Jira | Before CCB |
| CCB Members | Full CR package | Email + Confluence | 48 hours before CCB |

### After CCB Decision

**If Approved:**
- Notify requestor of approval + delivery timeline
- Update Jira with new stories; link to CR
- Brief the dev team on new scope
- Update sprint plan and release notes

**If Rejected:**
- Notify requestor with clear rationale (not just "rejected")
- Offer alternatives if possible: *"While we can't deliver X in this release, we could deliver Y which partially addresses your need"*
- Document the decision and rationale in Confluence for audit trail

**If Deferred:**
- Add to backlog with CR reference tag
- Set a reminder for the next planning cycle
- Communicate expected review timeline to requestor

### Communication Principles
- Always explain the WHY behind a decision — a rejection without rationale creates frustration and distrust
- Maintain a change log visible to all stakeholders (Confluence or shared tracker)
- Never communicate scope changes to end users before the CCB decision is final

---

## 6. Change Impact Sizing Guide

Use this guide to quickly classify a change before the CCB meeting.

| Classification | Criteria | Process |
|---|---|---|
| **Minor** | < 1 sprint; no architecture change; single system; no regulatory impact | PO can approve; notify CCB retrospectively |
| **Medium** | 1–3 sprints; touches 2–3 systems; moderate regression; no contractual impact | CCB review required; standard template |
| **Major** | > 3 sprints; architecture change; regulatory review; budget impact; multiple teams | CCB + executive sponsor + legal/risk review |
| **Emergency** | Production incident fix; regulatory deadline; security vulnerability | Fast-track CCB; retroactive documentation |

**Key principle:** When in doubt, escalate to the next classification. It's far worse to under-classify a major change and have it blow up in production than to over-classify a minor change and have a 30-minute CCB conversation.
