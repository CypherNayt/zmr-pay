---
id: EP-02
title: Invoice Management
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# EP-02 — Invoice Management

## 1. Context

Merchants need exact, independently identifiable payment requests with a unique destination and a clear deadline. EP-01 supplies domain value objects. Regtest demonstrated two watch-only addresses and one confirmed Sapling payment; mainnet-compatible Orchard remains a validation task.

## 2. Objective

Define an Invoice aggregate and application contracts for creation, unique address allocation, scoped retrieval and expiration.

## 3. Business Value

Merchants can request and identify payments without giving ZMR Pay spending keys. Integrators can rely on predictable invoice terms and queries.

## 4. Scope

- [ ] Create invoices with strictly positive ZMR amounts.
- [ ] Allocate and reserve one unique receiving destination per invoice.
- [ ] Retrieve merchant-owned invoices and consistent read models.
- [ ] Define immutable expiration and preserve observation after the deadline.

## 5. Out of Scope

Payment accounting, confirmation thresholds, reorganization and late-payment settlement (EP-03); actual RPC (EP-04); REST/authentication (EP-05); webhooks (EP-06); durable production infrastructure (EP-10); refunds, fiat conversion and checkout UI.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-02-001 | Invoices request a strictly positive exact amount and have immutable terms. |
| BR-EP-02-002 | Each invoice has an exclusive receiving destination assigned by the configured watch-only provider. |
| BR-EP-02-003 | Successful creation is atomic from the caller’s perspective; retries cannot create duplicate invoices. |
| BR-EP-02-004 | Retrieval is merchant-scoped and side-effect free. |
| BR-EP-02-005 | Expiration does not invalidate settlement, release addresses or disable payment observation. |

## 7. Domain Concepts

Proposed aggregate root: Invoice. Immutable terms include InvoiceId, MerchantId, Network, MonetaryAmount, PaymentAddress, created_at and expires_at. Settlement and deadline indicators are separate. InvoiceRepository, AddressProvider and Clock are application ports. In-memory implementations support the first domain tests. Production allocation and durable concurrency guarantees require later adapter validation.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-004](../user-stories/US-004-create-invoice.md) | Create an Invoice | MVP | proposed |
| [US-005](../user-stories/US-005-unique-payment-address.md) | Allocate a Unique Payment Address | MVP | proposed |
| [US-006](../user-stories/US-006-get-invoice.md) | Consult an Invoice | MVP | proposed |
| [US-007](../user-stories/US-007-invoice-expiration.md) | Define Invoice Expiration | MVP | proposed |

## 9. Dependencies

| Dependency | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Amount and address invariants | Yes for full implementation |
| EP-04 | Real wallet adapter | No for domain tests; yes for end-to-end release |
| EP-10 | Durable storage and operational recovery | No for domain prototype; yes for production |

The four stories describe one cohesive capability and may be refined together. EP-03 owns deposit identity accounting and settlement transitions.

## 10. Security and Privacy

Reject untrusted amounts, destinations and timestamps. Enforce scope and address exclusivity. Never request spending keys or seeds. Protect financial metadata and avoid leaking invoice existence. Fail safely on timeouts and inconsistent storage.

## 11. Risks and Open Questions

| Risk or question | Resolution |
|---|---|
| Ambiguous wallet allocation or database failure | Specify recovery and reservation persistence before production. |
| Wrong wallet or network | Validate context and receiver policy; test actual Orchard behavior. |
| Deadline and settlement conflict | Use separate indicators; specify late-payment policy in US-014. |
| Storage concurrency | Test atomic reservations and idempotency with production adapter. |

## 12. Acceptance Criteria

- [ ] US-004 through US-007 meet their acceptance criteria at their applicable level.
- [ ] Domain tests can run without node, wallet or database.
- [ ] No failed creation is returned as payable; scope and exclusivity are preserved.
- [ ] A deadline never discards an observed payment.

## 13. Definition of Done

- [ ] All four stories reviewed and implemented.
- [ ] Relevant tests and CI pass.
- [ ] Proposed ADRs and glossary are reconciled with accepted decisions.
- [ ] Later adapter, persistence and Orchard validation tasks are tracked explicitly.
- [ ] Documentation and diagram updated together.

## 14. Diagrams

![Proposed invoice aggregate and application ports](../../assets/diagrams/domain/invoice-aggregate.svg)

[Editable Excalidraw source](../../assets/diagrams/domain/invoice-aggregate.excalidraw)

The separate expiration and settlement indicators refine the earlier provisional lifecycle. Neither diagram is a final settlement specification.

## 15. References

- [Vision](../VISION.md)
- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [Domain Foundations](EP-01-domain-foundations.md)
