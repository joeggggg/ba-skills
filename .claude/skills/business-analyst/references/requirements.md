# Requirements Engineering Reference

## Table of Contents
1. [JTBD — Jobs to be Done](#1-jtbd)
2. [User Stories](#2-user-stories)
3. [INVEST Criteria](#3-invest)
4. [Acceptance Criteria](#4-acceptance-criteria)
5. [Full Worked Example — Banking](#5-worked-example)
6. [Requirements Traceability](#6-traceability)

---

## 1. JTBD — Jobs to be Done

**Core idea:** People don't buy products — they "hire" them to get a job done. Understanding the job reveals what to build and why.

### Job Story Format
> **When** [situation/trigger], **I want to** [motivation/need], **so I can** [expected outcome].

| Dimension | What to capture |
|---|---|
| Functional | The task the user is trying to complete |
| Emotional | How the user wants to feel |
| Social | How the user wants to be perceived |

### Applying JTBD to Requirements (Step-by-Step)

1. **Define the Core Job** — state it solution-agnostic: *"Get immediate access to my funds"* not *"get a card"*
2. **Build the Job Map** — break the job into universal steps: Define → Locate → Prepare → Confirm → Execute → Monitor → Conclude
3. **Identify Desired Outcomes** — for each step: *"Minimize time to... / Maximize confidence that..."*
4. **Find the Opportunity** — high importance + low satisfaction = highest priority
5. **Translate to Stories** — use desired outcomes and pain points to write user stories or job stories

### Banking Example
**Core Job:** "Gain immediate access to my money after card loss"
**Job Story:** *When my debit card is lost or stolen, I want to quickly get a replacement card without branch visits, so I can resume normal spending without financial disruption.*

**Opportunity:** Importance = 9/10, Satisfaction with current process = 3/10 → High priority.

---

## 2. User Stories

### Format
```
As a [specific user role],
I want to [action/feature],
So that [business value / outcome].
```

**Anti-pattern:** "As a user, I want to manage my profile." (too vague — apply INVEST to split)

**Good example:**
```
As a verified NAB home loan applicant,
I want to upload supporting documents via the mobile app,
So that I can complete my application without visiting a branch.
```

### Job Story vs. User Story
| | User Story | Job Story |
|---|---|---|
| Format | As a... I want... So that... | When... I want to... So I can... |
| Focus | Role + feature + benefit | Situation + motivation + outcome |
| Best for | Development backlog | Discovery and customer research |
| Context | Agile delivery | Product strategy and validation |

---

## 3. INVEST Criteria

Apply INVEST as a quality gate before stories enter a sprint.

| Criterion | Question to ask | Fix if "No" |
|---|---|---|
| **I**ndependent | Can this be built and delivered without requiring another specific story first? | Split dependencies, or combine if truly inseparable |
| **N**egotiable | Is this a conversation starter, not a rigid specification? | Remove implementation details, push to AC |
| **V**aluable | Does completing this story alone deliver clear value to a user or the business? | Rewrite the "so that" clause; kill stories with no clear value |
| **E**stimable | Can the team give it a size (story points, t-shirt, days)? | Break down further or run a spike to resolve unknowns |
| **S**mall | Can it be completed within one sprint? | Slice by: workflow step, user role, data type, or happy/sad path |
| **T**estable | Are there clear pass/fail acceptance criteria? | Define concrete Given/When/Then before grooming |

**Quick mental scan:**
- "Can we build this right now without anything else blocking it?" → I
- "Can we talk about *how* to build it, or is it already too prescribed?" → N
- "Will someone actually use or benefit from this piece alone?" → V
- "Can devs give it a number today?" → E
- "Could we finish this in a few days?" → S
- "How would we *prove* it's working correctly?" → T

---

## 4. Acceptance Criteria

### Given/When/Then Format
```
Given [initial context/precondition],
When [action/event occurs],
Then [expected observable outcome].
And [additional observable outcome if needed].
```

### Testability Principles
| Principle | Meaning | Bad Example | Good Example |
|---|---|---|---|
| **Specific** | No ambiguous language | "Works correctly" | "Card is dispensed within 10 seconds" |
| **Measurable** | Objective pass/fail | "Loads fast" | "Page loads in < 2 seconds on 4G" |
| **Independent** | Each AC tests one thing | Mixed conditions | Separate ACs for success, error, edge case |
| **Relevant** | Directly tied to the story | Nice-to-have checks | Only criteria that validate the story's value |
| **Verifiable** | Any QA/stakeholder can check it | "Feels intuitive" | "User completes flow in < 3 steps" |

### AC Coverage Checklist
For every story, cover at minimum:
- [ ] Happy path (primary success scenario)
- [ ] At least 1 error/failure scenario
- [ ] At least 1 boundary/edge case
- [ ] 1 non-functional requirement (performance, security, accessibility)

### Banking-Specific Non-Functional Requirements to Proactively Include
- Response time SLA (e.g., API responses < 2s for 95th percentile)
- Data privacy / PII masking
- Audit logging for regulatory compliance
- Session timeout / re-authentication
- Concurrent user load (especially for payment flows)

---

## 5. Worked Example — Banking (Kiosk Card Issuance)

**Business process:** Re-issue a Visa Debit Card at an auto bank kiosk

**JTBD Analysis:**
- Core Job: "Get immediate access to my money after card loss"
- Job Story: *When my card is lost and I need funds immediately, I want to get a replacement card on the spot, so I can make purchases without waiting for mail delivery.*
- Desired outcomes: Maximize speed, minimize steps, maximize security, minimize need for human assistance

**User Story (Happy Path — Card Dispensing):**
```
As a verified existing customer at an auto bank kiosk,
I want to receive my newly re-issued standard Visa Debit Card,
So that I can immediately begin using it for transactions.
```

**INVEST Check:** ✅ I (focuses only on dispensing, not verification) · ✅ N (delivery method negotiable) · ✅ V (card in hand = value delivered) · ✅ E (card printing API integration is estimable) · ✅ S (single focused action) · ✅ T (card dispenses or it doesn't)

**Acceptance Criteria:**
```
Scenario 1 — Successful Card Dispensing
Given the customer has passed biometric verification
And has confirmed all account and card details
When the card printing process completes
Then the physical Visa Debit Card is dispensed from the designated slot
And the card appears within 30 seconds of confirmation

Scenario 2 — Card Content Verification
Given the card has been dispensed
When the customer inspects the card
Then the card displays the correct customer name and card number
And the card design matches the selected standard type

Scenario 3 — System Feedback
Given the card has been successfully dispensed
When the customer removes the card
Then the screen displays "Card Dispensed Successfully"
And provides clear next-step instructions (e.g., "Activate via mobile app")

Scenario 4 — Receipt Issuance
Given the card has been dispensed
When the process concludes
Then the kiosk prints a receipt with last-4 digits, date/time, and service type

Scenario 5 — Printer Failure (Edge Case)
Given the card printer is offline or out of stock
When the customer initiates card issuance
Then the kiosk displays a "Service temporarily unavailable" message
And provides branch/call centre alternatives
```

**Non-Functional Requirements:**
- Card dispensing process completes within 30 seconds
- All biometric data is processed on-device (no transmission to external servers)
- Kiosk session auto-locks after 60 seconds of inactivity
- Full audit log written for every issuance transaction

---

## 6. Requirements Traceability

Maintain a traceability matrix linking: Business Need → Epic → User Story → AC → Test Case → Defect

| Business Need | Epic | Story | AC | Test ID |
|---|---|---|---|---|
| Reduce branch visits for card issues | Instant Card Issuance | Card dispensing at kiosk | SC1–SC5 above | TC-KIOSK-001 to 005 |

In Jira: use Epic links + Story links + label conventions (`[BABOK-REQ]`, `[PICC-CR-xxx]`) to maintain this chain automatically.
