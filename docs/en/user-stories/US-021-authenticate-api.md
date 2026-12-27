---
id: US-021
epic: EP-05
title: Authenticate and Authorize API Requests
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-021 — Authenticate and Authorize API Requests

## 1. User Story

**As an** operator,  
**I want** to authenticate integrators and authorize requests for their merchant and permitted operations,  
**So that** a credential cannot access another merchant or perform unauthorized actions.

## 2. Context

Merchant REST credentials are separate from zecnero-wallet Bearer tokens and zecnerod cookies. The gateway is an authenticated non-custodial API, not an unrestricted wallet proxy.

## 3. Scope

Proposed alpha scheme: opaque high-entropy API credentials supplied through Authorization: Bearer <merchant-api-key>; operator provisions/revokes via a secured local administrative workflow (not an internet-facing endpoint). A credential resolves to one MerchantId, credential ID, active/revoked/expired state and explicit permission set. Initial permissions are invoices:read and invoices:write; a write-only credential gets only its own creation response (no independent GET permission). Support overlapping key rotation and explicit expiry policy. Enforce at middleware and application/repository scope. Require TLS for non-loopback deployments; initially bind privately, no wildcard public CORS.

## 4. Out of Scope

User accounts, OAuth/OIDC, merchant self-service signup, public checkout credentials, public key management endpoint, webhook signature secrets, wallet access key management.

## 5. Business Rules

- BR-01: Generate secrets from a cryptographically secure random source with at least 256 bits entropy. Display the secret only when issued; persist a protected one-way verifier and nonsecret credential ID. Use a reviewed verifier design, constant-time secret comparison and protected storage.
- BR-02: Accept one well-formed Authorization Bearer header only. Reject missing, invalid, expired or revoked credentials before business effects using generic 401 and WWW-Authenticate: Bearer. Do not accept credentials in URLs or query strings.
- BR-03: Resolve MerchantId only from verified credential context; reject caller-supplied identity and enforce merchant scoping in all queries and creation reservations.
- BR-04: Return 403 for authenticated callers missing operation permission. For authorized read operations, unknown or other-merchant resources return identical 404 semantics.
- BR-05: Revocation must take effect on subsequent requests after committed revocation; rotation may provision a new credential then revoke the old. Define race semantics for already authorized in-flight requests and avoid stale authenticator caches.
- BR-06: Enforce TLS, connection/request/body/concurrency limits and rate limits per credential/merchant plus bounded unauthenticated traffic controls. Return 429 on applicable request rate limits. Never assume untrusted forwarded headers establish client identity.
- BR-07: Redact authorization and secrets from traces, logs and errors. Merchant API credentials are never forwarded to wallet or node; no wallet secret used as an API credential.

## 6. Domain Model

Proposed MerchantPrincipal (MerchantId, credential ID, permissions), ApiCredential verifier record, authentication adapter and authorization policy. Principal is constructed only by trusted authentication code; domain does not depend on HTTP headers.

### Invariants

- INV-01: No trusted principal from unverified transport data.
- INV-02: Credential cannot grant scope outside its merchant.
- INV-03: No spending secret or upstream token crosses API boundary.

## 7. Acceptance Criteria

- [ ] AC-01: A valid active credential with required permission resolves the correct merchant; an allowed request succeeds.
- [ ] AC-02: Missing, malformed, invalid, revoked and expired credentials return generic 401 challenge with no business side effects.
- [ ] AC-03: Valid credentials without the operation permission return 403; another merchant’s invoice returns 404 when read permission exists.
- [ ] AC-04: After rotating/revoking, the new credential succeeds and revoked credentials fail on subsequent requests; stored verifiers and logs contain no plaintext secrets.
- [ ] AC-05: Non-loopback without configured TLS deployment protection is rejected; rate/body limits are enforced and malicious inputs do not expose credentials or wallet internals.

## 8. BDD Scenarios

```gherkin
Feature: Authenticate and authorize API requests

  Scenario: Valid read permission (AC-01)
    Given a valid active credential mapped to merchant A with invoices:read
    When A retrieves an owned invoice
    Then the application receives the verified merchant A principal

  Scenario Outline: Authentication failure (AC-02)
    Given a request has <credential>
    When it reaches the authentication boundary
    Then status is 401 with a Bearer challenge
    And no invoice operation executes
    Examples:
      | credential |
      | missing credential |
      | duplicate or malformed Authorization header |
      | unknown secret |
      | revoked credential |
      | expired credential |

  Scenario: Permission and resource isolation (AC-03)
    Given a valid read-only credential belonging to merchant A
    When A attempts invoice creation
    Then status is 403
    When A reads an invoice belonging to merchant B
    Then status is 404

  Scenario: Rotation and revocation (AC-04)
    Given a valid old credential and a new credential for the same merchant
    When the old credential is revoked and the revocation commits
    Then subsequent requests with the old credential fail
    And the new credential works according to its permissions
    And persistent records and logs contain no plaintext credential

  Scenario: Protect transport and resource limits (AC-05)
    Given a configuration exposes the service without required TLS protection
    When the deployment is validated
    Then it is rejected
    Given a client exceeds a configured request rate limit
    When another request reaches that limit
    Then status is 429 without sensitive detail
    Given a request exceeds the configured body limit
    When it reaches the bounded HTTP boundary
    Then status is 413
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Verifier behavior, permission policy, secret redaction | AC-01–04 |
| Application | Merchant scope and lifecycle; no business side effects on denial | AC-01–04 |
| HTTP integration | 401 challenge, duplicates, 403/404, 429/413, TLS profile | AC-01–05 |
| Security tests | Cross-tenant negative tests, log review and key revocation race | AC-02–05 |

## 10. Implementation Tasks

- [ ] Review threat model and agree credential lifecycle, verifier and trusted deployment profile.
- [ ] Write failing authentication and authorization tests before implementing middleware.
- [ ] Implement protected provisioning/revocation and scoped policies.
- [ ] Test abuse limits and redaction, including reverse proxy behavior.

## 11. Security & Privacy

Protect credentials in transit and at rest; do not expose secrets in example shell commands, CI, fixtures or logs. Operator channel is trusted but must still require restricted permissions and audit. External deployment needs a reviewed TLS termination/trust boundary. Authorization is enforced even behind proxies.

## 12. Dependencies

US-019, US-020 and US-022 share API contract. EP-10 supplies protected persistent credential store, deployment and operational controls. EP-04 credentials remain separate.

## 13. Open Questions

Decide local provisioning mechanism, verifier format and secure storage, expiry policy, trusted proxy/TLS profile, rate and size budgets, revocation race semantics and audit retention. No auth library selected yet.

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
- [Security policy](../../../SECURITY.md)
- [HTTP Semantics (RFC 9110)](https://www.rfc-editor.org/rfc/rfc9110.html)
