---
id: US-032
epic: EP-08
title: Display Verified Payment Instructions
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-032 — Display Verified Payment Instructions

## 1. User Story

**As a** customer,  
**I want** to obtain unambiguous Zecnero payment instructions and a safe scannable address,  
**So that** I can pay the correct recipient and amount from my own compatible wallet.

## 2. Context

Mainnet payment recipients are unified addresses with Orchard receivers, not transparent mining addresses or Sapling-only addresses. EP-04 allocated watch-only merchant receivers; the local Regtest proof used a pre-NU1 Sapling path and does not demonstrate Mainnet Orchard wallet interoperability. The checkout must use the committed receiver and validated network rules.

## 3. Scope

Proposed initial payment instructions: approved merchant display label, invoice reference, ZMR network (explicit mainnet/testnet/regtest separation with conspicuous test warning), expected amount in ZMR, server-provided amount still missing from observed canonical receipts (only when current and eligible), full validated allocated unified address and explicit copy controls. Initial QR mode encodes only the exact validated address string using a maintained QR encoder locally or server-side; never send address to a third-party QR service. The UI clearly states "Address only — enter amount separately"; the amount is not encoded by that QR. Only enable QR after decoding generated output and validating actual supported Zecnero wallets on correct network. For long addresses use sufficient quiet zone, contrast and scan size; always provide copy/select text alternative.

Do not invent a zecnero: URI, ZIP-321-compatible scheme, deep link or automatic wallet open; amount-bearing URI is deferred until independently verified official format, encoding and target wallet support, including exact amount and network round-trip tests. For supported Mainnet payments require approved unified address carrying an Orchard receiver, correct canonical encoding and network; do not rely on prefix alone. Reject transparent/mining and unsupported pool/network addresses. Regtest and testnet use their validated respective policy and cannot be mistaken for production. The demonstration wireframe intentionally uses a nonfunctional QR placeholder and illustrative address, not a usable recipient.

Customer submits payment using their own wallet, verifies destination, network and amount, and pays any wallet/network fee separately. No send/sign/seed functionality in ZMR Pay. If a valid current partial payment is observed, display expected, canonical received, confirmed and remaining-to-reach-expected separately; any supplemental instructions require explicit user acknowledgment to check their wallet for pending/unobserved payments. No instruction when enough funds are already observed (Confirming or Paid), expired, late/unknown timing review, stale/unavailable evidence, invalid address or inaccessible grant. Preserve last known historical details only where permitted, disable payment actions and warn not to send again solely because status is delayed.

## 4. Out of Scope

Automatic send, payment signing, wallet connection with spending permission, generic cryptocurrency URI support, conversion/fiat price, fees estimate, automatic refunds, mining or Sapling Mainnet destination, third-party QR tracking.

## 5. Business Rules

- BR-01: Use only backend-validated receiver from the immutable committed invoice on its network. Never construct or substitute address in browser from query parameter or client data.
- BR-02: Mainnet supports only validated Orchard-capable unified payment addresses; test environments require explicit network/policy validation and prominent test label. Reject unsupported receiver even if prefix appears valid.
- BR-03: Format exact ZMR using checked integer/string arithmetic with up to 8 decimals; copy exactly the displayed valid address and actionable amount, never a shortened string. Explain wallet pays fees separately and user verifies both.
- BR-04: QR body equals exact full address bytes; validate round-trip decoder and target wallet interoperability before enabling. Provide address text/copy alternative. No unverified URI/deep link.
- BR-05: Offer actionable instructions only with active grant, unexpired invoice, valid receiver, current evidence and positive missing received amount, no review-required condition. Confirming/Paid, expired or stale/unavailable/review states must not prompt additional payment.
- BR-06: For partial payment amount advice use expected minus canonical received from current coherent view, not expected minus confirmed; warn about in-flight/unobserved payments and require explicit check. Never claim payment broadcast or guaranteed availability.

## 6. Domain Model

CheckoutPaymentInstructions projection: validated PaymentAddress, Network, expected/received/confirmed amounts, received deficit (checked backend), PaymentInstructionEligibility and PaymentEncodingProfile. UI QR renderer and exact amount formatter do not allocate or sign.

### Invariants

- INV-01: QR and displayed address are the same committed receiver.
- INV-02: No payment action with unverified receiver, wrong network, stale evidence or zero deficit.
- INV-03: ZMR Pay never asks for private key, seed or wallet spending permission.

## 7. Acceptance Criteria

- [ ] AC-01: For eligible invoice, UI shows exact amount/network/full committed address; copy works or accessible fallback and wallet fees are explained separately.
- [ ] AC-02: Address-only QR round-trips exact bytes through decoder and supported target wallet; explicitly identifies amount-entry requirement; manual alternative works if QR unsupported.
- [ ] AC-03: Wrong-network, transparent/mining and unsupported receiver addresses are rejected before exposing actionable instructions; test environments conspicuously labeled.
- [ ] AC-04: A current 5 ZMR invoice with 2 ZMR canonical received shows 3 ZMR remaining after explicit pending-payment warning, without counting only confirmed funds; no further instructions when fully observed.
- [ ] AC-05: Expired, review-required, unavailable or stale observation states disable QR/copy payment actions and present safe guidance without allocating a new address or requesting seed.

## 8. BDD Scenarios

```gherkin
Feature: Display verified payment instructions

  Scenario: Exact instruction (AC-01)
    Given an unexpired accessible invoice for 5.00000001 ZMR with current evidence
    And the committed receiver is validated for the configured network
    When payment instructions appear
    Then the full address and exact amount are shown
    And wallet fees are described separately

  Scenario: Address-only QR round-trip (AC-02)
    Given a verified supported wallet/address combination
    When the generated QR is decoded by that wallet and test decoder
    Then the decoded address equals the committed address exactly
    And the page says that the amount must be entered separately

  Scenario Outline: Unsafe receiver (AC-03)
    Given a candidate committed receiver fails <validation>
    When checkout renders
    Then actionable instructions and QR are unavailable
    Examples:
      | validation |
      | network mismatch |
      | transparent mining address |
      | unsupported Mainnet Sapling receiver |
      | invalid encoding or missing approved Orchard receiver |

  Scenario: Partial payment (AC-04)
    Given 5 ZMR is expected and current received is 2 ZMR but confirmed is zero
    When the customer reviews the deficit
    Then missing received amount is 3 ZMR
    And the user is warned to check pending payments before sending any remainder
    When current received reaches 5 ZMR
    Then additional payment instructions are disabled

  Scenario Outline: Do not prompt payment (AC-05)
    Given invoice evidence is <condition>
    When checkout refreshes
    Then payment actions are disabled and clear guidance is shown
    Examples:
      | condition |
      | expired |
      | stale |
      | unavailable |
      | late or unknown timing requires review |
      | access revoked |
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Exact amounts, eligibility, receiver/network validation, QR payload round-trip | AC-01–05 |
| Application | Committed receiver projection and checked deficit, no allocation | AC-01, AC-03–05 |
| UI integration | Copy fallback, address-only labels, QR decode/size, responsive state | AC-01–05 |
| E2E | Actual supported wallet scan on isolated test networks and validated Orchard before production | AC-02–03 |

## 10. Implementation Tasks

- [ ] Verify receiver formats and approved networks against EP-01/04 and official docs; agree address-only profile.
- [ ] Write exact amount/receiver/eligibility and QR round-trip tests before implementing UI.
- [ ] Implement first-party QR generation, text fallback, copy and pending-payment warning.
- [ ] Document and test wallet interoperability; keep QR disabled for unverified combinations.

## 11. Security & Privacy

Use HTTPS first-party resources, prevent output injection, never substitute/copy truncated or unvalidated addresses. No private keys, seeds, viewing keys or wallet credentials requested. Users must verify recipient in their own wallet; checkout does not prove merchant legitimacy or transaction broadcast. Avoid external QR and wallet-link trackers.

## 12. Dependencies

US-001–002, US-004–005, US-009–011, US-014–017, US-020, US-031 and US-033. EP-04 production-compatible Orchard validation required.

## 13. Open Questions

Confirm supported wallet matrix and QR address-only scanning, official URI format if any, exact receiver/network validator and partial payment warning UX. No production QR or URI compatibility assumed. Decide accessible QR sizing and localization.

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
- [Zecnero address types](https://docs.zecnero.org/docs/wallet/address-types)
- [Zecnero address formats](https://docs.zecnero.org/docs/integrators/address-formats)
- [EP-04](../epics/EP-04-wallet-integration.md)
