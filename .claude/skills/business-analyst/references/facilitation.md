# Facilitation Reference

## Table of Contents
1. [Facilitation Mindset](#1-facilitation-mindset)
2. [Core Facilitation Techniques](#2-core-techniques)
3. [Workshop Design](#3-workshop-design)
4. [Scrum Ceremony Facilitation](#4-scrum-ceremonies)
5. [Stakeholder Facilitation Challenges](#5-stakeholder-challenges)
6. [Facilitation Toolkit](#6-facilitation-toolkit)

---

## 1. Facilitation Mindset

**The core belief:** The team holds the solutions — your job is to unlock them, not provide them. The moment you shift from facilitator to expert, you lose the room.

| Facilitator Role | Expert/Consultant Role |
|---|---|
| Guides the process | Provides the answer |
| Asks questions | Makes statements |
| Creates space for all voices | Advocates for their own view |
| Stays neutral on content | Has opinions on outcomes |
| Focuses on group energy | Focuses on their own clarity |

**When to switch roles:** A BA often moves between facilitator and expert. Signal the switch explicitly: *"I'm going to step out of facilitation mode for a moment and share a BA perspective on this..."* Then step back into facilitation.

---

## 2. Core Facilitation Techniques

### Active Listening
- Paraphrase inputs back: *"So you're saying the approval bottleneck is at the credit assessment stage — is that right?"*
- Confirm before moving on: *"Is there anything I missed?"*
- Note-take visibly (whiteboard/Miro) so participants feel heard

### Open-Ended Questioning
Generate discussion rather than yes/no answers:
- "What's driving this requirement from the business perspective?"
- "What would happen if we didn't solve this?"
- "What are we not seeing that could be a risk here?"
- "What's the smallest change that would deliver the most value?"
- "What could go wrong technically that we haven't discussed?"

### Timeboxing
- Set explicit time limits for every discussion segment
- Use a visible timer (Miro / phone)
- **2-minute rule:** If a debate hasn't resolved in 2 minutes, park it: *"We're going in circles on this one. Let's park it — I'll capture it and we'll resolve it async or revisit next session."*

### Note & Vote
For decisions or prioritization with 5+ options:
1. Each participant silently writes ideas on sticky notes (2–3 min)
2. All notes are read aloud and grouped by theme
3. Each participant gets 3–5 votes (dot stickers or emoji)
4. Top-voted items become the priority

**Why:** Prevents dominant voices from hijacking discussion; ensures all perspectives surface.

### Round-Robin
Force equal participation by going around the room:
- "Let's go around — I want to hear one thing from each person before we discuss."
- "Starting with [name] — what's your biggest concern about this approach?"

### "Yes, And..."
Replace "No, because..." with "Yes, and..." to keep constructive momentum:
- ❌ "No, we can't do that because the API doesn't support it."
- ✅ "Yes, that would work — and we'd also need to design an API extension. That changes the effort estimate. Worth it?"

### Parking Lot
Create a visible "parking lot" (flipchart, Miro sticky, Jira label) for:
- Topics that are important but out of scope for this session
- Questions that need async investigation
- Items that need a decision-maker not present

**Key rule:** Always come back to the parking lot before closing. Assign owner + due date to every parked item.

---

## 3. Workshop Design

### The 4-Part Workshop Structure

| Phase | Duration | Purpose | Techniques |
|---|---|---|---|
| **Open** | 10% | Set context, ground rules, energy | Icebreaker, goal statement, agenda walk |
| **Explore** | 40% | Surface information, generate ideas | Brainstorm, user story mapping, journey mapping, stakeholder interviews |
| **Converge** | 40% | Analyse, decide, prioritize | Note & Vote, MoSCoW, affinity mapping, impact/effort matrix |
| **Close** | 10% | Capture outputs, confirm actions | Summary, parking lot review, next steps, feedback |

### Pre-Workshop Checklist
- [ ] Clear objective defined: "By the end of this session, we will have [specific output]"
- [ ] Right participants confirmed (decision-makers present for decisions)
- [ ] Pre-read sent 48 hours in advance (context, agenda, any required decisions)
- [ ] Visual tools ready (Miro board, whiteboard, sticky notes)
- [ ] Timings set per section
- [ ] Note-taker assigned (not the facilitator)
- [ ] Parking lot section set up
- [ ] "How might we...?" framing prepared for problem-solving segments

### Post-Workshop Checklist
- [ ] Summary sent within 24 hours
- [ ] Action items documented with owner + due date
- [ ] Parking lot items assigned
- [ ] Decisions documented with rationale
- [ ] Outputs uploaded to Confluence or shared drive
- [ ] Next session scheduled if needed

### Discovery Workshop (BA-Specific)
**Goal:** Elicit requirements, validate assumptions, and build shared understanding for a new feature or initiative.

**Typical flow (2 hours):**
- 15 min: Context setting — why are we here, what problem are we solving?
- 20 min: As-Is process walkthrough — what happens today?
- 30 min: Pain point identification — where does the current process fail?
- 30 min: Future state visioning — what does "great" look like?
- 15 min: Prioritization — what do we tackle first?
- 10 min: Outputs + next steps

**Key technique:** Use JTBD job stories to anchor the discussion on outcomes rather than features: *"Before we talk about solutions, let's agree on the job the user is trying to get done."*

---

## 4. Scrum Ceremony Facilitation

### Sprint Planning
**BA role:** Ensure stories entering the sprint meet DoR; bridge business context for the dev team.

| Phase | Duration | BA Activity |
|---|---|---|
| What: Sprint Goal setting | 30 min | Confirm sprint goal aligns with product roadmap and business priority |
| What: Story selection | 30 min | Clarify any AC questions; flag dependencies the team hasn't seen |
| How: Estimation | 60 min | Provide business context when estimation questions arise |
| How: Task breakdown | 30 min | Available for clarification; stay out of technical decomposition |

**Facilitation tip:** If stories are pulled in that haven't passed DoR, stop the session: *"This story hasn't gone through refinement — it doesn't have clear AC. We should defer it rather than pull it in with undefined scope."*

### Backlog Refinement
See `references/agile-delivery.md` for the full playbook.

### Sprint Review
See `references/agile-delivery.md` for the full flow.

**Facilitation tip:** Keep the demo product-focused, not process-focused. If the team starts presenting slides about what they worked on rather than showing working software, redirect: *"Can we switch to the actual product? Stakeholders need to see it in action to give useful feedback."*

### Sprint Retrospective (BA Observer Role)
The Scrum Master typically facilitates the retro, but a BA can add value:
- Bring in external feedback: *"The stakeholders mentioned X in the sprint review — is that something we want to address?"*
- Connect process improvements to BA artifacts: *"We had 3 stories with vague AC this sprint. Could we tighten up our refinement process?"*
- Track retro action items and verify they're reflected in next sprint's working agreements

---

## 5. Stakeholder Facilitation Challenges

### The Dominant Voice
**Symptom:** One person answers every question, others disengage.
**Response:**
- Round-robin: "Before we discuss, I want to hear from everyone once."
- Direct quiet participants: "Alex, we haven't heard from you on this — what's your take?"
- Thank and redirect: "That's useful context — let's hear another perspective before we converge."

### The Scope Creeper
**Symptom:** New requirements keep emerging mid-session, threatening to derail the agenda.
**Response:**
- Parking lot: "That's a great point — let me capture it in the parking lot. It's out of scope for today, but let's make sure it's reviewed in the next planning cycle."
- Hard boundary: "We agreed today's scope is X. This is related to Y, which we can raise as a new change request."

### The Absent Decision-Maker
**Symptom:** The session reaches a key decision point but the right authority isn't in the room.
**Response:**
- Don't force a decision: "We need [name/role] to confirm this. Let's mark this as a pending decision and schedule a follow-up."
- Document the options clearly with pros/cons so the decision-maker can decide asynchronously.

### The Technical Rabbit Hole
**Symptom:** Developers go deep on implementation detail when the session goal is requirements clarity.
**Response:**
- Redirect: "This is really useful technical context — can we capture it as a note in the story and stay at the requirement level for now?"
- Create a spike: "If this technical uncertainty blocks estimation, let's create a spike for the next sprint."

### Conflict Between Stakeholders
**Symptom:** Two stakeholders have opposing views on what the requirement should be.
**Response:**
- Separate positions from interests: "You both want X — you disagree on *how*. What outcome are each of you trying to achieve?"
- Refer to higher-level goals: "Our sprint goal is Y. Which option best serves that goal?"
- Defer if needed: "I don't think we'll resolve this today — can we schedule a decision session with the Product Owner?"

---

## 6. Facilitation Toolkit

### Digital Tools
| Tool | Best for |
|---|---|
| **Miro** | Online whiteboarding; USM; affinity mapping; retrospectives |
| **Figma FigJam** | Collaborative design exploration; brainstorming |
| **Jira** | Story management; backlog visualization; sprint boards |
| **Confluence** | Workshop notes; decision logs; process documentation |
| **Mentimeter** | Anonymous polls; live voting; icebreakers |
| **Mermaid** | Flowcharts and sequence diagrams in Markdown |

### Physical Techniques (In-Person)
| Technique | When to use |
|---|---|
| **Sticky note clustering** | Affinity mapping; grouping pain points or ideas |
| **Dot voting** | Prioritization with large groups |
| **Impact/Effort matrix** | Backlog prioritization on a whiteboard |
| **Walk-the-wall** | Extended user story map review |
| **Silent brainstorm** | Generate ideas before discussion (prevents anchoring) |

### Facilitation Phrases
- Opening: *"Today we'll achieve X. We're not here to solve everything — just to [specific outcome]. I'll keep us on track."*
- Redirecting: *"That's important — let me park it so we don't lose it. Back to [topic]..."*
- Converging: *"We have 5 options on the wall. Let's vote to see where the group's energy is."*
- Closing: *"Before we finish — everyone takes one sticky note and writes one thing they're taking away from today."*
- Feedback: *"On a scale of 1–5, how useful was this session? One word that describes your experience today?"*
