---
id: US-015
epic: EP-04
title: Communicate with the Wallet RPC
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# US-015 — Communicate with the Wallet RPC

## 1. User Story

**As an** operator,  
**I want** to connect ZMR Pay to the configured wallet service through an authenticated, typed adapter,  
**So that** invoice and observation workflows can use the wallet safely and consistently.

## 2. Context

The local wallet CLI 0.4.2 served JSON-RPC on 127.0.0.1:28735 and accepted a Bearer token. A list_deposits request with minconf 21 and limit 100 returned one Sapling output plus scan metadata. Node RPC on port 28443 used separate cookie credentials. These are local Regtest observations, not the production contract.

## 3. Scope

Define the outbound Rust wallet transport, request and response DTOs, error handling, method allowlist, configuration validation, bounded requests and diagnostics. Map validated observations to domain types.

## 4. Out of Scope

Implementing the invoice API (EP-05), spending endpoints, raw cryptography, node mining commands or an unrestricted RPC proxy.

## 5. Business Rules

- BR-01: Use a configured endpoint and merchant-wallet binding. In the first local adapter use loopback only; do not allow user-supplied URLs or redirects. Keep token credentials separate from node cookie authentication.
- BR-02: Use typed JSON-RPC 2.0 envelopes with unique request IDs. Verify response correlation, version, result/error structure and required method fields; reject conflicting or malformed responses. HTTP success alone does not establish RPC success.
- BR-03: Set bounded connection/request deadlines, response size and concurrency limits. Retry only classified transient failures on safe reads with bounded backoff; never blindly repeat a mutation after an unknown outcome.
- BR-04: Allowlist the read and address-allocation operations needed by PaymentObserver and AddressProvider; exclude spending, shielding, withdrawal, seed and private-key methods. Verify exact allocation RPC method and schema against the supported wallet version before implementation.
- BR-05: Deserialize atomic amounts as checked integer values, never floating point. Treat unknown or inconsistent identity, network, pool or scan metadata as invalid or unsupported.
- BR-06: Use sanitized error categories including authentication, timeout, transport, RPC failure, incompatible contract and unknown mutation outcome. Redact tokens, secrets, financial details and raw bodies.

## 6. Domain Model

Proposed infrastructure: WalletRpcClient, WalletRpcConfig, typed request/response DTOs, SecretProvider and WalletRpcError. Application-facing ports remain AddressProvider and PaymentObserver. Candidate node evidence port is separate and read-only. Async HTTP and serialization libraries will be chosen through review.

### Invariants

- INV-01: No infrastructure DTO or credential enters invoice domain types.
- INV-02: No success is returned for uncorrelated, malformed or errored responses.
- INV-03: No spending operation is accessible through the gateway adapter.

## 7. Acceptance Criteria

- [ ] AC-01: A valid authenticated list_deposits response maps the observed integer amount, identity, address and scan metadata into a typed record.
- [ ] AC-02: HTTP authentication failure, timeout, malformed JSON, RPC error or mismatched response ID yields an explicit safe error.
- [ ] AC-03: Invalid numeric values and incomplete required metadata cannot be silently defaulted to zero or accepted as a deposit.
- [ ] AC-04: Only permitted methods can be invoked; mutation timeout returns unknown outcome and does not automatically retry.
- [ ] AC-05: Configuration rejects non-loopback or redirected endpoints in the initial local deployment profile; tokens never appear in logs.

## 8. BDD Scenarios

```gherkin
Feature: Communicate with the Wallet RPC

  Scenario: Decode the observed Regtest contract (AC-01)
    Given a configured local wallet endpoint and synthetic authenticated response
    And the response includes value 500000000, confirmations 21 and scanned_height 125
    When list_deposits is called with minconf 21
    Then a typed deposit page is returned
    And the amount is represented exactly as 500000000 zatoshis

  Scenario Outline: Reject unsafe responses (AC-02, AC-03)
    Given the wallet returns <failure>
    When the RPC adapter processes the reply
    Then an explicit error is returned
    And no deposit is accepted
    Examples:
      | failure |
      | unauthorized HTTP status |
      | timeout |
      | malformed JSON |
      | JSON-RPC error |
      | mismatched response ID |
      | negative value |
      | fractional atomic value |
      | missing required deposit identity |

  Scenario: Unknown allocation result (AC-04)
    Given a permitted allocation operation was sent
    When the connection fails before receiving its response
    Then an unknown outcome is reported
    And no automatic mutation retry is issued

  Scenario: Reject forbidden method (AC-04)
    Given the gateway adapter is configured
    When a withdrawal operation is requested
    Then no request is transmitted

  Scenario: Reject unsafe endpoint (AC-05)
    Given a non-loopback wallet endpoint in the local profile
    When configuration is validated
    Then the endpoint is rejected
    And no credentials are transmitted

  Scenario: Redacted diagnostic (AC-05)
    Given a request uses a secret test token
    When authentication fails
    Then diagnostics contain a safe error category
    And do not contain the token
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | DTO boundaries, correlation, classifications and allowlist | AC-01–04 |
| Integration | Local mock HTTP server, timeouts, redirects and secret redaction | AC-01–05 |
| End-to-end | Regtest wallet 0.4.2 contract and supported release matrix | AC-01–03 |

## 10. Implementation Tasks

- [ ] Review the domain rules and resolve blocking questions.
- [ ] Write failing tests with synthetic observations and deterministic chain state.
- [ ] Implement the minimum behavior.
- [ ] Refactor; run tests, formatting and lint.
- [ ] Verify applicable real wallet and storage contracts before release.

## 11. Security & Privacy

Use only watch-only credentials and a restricted RPC client. Authentication protects transport access but does not prove wallet ownership, watch-only status or canonical chain correctness. Reject unsafe routing and sanitize diagnostics.

## 12. Dependencies

US-001, US-002, US-003, US-005, US-008. US-016 establishes trusted wallet context. US-017 and US-018 specialize evidence and recovery.

## 13. Open Questions

Confirm supported wallet releases, exact mutation and address-book RPC names, parameter shapes, error kinds, status surface, amount bounds and authentication behavior. Select HTTP client, timeout/budget policy and endpoint configuration through ADR review.

## 14. Definition of Done

- [ ] Acceptance criteria and applicable failure tests pass.
- [ ] Regtest integration evidence is recorded where required; production Orchard and recovery gaps are tracked.
- [ ] Formatting, lint and tests pass.
- [ ] Relevant ADRs, glossary and diagrams are reconciled.
- [ ] Pull request is reviewed and merged.

## 15. References

- [EP-04](../epics/EP-04-wallet-integration.md)
- [EP-03](../epics/EP-03-payment-detection-settlement.md)
- [EP-02](../epics/EP-02-invoice-management.md)
- [Domain glossary](../GLOSSARY.md)
- [Git conventions](../GIT-CONVENTIONS.md)
