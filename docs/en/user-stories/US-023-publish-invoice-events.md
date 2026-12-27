---
id: US-023
epic: EP-06
title: Publish Invoice Events
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-023 — Publish Invoice Events

## 1. User Story

**As an** integrator,  
**I want** to receive a versioned notification when an owned invoice meaningfully changes,  
**So that** my application can react to verified payment progress and corrective updates without continuously polling.

## 2. Context

US-013 commits a durable domain event with its invoice revision and observation checkpoint; US-012 can reverse a prior Paid state; US-014 requires late and unknown timing to remain visible. Webhooks are a projection of committed facts, not an additional settlement engine.

## 3. Scope

Define a single proposed versioned external event type invoice.updated for the MVP. Emit it on committed invoice creation and meaningful changes to canonical amounts, settlement, expiration, timing/review, or observation availability; a verified reorg affecting invoice evidence also emits a corrective update even if the settlement label remains the same. No event for an identical replay or unchanged scan/tip advance alone. No mempool credit. One logical event per committed externally meaningful revision, with a stable event_id and a strictly increasing per-invoice event_sequence; this sequence is independent of the opaque EP-05 revision. Record the event and its eligible merchant subscription delivery intent(s), or use a recoverable idempotent fan-out from the durable journal with captured routing eligibility. An intentional new subscription does not implicitly replay history.

Proposed event body (synthetic invoice; no live credentials or address):
```json
{
  "schema_version": 1,
  "event_id": "evt_demo_002",
  "type": "invoice.updated",
  "occurred_at": "2030-01-01T12:30:00Z",
  "invoice_id": "inv_demo_001",
  "revision": "rev_demo_002",
  "event_sequence": "2",
  "reason": "reorganization",
  "previous_settlement": "Paid",
  "snapshot": {
    "network": "regtest",
    "expected_amount_zatoshis": "500000000",
    "received_amount_zatoshis": "500000000",
    "confirmed_amount_zatoshis": "0",
    "confirmation_threshold": 21,
    "settlement": "Confirming",
    "expiration": "Open",
    "timing": "on_time",
    "review_required": false,
    "observation": {
      "status": "current",
      "as_of": "2030-01-01T12:30:00Z",
      "scanned_height": 125
    }
  }
}
```
The snapshot is historical evidence as of the event, not a live payment authorization. Amounts and event_sequence use canonical decimal strings; sequence is positive and compared numerically with checked integer bounds. Proposed reason enum: created, payment_observed, confirmations_changed, expired, timing_changed, observation_changed, reorganization, reconciliation. If multiple causes occur in one revision, choose a documented deterministic precedence (reorganization first); the full resultant snapshot carries all changes. The example uses the provisional EP-05 timing vocabulary; confirm review flag and schema compatibility before freeze. Include previous_settlement (null on creation), event time from trusted application clock, and nullable observation fields as appropriate. Never include merchant secrets, raw memos, private keys or customer identity.

## 4. Out of Scope

Public subscription management API, customer checkout, direct wallet RPC, transaction mempool notices, guaranteed real-time delivery, spending, refunds and merchant fulfillment decisions.

## 5. Business Rules

- BR-01: A notification must originate from a committed domain event; rolled-back work or duplicate ingestion cannot produce a new logical event.
- BR-02: Maintain stable event identity, immutable serialized payload and per-invoice event ordering sequence across restart and replay. Capture eligible subscriptions with merchant and endpoint generation binding and durable fan-out; uniqueness is (event_id, subscription_id, endpoint_generation).
- BR-03: Publish complete resulting invoice snapshot with independent observation availability, expiration and timing/review. Use only exact monetary fields, no address or deposit-level detail needed by default.
- BR-04: Emit an explicit reorganization reason for a verified corrective transition; prior event remains immutable. Incomplete recovery emits an observation availability change when committed, never a new current Paid claim.
- BR-05: Timestamp is event creation/commit time, not blockchain inclusion or the send time; webhook lateness must not classify a payment. Expiration changes occur through domain/clock workflow, not GET side effects.
- BR-06: Event routing and snapshot are tenant-scoped. Disabling an endpoint stops unsent deliveries; endpoint replacement must not send old sensitive events to the new destination implicitly.

## 6. Domain Model

Proposed DomainEvent, InvoiceUpdated integration DTO, EventId, InvoiceEventSequence, OutboxEntry, WebhookSubscription and delivery intent. US-013 owns atomic accounting/event commit; schema mapper and delivery adapters live outside the aggregate.

### Invariants

- INV-01: No event without durable committed change.
- INV-02: Exactly one logical event per meaningful committed revision; network delivery is not exactly once.
- INV-03: One subscription cannot receive another merchant’s event.

## 7. Acceptance Criteria

- [ ] AC-01: A committed creation, payment observation and transition to Paid produce distinct events with stable IDs, increasing sequence and exact snapshots.
- [ ] AC-02: Identical replay, transaction rollback and unchanged observation never create duplicate events; a restart preserves routing and payload.
- [ ] AC-03: Verified reorganization generates a corrective event, retaining prior Paid event; unavailable observation is explicit without false current settlement.
- [ ] AC-04: Expired or late/unknown timing state is independent of settlement and includes review flag; timestamp is not used as payment arrival evidence.
- [ ] AC-05: Fan-out uses captured eligible merchant subscription scope; concurrent workers or crashes do not duplicate logical delivery or reroute to another endpoint generation.

## 8. BDD Scenarios

```gherkin
Feature: Publish invoice events

  Scenario: Committed payment lifecycle (AC-01)
    Given an invoice is created and a verified payment later becomes confirmed
    When each meaningful revision commits
    Then each event has a stable distinct event ID and increasing sequence
    And each event contains the exact resulting snapshot

  Scenario: Replayed observation or rollback (AC-02)
    Given an event is committed for an invoice revision
    When identical observation is replayed or a later transaction rolls back
    Then no additional logical event is committed for that revision

  Scenario: Correct a prior Paid event (AC-03)
    Given a Paid event was committed
    When verified reconciliation reduces eligible confirmations
    Then a new event has reason reorganization and settlement Confirming
    And the prior Paid event is unchanged

  Scenario: Incomplete recovery (AC-03)
    Given an observation was current
    When recovery commits an unavailable observation status
    Then a new event explicitly reports unavailable
    And does not assert new current settlement

  Scenario: Timing review is independent (AC-04)
    Given an invoice is Expired and a confirmed payment has Unknown timing
    When the resulting Paid snapshot is committed
    Then the notification includes Expired, Paid and review_required true

  Scenario: Restart during fan-out (AC-05)
    Given one eligible subscription for merchant A and one for merchant B
    When a committed event for merchant A is dispatched concurrently after restart
    Then only one delivery intent exists for A's captured endpoint generation
    And B receives no event
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Event classification, exact DTO, sequence and reason mapping | AC-01–04 |
| Application | Replay, rollback, scoped event creation and recovery | AC-01–05 |
| Integration | Durable commit, fan-out concurrency and endpoint generation isolation | AC-02, AC-05 |
| End-to-end | Regtest payment and verified reorg fixture; real recovery before production | AC-01, AC-03–04 |

## 10. Implementation Tasks

- [ ] Agree event scope, reason precedence, sequence and schema in ADR.
- [ ] Write tests against US-013 journal and synthetic domain transitions.
- [ ] Implement immutable mapping and idempotent subscription fan-out.
- [ ] Document event examples and validate crash/restart and tenant isolation.

## 11. Security & Privacy

Financial snapshots are sensitive. Minimize payload, protect persisted bytes at rest, exclude addresses/memos/keys and redact logs. Webhooks report facts only; merchants must not fulfill based on an old Paid event or review-required payment.

## 12. Dependencies

US-004, US-006, US-007, US-008–US-014, US-017, US-018. US-024–026 deliver and consume the events. EP-10 durable storage and recovery required.

## 13. Open Questions

Approve event enum/reason mapping, timing/review shape shared with EP-05, exact sequence allocation, snapshot retention and captured subscription semantics. Determine event creation for observation availability and clock expiry without spurious updates.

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
- [US-012](US-012-reorganization-handling.md)
- [US-013](US-013-idempotent-deposit-processing.md)
- [US-014](US-014-late-payment.md)
- [EP-05](../epics/EP-05-rest-api.md)
