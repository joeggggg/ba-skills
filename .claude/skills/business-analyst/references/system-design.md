# System Design Reference

## Table of Contents
1. [Banking System Architecture Layers](#1-banking-system-architecture-layers)
2. [Integration Patterns](#2-integration-patterns)
3. [Supporting Infrastructure Patterns](#3-supporting-infrastructure)
4. [Solution Design Process](#4-solution-design-process)
5. [Solution Proposal Framework](#5-solution-proposal-framework)
6. [Feasibility Assessment](#6-feasibility-assessment)
7. [Worked Example — Home Loan Digital Platform](#7-worked-example)

---

## 1. Banking System Architecture Layers

Modern digital banking platforms follow a layered architecture. Use this as the reference model when analyzing existing systems or proposing solutions.

### Layer 1 — Human Interface Channels
| Component | Role | Technologies |
|---|---|---|
| Web (public / banker portal) | Anonymous browsing, authenticated banking operations | React, Angular, Next.js |
| Mobile (iOS / Android) | Native app experience | Swift, Kotlin, React Native |
| BFF (Backend for Frontend) | Per-channel data transformation, view model, validation | Node.js, Python Flask, Java Spring Boot |
| Apollo / GraphQL Server | Single entry point for all frontend data needs; prevents over-fetching | Apollo Server, Hasura |

### Layer 2 — Security & API Gateway
| Component | Role | Technologies |
|---|---|---|
| Edge protection | DDoS, bot detection, WAF | Akamai, Cloudflare, HIP |
| API Gateway (external) | Auth, rate limiting, routing from BFF to experience services | Kong, AWS API Gateway, Apigee |
| API Gateway (internal) | Inter-service traffic management between experience and business services | Kong, Istio, Envoy |

### Layer 3 — Microservices Layer
Split into two sub-layers separated by an internal gateway:

**Experience Services (external-facing):**
- Serve the GraphQL/BFF layer
- Read-heavy, optimized for UI performance
- Examples: Product & Promotion Service, Estimation Calculator, Customer Interaction

**Business Services (internal):**
- Core business logic, CRUD, workflow orchestration
- Not directly exposed to external channels
- Examples: Loan Origination, Customer Management, Transaction Approval, Scheduled Jobs

**Databases (per-service pattern):**
| DB | Service | Type | Purpose |
|---|---|---|---|
| Customer Transaction DB | Customer Mgmt | Relational (PostgreSQL) | Account + transaction records |
| Transaction Approval DB | Approval Service | Relational | Pending / approved / rejected decisions |
| Product & Promotion DB | Product Service | Relational + Cache | Product catalog, rates, promotions |
| Scheduled Jobs DB | Scheduler | Relational | Job state, retry queues |
| System Availability DB | Monitoring | Time-series | Uptime + health metrics |

### Layer 4 — Event-Driven Messaging
| Pattern | When to Use | Technology |
|---|---|---|
| Async command | High latency operation (core banking write) | Kafka |
| Domain event | State change notification across services | Kafka / EventBridge |
| Saga (choreography) | Distributed transaction spanning multiple services | Kafka + outbox pattern |
| Request/reply (async) | Need response but don't want to block | Kafka reply topic |
| Task queue / work distribution | Discrete jobs consumed once by one worker (not broadcast) | RabbitMQ |
| Saga (orchestration) | Distributed transaction with a central coordinator directing each step | Camunda / Zeebe |

### Layer 5 — Enterprise Services (Core Banking)
- System of record for all financial data (accounts, balances, transactions, customers)
- Typically mainframe-era or mission-critical legacy systems
- Integration via Kafka (async) + Kong (sync where required)
- Treat as a black box: design contracts carefully, test extensively, plan for latency

### Layer 6 — Supporting Infrastructure
| Category | Tools | Purpose |
|---|---|---|
| Containerisation & orchestration | Docker, AWS EKS | Deploy and scale microservices |
| Secrets management | HashiCorp Vault | Secure API keys, DB credentials, certificates |
| Feature flags | LaunchDarkly | Safe rollouts, A/B testing, kill switches |
| Observability | Splunk (logs), AppDynamics (APM) | Real-time monitoring, alerting, tracing |
| Code quality & security | SonarQube, Snyk | Static analysis, dependency vulnerability scanning |
| CI/CD | Harness | Automated deployment pipelines |
| Caching | AWS Redis/ElastiCache | Performance — reduce CBS round trips |
| Authentication | OAuth2 / OIDC, Digital Access Framework (DAF) | SSO, token validation |
| Analytics | Google Analytics, Adobe Analytics, AEM | User behaviour tracking, personalisation |
| Workflow orchestration | Camunda Platform / Zeebe | Long-running, multi-step, multi-actor business processes (e.g. loan origination decisioning) |
| Job scheduling | Kubernetes CronJob, Quartz, Control-M | Time-triggered batch jobs (EOD interest accrual, bureau data refresh, arrears sweep) |

---

## 2. Integration Patterns

### REST API (Synchronous)
**When:** Real-time reads, queries, simple CRUD operations where immediate response is required.

```
Client → [API Gateway] → Service → [Response]
```
- Request/response in single HTTP transaction
- Status codes carry semantic meaning (200, 201, 400, 404, 422, 500)
- Versioning: URI (`/v1/`) or header (`Accept: application/vnd.bank.v2+json`)
- Pagination: cursor-based preferred for large datasets

### GraphQL (Synchronous)
**When:** Frontend needs flexible, composable queries; avoids over-fetching / under-fetching.

```
Frontend → Apollo Server → [multiple downstream REST services]
```
- Single endpoint (`/graphql`); query shape defines the response
- Resolver pattern: each field resolves independently
- BFF implements resolvers calling downstream REST microservices
- Use for: product catalog, customer profile aggregation, multi-entity joins

### Kafka / Event-Driven (Asynchronous)
**When:** Decoupling, high-volume streams, long-running processes, core banking writes.

```
Producer Service → [Kafka Topic] → Consumer Service(s)
```

| Concept | Description | Banking Example |
|---|---|---|
| Topic | Named stream of events | `loan.application.submitted` |
| Producer | Publishes events | Loan Origination Service |
| Consumer Group | Reads and processes events | Core Banking System |
| Partition | Parallelism unit | Keyed by loan ID for ordering |
| Offset | Position in stream | Resume from last processed |
| DLQ (Dead Letter Queue) | Failed messages for manual review | `loan.application.dlq` |

**Kafka event design:**
```json
{
  "eventId": "uuid",
  "eventType": "loan.application.submitted",
  "version": "1.0",
  "timestamp": "2026-06-13T09:00:00Z",
  "source": "loan-origination-service",
  "payload": { "loanApplicationId": "LA-001", "customerId": "C-123" },
  "metadata": { "correlationId": "...", "traceId": "..." }
}
```

### RabbitMQ (Asynchronous — Task Distribution)
**When:** A discrete unit of work must be picked up by exactly one worker (not broadcast to every interested service), or you need routing flexibility (topic/fanout/direct exchanges) without standing up a streaming platform. Common for internal job queues rather than cross-domain event distribution.

```
Producer → [Exchange] → [Queue] → Consumer (competing consumers pattern)
```

| Concept | Description | Banking Example |
|---|---|---|
| Exchange | Routes messages to queue(s) by binding rule | `direct` exchange routes by `documentType` |
| Queue | Durable buffer; one message consumed by one worker | `kyc.document.verification.queue` |
| Routing key | Determines which queue(s) receive the message | `kyc.document.passport` |
| Ack / nack | Consumer confirms processing; nack triggers redelivery or DLQ | Failed OCR extraction → nack → retry queue |
| Prefetch | Limits in-flight messages per consumer (backpressure control) | Cap concurrent document-verification calls to a vendor API |

**Kafka vs RabbitMQ — when to recommend which:**

| Need | Kafka | RabbitMQ |
|---|---|---|
| Multiple independent consumers replay the same event | ✅ (log retention, consumer groups) | ❌ (message removed once acked) |
| Strict per-worker task distribution, no replay needed | Works, but heavier than needed | ✅ (purpose-built) |
| High-throughput event stream / audit trail | ✅ | Limited (not a log) |
| Complex routing (topic/fanout/priority queues) | Limited (topic-based only) | ✅ (flexible exchange types) |
| Team already runs one of the two | Prefer consistency over "textbook fit" — don't introduce a second broker for a single use case without strong justification | |

### SOAP (Synchronous, Legacy Integration)
**When:** Integrating with a legacy core banking system, an external bureau, or a payment rail that only exposes a WSDL contract — common in mainframe-era enterprise systems that predate REST adoption. Treat as a black box; do not attempt to "modernize" the contract, wrap it instead.

```
Client → [SOAP Envelope over HTTP/HTTPS] → Legacy Service → [SOAP Response]
```

| Concept | Description | Banking Example |
|---|---|---|
| WSDL | Contract defining operations, message shapes, bindings | Core banking `CustomerInquiryService.wsdl` |
| SOAP envelope | XML wrapper: `<Envelope><Header/><Body/></Envelope>` | Header carries auth token / correlation ID |
| Operation | A single callable action (RPC-style, not resource-based like REST) | `GetCustomerCreditProfile` |
| Fault | SOAP's structured error response (`<soap:Fault>`) | Maps to your service's error taxonomy at the adapter layer |

**Integration pattern:** Wrap the SOAP service behind an internal REST/GraphQL adapter (anti-corruption layer) so the rest of the platform never speaks SOAP directly. The adapter owns: XML↔JSON translation, WSDL versioning isolation, and fault→HTTP-status mapping. Document the adapter's contract in the REST API Spec (`specs-design.md` §9), not the raw WSDL.

### Camunda BPMN / Zeebe (Orchestrated Workflow)
**When:** A business process spans multiple steps, multiple systems, and/or requires human tasks (approvals), long-running waits, or visible auditability of "where is this application right now" — as opposed to a single async event fire-and-forget. Common for loan origination decisioning, KYC/onboarding, and dispute/exception handling.

```
Process Instance → [Service Task] → [Gateway] → [User Task] → [Service Task] → End
```

| Concept | Description | Banking Example |
|---|---|---|
| Process definition (BPMN) | The modeled flow — service tasks, gateways, events | `consumer-loan-decisioning.bpmn` |
| Service task | Automated step, typically an external task worker polling Zeebe | Call credit bureau, call fraud engine |
| User task | Human-in-the-loop step surfaced in a task list | Manual underwriter review for borderline scores |
| Gateway | Exclusive (XOR)/parallel (AND)/inclusive (OR) branching | "Score ≥ threshold?" exclusive gateway |
| Message correlation | External event resumes a waiting process instance | Bureau webhook correlates to the waiting `bureau-response-received` message |
| Incident | A failed job Zeebe surfaces for operator resolution | External task worker exception → incident raised in Operate |

**Orchestration (Camunda/Zeebe) vs. choreography (Kafka) — when to recommend which:**

| Need | Orchestration (Camunda/Zeebe) | Choreography (Kafka) |
|---|---|---|
| Central visibility of process state / SLA tracking per instance | ✅ (built-in — Operate dashboard) | ❌ (state is implicit, reconstructed from events) |
| Human tasks / approvals in the middle of the flow | ✅ (native user task) | Requires bolting on a separate task-list service |
| Simple, high-volume, fire-and-forget domain events | Overhead not justified | ✅ |
| Long-running process (days), needs to survive restarts | ✅ (durable process instance state) | Requires custom state management |
| Loose coupling — services shouldn't know who's "in charge" | ❌ (orchestrator is a coupling point by design) | ✅ |

**Modeling note:** the actual process diagram is authored as BPMN XML in Camunda Modeler, not Mermaid — Mermaid has no BPMN renderer. For BA working docs, approximate the flow as a `flowchart` (see `modeling-diagram.md` §8) and label it clearly as an **approximation of the BPMN**, not the source of truth; link to the `.bpmn` file location instead of trying to keep the Mermaid version byte-accurate.

---

## 3. Supporting Infrastructure

### Observability Stack (SRE Perspective)
| Pillar | Tool | What to Capture |
|---|---|---|
| Logs | Splunk | Structured JSON logs; include correlationId, traceId, userId |
| Metrics | AppDynamics / CloudWatch | Latency p50/p95/p99, error rate, throughput |
| Traces | AppDynamics / Jaeger | Distributed trace across service hops |
| Alerts | PagerDuty / OpsGenie | SLA breach, error rate spike, queue depth |

### Caching Strategy
| Level | What to Cache | TTL | Technology |
|---|---|---|---|
| API response | Product rates, promotion content | 5–15 min | AWS Redis |
| Session data | Auth tokens, user preferences | 30 min | Redis |
| DB query results | Account summary, static lookups | 1–60 min | Redis |
| CDN | Static assets, landing pages | 1–24 hrs | Akamai |

### Security Architecture
| Control | Implementation | Layer |
|---|---|---|
| Edge protection | WAF, bot mitigation | Akamai / HIP |
| Authentication | OAuth2 / OIDC, Digital Access Framework | API Gateway |
| Authorisation | JWT scope claims, RBAC | Service |
| Secrets | HashiCorp Vault, AWS Secrets Manager | All services |
| Transport | TLS 1.2+ (mTLS for internal services) | All layers |
| Vulnerability | Snyk (SAST/SCA), SonarQube | CI/CD pipeline |

---

## 4. Solution Design Process

### Phase 1 — Understand the Problem Space
1. What business problem are we solving? (JTBD / MECE framing)
2. Who are the actors? (users, systems, external parties)
3. What are the constraints? (regulatory, budget, team capability, existing tech)
4. What does "done" look like? (SMART success criteria)

### Phase 2 — Map the Current State
- Read `references/reverse-engineering.md` if current-state analysis is needed
- Identify: which existing systems / APIs / databases are relevant?
- Map: what integrations already exist that the solution can leverage?

### Phase 3 — Generate Solution Options
For every significant design decision, produce a **decision table**:

| Option | Description | Pros | Cons | Effort | Recommended? |
|---|---|---|---|---|---|

**Common decision points in banking systems:**
- Sync REST vs. async Kafka vs. GraphQL
- Event choreography (Kafka) vs. process orchestration (Camunda/Zeebe) — see §2
- Kafka vs. RabbitMQ for a given async need — see §2
- Wrapping a legacy SOAP dependency vs. requesting a REST-facing modernization — see §2
- New microservice vs. extend existing
- Database per service vs. shared schema
- Cloud-native vs. existing on-prem
- Real-time vs. batch processing (scheduled jobs — see Layer 6 job scheduling)

### Phase 4 — Design the Recommended Solution
Use the **Solution Design Document** template in `references/specs-design.md`.

Cover at minimum:
- Architecture diagram (Mermaid — use `references/modeling-diagram.md`)
- API contracts (endpoints, request/response schemas)
- Data model changes (new tables, modified columns, new indexes)
- Integration design (Kafka topics, REST endpoints, GraphQL resolvers)
- Security design (auth, authorisation, data classification)
- Non-functional requirements (latency SLA, throughput, availability)

### Phase 5 — Validate Feasibility
→ See Section 6.

---

## 5. Solution Proposal Framework

Use this structure to present a solution to stakeholders:

```markdown
# Solution Proposal — [Initiative Name]

## Problem Statement
[1 sentence: what pain / opportunity is this addressing?]

## Proposed Solution
[2–3 sentence narrative of the recommended approach]

## Architecture Overview
[Mermaid diagram showing the key components and interactions]

## Key Design Decisions
| Decision | Chosen Approach | Rationale | Alternatives Considered |
|---|---|---|---|

## Integration Design
| Integration | Protocol | Direction | Data Exchanged |
|---|---|---|---|

## Data Design
[ERD or table describing new/modified entities]

## Non-Functional Requirements
| Attribute | Target | Measurement |
|---|---|---|
| Availability | 99.9% | Uptime monitoring |
| Latency | p95 < 500ms | APM tracing |
| Throughput | X TPS | Load testing |

## Dependencies & Risks
| Item | Type | Impact | Mitigation |
|---|---|---|---|

## Delivery Phasing
[Phase 1 / Phase 2 / Phase 3 — progressive delivery if applicable]

## Open Questions
[Decisions that still require stakeholder input]
```

---

## 6. Feasibility Assessment

Before recommending a solution, validate across 4 dimensions:

| Dimension | Questions to Answer | Red Flags |
|---|---|---|
| **Technical** | Can existing systems support it? Do we need new capabilities? | Core banking API doesn't expose required data; no event bus in place |
| **Operational** | Can the team build and run it? What's the support model? | No team expertise in Kafka; no observability tooling for new stack |
| **Regulatory** | Does it comply with APRA, PDPA, PCI-DSS, open banking standards? | PII data exposed via new API; encryption at rest not confirmed |
| **Commercial** | Is the cost/benefit justified? What's the build vs. buy analysis? | Third-party SaaS cost exceeds projected savings |

---

## 7. Worked Example — Home Loan Digital Platform (NAB)

**Context:** Joe is designing a solution to allow customers to self-serve offset account linking through the NAB mobile app (currently banker-only operation).

**Architecture decision: Sync REST vs. async Kafka for link operation**

| Option | Pros | Cons | Recommended |
|---|---|---|---|
| Sync REST to CBS | Simple; immediate confirmation | CBS latency 2–8s; blocks app thread | ❌ |
| Async Kafka + polling | Decoupled; CBS latency invisible to user | UI complexity; polling logic; DLQ handling | ✅ |
| Async + webhook | Best UX (push notification on completion) | Requires push notification infra | ✅ (Phase 2) |

**Phase 1 solution:** Loan Origination Service publishes `offset.link.requested` event to Kafka. CBS consumer processes it (avg 3s). Mobile app polls `/offset-accounts/{id}/status` endpoint (exp backoff: 1s, 2s, 4s, max 10s). On success: app updates UI. On timeout: app shows "processing" state with notification pending.

**Phase 2:** CBS publishes `offset.link.completed` event → Notification Service → push notification to mobile app → eliminates polling.
