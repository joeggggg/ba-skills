# Agile Delivery Reference

## Table of Contents
1. [Backlog Refinement](#1-backlog-refinement)
2. [Sprint Review](#2-sprint-review)
3. [User Story Mapping](#3-user-story-mapping)
4. [Backlog Prioritization — MoSCoW & Value/Effort](#4-prioritization)
5. [Sprint Planning BA Checklist](#5-sprint-planning)
6. [Definition of Ready vs. Definition of Done](#6-dor-and-dod)

---

## 1. Backlog Refinement

**Purpose:** Ensure stories entering the sprint are clear, well-sliced, estimated, and have defined AC.

### Before the Session

| Task | Technique | Why |
|---|---|---|
| Pre-sort stories by priority | MoSCoW or Value/Effort matrix | Focus the session on what matters most |
| Pre-apply INVEST | INVEST checklist | Avoid wasting session time on stories that aren't ready |
| Prepare visual aids | Flow diagram, API contract, UI mockup, sequence diagram | Prevent misalignment from verbal-only discussion |
| Draft acceptance criteria | Given/When/Then | Starts the conversation rather than arriving cold |
| Identify dependencies | Dependency map | Surface blockers before they hit sprint planning |

**Agenda Template:**
- 5 min: Objective + ground rules
- 20 min: High-priority story refinement (story read, INVEST check, AC review, estimation)
- 15 min: Dependency mapping + spike identification
- 5 min: Recap + parking lot + action items

**Limit:** 5–7 stories maximum per session. Quality over quantity.

### During the Session

**Facilitation techniques:**
- **Active listening:** Paraphrase inputs to verify understanding: *"So you're saying the card PIN must be validated before dispensing — is that correct?"*
- **Effective questioning:**
  - *"What's the smallest slice that delivers value?"*
  - *"What could go wrong technically?"*
  - *"Is this a must-have for the MVP, or could we defer it?"*
- **2-minute rule:** Timebox debates. If unresolved in 2 minutes, park it and move on.
- **Round-robin input:** Explicitly ask quieter team members for their view to prevent dominant voices.
- **"Yes, and...":** Replace "No, because..." to keep discussions constructive.

**Spike creation:** If a story has high uncertainty (e.g., unknown API behaviour, new technology), create a spike — a time-boxed research task — instead of forcing estimation on incomplete information.

**Estimation factors to consider:**
- Dependencies on external APIs or legacy systems
- E2E and integration test effort (not just unit tests)
- Team familiarity with the technical domain
- Regulatory or compliance review time

**During-session checklist:**
- [ ] Story is read aloud — everyone has the same understanding
- [ ] INVEST applied — story is sliced appropriately
- [ ] AC reviewed — at least happy path + 1 error scenario + 1 edge case
- [ ] Dependencies identified and tagged
- [ ] NFRs captured (performance, security, compliance)
- [ ] Story estimated with consensus
- [ ] Unresolved items added to parking lot

### After the Session

- Update Jira tickets: final AC, dependencies, spikes created, team notes
- Send a concise summary to stakeholders (5 bullet points max)
- Follow up on parking lot items within 24 hours
- Quick retro (optional): "What worked? What slowed us down?" — 3-2-1 check:
  - **3** things clarified
  - **2** risks identified  
  - **1** action item for follow-up

### Pitfalls to Avoid

| Pitfall | Prevention |
|---|---|
| Unprepared stories → wasted session time | Pre-INVEST all stories before the session |
| Vague AC ("works as expected") | Every AC must have a measurable, observable outcome |
| Ignoring NFRs | Add performance/security/compliance AC to every story |
| Overloading the session | Cap at 5–7 stories; anything unprepared → defer |
| One person dominates | Round-robin technique; park any single-person monologue after 2 min |
| No follow-up on parking lot | Assign owner + due date before closing the session |

---

## 2. Sprint Review

**Purpose:** Inspect the increment, gather stakeholder feedback, adapt the product backlog.

### Pre-Session Preparation

| Role | Preparation |
|---|---|
| **Development Team** | Ensure increment is in demonstrable state; prepare concise demo script |
| **Product Owner** | Review sprint goal vs. what was completed; prepare backlog update discussion |
| **BA** | Prepare AC validation summary; note any stories with partial completion |
| **Scrum Master** | Confirm attendees, timebox, agenda; prepare facilitating questions |

### Typical Flow

| Section | Duration | Purpose |
|---|---|---|
| Welcome + Context | 5–10 min | Sprint goal recap; attendee introductions |
| Sprint Goal Review | 10 min | PO presents what was targeted; team confirms what was completed |
| **Demo of Increment** | 20–30 min | Working software only — not slides. Show features, not status. |
| Stakeholder Feedback | 15–20 min | Active Q&A; capture feedback items for backlog |
| Product Backlog Update | 10–15 min | PO presents backlog changes based on feedback; upcoming priorities |
| Timeline / Market Update | As needed | Budget, delivery date, competitive landscape updates |
| Closing + Next Steps | 5–10 min | Key decisions, action items, next sprint planning date |

### BA Role in Sprint Review

- **Validate AC:** Confirm each demo scenario matches the acceptance criteria defined in refinement
- **Capture feedback:** Structure stakeholder feedback as potential backlog items (not scope creep commitments)
- **Document gaps:** Stories that didn't meet DoD → document reason and carry forward
- **Bridge business ↔ tech:** Translate technical demo outputs into business value statements for executives

### Effective Demo Principles

- Demo the actual working product, not slides or mockups
- Walk through from the user's perspective, not the developer's
- Show the happy path first, then demonstrate one error handling scenario
- Connect each demo item back to the Sprint Goal and business value

---

## 3. User Story Mapping

**Purpose:** Visualize the complete user journey, prioritize a coherent MVP, and plan releases.

### Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                    BACKBONE (User Activities)                    │
│  [Browse Products]  [Add to Cart]  [Checkout]  [Manage Orders]  │
├────────────────────────────────────────────────────────────────  │
│ Steps (user tasks under each activity):                         │
│  Search products │ Select qty   │ View cart    │ View history   │
│  Filter results  │ Add to cart  │ Enter address│ Track delivery │
│  View product    │ Save for later│ Select payment│ Cancel order  │
├──────────────────────────────────────────────────────────────── │
│                         RELEASE 1 (MVP)                          │
│  Search products │ Add to cart  │ Enter address│                │
│  View product    │              │ Confirm order│                │
├──────────────────────────────────────────────────────────────── │
│                         RELEASE 2                                │
│  Filter results  │ Save for later│ Select payment│ View history  │
└─────────────────────────────────────────────────────────────────┘
```

### USM vs. Customer Journey Map

| Dimension | Customer Journey Map (CJM) | User Story Map (USM) |
|---|---|---|
| **Purpose** | Understand full customer experience; strategic insight | Plan product features; delivery roadmap |
| **Scope** | Broad — entire lifecycle, all channels | Specific — within one product or feature set |
| **Perspective** | Customer-centric (feelings, pain points, touchpoints) | Product-centric (activities, tasks, user stories) |
| **Audience** | Marketing, leadership, all stakeholders | Product team, BA, dev, QA |
| **Output** | Insights, opportunities, pain point map | Prioritized backlog, release plan, MVP definition |
| **Used in** | Discovery, UX research, strategy | Delivery planning, sprint prioritization |

**How they work together:** CJM identifies a pain point → USM breaks it into deliverable stories.

**Example:** CJM reveals "home loan application submission" is the highest pain point (Emotion: 😟 Anxious, Pain: form is too long and errors aren't clear) → USM creates a detailed backlog for that flow: save-and-resume, inline validation, progress indicator, pre-fill from existing profile.

### Steps to Build a USM

1. **Define the user(s)** — which persona? What's their core goal?
2. **Write the backbone** — user activities from left to right (the "walking skeleton")
3. **Add tasks** — under each activity, what specific actions does the user perform?
4. **Add user stories** — under each task, the deliverable stories
5. **Draw release lines** — group the minimum stories needed for a viable release
6. **Identify MVP** — the minimum coherent slice where a user can complete the full journey end-to-end

---

## 4. Prioritization

### MoSCoW

| Priority | Meaning | Sprint impact |
|---|---|---|
| **Must** | Non-negotiable for the release to launch | Always in scope for the target release |
| **Should** | Important but not critical for launch | Include if capacity permits; delay if needed |
| **Could** | Nice to have; low impact if omitted | Deprioritize; good candidates for future sprints |
| **Won't** | Agreed to exclude from this release | Document explicitly to manage expectations |

**Warning:** Avoid MoSCoW inflation — every stakeholder thinks everything is a "Must". Apply SMART + business value data to push back.

### Value vs. Effort Matrix

```
         HIGH VALUE
              │
   Quick Wins │ Strategic Projects
   (do first) │ (plan carefully)
              │
──────────────┼──────────────────── EFFORT →
              │
  Fill-ins    │  Time Sinks
  (low value, │  (deprioritize or
   low effort)│   eliminate)
              │
         LOW VALUE
```

- **Quick Wins:** High value, low effort → do immediately
- **Strategic Projects:** High value, high effort → plan, resource, commit
- **Fill-ins:** Low value, low effort → include if there's slack capacity
- **Time Sinks:** Low value, high effort → eliminate or defer indefinitely

---

## 5. Sprint Planning BA Checklist

Before sprint planning, confirm for every committed story:
- [ ] Story meets INVEST criteria
- [ ] AC is fully defined (Given/When/Then) including edge cases
- [ ] NFRs captured (performance, security, compliance)
- [ ] Dependencies identified and resolved or mitigated
- [ ] Design/mockups available (if UI work)
- [ ] API contracts agreed (if integration work)
- [ ] Team has agreed on a size estimate
- [ ] DoD criteria are clear and achievable within the sprint

---

## 6. Definition of Ready vs. Definition of Done

### Definition of Ready (DoR) — before a story enters a sprint
- User story written in As a / I want / So that format
- INVEST criteria met
- AC defined with Given/When/Then
- Dependencies identified
- Estimated by the team
- Design/wireframes attached (if applicable)
- Regulatory/compliance implications noted

### Definition of Done (DoD) — before a story is marked complete
- Code complete and peer-reviewed
- Unit tests written and passing
- AC verified by QA (all scenarios tested)
- No P1/P2 defects outstanding
- API documentation updated (if applicable)
- Deployed to staging environment
- PO has accepted the story
- Jira ticket updated with test evidence
