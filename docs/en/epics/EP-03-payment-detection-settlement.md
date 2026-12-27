---
id: EP-03
title: Payment Detection & Settlement
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# EP-03 — Payment Detection & Settlement

## 1. Context

Regtest validated a 5 ZMR Sapling deposit from a watch-only wallet, two independent invoice addresses, repeat observation and a 21-confirmation filter. Orchard, cursor recovery, reorg behavior and production readiness remain unverified. EP-02 defines immutable invoice terms and separate expiration/settlement dimensions.

## 2. Objective

Build an independently testable, deterministic payment accounting engine that attributes canonical deposits, tracks confirmation eligibility and reconciles failures and reorganizations without custody of merchant funds.

## 3. Business Value

Merchants can distinguish unpaid, underfunded, confirming and sufficiently confirmed invoices while retaining accurate records of excess and late funds.

## 4. Scope

- [ ] Detect an Incoming Payment
- [ ] Track Payment Confirmations
- [ ] Handle Partial Payments
- [ ] Handle Overpayments
- [ ] Handle Blockchain Reorganizations
- [ ] Prevent Duplicate Payment Accounting
- [ ] Handle Late Payments

## 5. Out of Scope

Actual wallet transport and scanning implementation (EP-04), REST API (EP-05), webhook delivery (EP-06), production storage/operations (EP-10), automatic refunds, custody, swaps and irreversible fulfillment guarantees.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-03-001 | Only validated canonical outputs attributed to a unique reserved receiver count. |
| BR-EP-03-002 | Monetary totals are checked and exact; deposit identity is output-level and network-scoped. |
| BR-EP-03-003 | Confirmed totals include only canonical outputs meeting the configured threshold. |
| BR-EP-03-004 | Expiration, excess, timing and observation availability are independent of financial settlement. |
| BR-EP-03-005 | Reconciliation may reverse Paid and produces corrective events; no new settlement on stale evidence. |
| BR-EP-03-006 | Deposit/accounting/checkpoint/event updates are recoverably atomic; replay does not duplicate credit. |
| BR-EP-03-007 | The gateway never spends funds or triggers automatic refunds. |

## 7. Domain Concepts

Invoice (EP-02), DepositId (EP-01), Deposit, PaymentObserver, ChainSnapshot, ConfirmationPolicy, SettlementSummary, ReconciliationService and ObservationCheckpoint are proposed concepts.

Let E be expected amount (>0), R total unique canonical received funds, and C the qualifying confirmed subset. For a valid current snapshot:

| Condition | Settlement |
|---|---|
| R = 0 | Pending |
| 0 < R < E | PartiallyPaid |
| R >= E and C < E | Confirming |
| C >= E | Paid |

Always 0 <= C <= R. Outstanding and excess are calculated separately for R and C with saturating-at-zero differences after checked totals. Expiration does not modify settlement. Late/unknown timing and unavailable observations are visible independently. Paid is a financial status, not a guarantee of irreversible settlement or permission to fulfill a late order.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-008](../user-stories/US-008-detect-incoming-payment.md) | Detect an Incoming Payment | MVP | proposed |
| [US-009](../user-stories/US-009-track-confirmations.md) | Track Payment Confirmations | MVP | proposed |
| [US-010](../user-stories/US-010-partial-payment.md) | Handle Partial Payments | MVP | proposed |
| [US-011](../user-stories/US-011-overpayment.md) | Handle Overpayments | MVP | proposed |
| [US-012](../user-stories/US-012-reorganization-handling.md) | Handle Blockchain Reorganizations | MVP | proposed |
| [US-013](../user-stories/US-013-idempotent-deposit-processing.md) | Prevent Duplicate Payment Accounting | MVP | proposed |
| [US-014](../user-stories/US-014-late-payment.md) | Handle Late Payments | MVP | proposed |

## 9. Dependencies

| Dependency | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Amount and output identity | Yes |
| [EP-02](EP-02-invoice-management.md) | Merchant-scoped, unique invoice destination | Yes |
| EP-04 | Wallet observations, synchronization and recovery | Yes for real-network validation |
| EP-10 | Durable checkpoint and event storage | Yes for production |

Start with fake ports, deterministic domain tests and synthetic chain fixtures. Implement US-008, US-009 and US-013 together as the core; refine US-010 and US-011, then validate US-012 and US-014 in a cohesive reconciliation flow. EP-06 consumes committed events later.

## 10. Security and Privacy

Validate identity, chain evidence, ownership and arithmetic. Use least privilege; keep viewing keys and wallet authentication secrets protected. Avoid leaking payment metadata. Fail closed during incomplete observation or recovery. Downstream integrations must understand corrective events and review flags.

## 11. Risks and Open Questions

| Risk | Mitigation or decision |
|---|---|
| Sapling-only Regtest proof | Test Orchard under mainnet-compatible rules before release. |
| Cursor replay or inconsistent pages | Verify adapter contracts, checkpoint scope and atomic persistence. |
| Stale chain or reorganization | Recover from verified ancestor or full rescan and expose availability. |
| Unreviewed confirmation threshold | Use 21 for proposed fixtures; approve actual production policy in ADR-0008. |
| Ambiguous deadline evidence | Review proposed inclusion timestamp proxy; Unknown when evidence is unavailable. |
| External fulfillment after reversal | Emit corrective records; merchants control fulfillment; no automatic refunds. |

## 12. Acceptance Criteria

- [ ] All seven User Stories satisfy their criteria at applicable levels.
- [ ] Settlement rules are deterministic for the same canonical snapshot.
- [ ] Replay, crash and replacement-chain scenarios preserve accounting integrity.
- [ ] Independent deadline, excess, timing and availability flags are exposed.
- [ ] No gateway component requires a spending key.

## 13. Definition of Done

- [ ] All seven stories reviewed and implemented.
- [ ] Unit, adapter and applicable Regtest tests pass, including failure and recovery cases.
- [ ] Production Orchard, real cursor and reorg validation gaps are explicitly tracked and resolved before production.
- [ ] Durable storage/event concurrency and recovery verified at applicable milestone.
- [ ] Security review, code review, CI, ADRs and documentation updated.

## 14. Diagrams

![Proposed payment accounting and settlement](../../assets/diagrams/domain/payment-settlement.svg)

[Editable Excalidraw source](../../assets/diagrams/domain/payment-settlement.excalidraw)

The state table is evaluated from current canonical totals. Reorganizations may reduce totals and reverse states. The diagram does not imply a linear, irreversible lifecycle.

## 15. References

- [Vision](../VISION.md)
- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [Invoice Management](EP-02-invoice-management.md)
