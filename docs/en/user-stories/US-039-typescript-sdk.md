---
id: US-039
epic: EP-09
title: Publish a JavaScript and TypeScript SDK
status: proposed
priority: post-MVP
milestone: v1.x
language: en
source_version: 1
---

# US-039 — Publish a JavaScript and TypeScript SDK

## 1. User Story

**As a** JavaScript or TypeScript developer,  
**I want** to use a typed server-side SDK for ZMR Pay,  
**So that** I can integrate Node-compatible backend services without losing monetary precision or exposing merchant credentials in the browser.

## 2. Context

EP-05 amounts are decimal strings, EP-06 signs exact raw bytes and EP-08 has a separate public checkout capability. JavaScript Number cannot be relied on for arbitrary integer atomic units; TypeScript types alone do not validate runtime remote input.

## 3. Scope

Proposed server-only TypeScript client, candidate npm package name @zmr-pay/sdk (availability/ownership unverified). Select tested Node runtime versions and ESM/CommonJS packaging during review; support JavaScript via documented emitted artifacts/types and TypeScript declarations. No default browser export containing API credentials. Keep amounts as canonical decimal strings on transport; optional checked BigInt convenience with explicit conversion, never JSON.stringify BigInt directly; reject Number inputs for atomic amounts and decimal parsing through floating point. Runtime schema validation for required fields, bounded response and unknown enums; type definitions align to versioned OpenAPI.

Provide typed createInvoice(terms, explicitIdempotencyKey) and getInvoice(id); expose structured timeout/unknown outcome/key conflict, retries with same immutable terms and key only. HTTPS configured origin, bounded AbortSignal/timeout and retries, no credential forwarding on redirect. Add EP-08 grant methods only after approved published contract, no checkout secret logged or sent to external origin.

Server webhook verification helper receives exact raw Buffer/Uint8Array before framework JSON parsing, validates canonical headers and clock using US-024 approved fixture, uses maintained crypto HMAC/timing-safe comparison, then schema validation. Integration guide explains raw-body route setup by chosen tested framework, stable dedup/event sequence using checked BigInt or canonical numeric comparison, durable receiver storage and current GET before order action. No browser/localStorage bearer usage or frontend example with secret. Tests against shared golden fixtures, mock gateway and version matrix; publish npm only after owner, license, package contents, dependency/security review and compatibility approval.

## 4. Out of Scope

Browser admin client, mobile spending wallet support, frontend secret storage, direct chain RPC, automatic merchant ordering/fulfillment, unsupported runtime/framework claims, fiat conversion.

## 5. Business Rules

- BR-01: Server-only documented deployment; protected API credential provider, no public frontend exposure or credentials in browser bundles/logs.
- BR-02: Strict runtime validation and canonical decimal strings; BigInt helpers optional with checked bounds, never Number coercion for atomic amounts or lexical sequence ordering.
- BR-03: Require caller-owned persistent idempotency key, preserve same terms/identity across retry, surface conflict/unknown outcome and safe read recovery. No arbitrary endpoint or authorization redirects.
- BR-04: Verify original raw bytes/headers before JSON parsing; enforce bounded size and freshness; verification alone not dedup/current-payment authorization.
- BR-05: Use typed adapter error mapping and safe compatibility rejection for unknown schema/version/status. Tests cover JS consumers and TS compilation, runtime behavior and approved Node versions.
- BR-06: Release package only after namespace ownership, provenance, dependencies and version matrix reviewed; no secrets or real customer data in examples.

## 6. Domain Model

Types and runtime codec, API client, transport/credential config, exact amount helpers, ApiProblem/UnknownOutcome and server webhook verification. Integration persistence remains caller responsibility.

### Invariants

- INV-01: No unsafe Number conversion or runtime unknown state interpreted as Paid.
- INV-02: Credentials never required by browser checkout.
- INV-03: Explicit key retained during unknown/retry outcome.

## 7. Acceptance Criteria

- [ ] AC-01: JS and TS server consumers create/get exact invoice values within approved API bounds; boundary values beyond Number safe range are rejected if outside that bound and never rounded. Invalid numeric inputs/schema rejected.
- [ ] AC-02: Caller key and terms survive timeout/conflict and retry; no automatic new key or cross-origin credential forwarding.
- [ ] AC-03: Webhook verification works on raw bytes using shared fixtures; parsed/reserialized or modified bodies and stale/unknown signatures rejected as appropriate; numeric sequence comparison correct.
- [ ] AC-04: Server-only package surface and examples keep secrets out of browser bundle/storage/logs; tests confirm runtime checks and protected transport.
- [ ] AC-05: Tested runtime/API matrix, type declarations, package contents and release provenance reviewed before publication.

## 8. BDD Scenarios

```gherkin
Feature: JavaScript and TypeScript SDK

  Scenario: Preserve exact large atomic value (AC-01)
    Given a fixture canonical amount at the approved API upper bound
    When the server SDK serializes and decodes that decimal string
    Then its exact value is retained
    And Number input is rejected rather than rounded
    Given a decimal string above the Number safe range
    When the codec validates it against approved API bounds
    Then it is retained exactly if allowed, otherwise explicitly rejected

  Scenario: Retry with explicit key (AC-02)
    Given a durable key and immutable request terms
    When the request times out
    Then the result is an explicit unknown outcome
    And retry uses the same key and terms

  Scenario: Raw body webhook verification (AC-03)
    Given shared fixture bytes including Unicode and whitespace
    When the server verifier checks the exact raw Buffer
    Then valid MAC verifies
    And a changed or reserialized body that changes bytes fails

  Scenario: Protect server credentials (AC-04)
    Given the SDK has server-only authorization
    When a redirect or unsafe endpoint is returned
    Then credential is not sent to another origin
    And sample public checkout code contains no merchant credential

  Scenario: Package compatibility (AC-05)
    Given a proposed release with supported runtime versions
    When JS smoke tests, TypeScript compilation and protocol fixtures run
    Then results and package contents are documented before release
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Decimal string/BigInt validation, runtime codecs and HMAC fixtures | AC-01–04 |
| Contract | Mock gateway, explicit retry, error/response compatibility | AC-01–04 |
| Integration | Node-version matrix, JS/TS consumers and raw-body receiver example | AC-01–05 |
| Release | Type declarations, bundle/package contents, provenance and docs | AC-04–05 |

## 10. Implementation Tasks

- [ ] Approve namespace, Node support, ESM/CJS and server-only packaging ADR.
- [ ] Write cross-language golden fixture and exact amount/type tests.
- [ ] Implement runtime codecs, transport, explicit retry/error behavior and verifier.
- [ ] Review example raw-body receiver, inspect package contents and compatibility before publication.

## 11. Security & Privacy

Server SDK is not a public checkout credential store. Avoid logging authorization, checkout tokens, raw payloads or untrusted errors. Protect origin configuration, use TLS and maintained crypto. No telemetry or dependency that exfiltrates payment metadata by design.

## 12. Dependencies

US-019–026, US-035; EP-08 grant contract for future methods; US-038 parallel contract fixtures.

## 13. Open Questions

Decide npm namespace, supported Node/runtime modules, schema validator, browser import prevention strategy, dependency policy and semver/release maintainers. Use boundary fixtures within validated monetary bounds; large-value parser tests may use separate protocol codec bounds if necessary.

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
- [EP-05](../epics/EP-05-rest-api.md)
- [EP-06](../epics/EP-06-webhook-notifications.md)
