---
id: US-024
epic: EP-06
title: Sign and Verify Webhook Notifications
status: proposed
priority: MVP
milestone: v0.3.0
language: en
source_version: 1
---

# US-024 — Sign and Verify Webhook Notifications

## 1. User Story

**As an** integrator,  
**I want** to verify a signed webhook before processing its content,  
**So that** I can reject forged, altered or excessively old notifications.

## 2. Context

Webhook authentication is distinct from merchant REST API credentials and wallet/node credentials. HTTPS protects the connection; message authentication lets the merchant verify payload integrity and sender possession of a shared secret.

## 3. Scope

Proposed v1 scheme: HMAC-SHA-256 (RFC 2104 construction) using a distinct random secret of at least 256 bits per endpoint generation/key ID, stored with restricted access. POST the same immutable UTF-8 JSON bytes on retries; sign a new attempt timestamp with the active key. Content-Type application/json, no compression or body transformations. Proposed headers (single values only):

| Header | Value |
|---|---|
| ZMR-Webhook-Id | stable delivery_id, opaque visible ASCII |
| ZMR-Webhook-Key-Id | active key identifier, opaque visible ASCII |
| ZMR-Webhook-Timestamp | current attempt Unix seconds, canonical decimal |
| ZMR-Webhook-Signature | `v1=<64 lowercase hex characters>` |

Signed input is the byte concatenation of ASCII `v1` + LF + delivery_id + LF + key_id + LF + timestamp + LF + exact raw body bytes. The illustrative notation LF is one byte 0x0A; no literal backslash-n, delimiter escaping or trailing newline is added to the body. Restrict ID tokens to `[A-Za-z0-9_-]` and bounded lengths, timestamp to a canonical bounded non-negative integer; reject duplicates/ambiguous headers. Compute HMAC-SHA-256 over these bytes and compare decoded MAC in constant time. The event_id and all fields in the raw JSON body are covered. Key ID must resolve to a trusted subscription/endpoint generation, not an arbitrary secret source. Never sign parsed/re-serialized JSON.

Proposed default verification tolerance ±300 seconds against receiver UTC clock; reject invalid/overflowing timestamps and out-of-window attempts. This limits freshness, not duplicates; US-026 persists event IDs. Stable delivery ID does not change on retry or redrive, but attempt timestamp is recomputed and the signature regenerated. Rotation supports an explicit overlap window for old/new key IDs; stop accepting revoked/expired keys, activate new secret before signing with it. Receiver rejects unknown versions. Use maintained cryptographic libraries and test vectors, not custom cryptographic primitives.

## 4. Out of Scope

OAuth, asymmetric signature scheme, public key exchange API, spending-key signatures, certificate pinning, secret distribution over webhooks, merchant self-service management.

## 5. Business Rules

- BR-01: Generate independent high-entropy secrets per endpoint generation, securely provision out of band and protect at rest. No API/wallet secret reuse.
- BR-02: Authenticate exact raw body bytes, protocol version, delivery ID, key ID and attempt timestamp as specified. TLS certificate verification remains mandatory in production.
- BR-03: Before business processing bound body size, parse single canonical headers, resolve trusted active/overlap key and verify freshness/MAC; only then parse and validate JSON structure.
- BR-04: Use fixed version prefix and constant-time MAC comparison. Reject absent, malformed, duplicate, unknown-key, stale/future or invalid signature without exposing detailed verification internals.
- BR-05: Rotate keys with a bounded overlap, explicit revocation and clear cutover. A pending delivery is signed at send time with its endpoint’s valid active key; old attempts may be rejected after revocation and retried with new credentials if allowed.
- BR-06: Never put webhook secrets, MACs, raw payload or signing input in logs; no real keys in examples. Receiver must deduplicate valid repeated events even within tolerance.

## 6. Domain Model

WebhookSigningKey (key_id, endpoint generation, validity, secret reference), SignatureSigner, SignatureVerifier reference contract, immutable WebhookPayload, Clock. Signing is transport behavior, not a domain event mutation.

### Invariants

- INV-01: An event body is unchanged across authenticated attempts.
- INV-02: Acceptance requires a matching MAC and allowed timestamp/key.
- INV-03: No credentials cross trust boundaries other than intended signature and key ID.

## 7. Acceptance Criteria

- [ ] AC-01: A deterministic signing/verification fixture authenticates raw body, delivery ID, key ID and timestamp, including Unicode and whitespace.
- [ ] AC-02: Body or signed-header modification, malformed/duplicate headers, missing signatures and unsupported version/key all fail before application effects.
- [ ] AC-03: Boundary tests accept timestamps within proposed tolerance and reject older or farther-future timestamps, while valid duplicate events still require deduplication.
- [ ] AC-04: A retry uses the same body/delivery identity and current signature; rotation accepts explicitly allowed overlapping keys and rejects revoked/expired key IDs.
- [ ] AC-05: Secrets are independent and protected, logs contain no secrets or payloads, and exposed delivery requires verified HTTPS.

## 8. BDD Scenarios

```gherkin
Feature: Sign and verify webhook notifications

  Scenario: Verify raw bytes (AC-01)
    Given a synthetic signing secret and deterministic timestamp
    And a UTF-8 payload containing whitespace and Unicode
    When the signer computes the prescribed MAC
    Then the receiver verifies the original bytes and headers

  Scenario Outline: Reject tampering or invalid headers (AC-02)
    Given a signed delivery with <problem>
    When verification runs
    Then authentication fails before application processing
    Examples:
      | problem |
      | changed raw body |
      | changed delivery ID |
      | changed key ID |
      | changed timestamp |
      | duplicate signature header |
      | malformed MAC |
      | missing signature |
      | unsupported version or unknown key |

  Scenario Outline: Timestamp boundary (AC-03)
    Given a valid MAC and receiver clock at 1000000 seconds
    When the signed attempt time is <time>
    Then verification is <result>
    Examples:
      | time | result |
      | 999700 | accepted |
      | 1000300 | accepted |
      | 999699 | rejected |
      | 1000301 | rejected |

  Scenario: Retry and key rotation (AC-04)
    Given a pending delivery signed with an old key
    And a new key becomes active during the approved overlap
    When the delivery is retried
    Then the body and delivery ID remain unchanged
    And the new attempt uses the active key and new signing time
    And a revoked key no longer verifies

  Scenario: Protect credentials (AC-05)
    Given two endpoint generations with independent signing keys
    When one key is used and a verification failure is logged
    Then the other key is not exposed
    And logs contain no raw payload, MAC or secrets
    And a non-TLS production endpoint is rejected
```

## 9. Test Strategy

| Level | Behavior | Criteria |
|---|---|---|
| Unit | Known HMAC fixtures, byte canonicalization, timing and MAC failures | AC-01–04 |
| Application | Scoped key lifecycle and immutable payload | AC-04–05 |
| Integration | Raw HTTP receiver, header duplication, TLS, log redaction | AC-01–05 |
| Security review | Crypto library selection, secret provisioning, rotation and replay | AC-02–05 |

## 10. Implementation Tasks

- [ ] Approve signing profile, delimiters, clock tolerance and rotation in ADR.
- [ ] Produce deterministic synthetic fixtures and independent verifier tests first.
- [ ] Implement signer and example receiver using reviewed libraries.
- [ ] Verify raw transport, secret protection, HTTPS, rotation and redaction.

## 11. Security & Privacy

Shared secrets permit both parties to compute a MAC; this is not a public nonrepudiation signature. Keep secret storage and distribution private, and monitor clock skew. Treat untrusted headers as bounded input. Pair freshness with durable deduplication and endpoint authorization.

## 12. Dependencies

US-023 payload/identity; US-025 attempt transport; US-026 verification/deduplication. EP-10 secrets, clock and production deployment. EP-05 API auth deliberately separate.

## 13. Open Questions

Review whether to adopt a compatible ecosystem signing scheme instead of this proposed v1 profile. Approve header lengths, clock skew and key lifecycle, storage, receiver examples and interoperability fixture before release.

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
- [RFC 2104 — HMAC](https://www.rfc-editor.org/rfc/rfc2104.html)
- [Security policy](../../../SECURITY.md)
