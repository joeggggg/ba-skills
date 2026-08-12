# Reverse Engineering & Current State Analysis

## Table of Contents
1. [When to Apply](#1-when-to-apply)
2. [Input-to-Technique Mapping](#2-input-to-technique-mapping)
3. [Four-Step Process](#3-four-step-process)
4. [Current State Baseline Template](#4-baseline-template)
5. [Worked Example — NAB Offset API](#5-worked-example)
6. [Key Principles](#6-key-principles)

---

## 1. When to Apply

Reverse engineering in a BA context means working backwards from what exists — code, documents, APIs, data models — to reconstruct a reliable current-state baseline when no formal spec exists or when specs have drifted from reality.

**Trigger scenarios:**
- Onboarding to a new platform with no living documentation
- Change impact analysis requiring as-is understanding before designing to-be
- Modernization / migration initiative needing current architecture evidence
- Regulatory audit requiring proof of current system behavior
- Post-incident review needing a clear picture of what was actually running

---

## 2. Input-to-Technique Mapping

| Input Available | Technique | Output |
|---|---|---|
| Source code / repo structure | Directory analysis, entry points, dependency scan | Component map + tech stack |
| API spec (OpenAPI / Swagger / Postman) | Schema analysis, endpoint inventory | Capability list + data model |
| Running system (Postman/network) | API probing, response schema capture | Actual behavior vs. spec |
| Database schema / ERD | Entity analysis, FK mapping, enum scan | Data model + embedded business rules |
| Existing documents (BRD, SRS, Confluence) | Requirement extraction, gap flagging | Requirements baseline + gaps |
| Test suite / QA scripts | Test coverage analysis | Implicit requirements |
| Architecture diagrams | Topology analysis, layer mapping | System layer + integration map |
| Conversation logs / user interviews | Behavior reconstruction | Use case map + pain points |

---

## 3. Four-Step Process

### Step 1 — Scope & Question
Before touching any artifact, define:
- What system / component / process is under analysis?
- What question does the baseline need to answer? (e.g., "What does this API do?", "What systems does this service depend on?")
- What level of detail is needed? (executive summary / BA working doc / engineering spec)
- What artifact format is the output? (diagram / table / narrative / spec section)

### Step 2 — Structural Decomposition

**⚠️ Secrets exclusion — read before touching config files.** Config files are analyzed for their *structure* (what variables exist, what they configure) — never for their *values* when those values are live credentials. Before this step, check the target for a `.baignore` file (or create one — see template below) and treat anything it lists as out of scope. If no exclusion file exists, exclude on sight: `.env`, `.env.*`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `secrets/`, `credentials/`. Whatever is included here is going into the LLM prompt — a live API key or DB password pasted into an analysis session should be treated as an incident, not a convenience.

```
# .baignore — exclude from BA reverse-engineering analysis
.env
.env.*
*.pem
*.key
*.pfx
*.p12
*.jks
*.keystore
secrets/
config/secrets/
credentials/
**/private/**
```

**For codebases / repos:**
- Directory structure → module / service boundary map
- Entry points (routing, main files, CLI commands) → capability inventory
- `package.json` / `pom.xml` / `requirements.txt` → tech stack + version constraints
- Config files (`.env`, `application.yml`, `kong.yml`) → **variable names and structure only** (downstream URLs, feature flag names, which secrets exist) — never their live values; see exclusion note above
- README / inline docs → stated purpose vs. actual behavior (flag discrepancies)

**For APIs (OpenAPI/Swagger or live probing):**
- Endpoint inventory: `METHOD /path → purpose` for every endpoint
- Request schema + required/optional fields → implicit business rules
- Response schema + error codes → system behavior under failure
- Auth mechanism: OAuth2 / JWT / API key / mutual TLS
- Async signals: webhooks, callbacks, Kafka topics in spec

**For databases:**
- Table/collection inventory with key columns
- PK/FK relationships → entity graph
- Enum/lookup tables → business rules embedded in data
- Stored procedures / triggers → hidden business logic (highest risk)
- NULL rates, orphaned rows → data quality signals

**For documents (Confluence, Word, PDFs):**
- Extract all stated requirements (functional + non-functional)
- Identify implicit requirements embedded in examples or process descriptions
- Flag: ambiguous statements, contradictions, version date vs. code state

### Step 3 — Behavioral Mapping

Map what the system **does** (not just what it **is**).

**User-facing behavior:**
| Actor | Action | Entry Point | Data In | Data Out | Failure Mode |
|---|---|---|---|---|---|

**System-to-system behavior:**
| This system | Direction | Integration | Protocol | Data Exchanged | Sync/Async |
|---|---|---|---|---|---|

**Business rule inventory:**
| Rule ID | Rule Description | Location (code/DB/config) | Trigger | Outcome |
|---|---|---|---|---|

### Step 4 — Baseline Summary

→ See template in Section 4.

---

## 4. Baseline Template

```markdown
# Current State Baseline — [System / Process Name]
**Analysis date:** DD-MMM-YYYY  
**Analyst:** Joe  
**Scope:** [What was analyzed — repo name, API version, document set]  
**Source artifacts:** [Enumerate each input examined]

---

## 1. System Purpose
[1–2 sentences: what does this system do and for whom?]

## 2. Actors & Roles
| Actor | Role | Primary Actions |
|---|---|---|

## 3. Core Capabilities
| Capability | Description | Location (service / module / API endpoint) |
|---|---|---|

## 4. System Interfaces
| Integration | Direction (In/Out/Both) | Protocol | Data Exchanged | Sync/Async |
|---|---|---|---|---|

## 5. Data Model Summary
| Entity | Purpose | Key Attributes | Relationships |
|---|---|---|---|

## 6. Business Rules Inventory
| Rule ID | Rule Description | Location | Source Artifact |
|---|---|---|---|

## 7. Technology Stack
| Layer | Technology | Version | Notes |
|---|---|---|---|

## 8. Gaps & Risks
| Gap/Risk | Description | Impact | Recommended Action |
|---|---|---|---|

## 9. Assumptions
[Assumptions made where evidence was ambiguous — flag for stakeholder verification]
```

---

## 5. Worked Example — NAB Offset Account API

**Input:** Swagger 3.0 spec (14 endpoints) + 2 Confluence pages (process description, known issues)

**Step 1 — Scope:** Understand how offset accounts link to home loans for NAB retail banking; needed for a change impact analysis on the Multiple Offset Accounts initiative.

**Step 2 — Structural decomposition:**
- 14 endpoints grouped into 4 clusters: Link, Unlink, Balance Inquiry, Transaction History
- 3 downstream integrations identified: Core Banking System (CBS), Notification Service, Audit Service
- Discovery: balance inquiry = sync REST call; link/unlink = async (Kafka event published, CBS processes asynchronously)
- Config files reveal: 3 environment-specific CBS endpoints (SIT, UAT, PROD) with different base URLs

**Step 3 — Behavioral mapping:**
- Actors: Retail customer, NAB banker, system scheduler (automated jobs)
- Core happy path: Customer applies → CBS approves → Offset account auto-created → Link event published to Kafka → CBS consumes → Balance begins offsetting
- Business rule found in DB enum: Maximum 4 offset accounts per loan account (embedded in `max_offset_count` config table — not in Confluence)

**Step 4 — Baseline output:** Structured baseline table including the undocumented 4-account business rule flagged as a critical gap requiring stakeholder confirmation.

---

## 6. Key Principles

| Principle | Why It Matters |
|---|---|
| **Evidence over assumption** | Every claim must trace to a source artifact — no inference without citation |
| **Separate "is" from "should"** | Document current behavior; flag deviations from spec separately |
| **Surface hidden business rules** | Rules in DB enums, stored procs, and config tables are the most dangerous undocumented requirements |
| **Match depth to question** | A migration impact analysis needs less detail than a regulatory audit — don't gold-plate |
| **Flag the gaps explicitly** | A gap in your baseline is a risk to the project; surface early, assign for resolution |
| **Structure, never live secrets** | Config/credential files are analyzed for shape, not content — exclude live values per the `.baignore` pattern in §3 before analysis begins |
