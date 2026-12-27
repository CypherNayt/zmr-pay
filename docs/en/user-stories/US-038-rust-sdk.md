---
id: US-038
epic: EP-09
title: Publish a Rust SDK
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-038 — Publish a Rust SDK

## 1. User Story

**As a** Rust developer,  
**I want** to integrate using a typed Rust SDK,  
**So that** I can create and read invoices and verify webhooks without duplicating transport and serialization details.

## 2. Context

ZMR Pay core is Rust, but consumers should depend only on public protocol contracts, not server internals, wallet RPC, database models or consensus types. The SDK is a proposed separate library package or workspace member, not published yet.

## 3. Scope

Proposed crate name to verify availability: zmr-pay-client; SDK version independent of gateway version with documented compatibility matrix. Expose configured validated HTTPS base URL and scoped credential provider, typed CreateInvoiceRequest, InvoiceView, IdempotencyKey, opaque InvoiceId/Revision, exact checked atomic amounts internally and canonical decimal string wire serialization, explicit unknown/unsupported enum handling (fail closed for settlement decisions), error categories from EP-05 problem responses.

API operations: create_invoice(request, explicit_key) and get_invoice(id); add checkout grant issuance only once EP-08 privileged contract is approved and published, with separate scope. No hidden fresh key on retry, explicit timeouts and bounded safe retries; expose UnknownOutcome preserving original caller request/key, retry same terms only as US-019. No arbitrary URL override, redirect-following credentials or direct node/wallet RPC. Async design candidate with runtime/HTTP dependencies selected in ADR. Provide pure webhook verifier on bounded raw body bytes plus parsed canonical signed headers and injected clock using approved US-024 fixtures; verify before parsing, constant-time library MAC, no claim of dedup persistence. Provide example durable inbox/reconciliation and no guaranteed exact-once external effect. Examples use synthetic secrets and test endpoints only. Build docs, unit tests, contract tests against mocked actual OpenAPI schema and selected isolated gateway versions, package reproducibility, license and independent SemVer compatibility policy. No package publish until review and ownership confirmed.

## 4. Out of Scope

Server domain exports, spending, wallet mnemonic or RPC client, HTTP framework-specific middleware requirement, automatic order fulfillment, public browser SDK, arbitrary API generation without review.

## 5. Business Rules

- BR-01: Use only public reviewed API/webhook contracts and typed request/response; never leak raw credentials/error bodies in Debug/Display or logs.
- BR-02: Exact checked integer amount type with strict canonical decimal-string parser/wire mapper; validate bounds per approved API and reject unsafe enum/required fields.
- BR-03: Caller supplies durable key; retries preserve normalized terms, key and scoped endpoint. Uncertain outcomes exposed as explicit error, never blindly allocate a new intent.
- BR-04: Verify HTTPS target, bound timeouts/size/concurrency, safe retry/backoff; no redirects forwarding authorization. Do not require real secrets in tests.
- BR-05: Webhook verifier matches raw body and signed header bytes precisely; verification not equivalent to deduplication or current payment state, require caller-managed durable receipt and fresh scoped GET.
- BR-06: Document supported gateway versions and stable public interfaces, test against shared fixtures and actual versioned contract, publish only after release review.

## 6. Domain Model

SDK types and protocol DTOs; transport trait/adapter, credential provider, explicit IdempotencyKey, typed ApiError and webhook verifier. No direct import of internal invoice repository or wallet credentials.

### Invariants

- INV-01: Atomic values round-trip without rounding.
- INV-02: SDK cannot silently retry create with new key or declare unknown settlement Paid.
- INV-03: No server private data or wallet/node access exposed.

## 7. Acceptance Criteria

- [ ] AC-01: Typed create/get operations round-trip exact amounts and preserve required scope/header/schema; unsupported response is explicit error.
- [ ] AC-02: Timeout/replay and conflict errors preserve caller key and typed recovery guidance; no hidden key generation or redirect credential leak.
- [ ] AC-03: Webhook raw-byte verification matches shared independent fixtures, rejects altered/stale/unknown signatures and documents durable receiver responsibility.
- [ ] AC-04: Credential redaction, bounded transport and unsupported version behavior pass tests; no direct wallet dependencies.
- [ ] AC-05: Documentation, package metadata and compatibility/test matrix reviewed; examples are reproducible against mock/isolated gateway, no package publishing without approval.

## 8. BDD Scenarios

```gherkin
Feature: Rust SDK

  Scenario: Exact DTO round-trip (AC-01)
    Given a typed amount of 500000001 zatoshis
    When a create invoice request is serialized and its response decoded
    Then the wire amount is "500000001" and exact value is preserved
    And unsupported settlement enum cannot become Paid

  Scenario: Unknown outcome (AC-02)
    Given the caller provides durable key K and immutable terms
    When a creation request times out
    Then the SDK exposes uncertain outcome and original key context
    And an explicit retry uses K and same terms

  Scenario: Verify raw webhook (AC-03)
    Given versioned synthetic signature fixtures
    When the Rust verifier receives exact signed bytes
    Then valid fixtures pass and changed bytes or timestamps fail
    And callers are informed verification alone does not deduplicate

  Scenario: Protected transport (AC-04)
    Given a configured API credential and HTTPS base origin
    When an unexpected redirect or incompatible response occurs
    Then authorization is not forwarded to a new origin
    And logs do not include the secret

  Scenario: Compatibility validation (AC-05)
    Given a proposed SDK release and supported gateway versions
    When public contract tests and examples execute
    Then compatibility results are documented before publication
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Typed amount, request, enum/error, HMAC fixtures and redaction | AC-01–04 |
| Contract | Mock server, request/retry and response compatibility | AC-01–04 |
| Integration | Isolated gateway version matrix and example flows | AC-01–05 |
| Release | Cargo metadata, docs, dependencies and packaging review | AC-05 |

## 10. Implementation Tasks

- [ ] Review crate name/ownership, license, Rust MSRV, dependency and async runtime ADR.
- [ ] Write shared fixture tests and mock protocol before implementing types/transport.
- [ ] Implement typed create/get, explicit recovery errors and webhook verifier.
- [ ] Document durable integration example and test compatibility before package release.

## 11. Security & Privacy

No browser or wallet credentials; secrets supplied through protected configuration and redacted. Review dependencies, TLS backend and timeout behavior; no unsafe custom cryptographic implementation. No real API key in docs or fixtures.

## 12. Dependencies

US-019–026, US-035; EP-08 checkout grant methods later after approved contract; EP-10 for integration environment.

## 13. Open Questions

Decide crate workspace/repository, package name, MSRV, async runtime, TLS backend, dependency policy, semver/compatibility and release maintainer. No crates.io publication implied.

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
- [Rust Cargo package publishing guide](https://doc.rust-lang.org/cargo/reference/publishing.html)
- [EP-05](../epics/EP-05-rest-api.md)
- [EP-06](../epics/EP-06-webhook-notifications.md)
