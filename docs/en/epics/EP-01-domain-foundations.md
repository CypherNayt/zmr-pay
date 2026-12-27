---
id: EP-01
title: Domain Foundations
status: proposed
priority: MVP
milestone: v0.1.0
language: en
source_version: 1
---

# EP-01 — Domain Foundations

## 1. Context

Invoice accounting needs exact amounts, validated destinations and unambiguous output identities.

## 2. Objective

Provide independently testable domain primitives without infrastructure coupling.

## 3. Business Value

Prevent rounding errors, invalid destinations and identity collisions.

## 4. Scope

- [ ] Monetary amounts
- [ ] Payment addresses
- [ ] Deposit identities

## 5. Out of Scope

Invoice lifecycle, persistence, RPC integration, settlement and webhooks.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-01-001 | Monetary arithmetic is exact and checked. |
| BR-EP-01-002 | Addresses satisfy network and receiver policy. |
| BR-EP-01-003 | Deposit identity distinguishes network, transaction, pool and output. |

## 7. Domain Concepts

MonetaryAmount, PaymentAddress, DepositId, Network and ShieldedPool are proposed value objects.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-001](../user-stories/US-001-monetary-amount.md) | Monetary Amount | MVP | proposed |
| [US-002](../user-stories/US-002-payment-address.md) | Payment Address | MVP | proposed |
| [US-003](../user-stories/US-003-deposit-identity.md) | Deposit Identity | MVP | proposed |

## 9. Dependencies

No prior epic. Protocol-compatible address decoding and RPC contract evidence are required for relevant stories.

## 10. Security and Privacy

Reject malformed external inputs; never require spending keys. Avoid logging sensitive addresses.

## 11. Risks and Open Questions

Protocol limits, receiver policy and Orchard identity semantics require verification before approval.

## 12. Acceptance Criteria

- [ ] All three stories satisfy their acceptance criteria.
- [ ] Domain primitives are testable without a running node or database.

## 13. Definition of Done

- [ ] All required stories completed.
- [ ] Tests, CI and review pass.
- [ ] Relevant ADRs and documentation updated.

## 14. Diagrams

![Proposed domain foundations](../../assets/diagrams/domain/domain-foundations.svg)

[Editable Excalidraw source](../../assets/diagrams/domain/domain-foundations.excalidraw)

## 15. References

- [Vision](../VISION.md)
- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
