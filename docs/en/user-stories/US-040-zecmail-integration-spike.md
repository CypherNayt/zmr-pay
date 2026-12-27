---
id: US-040
epic: EP-09
title: Explore ZecMail Integration
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-040 — Explore ZecMail Integration

## 1. User Story

**As a** ZecMail ecosystem contributor,  
**I want** to evaluate a privacy-preserving way to share ZMR Pay checkout requests within ZecMail,  
**So that** the two independent projects can explore interoperability without compromising user wallet keys or messaging privacy.

## 2. Context

Zecnero ecosystem listing describes ZecMail as an independent alpha application with its own wallet and messages encoded in Orchard payment memos. No integration API or maintainer agreement has been verified. This is intentionally a feasibility spike / community opportunity, not a commitment to change ZecMail or an implemented integration.

## 3. Scope

First deliverables: inspect the relevant public ZecMail version/repository and license with maintainers, document available safe link/message handling and threat model, design an explicit user-controlled payment request sharing flow and test with synthetic messages/Regtest. Proposed minimal interoperable flow: merchant generates a scoped checkout grant in their own ZMR Pay instance through trusted UI/backend, then may intentionally share a link using a channel that is approved for bearer capabilities. ZecMail user opens a recognized HTTPS checkout only after explicit user action and visible expected trusted origin, verifies merchant/receiver/network/amount in hosted page, and pays separately through their existing supported wallet. No read credentials for merchant API on untrusted client; no automatic shell, wallet action, message send, deep-link invocation or checkout auto-open.

Because the scoped link is a sensitive reusable bearer capability, do NOT put raw grant token, merchant credential, viewing/spending key, payment address or order/customer identity into on-chain memos, community posts, public logs or arbitrary message metadata by default. Even if shielded/encrypted, published chain data has retention and endpoint access considerations. If ZecMail's only message path writes to the chain, do not transmit the bearer capability through it; use an approved off-chain end-to-end channel or a nonsecret invitation/reference that cannot resolve private invoice data without separately authorized capability. Such invitation exchange is a future contract requiring privacy/security/maintainer review, not assumed in current ZecMail. Generic user-pasted HTTPS link handling can be evaluated in a local fixture without actually sending on-chain messages. No custom ZecMail protocol or native wallet API assumed. Any future integration requires explicit upstream approval, license compatibility and wallet/network/Orchard interop tests; do not push changes to another repository without authorization.

## 4. Out of Scope

Automatic memo payments, on-chain commerce metadata, escrow/P2P exchange, changes to ZecMail source without project approval, direct wallet integration or spending API, identity federation, public customer directory, hidden telemetry, claiming partnership.

## 5. Business Rules

- BR-01: Treat ZecMail as independent project; verify actual version/licensing/interfaces and solicit maintainer review before choosing integration approach.
- BR-02: User must take explicit action to open confirmed trusted HTTPS origin; never auto-follow arbitrary links, URI or third-party host, never automatically pay/send messages.
- BR-03: Checkout capability scoped and revocable; bearer secrets and private financial details not written to on-chain memos or shared publicly. Only approved off-chain protected channel or separate nonsecret invitation design after review.
- BR-04: No merchant credential, wallet viewing/spending key, seed or identity secret in connector or message data. No direct wallet RPC, automatic signing or unverified payment URI.
- BR-05: If no safe channel/interface is available, mark integration blocked/deferred with reasoning and alternatives; no invented API or compatibility claim.
- BR-06: Proof-of-concept uses synthetic data and isolated tests only; maintainer agreement, license and privacy review required before native integration/release.

## 6. Domain Model

Proposed feasibility artifacts: IntegrationDecision/ADR, CompatibilityMatrix, ThreatModel and synthetic user flow; no new payment domain type. CheckoutGrant remains existing EP-08 capability, invitation reference would require separate approved contract.

### Invariants

- INV-01: No payment capability or secret written to chain by proposed flow.
- INV-02: No implied upstream integration or automatic spending.
- INV-03: No unsupported wallet/URI or safe-channel claim absent validation.

## 7. Acceptance Criteria

- [ ] AC-01: Feasibility report identifies tested public version, relevant interfaces/license and unknowns, with documented maintainer dependency.
- [ ] AC-02: Synthetic flow shows explicit user-approved HTTPS checkout opening and manual wallet payment; untrusted or unsupported link is not auto-opened.
- [ ] AC-03: Threat model demonstrates no bearer grant, key, order identity or private payment data written to on-chain memo/community or public logs.
- [ ] AC-04: If safe off-chain delivery or separately authorized invitation is unavailable, recommendation is blocked/deferred rather than leaking sensitive capabilities.
- [ ] AC-05: Any proposed native connector is separately reviewed by maintainers, with scoped tests, upstream permission and compatible wallet/network before implementation is committed.

## 8. BDD Scenarios

```gherkin
Feature: Explore ZecMail interoperability

  Scenario: Verify feasibility before coding (AC-01)
    Given an independent ZecMail repository and selected public version
    When a contributor reviews available interfaces and licensing
    Then findings and uncertainties are recorded
    And no native integration is claimed without evidence

  Scenario: Explicit checkout opening (AC-02)
    Given a synthetic approved off-chain checkout link fixture
    When the user explicitly selects the visible trusted HTTPS destination
    Then the hosted invoice can be evaluated by the customer
    And no wallet operation or message sending occurs automatically

  Scenario: Unsafe messaging channel (AC-03, AC-04)
    Given a messaging path writes content into blockchain memos
    When a reusable checkout grant would be included in that content
    Then the connector must not publish the grant or private payment metadata
    And the flow is deferred absent an approved alternative

  Scenario: Upstream approval required (AC-05)
    Given a native connector prototype is proposed
    When no maintainer approval or safe supported interface has been established
    Then it remains a documented feasibility proposal
    And no external repository change or compatibility claim is made
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Research | Public version/interface and licensing review | AC-01, AC-05 |
| Threat model | Bearer capability, chain retention, link phishing, identity scope | AC-02–04 |
| Prototype fixture | Explicit safe link opening with synthetic isolated data | AC-02–04 |
| Review | Maintainer feedback, upstream approval and supported wallet/network gates | AC-05 |

## 10. Implementation Tasks

- [ ] Inspect public repository/version and licensing, ask maintainers about safe channels and interface constraints.
- [ ] Document threat model, feasibility questions and minimal user-controlled flow.
- [ ] Use synthetic fixtures to test only safe URL/invoice presentation; do not send on-chain capability.
- [ ] Publish decision/ADR with go/defer criteria and separate contribution issue if approved.

## 11. Security & Privacy

ZecMail messaging and shielded chain data are distinct from an off-chain checkout capability. A bearer link is private even when transport is encrypted. No identity correlation, raw keys or financial metadata in memos/community. No external code modification or endorsement assumed.

## 12. Dependencies

US-031–034, US-035; EP-04 supported wallet/Orchard validation and EP-10 secure hosting. External ZecMail maintainer cooperation and review are prerequisites for any native integration.

## 13. Open Questions

Verify actual repository, supported platform/version, link handling, off-chain or invitation feasibility, licensing, upstream interest and privacy/security review. If unavailable, keep as community spike with explicit blocked status; no timeline.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and integration and compatibility tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] Integration contracts, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-09](../epics/EP-09-ecosystem-integrations.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [Zecnero ecosystem listing](https://zecnero.org/ecosystem)
- [ZecMail public repository (candidate for review)](https://github.com/wqy2706113/zecmail)
- [EP-08](../epics/EP-08-customer-checkout.md)
