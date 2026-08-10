# Credit Risk & Consumer Lending Domain Reference

## Table of Contents
1. [When to Apply](#1-when-to-apply)
2. [Consumer Loan Journey Map](#2-consumer-loan-journey-map)
3. [Credit Scoring](#3-credit-scoring)
4. [Anti-Fraud](#4-anti-fraud)
5. [External Data & Enrichment](#5-external-data-enrichment)
6. [Credit Policy — Business Rule Inventory](#6-credit-policy-business-rule-inventory)
7. [Regulatory Touchpoints](#7-regulatory-touchpoints)
8. [Worked Example — Consumer Loan Decisioning](#8-worked-example)
9. [Key Principles](#9-key-principles)

---

## 1. When to Apply

Use this reference when the task requires domain fluency in *how a consumer lending decision gets made*, not just the delivery mechanics around it. Trigger scenarios:

- Specifying or reviewing a credit scoring / decisioning feature
- Designing or reviewing an anti-fraud check in the application flow
- Integrating a credit bureau, KYC/eKYC provider, or alternative-data source
- Writing a data mapping / lineage doc for a scoring or fraud pipeline
- Reverse-engineering an existing decisioning engine's rule set
- Reviewing a spec against banking controls (pair with `ba:banking-controls-check`)

This is **domain knowledge**, not a delivery technique — combine it with `requirements.md` (for the story/AC), `system-design.md` (for the integration pattern — REST/SOAP bureau calls, async fraud engine, orchestrated decisioning via Camunda/Zeebe), and `specs-design.md` (for the actual API/event spec) rather than treating it as a standalone workflow.

---

## 2. Consumer Loan Journey Map

```mermaid
flowchart LR
    A([Application]) --> B[Data collection]
    B --> C[Identity verification / eKYC]
    C --> D[Fraud screening]
    D --> E[Credit assessment]
    E --> F{Decision}
    F -->|Approve| G[Offer & terms]
    F -->|Refer| H[Manual underwriting]
    F -->|Decline| I([Declined])
    H --> F
    G --> J[Settlement / drawdown]
    J --> K[Servicing]
    K --> L[Collections / arrears]
```

| Stage | What happens | Domain techniques in play |
|---|---|---|
| **Application** | Customer submits application (self-serve or assisted) | Requirements/AC for the intake form; data validation rules |
| **Data collection** | Application data + consented external data pulled | See §5 — bureau, open banking, alternative data |
| **Identity verification / eKYC** | Document capture, liveness check, identity match | eKYC vendor integration; ties to KYC/AML controls (§7) |
| **Fraud screening** | Fraud engine scores the application before/alongside credit assessment | See §4 |
| **Credit assessment** | Scorecard produces a risk grade from bureau + internal + alternative data | See §3 |
| **Decision** | Rules engine combines credit score + fraud score + policy rules → auto-approve / refer / decline | See §6 |
| **Offer & terms** | Approved applicants receive risk-based pricing (rate/limit tied to risk grade) | Links credit grade to the pricing/product spec |
| **Settlement / drawdown** | Funds disbursed; loan account created in core banking | System design — CBS integration (`system-design.md` Layer 5) |
| **Servicing** | Repayments, statements, limit reviews | Behavioral scorecard refresh (§3) |
| **Collections / arrears** | Missed payments trigger the arrears workflow | Often Camunda/Zeebe-orchestrated (escalation steps, human tasks) |

---

## 3. Credit Scoring

### Scorecard types

| Type | Used when | Inputs |
|---|---|---|
| **Application scorecard** | First-time applicant, no internal repayment history | Bureau data, demographic/application data, alternative data |
| **Behavioral scorecard** | Existing customer (limit review, top-up, renewal) | Internal repayment history, account conduct, utilization trend + refreshed bureau pull |
| **Fraud-adjusted scorecard** | Any stage where fraud score modifies the credit decision | Credit score + fraud score combined via a decision matrix (§4) |

### From score to decision

```
Raw score → Score band → Risk grade → Policy action
```

| Score band (example) | Risk grade | Typical policy action |
|---|---|---|
| ≥ 720 | A (Low risk) | Auto-approve, best rate tier |
| 650–719 | B (Medium-low) | Auto-approve, standard rate tier |
| 580–649 | C (Medium) | Refer to manual underwriting |
| 500–579 | D (Medium-high) | Refer with additional conditions (e.g. lower limit, guarantor) |
| < 500 | E (High risk) | Auto-decline |

Treat exact thresholds as **policy configuration**, not something to hardcode into a spec — reference the credit policy document / rules engine as the source of truth and document *where* the threshold lives (e.g., a rules-engine ruleset ID), not just its current value.

### Specifying a scoring feature as a BA artifact

When writing a spec that touches the scorecard, capture:

1. **Score inputs** — exact fields consumed, their source (internal / bureau / alternative), and whether each is mandatory or optional-with-fallback
2. **Score output contract** — score value, band, reason codes (adverse action reasons — required for declined-applicant disclosure in most jurisdictions)
3. **Freshness rule** — how old can a bureau pull be before it must be refreshed (e.g. re-pull if > 30 days old)
4. **Fallback behavior** — what happens if the bureau/scoring service times out or errors (fail closed → refer to manual review is the common banking default; fail open is rarely acceptable for credit decisions)
5. **Explainability requirement** — reason codes returned alongside the score so the decision can be disclosed and audited (see §7)

---

## 4. Anti-Fraud

### Fraud typologies in consumer lending

| Typology | Description | Primary signal |
|---|---|---|
| **Identity fraud** | Real identity used without consent | eKYC mismatch, device/behavioral anomaly vs. known customer pattern |
| **Synthetic identity fraud** | Fabricated identity blending real + fake data | Bureau "thin file" combined with inconsistent data points, no historical footprint |
| **First-party fraud** | Applicant misrepresents own information (income, employment) intending not to repay | Income/employment inconsistent with bureau or bank-statement data |
| **Application/document fraud** | Falsified supporting documents (payslips, bank statements) | Document forensics (metadata, template matching), OCR-vs-declared mismatch |
| **Bust-out fraud** | Good repayment history built deliberately, then maxed out and abandoned | Behavioral scorecard drift detection (existing customers) |

### Fraud signals commonly integrated

| Signal | What it catches | Typical source |
|---|---|---|
| Device fingerprinting | Same device used across many identities | Fraud-detection SDK (e.g. device ID, emulator detection) |
| Velocity checks | Same identity/device/IP applying repeatedly in a short window | Internal application-log analysis |
| Geolocation mismatch | Application location inconsistent with declared address / IP | IP geolocation vs. declared address |
| Sanctions / PEP / watchlist screening | Regulatory-mandated fraud/financial-crime check | Screening vendor (see §7 — this is also a KYC/AML control, not fraud-only) |
| Document forensics | Tampered or template-generated documents | Document verification vendor |
| Bureau inquiry pattern | Multiple recent applications across lenders (shopping/fraud ring behavior) | Credit bureau inquiry history |

### Combining fraud score with credit score

Specify the **decision matrix**, not just each score independently — this is the most common gap in specs for this domain:

| Fraud score | Credit grade A/B | Credit grade C/D | Credit grade E |
|---|---|---|---|
| Low risk | Auto-approve | Refer | Decline |
| Medium risk | Refer | Refer + enhanced verification | Decline |
| High risk | Decline (or hold for investigation) | Decline | Decline |

**Integration pattern:** fraud screening is usually a **synchronous, pre-decision** call (blocks the application flow briefly) for real-time channels, with a **secondary async batch re-screen** against updated watchlists/typology models — document both paths explicitly; they have different latency SLAs and different fallback behavior.

---

## 5. External Data & Enrichment

| Data source | What it provides | Typical integration | Regional note |
|---|---|---|---|
| Credit bureau | Credit history, existing debt, inquiry history, default/delinquency records | SOAP or REST, often synchronous with strict latency SLA | Vietnam: CIC (Credit Information Center, State Bank of Vietnam); also private bureaus (e.g. PCB). AU/NZ: Equifax, illion. Broader APAC/global: Experian, TransUnion |
| Open banking / bank statement data | Verified income and cash-flow behavior beyond bureau data | REST, consent-driven (open banking API or statement-scraping/aggregator) | Regulatory maturity varies sharply by market — confirm open banking regime applies before assuming API access exists |
| eKYC / identity verification | Document authenticity, liveness/biometric match, identity data extraction | REST, often vendor SDK + backend verification call | National ID integration varies by country (e.g. VNeID in Vietnam) — confirm before assuming a government identity API is available |
| Alternative data | Telco payment history, utility payment history, e-commerce/behavioral data | REST, usually a data broker/aggregator | Most valuable for thin-file / no-bureau-history applicants |
| Sanctions / PEP screening | Regulatory watchlist match | REST, synchronous, mandatory pre-decision | Screening lists are jurisdiction-specific; confirm which lists are in scope (local + international, e.g. OFAC) |

### Data mapping & lineage — the BA artifact this domain most often needs

For every external data point consumed in a decision, document:

| Field (internal) | Source field (external) | Source system | Transformation | Used in | PII classification |
|---|---|---|---|---|---|
| `applicant.creditScore` | `CreditScore` | CIC bureau response | Direct map, normalize to internal 300–850 scale | Credit assessment | Sensitive |
| `applicant.monthlyIncome` | `avgMonthlyCredit` | Bank statement aggregator | 6-month average, exclude one-off transfers > 3x median | Affordability check | Sensitive |
| `applicant.identityVerified` | `livenessScore ≥ 0.95 AND docMatch == true` | eKYC vendor | Derived boolean from two vendor fields | Fraud gate | PII |

This table is the single most valuable artifact for audit, dispute resolution ("why was I declined"), and impact analysis when a vendor changes their response schema — treat it as a living document, not a one-time design artifact. Cross-reference `specs-design.md` §8 (Data Dictionary) for the full field-level spec once the mapping is confirmed.

---

## 6. Credit Policy — Business Rule Inventory

Apply the same business-rule-inventory technique as `reverse-engineering.md` §3, scoped to credit policy:

| Rule ID | Rule | Source (policy doc / rules engine) | Trigger | Outcome |
|---|---|---|---|---|
| CR-001 | Decline if bureau shows active default > 90 days in last 24 months | Credit Policy v3.2 §4.1 | Bureau pull returns default flag | Auto-decline |
| CR-002 | Refer to manual review if debt-to-income > 50% | Credit Policy v3.2 §4.3 | DTI calculation post-income-verification | Refer |
| CR-003 | Maximum 2 active unsecured loans per customer | Credit Policy v3.2 §5.1 | Internal account lookup | Auto-decline if exceeded |

Flag any rule found embedded in code/config but **not** traceable to a written policy document as a high-priority gap — undocumented credit-decision logic is both an audit risk and a fair-lending risk.

---

## 7. Regulatory Touchpoints

Credit risk and anti-fraud work intersects heavily with banking controls. Don't duplicate that lens here — run `ba:banking-controls-check` (from this repo's `ba/` namespace) against any credit-scoring or fraud-screening spec, specifically:

- **KYC/AML/CTF** — identity verification, sanctions screening (§4, §5)
- **Data Privacy & Security** — bureau/alternative data is sensitive PII; confirm encryption, retention, and consent basis
- **Customer Communication** — adverse action / decline reason disclosure obligations (§3 explainability requirement)
- **Fraud & Operational Risk** — velocity controls, override audit trail, fallback behavior

---

## 8. Worked Example — Consumer Loan Decisioning

**Context:** Specifying the decisioning step for a digital consumer loan product. Applicant submits online; no existing relationship with the bank (application scorecard, thin-file risk present).

**Current-state analysis (using `reverse-engineering.md` technique):** existing decisioning service calls the bureau (SOAP, legacy contract, ~2s p95 latency) synchronously, then an internal rules engine (Drools) applies policy rules, with no separate fraud engine call today — fraud checks are manual, post-approval, sampling-based.

**Gap identified:** no pre-decision fraud screening — flagged as a high-priority gap given rising synthetic-identity fraud in the unsecured consumer segment.

**Proposed solution (using `system-design.md` decision-table technique):**

| Option | Pros | Cons | Recommended |
|---|---|---|---|
| Add sync fraud-engine call before credit assessment | Blocks fraud early, before bureau cost is incurred | Adds latency to every application | ✅ |
| Fraud check async, post-approval | No added latency | Money/product already offered before fraud caught | ❌ |
| Fraud check orchestrated via Camunda alongside credit assessment (parallel gateway) | Runs fraud + credit concurrently, minimizes added latency, gives auditable process-instance visibility per application | Requires orchestration engine the team doesn't currently run | ✅ (if team has Camunda/Zeebe capability) |

**Decision:** Phase 1 — synchronous fraud call before bureau call (fail fast on cheap fraud check before paying for a bureau pull). Phase 2 — migrate to Camunda-orchestrated parallel gateway once the team has orchestration capability, per the pattern in `system-design.md` §2 (Camunda BPMN / Zeebe).

**Data mapping produced:** device fingerprint score, bureau credit score, bureau inquiry count (last 90 days), and bank-statement-derived income — each mapped per the §5 template, each classified for PII sensitivity, each traced to the decision matrix in §4.

---

## 9. Key Principles

| Principle | Why It Matters |
|---|---|
| **Every declined-applicant reason must be explainable** | Regulatory disclosure obligations and fair-lending risk — a score without reason codes is not a shippable feature |
| **Fail closed, not open, on decisioning-service failure** | A timeout that silently approves a loan is a far worse failure mode than one that delays a decision |
| **Treat thresholds as policy config, not spec content** | Specs should reference the policy source, not hardcode a number that will drift out of sync |
| **Fraud and credit are separate scores combined by an explicit matrix** | The most common spec gap in this domain is describing each score in isolation and leaving the combination logic implicit |
| **Data lineage is the artifact, not an afterthought** | External data feeding a credit decision needs traceable, auditable mapping — this is what a dispute investigation or regulator will ask for first |
