---
id: US-026
epic: EP-06
title: Process Duplicate and Out-of-Order Webhooks
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-026 — Process Duplicate and Out-of-Order Webhooks

## 1. User Story

**As an** integrator,  
**I want** to process authenticated duplicate and out-of-order notifications safely,  
**So that** my order workflow can converge on the latest evidence without repeated fulfillment or ignoring a settlement correction.

## 2. Context

At-least-once attempts and network failure can deliver the same event repeatedly, including with a fresh signature or across multiple subscriptions. Independent deliveries may arrive out of order. An event snapshot is historical and Paid can be reversed.

## 3. Scope

Define receiver integration contract and reference tests/example, not a merchant checkout implementation. Verify signature and timestamp before parsing, then schema and expected merchant/subscription/network/invoice association. Store a durable inbox unique by trusted issuer/merchant scope and event_id (not delivery_id alone), an immutable event payload fingerprint, and a per-invoice highest applied event_sequence. Compare numeric sequence, not event time, lexicographic text, or opaque REST revision. The receiver can use a separate delivery audit record; dedup business processing across subscriptions only if events originate from the same trusted issuer and merchant.

Persist verified receipt with projection update and downstream business intent in one transaction (or validated recoverable equivalent). Acknowledge with 2xx only after durable acceptance; if duplicate already accepted, return 2xx even when original response was lost. Same event ID with different body, or same invoice sequence with different identity, is a protocol conflict: quarantine, avoid effects, alert; reject with documented non-2xx. A stale event is retained/audited and acknowledged after durable dedup; never overwrite newer projection. If a sequence gap is detected, record it, accept latest snapshot as historical information, and retrieve current owner-scoped invoice via authenticated EP-05 GET outside the receipt transaction; do not assume sequence is contiguous across subscription activation. Use a separate reconciliation workflow, durable processing intent and monotone event high-water mark; REST revision is opaque and must not be cast to an event sequence. A GET result does not overwrite that event cursor. Re-check current state and merchant policy before fulfillment; never treat old Paid or expired, late/unknown, or unavailable evidence as sufficient. Even fresh Paid can be reversed before fulfillment; application owns residual risk, corrective handling and external action idempotency.

Retain dedup identities (or equivalent compact tombstones) for at least all automatic retry/redrive windows; coordinate retention and reject/redrive policy so removing old records cannot rerun irreversible work. External fulfillment uses a stable merchant order action idempotency key and transactional intent/outbox; an arbitrary non-idempotent external system cannot be guaranteed exactly once.

## 4. Out of Scope

Building merchant checkout, guaranteeing exactly-once external side effects or irreversible blockchain finality, auto-refunds, automatic cancellation of shipped goods, cross-merchant event aggregation.

## 5. Business Rules

- BR-01: Authenticate raw bytes and freshness first (US-024); reject unknown schema and routing scope before acceptance. A duplicate with invalid signature is still denied.
- BR-02: Durably deduplicate by issuer/merchant and event_id, preserving payload fingerprint and per-invoice sequence; delivery ID is a transport identity. Concurrent receipts of identical events produce at most one logical receipt and one business intent.
- BR-03: Apply only higher invoice event sequences to event projection; store lower sequences for audit without undoing newer data. Conflicting identities or same ID with altered body are quarantined rather than silently accepted.
- BR-04: Acknowledge only after durable receipt and transactionally saved effects/intent; duplicate or older valid events may be acknowledged once safely recorded. Transient receiver storage failure returns non-2xx, allowing sender retry.
- BR-05: Do not rely solely on historical Paid or sequence order for fulfillment. Use authenticated current GET and explicit merchant policy, block normal fulfillment when stale/unavailable or late/unknown/review-required, and handle corrections even after external effects.
- BR-06: Durable audit, retention and replay windows must align. Stable external action key and recoverable outbox avoid repeated order actions where downstream supports idempotency; no exactly-once external guarantee.

## 6. Domain Model

Reference receiver: EventInbox, EventFingerprint, InvoiceEventProjection, HighestAppliedSequence, OrderActionIntent and reconciliation reader. These are integrator responsibilities, not a new domain aggregate or required database technology in ZMR Pay.

### Invariants

- INV-01: A duplicate logical event cannot produce a second processing intent.
- INV-02: A lower sequence cannot regress the event projection; a higher corrective event can change Paid to Confirming/Pending.
- INV-03: An acknowledged receipt survives restart; historical events do not prove current payable/fulfillable state.

## 7. Acceptance Criteria

- [ ] AC-01: Valid first receipt persists event and intent atomically; duplicate across multiple attempts/subscriptions returns 2xx without additional logical effect.
- [ ] AC-02: An invalid signature, invalid scope or incompatible schema fails before business processing; conflicting fingerprint/sequence is quarantined and reported.
- [ ] AC-03: Out-of-order lower sequence is recorded without overwriting newer projection; higher correction reverses prior Paid when appropriate.
- [ ] AC-04: Failure before receipt commit returns non-2xx; restart after commit with lost acknowledgment returns 2xx for duplicate without reprocessing.
- [ ] AC-05: Gap or historical/unavailable/late/unknown snapshot triggers appropriate reconciliation/review; reference guide demonstrates current authenticated read and stable external action key, with retention and residual risk documented.

## 8. BDD Scenarios

```gherkin
Feature: Consume duplicate and out-of-order webhooks

  Scenario: Duplicate across subscriptions (AC-01)
    Given a verified event is received from the same issuer and merchant
    When two eligible subscription deliveries carry the same event ID and bytes
    Then one logical receipt and at most one business intent are committed
    And both accepted deliveries are acknowledged

  Scenario: Reject invalid or conflicting events (AC-02)
    Given an event ID already exists with a committed fingerprint
    When a validly signed event reuses it with different bytes
    Then the conflict is quarantined and no duplicate effect occurs
    Given a forged duplicate or incorrect merchant association
    When it is received
    Then it is rejected before business processing

  Scenario: Corrective event arrives before original (AC-03)
    Given sequence 8 is a verified corrective Confirming snapshot
    When sequence 8 is accepted before sequence 7 reporting Paid
    Then sequence 7 is retained for audit only
    And the projected settlement remains Confirming

  Scenario: Higher correction after Paid (AC-03)
    Given sequence 7 reporting Paid is projected
    When sequence 8 changes settlement to Pending after a reorg
    Then the new projection is Pending
    And a corrective workflow may be recorded without pretending goods are returned

  Scenario: Crash and lost response (AC-04)
    Given a receiver fails before committing a verified receipt
    When it receives the event again
    Then it can commit it once
    Given the commit succeeded but acknowledgment was lost
    When delivery is retried
    Then it returns 2xx without another business intent

  Scenario: Historical event with missing updates (AC-05)
    Given a Paid event arrives with a sequence gap
    When the receiver obtains an authenticated current invoice view
    And observation is unavailable or review is required
    Then ordinary fulfillment is not automatically authorized
    And the event high-water mark is not replaced with the opaque REST revision
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Numeric sequence comparison, fingerprint conflict, scope and projection | AC-01–03 |
| Application | Inbox transaction, dedup and crash injection, action intent | AC-01–05 |
| Integration | Sample receiver, signed retries, reordering and fake API reconciliation | AC-01–05 |
| Documentation review | Retention, safe fulfillment and residual risks | AC-05 |

## 10. Implementation Tasks

- [ ] Define receiver contract and deterministic test vectors with signing/delivery stories.
- [ ] Write out-of-order, duplicate and acknowledgment-loss tests first.
- [ ] Implement reference integration example or executable test receiver using inbox and persistent intent.
- [ ] Document API reconciliation, retention, review and external action idempotency; verify examples in CI.

## 11. Security & Privacy

Verify before acknowledging any purported duplicate. Scope issuer and merchant in storage, protect payload fingerprints and audit, and redact sensitive fields. Do not use a historical event alone to trigger irreversible actions. Operators need corrective workflow for previously fulfilled orders.

## 12. Dependencies

US-019–022 for authenticated invoice reads and exact wire contract; US-023–025 event, signing and delivery; US-012–014 reorg/replay/timing; EP-09 may provide production SDKs later.

## 13. Open Questions

Approve issuer identity and dedup namespace, retention/redrive limits, documented receiver error handling, same-sequence conflict strategy, reference receiver storage and reconciliation examples. Merchant-specific fulfillment remains outside gateway guarantee.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and HTTP integration tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Webhook contract, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-06](../epics/EP-06-webhook-notifications.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [EP-05](../epics/EP-05-rest-api.md)
- [US-012](US-012-reorganization-handling.md)
- [US-013](US-013-idempotent-deposit-processing.md)
