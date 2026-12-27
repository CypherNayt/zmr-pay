---
id: US-034
epic: EP-08
title: Communicate Payment Completion and Exceptions
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-034 — Communicate Payment Completion and Exceptions

## 1. User Story

**As a** customer,  
**I want** to receive understandable payment outcome and exception guidance,  
**So that** I know when payment is observed, settlement is currently confirmed, or merchant review is needed without accidentally paying again.

## 2. Context

Financial Paid may be reversed by a verified reorg; expiry or late/unknown timing does not disappear when confirmed funds suffice. A checkout completion screen cannot guarantee delivery of goods, irreversible finality or automatic refunds.

## 3. Scope

Proposed outcome/exception UI, still part of the same scoped checkout: show current confirmed payment only when coherent current Paid snapshot exists; if Open and no review flag, message "Payment confirmed under this invoice’s confirmation policy" with reference, exact received/confirmed amounts, threshold and last checked time. Avoid "Order fulfilled" or "irreversible". If expired and Paid, or late/unknown/review-required, use "Payment observed/confirmed — merchant review required"; do not invite resending, do not promise acceptance/refund. Overpayment shows exact observed excess returned by backend, independent of confirmed excess where needed; direct customer to merchant for reconciliation; no automatic refund or refund-address prompt. Pending/partial/confirming guidance follows US-032/033. If observation becomes stale/unavailable after Paid, replace current claim with historical confirmation plus warning. Verified reorg can reverse Paid to Confirming, PartiallyPaid or Pending; display explicit correction when provided by backend scoped projection (safe reason), update current snapshot and advise customer to check wallet/contact merchant rather than automatically pay again. Any corrected state following previously observed payment requires manual merchant review before renewed payment instructions until backend-defined review clears it; introduce explicit eligibility/review flag to be approved with EP-03 rather than a new settlement status.

Offer a safe merchant contact/return-to-store affordance only if configured and approved by merchant through trusted authorization; contact text sanitized, no customer PII required. Default no automatic redirect. Optional user-initiated return URL must be a preapproved HTTPS origin/destination without credential or checkout token, no arbitrary open redirect or untrusted query parameter; omit if missing/invalid. Public checkout does not expose merchant credentials, internal event history or raw reorg details. Do not create a new invoice automatically on expiry or access loss; customer may contact merchant for a new request. Keep status inspectable while access grant remains active, including after a current Paid observation; merchant may issue renewed access for corrections.

## 4. Out of Scope

Shipping/fulfillment guarantees, invoice chargeback/refund automation, customer account/PII collection, guaranteed finality, arbitrary callback or unverified links, automatic retry send, creation of replacement invoice from public checkout.

## 5. Business Rules

- BR-01: Success presentation requires coherent fresh Paid snapshot; label confirmation policy and time, no claims of finality or fulfillment.
- BR-02: Expired plus Paid, late/unknown/review and overpayment are distinct from clean completion; display safe merchant-review guidance and exact backend-provided excess where appropriate; no refund promises.
- BR-03: On stale/unavailable evidence after Paid, show historical confirmation only and disable payment actions. If verified reorg corrects a prior observed payment, display current corrected status and merchant-review hold before any supplemental instructions.
- BR-04: Never automatically resend, create invoices, allocate addresses, or request refund/private key details; consumer pays only using independent wallet and merchant-approved terms.
- BR-05: No automatic return redirect; only explicit, approved HTTPS return/contact link under server configuration, no secret appended, no-referrer. If no approved destination, show neutral contact merchant text.
- BR-06: Preserve access scope and accessible outcome/status updates; no durable customer receipt or order fulfillment claim unless separately specified and backed by trusted merchant system.

## 6. Domain Model

CheckoutOutcomeView derived from current CheckoutStatusView, review eligibility, excess amounts, safe correction flag and optional ApprovedReturnDestination. No new settlement state. Fulfillment/refund decisions stay external merchant responsibilities.

### Invariants

- INV-01: Historical Paid is not current guaranteed finality.
- INV-02: Checkout cannot initiate spending, refund or replacement invoice.
- INV-03: Untrusted return destination or secret cannot be embedded in navigation.

## 7. Acceptance Criteria

- [ ] AC-01: Coherent current Paid Open invoice without review displays confirmation-policy success and exact summary, not fulfillment or irreversibility.
- [ ] AC-02: Expired/late/unknown and overpaid observations display separate review/guidance with accurate amounts; no extra payment or refund prompts.
- [ ] AC-03: Stale after Paid or reorg correction visibly changes presentation and disables automatic further payment until approved eligibility/review; no prior success cached as guaranteed.
- [ ] AC-04: Missing, revoked or expired access shows neutral guidance; approved user-initiated return link works without secret and unapproved/open-redirect target is omitted.
- [ ] AC-05: Outcome screens remain read-only, scoped, accessible, inspectable while grant valid and do not request spending secrets or personal identity.

## 8. BDD Scenarios

```gherkin
Feature: Communicate payment completion and exceptions

  Scenario: Current confirmed payment (AC-01)
    Given a fresh coherent Paid and Open invoice with no review requirement
    When checkout displays its outcome
    Then it confirms payment under the invoice threshold
    And does not state that goods have shipped or payment is irreversible

  Scenario: Late confirmed payment (AC-02)
    Given an invoice is Paid and Expired with Late timing
    When its outcome is shown
    Then merchant review is required
    And the customer is not prompted to send another payment or expect a refund

  Scenario: Overpayment (AC-02)
    Given 5 ZMR is expected and 6 ZMR is currently received
    When the backend reports observed excess of 1 ZMR
    Then the UI displays the exact observed excess
    And directs the customer to the merchant for reconciliation

  Scenario: Prior Paid becomes stale or corrected (AC-03)
    Given a checkout previously showed current Paid
    When observation becomes unavailable
    Then Paid is shown only as historical with current evidence unavailable
    When a later verified reorg corrects payment to Confirming
    Then the current corrected state and review guidance are visible
    And no automatic further payment is requested

  Scenario: Safe return affordance (AC-04)
    Given a merchant-approved HTTPS return destination
    When the customer intentionally selects Return to store
    Then navigation uses the approved destination without grant/session data
    Given the destination is missing or unapproved
    Then the return link is omitted
    And no automatic redirect occurs

  Scenario: Read-only completion revisit (AC-05)
    Given a Paid invoice and a still-valid checkout grant
    When the customer reloads the outcome page
    Then only the current scoped view is rendered
    And no address allocation, new invoice, spending or PII prompt occurs
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Outcome mapping, excess formatting, safe return validation | AC-01–04 |
| Application | Review hold and correction projection, scoped current view | AC-01–05 |
| UI integration | Stale Paid, reorg, expiry, no-resend and safe navigation | AC-01–05 |
| E2E | Controlled Regtest/fixture payment plus correction; responsive accessibility | AC-01–05 |

## 10. Implementation Tasks

- [ ] Agree outcome and correction-review eligibility with EP-03/05, merchant copy and support boundaries.
- [ ] Write outcome, stale/reorg and return destination tests before UI.
- [ ] Implement scoped outcome states with accessible labels and no mutation.
- [ ] Review no automatic send/refund/redirect, validate historical status behavior.

## 11. Security & Privacy

Prevent open redirects, phishing through unapproved merchant data, or sensitive query parameters/referrers. Never request customer seed, private key, refund destination, identity or raw wallet record. Merchant owns decisions about fulfillment/refunds and handles valid corrections. Do not expose other invoice or merchant data.

## 12. Dependencies

US-010–014, US-017–018, US-020, US-023–026, US-031–033. EP-07 may provide trusted merchant configuration; EP-09 later integrates external order status.

## 13. Open Questions

Approve clean completion vs overpayment review behavior, explicit post-reorg review hold clearing, contact/return allowlist and localization/copy. Decide whether minimal receipt/reference is sufficient; no external fulfillment status without separate contract.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and accessibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Checkout contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-08](../epics/EP-08-customer-checkout.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [EP-03](../epics/EP-03-payment-detection-settlement.md)
- [EP-06](../epics/EP-06-webhook-notifications.md)
