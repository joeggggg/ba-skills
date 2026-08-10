# Modeling & Diagram Reference

## Table of Contents
1. [Diagram Type Selector](#1-diagram-type-selector)
2. [Flowchart — Process & Decision Flows](#2-flowchart)
3. [Sequence Diagram — API & Integration Flows](#3-sequence-diagram)
4. [ER Diagram — Data Models](#4-er-diagram)
5. [State Diagram — Lifecycle & Status](#5-state-diagram)
6. [Gantt Chart — Timeline Planning](#6-gantt-chart)
7. [Mindmap — Concept & Framework Trees](#7-mindmap)
8. [C4 Context — System Context](#8-c4-context)
9. [BPMN-style Workflow Approximation (Camunda/Zeebe)](#9-bpmn-approximation)
10. [Diagram Quality Principles](#10-quality-principles)

---

## 1. Diagram Type Selector

| When Joe says... | Use this diagram type |
|---|---|
| "Show me the process", "how does this flow", "decision tree" | `flowchart` |
| "How does the API work", "sequence of calls", "integration flow", "what happens when X calls Y" | `sequenceDiagram` |
| "Data model", "ERD", "database schema", "entity relationships" | `erDiagram` |
| "Lifecycle", "status transitions", "state machine", "what states does X go through" | `stateDiagram-v2` |
| "Project timeline", "Gantt", "delivery schedule", "when does each phase happen" | `gantt` |
| "Mind map", "concept map", "framework overview", "brainstorm structure" | `mindmap` |
| "System context", "what are the boxes and arrows", "high level architecture" | `flowchart` (C4-style subgraph) |
| "User journey", "happy path across systems" | `sequenceDiagram` |

---

## 2. Flowchart — Process & Decision Flows

**Syntax:** `flowchart TD` (top-down) or `flowchart LR` (left-right)

**Node shapes:**
- `[Text]` — rectangle (process step)
- `(Text)` — rounded rectangle (start/end)
- `{Text}` — diamond (decision / gateway)
- `[(Text)]` — cylinder (database)
- `>Text]` — flag (document/artifact)
- `((Text))` — circle (connector)

**Banking example — Offset Account Linking:**
```mermaid
flowchart TD
    A([Customer in NAB App]) --> B[Select offset account to link]
    B --> C{Max 4 accounts reached?}
    C -->|Yes| D[Show error: limit reached]
    C -->|No| E[Submit link request]
    E --> F[Loan Origination Service]
    F --> G{Account eligible?}
    G -->|No| H[Return ineligible error]
    G -->|Yes| I[Publish offset.link.requested to Kafka]
    I --> J[(CBS — Core Banking)]
    J --> K{Link successful?}
    K -->|Yes| L[Publish offset.link.completed]
    K -->|No| M[Publish offset.link.failed → DLQ]
    L --> N[Notification Service]
    N --> O([Push notification to customer])
    M --> P([Alert: manual review required])
```

**Tips:**
- Use `subgraph Name[Label]` to group related steps into system lanes
- Use `-->|Label|` for labelled edges (decision outcomes)
- Use `style NodeID fill:#color,stroke:#color` for colour coding
- Keep decision diamonds to 2–3 outcomes max; split complex logic into sub-flows

---

## 3. Sequence Diagram — API & Integration Flows

**Syntax:** `sequenceDiagram`

**Participants:** `participant ShortName as Full Label`

**Message types:**
- `A->>B: message` — synchronous call
- `A-->>B: message` — response (dashed)
- `A-xB: message` — async / fire-and-forget
- `A-)B: message` — async message (arrow)

**Banking example — GraphQL + BFF + Microservice:**
```mermaid
sequenceDiagram
    participant UI as Mobile App
    participant GQL as Apollo GraphQL
    participant BFF as Mobile BFF
    participant ES as Experience Service
    participant BS as Business Service
    participant Kafka
    participant CBS as Core Banking

    UI->>GQL: mutation linkOffsetAccount(loanId, accountId)
    GQL->>BFF: resolve linkOffsetAccount
    BFF->>ES: POST /offset-accounts/link-requests
    ES->>BS: POST /internal/link-requests (via Kong)
    BS->>BS: Validate eligibility
    BS->>Kafka: Publish offset.link.requested
    BS-->>ES: 202 Accepted {requestId}
    ES-->>BFF: {requestId, status: "PROCESSING"}
    BFF-->>GQL: {requestId, status: "PROCESSING"}
    GQL-->>UI: {requestId, status: "PROCESSING"}

    Note over Kafka,CBS: Async processing
    CBS->>Kafka: Consume offset.link.requested
    CBS->>CBS: Link account in core system
    CBS->>Kafka: Publish offset.link.completed

    Note over BS,UI: Polling / webhook path
    UI->>GQL: query linkRequestStatus(requestId)
    GQL->>BFF: resolve status
    BFF->>BS: GET /link-requests/{requestId}
    BS-->>BFF: {status: "COMPLETED", linkedAt: "..."}
    BFF-->>GQL: COMPLETED
    GQL-->>UI: Link confirmed ✓
```

**Tips:**
- Use `Note over A,B: text` for cross-participant annotations
- Use `rect rgb(200,240,200)` ... `end` to highlight a section
- Use `loop Every 2s` ... `end` to show polling patterns
- Use `alt condition` / `else` / `end` for conditional paths
- Keep participants to ≤8; split complex diagrams into two focused ones

---

## 4. ER Diagram — Data Models

**Syntax:** `erDiagram`

**Relationship cardinalities:**
- `||--||` — one-to-one
- `||--o{` — one-to-many (zero or more)
- `||--|{` — one-to-many (one or more)
- `}o--o{` — many-to-many

**Banking example — Loan & Offset Schema:**
```mermaid
erDiagram
    CUSTOMER {
        uuid customer_id PK
        string full_name
        string email
        string mobile
        date date_of_birth
        timestamp created_at
    }
    LOAN_ACCOUNT {
        uuid loan_id PK
        uuid customer_id FK
        decimal loan_amount
        decimal current_balance
        decimal interest_rate
        string status "ACTIVE|CLOSED|ARREARS"
        date settlement_date
    }
    OFFSET_ACCOUNT {
        uuid offset_id PK
        uuid customer_id FK
        string account_number
        decimal current_balance
        string status "ACTIVE|INACTIVE"
    }
    OFFSET_LINK {
        uuid link_id PK
        uuid loan_id FK
        uuid offset_id FK
        string status "LINKED|UNLINKED|PENDING"
        timestamp linked_at
        timestamp unlinked_at
    }
    LINK_REQUEST {
        uuid request_id PK
        uuid loan_id FK
        uuid offset_id FK
        string kafka_event_id
        string status "PROCESSING|COMPLETED|FAILED"
        timestamp created_at
        timestamp updated_at
    }

    CUSTOMER ||--|{ LOAN_ACCOUNT : "holds"
    CUSTOMER ||--|{ OFFSET_ACCOUNT : "holds"
    LOAN_ACCOUNT ||--o{ OFFSET_LINK : "linked via"
    OFFSET_ACCOUNT ||--o{ OFFSET_LINK : "linked via"
    LOAN_ACCOUNT ||--o{ LINK_REQUEST : "requested for"
```

**Tips:**
- Add `PK`, `FK`, `UK` annotations after the type for clarity
- Include enums as a comment string `"VALUE1|VALUE2"` on the field
- Separate logical models (business entities) from physical models (DB tables with indexes) when the audience is mixed

---

## 5. State Diagram — Lifecycle & Status

**Syntax:** `stateDiagram-v2`

**Banking example — Loan Application Lifecycle:**
```mermaid
stateDiagram-v2
    [*] --> DRAFT: Customer starts application

    DRAFT --> SUBMITTED: Customer submits
    DRAFT --> ABANDONED: Customer exits (>30 days idle)

    SUBMITTED --> UNDER_REVIEW: Automated eligibility check passed
    SUBMITTED --> INELIGIBLE: Automated check failed

    UNDER_REVIEW --> CONDITIONALLY_APPROVED: Credit assessment passed
    UNDER_REVIEW --> DECLINED: Credit assessment failed

    CONDITIONALLY_APPROVED --> APPROVED: All conditions satisfied
    CONDITIONALLY_APPROVED --> DECLINED: Conditions not met (>30 days)

    APPROVED --> SETTLED: Loan drawn down
    APPROVED --> WITHDRAWN: Customer withdraws

    SETTLED --> CLOSED: Final repayment made
    SETTLED --> IN_ARREARS: Missed repayment (>30 days)

    IN_ARREARS --> SETTLED: Arrears cleared
    IN_ARREARS --> DEFAULTED: Unresolved (>90 days)

    ABANDONED --> [*]
    INELIGIBLE --> [*]
    DECLINED --> [*]
    WITHDRAWN --> [*]
    CLOSED --> [*]
    DEFAULTED --> [*]
```

**Tips:**
- Use `note right of STATE: annotation` for business rules on transitions
- Use `state CompositeState { }` for sub-states within a parent state
- Always show terminal states (→ `[*]`) to make the lifecycle complete

---

## 6. Gantt Chart — Timeline Planning

**Syntax:** `gantt`

```mermaid
gantt
    title Offset Account Self-Service — Delivery Plan
    dateFormat  YYYY-MM-DD
    excludes    weekends

    section Discovery & Design
    Current state analysis          :done,    dis1, 2026-06-01, 5d
    Solution design                 :done,    dis2, after dis1, 5d
    API spec & data model           :active,  dis3, after dis2, 5d

    section Sprint 1 — Foundation
    BFF endpoint (link request)     :         sp1a, 2026-06-22, 5d
    Loan Origination Service update :         sp1b, 2026-06-22, 5d
    Kafka producer (link.requested) :         sp1c, after sp1b, 3d

    section Sprint 2 — Integration
    CBS Kafka consumer              :         sp2a, 2026-07-06, 5d
    Link status polling endpoint    :         sp2b, 2026-07-06, 5d
    Mobile app UI (Phase 1)         :         sp2c, 2026-07-06, 10d

    section Sprint 3 — Hardening
    Push notification integration   :         sp3a, 2026-07-20, 5d
    SIT integration testing         :         sp3b, 2026-07-20, 5d
    UAT                             :         sp3c, after sp3b, 5d

    section Go-Live
    Production deployment           :milestone, m1, 2026-08-03, 0d
    Hypercare (2 weeks)             :          hc1, 2026-08-03, 10d
```

**Tips:**
- `done` / `active` / `crit` are status markers (completed / in-progress / critical path)
- `milestone` creates a diamond marker
- `after task_id` creates a dependency link
- Use `section` to group by workstream or team

---

## 7. Mindmap — Concept & Framework Trees

**Syntax:** `mindmap`

**Example — BA Technique Map:**
```mermaid
mindmap
  root((BA Techniques))
    Requirements
      JTBD
      INVEST
      Given/When/Then
      RTM
    Problem Analysis
      MECE
      5 Whys
      DMAIC
      8D
      BACCM
    Strategy
      McKinsey 7-S
      Three Horizons
      GE Matrix
      Business Case
    Delivery
      MoSCoW
      Story Mapping
      Epic Decomposition
      RAID Log
    Facilitation
      Note & Vote
      Discovery Workshop
      Sprint Ceremonies
```

---

## 8. C4 Context — System Context

Use `flowchart` with `subgraph` blocks to approximate C4 context and container diagrams:

```mermaid
flowchart TB
    subgraph External["External Actors"]
        C([Customer])
        B([NAB Banker])
    end

    subgraph NAB_Digital["NAB Digital Platform"]
        subgraph Frontend["Channels"]
            MA[Mobile App]
            WA[Web App]
        end
        subgraph Middleware["BFF + Microservices"]
            BFF[Mobile / Web BFF]
            GQL[Apollo GraphQL]
            LOS[Loan Origination Service]
            CMS[Customer Mgmt Service]
        end
        subgraph Infra["Infrastructure"]
            KF[(Kafka)]
            RD[(Redis Cache)]
            DB[(PostgreSQL)]
        end
    end

    subgraph Enterprise["Enterprise Systems"]
        CBS[Core Banking System]
        NSF[Notification Service]
        AUD[Audit Service]
    end

    C --> MA
    C --> WA
    B --> WA
    MA & WA --> GQL
    GQL --> BFF
    BFF --> LOS
    BFF --> CMS
    LOS --> KF
    KF --> CBS
    CBS --> KF
    KF --> NSF
    LOS & CMS --> DB
    LOS & CMS --> RD
    LOS --> AUD
```

---

## 9. BPMN-style Workflow Approximation (Camunda/Zeebe)

Mermaid has no BPMN renderer. When documenting a Camunda/Zeebe-orchestrated process for a BA working doc (not the executable definition), approximate it as a `flowchart` using this shape convention so it reads close to BPMN notation:

- `([Text])` — start/end event
- `[Text]` — service task (automated)
- `[/Text/]` — user task (human-in-the-loop)
- `{Text}` — exclusive gateway (XOR)
- `((Text))` — intermediate event (e.g. message received, timer)

**Banking example — Consumer Loan Decisioning:**
```mermaid
flowchart TD
    A([Application submitted]) --> B[Service task: Call credit bureau]
    B --> C((Message: bureau response received))
    C --> D[Service task: Run fraud engine]
    D --> E{Score ≥ threshold?}
    E -->|Auto-approve range| F[Service task: Generate offer]
    E -->|Borderline| G[/User task: Underwriter review/]
    E -->|Below floor| H([Auto-declined])
    G --> I{Underwriter decision}
    I -->|Approve| F
    I -->|Decline| H
    F --> J([Offer issued])
```

**Rules when using this approximation:**
- Label it explicitly as an approximation (e.g. diagram title: "BPMN approximation — see `loan-decisioning.bpmn` for the executable definition")
- Link to the actual `.bpmn` file's location — never let the Mermaid version drift into being treated as the source of truth
- Show gateway conditions as edge labels, matching how Camunda's DMN/expression conditions would read
- Use `((...))` intermediate events specifically for message correlations and timers — these are the steps most often missed when a BA describes a process from memory instead of the actual definition

---

## 10. Diagram Quality Principles

| Principle | Guidance |
|---|---|
| **One question per diagram** | A diagram that answers "everything" answers nothing. Scope each to a specific question. |
| **Audience-appropriate detail** | Executive: system context only. BA/PO: process + state. Engineer: sequence + ERD. |
| **Name participants explicitly** | Avoid abbreviations without labels — every node should be self-explanatory |
| **Show the failure path** | Happy path only is incomplete — always show at least one error or edge-case branch |
| **Consistent direction** | Pick TD or LR and stick to it within a diagram |
| **Colour coding** | Use sparingly and consistently: green = success/happy path; red = error; grey = external systems |
| **Version and date** | Add a title with version or date for diagrams that will be shared as artifacts |
