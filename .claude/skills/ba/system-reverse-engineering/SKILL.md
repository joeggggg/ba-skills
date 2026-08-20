---
name: system-reverse-engineering
description: Reverse-engineer As-Is software architecture, component topology, integration flows, entity relationships, and domain concepts from scattered inputs (unorganized Confluence pages, meeting transcripts, codebases, API contracts, DB DDLs). Generates Mermaid.js diagrams, interface registers, component maps, and prioritized SME question banks. Use when analyzing undocumented or legacy systems, mapping core lending/banking modules, or converting raw discovery inputs into structured architectural specs.
---

# System Reverse-Engineering & Architecture Reconstruction

> **Purpose**: A disciplined, layer-by-layer methodology to discover, reconstruct, and visualize As-Is software architecture, domain concepts, integration flows, and entity models from fragmented, unorganized, or legacy documentation sources.

---

## 1. Core Principles

1. **Layer-by-Layer Across All Modules First (Shallow) → Deepen per Tier-1 Module**. Do not get trapped deep inside one module before the overall landscape is mapped.
2. **Disk & Code Beat Prose**. Architecture diagrams rot faster than systems change. Trace one real live application, API payload, schema, or log before trusting an unverified diagram.
3. **Contradictions Go to the Log, Never Silently Resolved**. Conflicting statements between Confluence, codebases, and meeting transcripts must be logged explicitly — never resolved by guessing.
4. **Distinguish Facts from Inferences**. Surfaced assumptions must be explicitly flagged with `agent_inferred: true` and surfaced in the SME Question Bank.
5. **Diagram-First Visualization**. Process flows, integration topologies, sequence interactions, and domain entity relationships must be rendered as clean Mermaid.js diagrams.

---

## 2. Layer-by-Layer Discovery Sweep (D1–D6 Methodology)

Execute discovery in systematic stages, converting raw inputs into structured evidence:

```mermaid
flowchart TD
    S0["Stage 0: Source Inventory & Staleness Check"] --> S1["Stage 1: Spine Pages & Landscape Mapping"]
    S1 --> S2["Stage 2: D1 Capability Sweep (All Modules, Shallow)"]
    S2 --> S3["Stage 3: D4 Interface Register Sweep (Sync & Async)"]
    S3 --> S4["Stage 4: D2 Data Entity & State Lifecycle Sweep"]
    S4 --> S5["Stage 5: D3 Rule Engine & Config Sweep"]
    S5 --> S6["Stage 6: D6 Defect, Workaround & Contradiction Sweep"]
    S6 --> OUT["Structured As-Is Architecture Primer & Visual Specs"]
```

### Stage 0 — Source Inventory & Staleness Check
- Inventory all available sources: Confluence space tree, page updated dates, Git repositories, API gateway specs (Swagger/OXM schemas), DB DDLs, historic Solution Design Documents / RFCs / architecture decision records, Jira tickets, and raw meeting/KT transcripts.
- Flag document staleness: 🟢 Current (<6 months), 🟡 Aging (6–12 months), 🔴 Stale (>12 months). A historic SDD describes intent-at-design-time, not current behavior — always rank it below live code/schema/payload evidence per Principle 2.

### Stage 1 — Spine Pages & Landscape Mapping
- Identify core landing pages, admin menus, domain overviews, and service catalogues.
- Extract the true system module names, environment topology (Dev, UAT, Prod), and top-level boundaries.

### Stage 2 — D1 Business Capability Sweep (Shallow Across All Modules)
- For every system module, capture:
  - Core business purpose (1 paragraph).
  - Primary upstream consumers and downstream providers.
  - Business capability category (Origination, Decisioning/Risk, Accounting, Servicing, Notifications).

### Stage 3 — D4 Interface Register Sweep (Integration Boundaries)
- Catalog all synchronous (REST APIs, SOAP services) and asynchronous (Kafka topics, RabbitMQ queues, batch files) interfaces.
- Construct the **Interface Register**:

| Interface ID | Source Module | Target Module | Transport | Protocol / Schema | Direction | Pattern (Sync/Async) | Key Payload / Intent | Status / Gaps |
|---|---|---|---|---|---|---|---|---|
| `INT-001` | Origination | Credit Risk | HTTP/REST | JSON / OpenAPI | Outbound | Sync | Credit Decision Request | Confirmed |
| `INT-002` | Credit Risk | Core Banking | Kafka Topic | Protobuf / Avro | Outbound | Async | Loan Approved Event | Unconfirmed Payload |

### Stage 4 — D2 Data Entity & Lifecycle Sweep (Deep-Dive)
- Identify primary domain entities, aggregate roots, unique keys, and relationship cardinalities.
- Trace entity state machines (e.g., Application States: `DRAFT → SUBMITTED → IN_DECISION → APPROVED → DISBURSED`).

### Stage 5 — D3 Rule Engine & Configuration Sweep
- Catalog business rule engines (Camunda BPMN/Zeebe, FICO Blaze, Drools, custom SQL rules).
- Document maker-checker workflows, parameter tables, and effective-dating mechanisms.

### Stage 6 — D6 Defect, Workaround & Contradiction Sweep
- Search Jira/Confluence incident postmortems, recurring defect tags, and known-workaround pages.
- Capture system constraints, manual interventions, and technical debt.

---

## 3. Standardized Visual Diagram Templates (Mermaid.js)

Always visualize reconstructed architecture using strict Mermaid.js syntax:

### 3.1 C4 System Context / Topology Map
```mermaid
flowchart TB
    subgraph Channels ["Channel / Front-End Layer"]
        MobileApp["Mobile Banking App"]
        WebPortal["Web Application"]
    end

    subgraph CoreDomain ["Credit Risk & Decisioning Domain"]
        RiskEngine["Risk Decision Engine (Risk-C)"]
        ScoringSvc["Scoring Service"]
        RuleEngine["Camunda BPMN / Rule Engine"]
    end

    subgraph Integration ["Integration & Core"]
        KafkaBus[("Kafka Event Bus")]
        CoreBanking["Core Banking System"]
    end

    MobileApp -->|REST API / JSON| RiskEngine
    WebPortal -->|SOAP / XML| RiskEngine
    RiskEngine -->|Sync Call| ScoringSvc
    RiskEngine -->|Execute Workflow| RuleEngine
    RiskEngine -->|Publish Event| KafkaBus
    KafkaBus -->|Consume Event| CoreBanking
```

### 3.2 Integration Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Client as Origination Gateway
    participant Risk as Credit Risk Engine
    participant Score as Scoring Service
    participant Bus as Kafka Event Bus

    Client->>Risk: POST /v1/decision-request (Application Data)
    activate Risk
    Risk->>Score: POST /v1/score (Applicant Identifiers)
    activate Score
    Score-->>Risk: 200 OK (Score Result & Band)
    deactivate Score
    Risk->>Risk: Evaluate Camunda Decision Matrix
    Risk->>Bus: Publish topic: credit.decision.computed
    Risk-->>Client: 200 OK (Decision: APPROVED / REJECTED)
    deactivate Risk
```

### 3.3 Entity Relationship Diagram (ERD)
```mermaid
erDiagram
    APPLICANT ||--o{ CREDIT_APPLICATION : submits
    CREDIT_APPLICATION ||--|| DECISION_RESULT : produces
    CREDIT_APPLICATION ||--o{ SCORE_RECORD : generates
    DECISION_RESULT ||--o{ DECISION_RULE_LOG : logs

    CREDIT_APPLICATION {
        string application_id PK
        string applicant_id FK
        decimal requested_amount
        string status
        datetime created_at
    }

    DECISION_RESULT {
        string decision_id PK
        string application_id FK
        string decision_code
        decimal approved_limit
        datetime decided_at
    }
```

---

## 4. Contradiction & Assumption Management

When reconstructing systems from ambiguous inputs, format contradictions and assumptions rigorously:

### 4.1 Contradiction Log Format
| ID | Topic / Module | Source A (e.g. Confluence) | Source B (e.g. Codebase / Payload) | Contradiction / Conflict | Impact | Proposed Resolution |
|---|---|---|---|---|---|---|
| `CON-01` | Risk-C Payload | Docs claim Kafka event uses `app_id` | Schema shows field is `applicationId` | Field naming mismatch breaks deserializer | High | Update spec to match schema |

### 4.2 SME / Architect Question Bank Format
Categorize and rank questions to maximize value during limited SME time:

| Ref # | Module / Boundary | Question | Context & Observed Evidence | Impact if Unresolved | Priority (P1-P4) | Targeted SME / Role |
|---|---|---|---|---|---|---|
| `Q-01` | Decisioning | Is approval limit calculated in Risk-C or Core Banking? | `RISK_DOMAIN_OVERVIEW.md` §3 contradicts API schema | Delays solution design for limit change | **P1** | Lead Risk Architect |

---

## 5. Output Deliverables: Two Audiences, Two Documents

Reverse-engineering serves three purposes in sequence — your own survival first, then two different readers. Produce the artifact that matches who's reading; don't force one document to serve both.

### 5.1 As-Is Architecture Primer (Analyst-Grade — for you, and later for engineering)
The working document you build incrementally through the D1–D6 sweep, and the one that survives as the team's reference. Compile a single structured document containing:
1. **Executive Summary & Scope Boundary**
2. **Component Topology & Context Map (Mermaid)**
3. **Interface Register Table (Sync REST/SOAP + Async Kafka/Events)**
4. **Data Model & Entity Lifecycles (ERD + State Diagrams)**
5. **Contradiction Log & Assumption Register**
6. **Prioritized SME Question Bank**

### 5.2 Leadership Readout (1-Pager — for your manager/architect review)
A condensed extract of §5.1, not a separate investigation. Leadership needs the shape of the risk, not the evidence trail:
1. **What I now understand** — 3-5 bullets, plain language, no jargon
2. **System Context Diagram** — one Mermaid `flowchart TB`, boundary-level only (no internal component detail)
3. **Top 3 Risks / Unknowns** — tied to the Contradiction Log or highest-priority SME questions
4. **Top 3 Asks** — specific SME time, access, or decisions needed to close the gaps
5. **Confidence Level** — 🟢/🟡/🔴 per major module, from the Stage 0 staleness flags

---

## 6. Handoff to Standardization

Once a module's As-Is Primer (§5.1) is stable, it becomes the **Current-State input** for the [`solution-design-standardizer`](../solution-design-standardizer/SKILL.md) skill — do not re-discover current state inside a Solution Design Document; reference the Primer. For everyday, non-onboarding-scale reverse engineering (e.g. "what does this one endpoint do"), the lighter `business-analyst` skill (Mode 9) is usually sufficient — reach for this skill when the scope is a full module/domain or the documentation is genuinely absent, not for a single quick lookup.
