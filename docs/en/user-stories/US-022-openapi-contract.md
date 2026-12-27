---
id: US-022
epic: EP-05
title: Publish and Validate the API Contract
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-022 — Publish and Validate the API Contract

## 1. User Story

**As an** integrator,  
**I want** to use a reviewed versioned OpenAPI description and consistent machine-readable errors,  
**So that** clients can integrate and handle failures without reverse-engineering the gateway.

## 2. Context

The v0.3.0 developer alpha needs an explicit contract for the two merchant operations. US-019 to US-021 own behaviors; this story consolidates schemas, error mapping, compatibility and documentation validation.

## 3. Scope

Publish a proposed repository contract at docs/api/openapi.yaml (OpenAPI 3.1 family; exact patch/tooling selected during review). The contract includes the /api/v1/invoices POST and /api/v1/invoices/{invoice_id} GET, security, Idempotency-Key, request and response schemas, headers, examples and all outcomes. API major path version is distinct from application release version. Use application/problem+json for documented errors following RFC 9457, with type (stable URI), title, status, code (stable extension), and request_id (opaque safe extension). Detail may be a safe message; optional field errors list only known field paths, not rejected values.

| HTTP | Proposed code | Meaning |
|---|---|---|
| 400 | invalid_request | malformed JSON, invalid/missing required header |
| 401 | unauthenticated | generic auth error plus WWW-Authenticate: Bearer |
| 403 | forbidden | verified principal lacks permission |
| 404 | invoice_not_found | absent or out-of-scope invoice |
| 409 | idempotency_conflict | same merchant/key, different normalized terms |
| 409 | creation_in_progress | same intent unresolved; retry same key |
| 413 | payload_too_large | bounded request |
| 415 | unsupported_media_type | unsupported POST media type |
| 422 | invalid_invoice_terms | valid JSON but invalid schema/domain terms |
| 429 | rate_limited | configured request budget exceeded |
| 503 | dependency_unavailable | dependency/store unavailable |
| 503 | creation_outcome_unknown | recover via same original idempotency key |
| 500 | internal_error | unexpected internal failure, sanitized |

Use Retry-After with rate limiting or temporary failures when a reliable retry interval is known. Error type URI namespace must be reserved by the project before publication; do not claim a live documentation host. A client sees no raw wallet RPC, stack traces or credentials.

The OpenAPI file itself is an implementation deliverable, not included in this backlog pack.

## 4. Out of Scope

SDK generation, webhooks (EP-06), public checkout, operator administrative HTTP API, automatic fiat conversion, actual framework choice.

## 5. Business Rules

- BR-01: Record all supported operations and statuses in a versioned OpenAPI contract, including security scheme, response headers, decimal-string amount patterns, timestamp constraints, errors and representative synthetic examples.
- BR-02: HTTP DTOs and application error categories map consistently; HTTP status matches problem status when present. Extension code is stable, machine-readable and documented; clients do not parse title or detail for control flow.
- BR-03: Use request correlation IDs generated or validated by the gateway; safe logging includes error category and request ID, excludes secrets, raw request bodies and sensitive invoice data. Ensure no-store on invoice and error responses.
- BR-04: Differentiate safe reads from uncertain writes: integrators retry GET according to policy; retry creation with identical terms and original key only, never generate a replacement key because response was lost.
- BR-05: Validate the OpenAPI document and examples in CI; run HTTP contract tests against actual behavior including auth failures, large bodies, malformed requests and dependency faults. Changes that break v1 require explicit versioning or a reviewed pre-stable compatibility decision.
- BR-06: Documentation describes historical status, reorg reversals, exact atomic units, key lifecycle, retry behavior, Regtest limitations and alpha-not-for-production-funds.

## 6. Domain Model

Proposed API problem DTO, adapter error mapping, request correlation identifier and contract tests. Error categories map from application failures; no domain state changes in error serialization.

### Invariants

- INV-01: All documented monetary amounts preserve integer precision.
- INV-02: Every expected API failure has a deterministic safe wire representation.
- INV-03: Public contract does not expose internal stack, secret or wallet messages.

## 7. Acceptance Criteria

- [ ] AC-01: OpenAPI validation passes and examples conform to schemas; both routes, auth, headers, and success/failure responses are documented.
- [ ] AC-02: Each documented error category maps to matching HTTP status and problem code with no sensitive payload; invalid and foreign invoice behavior is indistinguishable as required.
- [ ] AC-03: Client retry guidance and contract tests distinguish replay success, conflict, in-progress and uncertain creation outcomes.
- [ ] AC-04: Contract CI detects a schema/runtime mismatch; breaking changes require documented review/version policy.
- [ ] AC-05: Integrator guide accurately describes atomic amounts, independent expiration and observation states, reversible Paid and alpha limitations.

## 8. BDD Scenarios

```gherkin
Feature: Publish and validate the API contract

  Scenario: Validate the published specification (AC-01)
    Given the versioned OpenAPI file and examples
    When the contract validator runs
    Then the two operations and all declared examples validate

  Scenario Outline: Map failures safely (AC-02)
    Given the request causes <failure>
    When an error response is produced
    Then its HTTP status is <status> and code is <code>
    And there are no internal messages, secrets or rejected values
    Examples:
      | failure | status | code |
      | malformed JSON | 400 | invalid_request |
      | missing authentication | 401 | unauthenticated |
      | insufficient permission | 403 | forbidden |
      | unknown or foreign invoice | 404 | invoice_not_found |
      | conflicting key | 409 | idempotency_conflict |
      | oversized body | 413 | payload_too_large |
      | wrong media type | 415 | unsupported_media_type |
      | zero amount | 422 | invalid_invoice_terms |
      | rate limit | 429 | rate_limited |
      | store unavailable | 503 | dependency_unavailable |
      | unexpected failure | 500 | internal_error |

  Scenario: Retry after ambiguous creation (AC-03)
    Given a client received creation_outcome_unknown
    When it follows the documented guidance
    Then it repeats the same key and terms
    And the service returns the committed identity or a documented unresolved response

  Scenario: Contract drift (AC-04)
    Given a code change removes a required response field
    When HTTP contract tests execute in CI
    Then the mismatch causes a failing check

  Scenario: Integrator documentation review (AC-05)
    Given an integrator reads the payment status and retry guide
    When observation is unavailable or a reorg changes settlement
    Then the guide explains why historical Paid is not current guaranteed finality
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Static | OpenAPI lint, schema and example validity | AC-01, AC-04 |
| Unit | Error category mapping and redaction | AC-02 |
| HTTP integration | Status, schema, auth/limits, retry/error behavior | AC-01–04 |
| Documentation review | Guide consistency with domain and actual alpha capabilities | AC-05 |

## 10. Implementation Tasks

- [ ] Approve version and compatibility policy, stable problem URI namespace and schemas.
- [ ] Write OpenAPI contract and synthetic examples before endpoint implementation.
- [ ] Add lint and HTTP contract tests to CI; review documentation and error redaction.
- [ ] Verify runtime and spec agree on all paths and responses before alpha release.

## 11. Security & Privacy

No real token, wallet address, viewing key or private transaction record in examples. Prevent error-based information leakage and do not echo user-supplied values. Document TLS, limits, rate limiting, idempotency and stale evidence.

## 12. Dependencies

US-019, US-020, US-021; EP-02 and EP-03 domain contracts; EP-10 deployment. EP-06 uses separate webhook contract.

## 13. Open Questions

Approve schema file path, precise OpenAPI release/tooling, URI namespace, default limits, timestamp precision, compatibility checking and response schema decisions from US-019/020. Decide whether to generate or maintain schemas contract-first.

## 14. Definition of Done

- [ ] All acceptance criteria and applicable failure scenarios pass.
- [ ] Relevant unit, application and HTTP integration tests pass.
- [ ] Formatting, lint and CI pass.
- [ ] Security and privacy review is complete; deferred work is tracked.
- [ ] OpenAPI contract, ADRs and relevant diagrams are aligned.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-05](../epics/EP-05-rest-api.md)
- [Glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
- [Contribution guidelines](../../../CONTRIBUTING.md)
- [RFC 9457 — Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
