# Customer Research & Journey Mapping Reference

## Table of Contents
1. [Customer Journey Mapping (CJM)](#1-customer-journey-mapping)
2. [Personas](#2-personas)
3. [CJM + Personas Together](#3-cjm-and-personas)
4. [JTBD Discovery Interviews](#4-jtbd-discovery-interviews)
5. [From CJM to Backlog](#5-from-cjm-to-backlog)
6. [Banking Worked Example](#6-banking-example)

---

## 1. Customer Journey Mapping (CJM)

**Purpose:** Gain a holistic, strategic understanding of the customer's entire experience — what they do, feel, and think at every touchpoint. Used for discovery, pain point identification, and cross-team alignment.

**When to use:** Before building a product or feature (discovery phase), when NPS drops without a clear cause, when multiple teams need alignment around the customer experience.

### Standard CJM Structure

| Component | What to capture |
|---|---|
| **Stages** | Key phases of the experience (Awareness → Consideration → Purchase → Use → Advocacy) |
| **Touchpoints** | Channel and interaction at each stage (web, app, branch, call centre, email) |
| **Customer goal** | What the customer is trying to achieve at this stage |
| **Actions** | What the customer actually does |
| **Thoughts** | What they're thinking (voiced or inferred from research) |
| **Emotions** | 😃 😐 😟 — emotional curve showing highs and lows |
| **Pain points** | Frustrations, blockers, confusion |
| **Opportunities** | Where improvement would have the highest impact |

### CJM Table Format

| Stage | Touchpoint | Customer Goal | Emotion | Pain Point | Opportunity |
|---|---|---|---|---|---|
| Awareness | Bank website | Understand loan options | 😐 Curious | Too much jargon | Plain-language explainer + eligibility calculator |
| Consideration | Loan calculator | See if they qualify | 🙂 Hopeful | Confusing inputs | Simplify inputs + show guidance text |
| Application | Online form | Submit application | 😟 Anxious | Form too long + errors unclear | Save-and-resume + inline validation + progress bar |
| Approval | Banker call / SMS | Get a decision | 😃 Relieved | Wait time + no status updates | Real-time status tracker + proactive push notifications |
| Post-settlement | Mobile app | Track repayments | 🙂 Confident | Hard to see offset impact | Clear offset dashboard + repayment projections |

### Emotion Curve
Map emotions across stages as a line chart overlay on the journey. Drops indicate pain points; peaks are moments of delight to amplify.

---

## 2. Personas

**Purpose:** Create a research-based archetype that represents a real customer segment. Personas make CJMs concrete and prevent teams from designing for "average users" (who don't exist).

**A persona includes:**
- Name, age, role (fictional but research-grounded)
- Primary goal (what they're trying to accomplish)
- Context (situation, environment, constraints)
- Pain points (what frustrates or blocks them)
- Motivations (what they care about)
- Tech comfort level
- Quote (captures their voice)

### Persona Template

```
Name: Anna, 28 — First-Time Homebuyer
Role: Marketing coordinator, Ho Chi Minh City
Goal: Get a mortgage approved quickly with minimal paperwork

Context: Just engaged, looking to buy a 2BR apartment in District 7.
Working full-time, limited time to visit branches. Primarily uses
smartphone for financial tasks.

Pain points:
- Doesn't understand banking jargon
- Frustrated by long waiting periods with no status updates
- Anxious about making the "wrong" financial decision

Motivations:
- Wants to feel financially empowered and in control
- Values speed and transparency over lowest rate

Quote: "I just want to know what I need to do, and when I'll hear back."

Tech comfort: High (uses Grab Financial, ZaloPay, MoMo daily)
```

**Avoid:**
- Personas based on assumptions rather than research
- Too many personas (3–5 is the practical limit)
- Demographic-only personas (age, gender) without behavioural insight

---

## 3. CJM + Personas Together

**Persona = WHO is experiencing the journey**
**CJM = HOW that persona experiences the product/service**

Without a persona, a CJM becomes generic and loses specificity. With a persona attached, every stage of the CJM has context: "This is what *Anna* thinks, feels, and does at this stage."

**In Agile delivery:**
- **Discovery / Sprint 0:** Personas + CJM define the problem space before any solutioning
- **Backlog Refinement:** CJM pain points → Features → User Stories; personas help validate "is this the right solution for THIS user?"
- **Sprint Planning:** Personas help prioritize stories by segment impact
- **UX Validation:** Persona-driven CJMs ensure designs align with real user goals, not internal assumptions

---

## 4. JTBD Discovery Interviews

**Purpose:** Understand the underlying job (not just surface-level feature requests) through qualitative customer research.

### Interview Principles
- Focus on their *journey* and *context*, not feature wishes
- Ask about the last time they tried to do the thing — real, specific events, not hypotheticals
- Listen for the *situation* that triggered action, the *motivation*, and the *expected outcome*

### Core Interview Questions

**Context & trigger:**
- "Tell me about the last time you tried to [open an account / apply for a loan / transfer money internationally]."
- "What made you decide to do it that day?"
- "What were you using before? What made you switch?"

**Journey:**
- "Walk me through exactly what you did, step by step."
- "What did you try first? What happened?"
- "Were there any moments where you almost gave up?"

**Desired outcomes:**
- "When you imagine this going perfectly, what does that look like?"
- "How would you know if this worked well?"
- "What would make it twice as good?"

**Pain points:**
- "What was the most frustrating part?"
- "What took longer than you expected?"
- "What did you have to do that felt unnecessary?"

**Importance + satisfaction:**
- "On a scale of 1–10, how important is [specific outcome] to you?"
- "On a scale of 1–10, how satisfied are you with how [current solution] delivers on that?"
- High importance + low satisfaction = highest priority opportunity

### Synthesizing Research

After 5–7 interviews, patterns emerge. Synthesize into:
1. **Core Jobs** — what are users fundamentally trying to accomplish?
2. **Job Map** — universal steps in completing the job
3. **Desired Outcomes** — measurable success criteria for each step
4. **Pain Points** — where the current experience fails
5. **Opportunity Scores** — Importance – Satisfaction = priority

---

## 5. From CJM to Backlog

**The translation process:**

```
CJM Pain Point → Insight → Epic → Feature → User Story → AC
```

**Example:**
- **CJM Pain Point:** "Application form is too long; users abandon at document upload step" (😟 Anxious)
- **Insight:** Users lack confidence in what documents are needed and feel the process could be shorter
- **Epic:** *Streamline Loan Application Experience*
- **Features:** Save-and-resume; document checklist upfront; pre-fill from existing customer profile; progress indicator
- **User Story:** *As a first-time loan applicant, I want to see a clear document checklist before I start the form, so I can gather everything in advance and avoid interruptions.*
- **AC:** Given I'm on the application landing page, When I click "See what you'll need", Then I see a personalised checklist based on my loan type and existing profile data. Given I close the checklist, When I return to the application, Then my progress is saved automatically.

### BA Deliverable: CJM → Backlog Translation Table

| Stage | Pain Point | Epic | Priority (MoSCoW) | Stories |
|---|---|---|---|---|
| Application | Form too long | Streamline Application | Must | Save-and-resume; progress bar |
| Application | Document upload unclear | Streamline Application | Must | Pre-upload checklist; supported format guide |
| Approval | No status updates | Proactive Comms | Should | Push notification milestones; status tracker |
| Post-settlement | Can't see offset impact | Offset Dashboard | Should | Offset balance visualisation; projection tool |

---

## 6. Banking Worked Example — First-Time Home Buyer (Anna)

**Persona:** Anna, 28, first-time homebuyer, Ho Chi Minh City
**Core Job:** "Secure a home loan I understand, without feeling overwhelmed or losing time"

**CJM:**

| Stage | Touchpoint | Anna's Goal | Emotion | Pain Point | Opportunity |
|---|---|---|---|---|---|
| Awareness | Bank website / Zalo | Learn about mortgage options | 😐 Curious | Too much jargon; no plain language | Plain-language explainer; repayment calculator |
| Consideration | Online calculator | Check if she qualifies | 🙂 Hopeful | Confusing form; unclear eligibility criteria | Simplified inputs + live eligibility indicator |
| Application | Online form | Submit application | 😟 Anxious | Form too long; errors not explained; no save | Progress bar; save-and-resume; inline help text |
| Approval | Banker call | Get a decision | 😃 Relieved | 3-day wait with no updates | Real-time status tracker; push notification milestones |
| Settlement | Branch visit | Sign documents | 😐 Overwhelmed | Too much paperwork; jargon-heavy | Digital signing; jargon glossary |
| Post-settlement | Mobile app | Track repayments | 🙂 Confident | Can't see offset impact | Offset balance dashboard; repayment projections |

**Epics extracted from CJM:**
1. Plain-language content strategy (Awareness stage)
2. Digital eligibility pre-check (Consideration stage)
3. Streamlined application UX (Application stage) ← **highest priority** (😟 Anxious)
4. Proactive approval comms (Approval stage)
5. Digital settlement workflow (Settlement stage)
6. Offset account visibility (Post-settlement stage)

**User Story (top priority):**
```
As a first-time home loan applicant,
I want to see my application progress and what's needed next,
So that I don't feel anxious about where my application is at.

AC:
Given I have submitted my application
When I log in to the app
Then I see a visual progress tracker showing: Submitted → Under Review → Assessment → Decision → Settlement
And I can see the last updated date and the estimated next milestone
And I receive a push notification whenever my status changes
```
