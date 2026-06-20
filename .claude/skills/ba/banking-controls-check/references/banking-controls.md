# Banking Controls Reference — Detailed Checklists

## Table of Contents
1. [KYC / AML / CTF Controls](#1-kyc-aml-ctf)
2. [Auditability & Traceability Controls](#2-auditability)
3. [Segregation of Duties (SoD)](#3-sod)
4. [Payment Rail Controls](#4-payment-rail)
5. [Customer Communication Obligations](#5-customer-comms)
6. [Data Privacy & Information Security](#6-data-privacy)
7. [Fraud & Operational Risk Controls](#7-fraud-risk)
8. [Regulatory Reference Index](#8-regulatory-index)

---

## 1. KYC / AML / CTF Controls

### Regulatory basis
- AU: AML/CTF Act 2006, AUSTRAC reporting obligations
- SG: MAS Notice 626
- VN: Circular 09/2023/TT-NHNN

### Identity Verification (KYC)
- [ ] CDD (Customer Due Diligence) performed at onboarding — identity verified against government-issued document
- [ ] EDD (Enhanced Due Diligence) triggered for high-risk customers (PEPs, high-value transactions, high-risk jurisdictions)
- [ ] Identity verification re-triggered on significant account changes (new products, large limit increases)
- [ ] KYC status is a gating condition — no product activation without KYC pass
- [ ] Biometric match rate threshold defined and enforced (typically > 99% for automated pass)
- [ ] KYC check result and evidence stored with immutable timestamp

### AML / CTF Transaction Monitoring
- [ ] Transaction monitoring rules defined for the feature (velocity, amount thresholds, pattern detection)
- [ ] Threshold Report (TTR) triggers defined: AU threshold is AUD 10,000 cash or physical currency
- [ ] Suspicious Matter Report (SMR) workflow defined — who flags, who reviews, what's the SLA
- [ ] Sanctions screening applied at onboarding and on each significant transaction (OFAC, UN, AU DFAT lists)
- [ ] PEP (Politically Exposed Person) screening applied at onboarding
- [ ] Ongoing monitoring: re-screen triggered on periodic review cycle or triggered by behaviour change
- [ ] No tipping-off: system must not notify the customer that an SMR was filed

### Common AML Gaps in Digital Banking
| Gap | Risk | Remediation |
|---|---|---|
| Feature bypasses KYC gate for "convenience" | Customer not verified → fraud, AML breach | Enforce KYC status check as prerequisite for all product activations |
| New transfer type has no AML rule | Unmonitored channel → structuring risk | Add transfer type to monitoring ruleset before go-live |
| Customer notified of hold before AML review completes | Tipping-off violation | Hold notification until AML review status finalised |
| Cash-equivalent feature (gift cards, crypto) with no TTR trigger | Regulatory breach | Define TTR threshold and reporting workflow explicitly |

---

## 2. Auditability & Traceability Controls

### Regulatory basis
- AU: APRA CPS 234, Banking Act 1959, ASIC RG 255
- All: PCI-DSS 10 (log management)

### Event Logging Requirements
- [ ] Every state change in the customer journey produces an immutable audit log entry
- [ ] Every privileged/admin action is logged with actor identity, timestamp, and before/after state
- [ ] Every payment initiation, modification, and cancellation is logged with full payload hash
- [ ] Log entries include: event type, actor ID, customer ID, account ID, timestamp (UTC), IP, device fingerprint, correlation ID
- [ ] Logs are tamper-evident: stored in append-only system, hash-chained where possible
- [ ] Log retention period meets regulatory minimum: AU = 7 years for financial records; vary by jurisdiction

### Correlation & Traceability
- [ ] Every API call carries a unique `X-Correlation-ID` propagated across all downstream services
- [ ] Correlation ID written to all log entries — end-to-end trace of a customer transaction is possible
- [ ] Payment instruction carries a trace from customer initiation through to settlement confirmation
- [ ] Error events include enough context to reconstruct the full transaction state at point of failure

### Regulatory Reporting
- [ ] Reporting obligations identified for the feature (AUSTRAC, ASIC, RBA, APRA)
- [ ] Data captured in the feature is reportable in the required format (field mapping documented)
- [ ] Reporting pipeline exists and is included in scope (not assumed to be pre-existing)
- [ ] Report generation and submission is auditable — who ran it, when, what was submitted

### Audit Log Anti-Patterns to Flag
| Anti-pattern | Risk |
|---|---|
| Logs contain plaintext PII or card numbers | Privacy breach + PCI violation |
| Logs deleted or rotated after 30 days | Regulatory breach (7-year rule) |
| Log entry has no correlation ID | End-to-end trace impossible for disputes or incidents |
| Admin actions not logged | Insider fraud risk, audit finding |
| Logs stored in same system as data | Single point of compromise |

---

## 3. Segregation of Duties (SoD)

### Core Principle
No single individual should be able to: initiate, approve, and execute a high-risk transaction or configuration change. This applies to both human actors and system processes (automated approvals require equivalent controls).

### SoD Checklist

**Payment & Fund Movement**
- [ ] Payment initiation and payment approval are held by different roles
- [ ] High-value payment threshold defined — above threshold requires second approver
- [ ] Bulk payment upload and bulk payment approval separated
- [ ] Refund/reversal initiation and refund/reversal approval separated
- [ ] Manual override of payment limit requires dual approval + audit log

**Account Management**
- [ ] Account opening and account activation separated (or auto-activation has compensating AML control)
- [ ] Credit limit increase: request, credit assessment, and approval by different roles
- [ ] KYC override (manual pass) requires second-level approval and documented rationale
- [ ] Account closure initiated by customer but executed by ops — not auto-executed

**System Administration**
- [ ] Production config changes require change management approval (PICC), not ad-hoc deployment
- [ ] Database access for production data requires separate approval from development access
- [ ] Privileged API keys are not shared across roles — scoped to minimum required permissions

### SoD Risk Matrix

| Operation | Required separation | High-value threshold (AU) |
|---|---|---|
| Domestic payment | Initiation / Approval | > AUD 50,000 |
| International wire | Initiation / Approval / Compliance review | > AUD 10,000 (AML threshold) |
| Bulk payment file | Upload / Approval | Any amount |
| Credit limit change | Request / Assessment / Approval | > AUD 10,000 increase |
| KYC manual override | Operator / Supervisor | Any |
| Refund/reversal | Initiation / Approval | > AUD 1,000 |

### Compensating Controls (when strict SoD is not feasible)
When a process cannot enforce full SoD (e.g., small team, automated system), document compensating controls:
- Enhanced audit logging of every action by the single actor
- Post-hoc supervisory review within 24 hours
- Hard system limits that cannot be overridden by that role

---

## 4. Payment Rail Controls

### Regulatory basis
- AU: NPP Regulations, BECS rules (Australian Payments Network), RBA Payment System Framework
- International: SWIFT gpi rules, FATF Recommendation 16 (wire transfer)
- Card: PCI-DSS, Visa/Mastercard operating rules

### Idempotency & Duplicate Prevention
- [ ] Every payment endpoint accepts and requires an idempotency key (`Idempotency-Key` header)
- [ ] Idempotency key format and generation pattern documented (UUID v4 recommended)
- [ ] Server stores idempotency key for at least 24 hours; duplicate requests return original response
- [ ] Response on duplicate: HTTP 409 Conflict with original transaction reference
- [ ] Idempotency behaviour tested: same key, same payload → same result; same key, different payload → 422 Unprocessable

### Payment Limit Enforcement
- [ ] Daily transfer limit defined and enforced per customer tier
- [ ] Single transaction limit defined per payment type
- [ ] Limit enforcement is server-side (not UI-only)
- [ ] Limit override requires SoD-compliant approval (see Lens 3)
- [ ] Limit breach attempt is logged and potentially triggers fraud review

### Settlement & Finality
- [ ] Settlement finality rule defined: at what point is the payment irrevocable?
- [ ] Pre-settlement cancellation window defined (if applicable)
- [ ] Failed settlement behaviour: customer notification, balance reconciliation, retry logic
- [ ] NPP (OSKO) payments: real-time confirmation to customer; no settlement delay messaging

### Payment Instruction Data Quality
- [ ] BSB + Account Number validation before submission (Luhn check for cards, BSB registry lookup)
- [ ] PayID resolution confirmed before fund transfer
- [ ] SWIFT BIC validation for international transfers
- [ ] Beneficiary name verification (CoP — Confirmation of Payee) where applicable
- [ ] Payment reference field: character limit, allowed characters, and sanitisation defined

### Payment Rail-Specific Rules
| Rail | Key control requirement |
|---|---|
| NPP / OSKO | Real-time 24/7; idempotency critical; max payload AUD 999,999,999 |
| BECS (Direct Entry) | Batch processing; file format DEX; 2-business-day settlement; reversal rules |
| SWIFT (international) | FATF Rec 16 — originator and beneficiary info required; AML screening pre-send |
| Card payment | PCI-DSS tokenisation; no PANs in logs; 3DS2 for card-not-present |
| BNPL | Repayment schedule disclosure; hardship provisions; ASIC hardship notification trigger |

---

## 5. Customer Communication Obligations

### Regulatory basis
- AU: National Consumer Credit Protection Act (NCCP), Banking Code of Practice, ASIC hardship provisions
- AU: ePayments Code (AFCA dispute resolution)
- VN: SBV Circular 36/2012 on customer communication

### Disclosure Requirements
- [ ] Key Feature Disclosure (KFD) or Product Disclosure Statement (PDS) delivered at application or pre-activation
- [ ] Fee and charge schedule disclosed before commitment
- [ ] Interest rate disclosure (comparison rate, total cost of credit) before loan acceptance
- [ ] Cooling-off period offered and clearly communicated where legally required (14 days for most credit products in AU)
- [ ] Terms and conditions version-controlled — customer accepts current version at sign-up and on material change

### Decision Notifications
- [ ] Approval: customer notified with full terms, account details, and next steps
- [ ] Rejection: customer notified with reason (at a level allowed by AML tipping-off rules) and right to seek review
- [ ] Variation: customer notified of any material change to their product (rate change, limit change, fee change) with required notice period
- [ ] Hardship: customer experiencing financial hardship must be notified of hardship assistance options — NCCP Part 4-2

### Transaction Notifications
- [ ] Debit notification: customer receives confirmation for every debit > threshold (varies by bank policy, typically > $0)
- [ ] Failed payment: customer notified of failed direct debit with reason and retry information
- [ ] Suspicious activity: fraud hold notifications timed to avoid tipping-off but still inform customer within regulatory window
- [ ] Account close: customer notified with required notice period; statement of final balance issued

### Communication Channel Requirements
- [ ] Customer's preferred communication channel honoured (email, SMS, push, mail)
- [ ] Accessibility: communications meet WCAG 2.1 AA for digital channels
- [ ] Language: plain English (or applicable language); Flesch-Kincaid reading level appropriate for target segment
- [ ] Opt-out: marketing communications include unsubscribe mechanism; transactional communications cannot be opted out

### Common Customer Communication Gaps
| Gap | Regulatory risk |
|---|---|
| Feature activates without disclosure delivery | NCCP breach; ePayments Code breach |
| Rejection message reveals AML investigation | Tipping-off violation |
| Rate change without 30-day notice | Banking Code of Practice breach |
| Hardship request with no response within 21 days | NCCP breach |
| Push notification suppressed by OS but no fallback | Customer harm; dispute liability |

---

## 6. Data Privacy & Information Security

### Regulatory basis
- AU: Privacy Act 1988, Australian Privacy Principles (APPs 1–13)
- EU/international: GDPR (if serving EU customers)
- SG: PDPA 2012
- VN: Decree 13/2023/ND-CP (personal data protection)
- All: PCI-DSS v4.0 (for card data)

### PII Handling
- [ ] All PII fields identified in the data model: name, DOB, address, TFN, phone, email, biometric data, account numbers
- [ ] PII classified by sensitivity: Sensitive (biometric, health, TFN) vs. Personal (name, email)
- [ ] PII collected only if there is a stated purpose and legal basis (APP 3)
- [ ] PII not retained beyond the stated retention period (APP 11); deletion or anonymisation scheduled
- [ ] PII not disclosed to third parties without consent or legal basis (APP 6)

### Data Security
- [ ] PII encrypted at rest (AES-256 minimum) and in transit (TLS 1.2+)
- [ ] Card data: PAN never stored post-authorisation (PCI-DSS); tokenisation required
- [ ] PII masked in: API responses (show last 4 digits only), application logs, error messages, support screens
- [ ] Access to PII is role-based and logged (who accessed what, when)
- [ ] Data breach notification procedure defined: 30-day OAIC notification obligation (AU)

### Cross-Border Transfer
- [ ] Identify if feature sends data outside Australia (cloud hosting, third-party APIs, offshore support)
- [ ] Cross-border disclosure in privacy policy if data leaves AU
- [ ] Offshore recipient assessed for equivalent privacy protection (APP 8)
- [ ] SG/VN: data localisation requirements assessed

### PCI-DSS Quick Checklist (card-touching features)
- [ ] PAN never stored in full post-authorisation
- [ ] PAN masked in all display contexts (first 6, last 4 only)
- [ ] CVV/CVC never stored
- [ ] Card data in transit encrypted (TLS 1.2+)
- [ ] Tokenisation applied for recurring payments
- [ ] Access to cardholder data limited to specific authorised roles
- [ ] All access to cardholder data logged

---

## 7. Fraud & Operational Risk Controls

### Velocity Controls
- [ ] Failed authentication: lockout after N attempts (typically 5); lockout duration and unlock procedure defined
- [ ] Payment velocity: maximum N payments per day/hour per customer; alert or block above threshold
- [ ] New payee: cooling period (e.g., 24-hour delay) or additional verification for first payment to new beneficiary
- [ ] Device change: re-authentication required when new device detected; notification to registered channels

### Anomaly Detection
- [ ] Feature outputs feed into fraud scoring engine (if available)
- [ ] Unusual transaction patterns trigger review queue (large amounts, unusual hours, new geography)
- [ ] Account takeover signals defined: rapid profile changes, failed login spikes, new device + immediate high-value transfer

### Manual Override Controls
- [ ] Manual overrides of system decisions (fraud holds, limit blocks) require:
  - Dual approval (SoD — see Lens 3)
  - Documented justification
  - Audit log entry with operator ID
- [ ] Override of automated fraud decline cannot be done by the same operator who triggered the original case

### Fallback & Resilience
- [ ] Degraded mode defined: what happens if payment rail is unavailable? (queue, reject, or partial service)
- [ ] Timeout handling: what is the customer experience when a downstream system times out?
- [ ] Retry logic with backoff: payment retries must not cause duplicate payments (idempotency — see Lens 4)
- [ ] Circuit breaker pattern: service degrades gracefully instead of cascading failure

### Operational Risk — Key Triggers
| Trigger | Required control |
|---|---|
| New payment type | Idempotency + velocity + limit controls before go-live |
| New customer segment (e.g., business accounts) | SoD review + updated KYC/AML rules |
| Third-party API integration | Vendor risk assessment + API security review |
| Manual process removed (automation) | Compensating control audit + SoD review |
| New data type collected | PII classification + privacy impact assessment |

---

## 8. Regulatory Reference Index

| Regulation | Jurisdiction | Scope | Key BA trigger |
|---|---|---|---|
| AML/CTF Act 2006 | AU | Anti-money laundering and counter-terrorism financing | Any feature involving fund movement or new customer onboarding |
| Privacy Act 1988 (APPs) | AU | Personal information handling | Any feature collecting, storing, or transmitting personal data |
| NCCP Act 2009 | AU | Consumer credit obligations | Any lending, BNPL, or credit facility feature |
| Banking Code of Practice | AU | Customer treatment standards | Any customer-facing feature |
| APRA CPS 234 | AU | Information security for regulated entities | Any feature touching core banking or customer data |
| ePayments Code | AU | Electronic payment dispute resolution | Any payment feature accessible to consumers |
| PCI-DSS v4.0 | Global | Card data security | Any feature touching card numbers or CVV |
| NPP Rules | AU | New Payments Platform operations | Any OSKO/PayID feature |
| PDPA 2012 | SG | Personal data protection | Any feature serving Singapore customers |
| GDPR | EU | Personal data rights | Any feature serving EU residents |
| Decree 13/2023 | VN | Personal data protection | Any feature serving Vietnam customers |
| SBV Circular 09/2020 | VN | Internet banking security | Any digital banking feature for VN market |
| MAS TRM 2021 | SG | Technology risk management | Any feature for Singapore banking operations |
