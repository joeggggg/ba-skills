# BA Claude Setup

A Claude Code skill library and configuration for Business Analysts working in digital product delivery, API integration, and regulated industries (banking/fintech by default — adaptable to any domain).

## What's Inside

### Skills

| Skill | Invocation | Purpose |
|---|---|---|
| `business-analyst` | Auto-triggered | 14-mode BA hub covering the full BA workstream |
| `ba:ba-review` | Manual or auto | Structured artifact quality gate |
| `ba:traceability-matrix` | Manual | RTM builder and coverage gap analysis |
| `ba:banking-controls-check` | Manual | 7-lens regulatory/risk controls review |
| `ba:system-reverse-engineering` | Manual or auto | Onboarding-scale As-Is discovery from scattered docs/code/transcripts |
| `ba:solution-design-standardizer` | Manual or auto | Deliverable governance — 3-tier SDD/RCA/Gap Analysis framework + doc-architecture reorg |

#### `business-analyst` — 14 modes

The catch-all skill. Auto-triggers on any BA task. Routes to a reference file only when relevant, keeping context lean.

| Mode | Triggers on |
|---|---|
| Requirements Engineering | User stories, INVEST, JTBD, acceptance criteria |
| Problem Structuring | Root cause, 5 Whys, 8D, DMAIC, MECE issue tree |
| Framework Advisor | "Which framework should I use", framework comparison |
| Agile Delivery | Backlog refinement, sprint review, MoSCoW, story mapping |
| Customer Research | CJM, persona, JTBD discovery, empathy map |
| Change Impact Analysis | PICC, change request, CCB submission |
| Facilitation Design | Workshop design, Scrum ceremonies, conflict resolution |
| Strategic Analysis | Business case, McKinsey frameworks, Three Horizons |
| Reverse Engineering | As-is analysis from code/docs/API/DB schema |
| System Design | Architecture proposals, integration patterns, banking layer model |
| Modeling & Diagrams | Mermaid flowchart, sequence, ERD, state, Gantt, mindmap |
| Specs Design | BRD, SRS, FRS, API spec, Kafka event spec, data dictionary |
| Delivery Planning | WBS, Gantt, RAID log, epic decomposition, stakeholder engagement |
| Credit Risk & Lending Domain | Credit scoring/scorecards, anti-fraud, credit bureau/eKYC integration, external data enrichment, consumer loan journey |

#### `ba:ba-review` — Artifact Quality Gate

Reviews any BA artifact for: ambiguity, gaps, contradictions, missing actors, untestable criteria, and weak decisions.

**Artifact types covered:** user story, acceptance criteria set, BRD/FRD/SRS section, API spec, process flow, change request, epic + story set.

**Output:** findings table (🔴 Critical / 🟡 Major / 🟢 Minor) + sprint readiness verdict.

#### `ba:traceability-matrix` — RTM Builder

Builds and gap-analyses a Requirements Traceability Matrix across 7 layers:

```
Business Objective → Capability → Epic → Story → Business Rule → AC → Test Case
```

**Modes:** Build from scratch · Extend existing matrix · Gap analysis · Verify

**Output:** RTM table + coverage heatmap + gap report + Jira JQL for automated gap detection.

#### `business-analyst` — System Design mode now covers RabbitMQ, SOAP, Camunda/Zeebe

`references/system-design.md` includes integration patterns beyond REST/GraphQL/Kafka:

| Pattern | When |
|---|---|
| RabbitMQ | Task-queue distribution to a single competing consumer, not broadcast events |
| SOAP | Legacy core-banking / bureau contracts — wrapped behind an anti-corruption adapter |
| Camunda / Zeebe | Orchestrated, auditable multi-step workflows with human tasks (loan decisioning, KYC/onboarding) — includes a Kafka-choreography-vs-Camunda-orchestration decision table |

`references/modeling-diagram.md` includes a Mermaid-based BPMN approximation convention for documenting Camunda/Zeebe processes in BA working docs (explicitly labeled as an approximation, linking to the real `.bpmn` file).

#### `ba:banking-controls-check` — Banking Controls Reviewer

Applies 7 control lenses to any feature, spec, or change request:

| Lens | What it checks |
|---|---|
| KYC / AML / CTF | Identity verification, sanctions screening, suspicious activity |
| Auditability | Audit logs, correlation IDs, regulatory reporting |
| Segregation of Duties | Dual controls, no single-actor risk |
| Payment Rail Controls | Idempotency, duplicate prevention, limit enforcement, rail-specific rules |
| Customer Communication | Disclosure obligations, decision notifications, ePayments Code |
| Data Privacy & Security | PII handling, APPs/GDPR/PDPA, PCI-DSS, encryption |
| Fraud & Operational Risk | Velocity controls, anomaly detection, override audit, fallback |

**Output:** findings table + showstopper list + escalation recommendations.

#### `ba:system-reverse-engineering` — Onboarding-Scale As-Is Discovery

For inheriting a system with little to no existing documentation — the scenario `business-analyst` Mode 9 doesn't cover at full depth. Runs a D0-D6 discovery sweep (source inventory & staleness → landscape mapping → capability sweep → interface register → data/entity lifecycle → rule engine sweep → contradiction/defect sweep) across scattered inputs: unorganized wiki pages, KT transcripts, the codebase, and historic design docs.

**Output:** an As-Is Architecture Primer (component topology, interface register, ERD/state diagrams, contradiction log, prioritized SME question bank) — plus a condensed 1-page Leadership Readout for sharing progress upward. Hands off to `ba:solution-design-standardizer` once a module's current state is stable, so downstream SDDs reference the Primer instead of re-discovering current state.

#### `ba:solution-design-standardizer` — Deliverable Governance & Standardization

For teams with no existing standard for requirement/design deliverables. Establishes a 3-tier change-packaging framework (Small/Medium/Large, each with its own required deliverable set and timebox) and provides full templates: RCA, Current-vs-To-Be state, 4-dimension MECE Gap Analysis, Solution Design Document, single-source Data Dictionary, contract-first API/Event spec, User Stories + INVEST AC, and a Pre-Deployment Impact Checklist. Includes a wiki/repository documentation-architecture blueprint and a quality review gate — designed to make the next new-hire wave's ramp-up faster, not just to produce one document.

### `business-analyst` — Credit Risk & Lending Domain mode

Domain fluency for consumer lending decisioning — not a delivery technique on its own, use it alongside Requirements Engineering, System Design, and Specs Design modes.

**Covers:** consumer loan journey map, application vs. behavioral scorecards, score-band → risk-grade → policy-action mapping, fraud typologies (identity/synthetic/first-party/document/bust-out fraud), fraud + credit score decision matrix, external data sources (credit bureau incl. Vietnam CIC, open banking, eKYC, alternative data) with a data mapping/lineage table template, and a credit-policy business-rule inventory pattern.

**Pairs with:** `ba:banking-controls-check` for the regulatory lens (KYC/AML/CTF, data privacy) rather than duplicating it.

### Commands

| Command | Invocation | Purpose |
|---|---|---|
| `/explain` | `/explain <topic>` | Structured explanation: Quick Overview → Main Content → Knowledge Reinforcement |

---

## Installation

### Option A — Project-level (recommended for team use)

Copy `.claude/` into your project root:

```
your-project/
├── CLAUDE.md           ← copy and customize from this repo
└── .claude/
    ├── skills/         ← copy this entire directory
    └── commands/       ← copy this entire directory
```

Skills activate automatically when Claude Code opens the project.

### Option B — User-level (available in every project)

Copy `.claude/` to your Claude Code user directory:

**Mac/Linux:**
```bash
cp -r .claude/skills/* ~/.claude/skills/
cp -r .claude/commands/* ~/.claude/commands/
```

**Windows (PowerShell):**
```powershell
Copy-Item -Recurse -Force ".claude\skills\*" "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse -Force ".claude\commands\*" "$env:USERPROFILE\.claude\commands\"
```

User-level skills persist across all projects and sessions.

---

## Configuration

1. Copy `CLAUDE.md` to your project root (or `~/.claude/CLAUDE.md` for user-level)
2. Open it and fill in the `[CUSTOMIZE]` fields:
   - Your name
   - Your domain (e.g., "digital banking, APAC" → "healthcare SaaS, US")
   - Your certifications and career goal
3. Adjust the `Context bias` row if your domain is not APAC banking

---

## Quick Reference

### Invocation

```
# Auto-triggered (describe the task naturally):
"Write me a user story for the payment feature"
"Review this acceptance criteria"
"Build a traceability matrix for this epic"

# Explicit invocation via Skill tool:
/ba:ba-review
/ba:traceability-matrix
/ba:banking-controls-check
/ba:system-reverse-engineering
/ba:solution-design-standardizer
/business-analyst
/explain <topic>
```

### When to use which skill

| Situation | Skill |
|---|---|
| Writing or reviewing any BA artifact | `business-analyst` (auto) |
| Checking a draft story/spec/AC before sprint | `ba:ba-review` |
| Mapping requirements to test evidence | `ba:traceability-matrix` |
| New feature needs compliance/risk check | `ba:banking-controls-check` |
| Inheriting an undocumented system, full module/domain | `ba:system-reverse-engineering` |
| No standard exists for SDD/spec deliverables on your team | `ba:solution-design-standardizer` |
| Learning a new framework or concept | `/explain` |

---

## Customizing for Your Domain

The skills default to **digital banking, APAC**. To adapt:

1. **`CLAUDE.md`** — change the domain, context bias, and examples to your industry
2. **`business-analyst/SKILL.md`** — update the BA Context table (domain, toolset)
3. **`ba/banking-controls-check/references/banking-controls.md`** — swap regulatory references for your jurisdiction (e.g., HIPAA for US healthcare, GDPR for EU, MAS for Singapore)

The `business-analyst` skill's 13 modes and the `ba:ba-review` checklists are industry-agnostic and require no changes for non-banking domains.

---

## File Structure

```
ba-claude-setup/
├── CLAUDE.md                              # BA persona — copy & customize
├── .claude/
│   ├── commands/
│   │   └── explain.md                     # /explain command
│   └── skills/
│       ├── business-analyst/              # /business-analyst (14-mode hub)
│       │   ├── SKILL.md
│       │   └── references/               # 13 technique reference files
│       │       ├── requirements.md
│       │       ├── problem-analysis.md
│       │       ├── strategic.md
│       │       ├── agile-delivery.md
│       │       ├── customer-research.md
│       │       ├── change-management.md
│       │       ├── facilitation.md
│       │       ├── reverse-engineering.md
│       │       ├── system-design.md
│       │       ├── modeling-diagram.md
│       │       ├── specs-design.md
│       │       ├── delivery.md
│       │       └── credit-risk-domain.md
│       └── ba/                            # Focused BA skills (ba: namespace)
│           ├── ba-review/                 # ba:ba-review
│           │   ├── SKILL.md
│           │   └── references/review-checklist.md
│           ├── traceability-matrix/       # ba:traceability-matrix
│           │   ├── SKILL.md
│           │   └── references/rtm-guide.md
│           ├── banking-controls-check/    # ba:banking-controls-check
│           │   ├── SKILL.md
│           │   └── references/banking-controls.md
│           ├── system-reverse-engineering/    # ba:system-reverse-engineering
│           │   └── SKILL.md
│           └── solution-design-standardizer/  # ba:solution-design-standardizer
│               └── SKILL.md
```

---

## Skill Architecture Notes

The skill library follows a 3-layer pattern:

- **`SKILL.md`** — lean entry point: routing logic, output format, behavioral rules. Loaded when the skill fires.
- **`references/*.md`** — deep technique content loaded on demand by each mode. Not in context unless needed.
- **`CLAUDE.md`** — stable project context: domain, actors, naming conventions, career goal. Always in context.

This means the full `business-analyst` library (13 modes × 12 reference files) only loads one reference file per session, keeping context lean while maintaining depth.

---

## Related

- [BABOK v3](https://www.iiba.org/career-resources/a-business-analysis-body-of-knowledge/) — foundational framework for the requirements and facilitation skills
- [Claude Code Skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills) — how skills work
- [Anthropic skills repository](https://github.com/anthropics/anthropic-skills) — reference implementation for skill structure
