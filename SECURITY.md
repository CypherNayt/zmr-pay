# ZMR Pay — Security Policy

## 1. Project status

ZMR Pay is in early development. No production release is currently supported. Use Regtest or Testnet and never entrust experimental deployments with real payment flows.

## 2. Security principles

ZMR Pay is self-hosted and non-custodial. It must never request, store or use spending keys or seed phrases. Incoming viewing keys, wallet credentials, API tokens and webhook secrets are sensitive. Collect only necessary data and enforce least privilege.

## 3. Trust boundaries

![Security trust boundaries](docs/assets/diagrams/architecture/security-boundaries.svg)

[Editable Excalidraw source](docs/assets/diagrams/architecture/security-boundaries.excalidraw)

The diagram is a proposed architecture, not a verified deployment. Merchant spending keys remain outside the gateway. The gateway relies on authenticated wallet observations and must validate synchronization, network identity and canonical chain state.

## 4. Threat model

Consider payment address substitution, forged payment observations, duplicate deposits, reorganizations, stale wallet state, unauthorized invoice access, webhook forgery and replay, secret disclosure, compromised dependencies and denial of service. Non-custodial operation does not eliminate these risks.

## 5. Secrets and infrastructure

- Keep node and wallet RPC endpoints private and authenticated; use protected transport across hosts.
- Restrict filesystem permissions and service privileges.
- Never commit secrets, real wallet files or seed phrases.
- Redact sensitive information from logs, errors and test fixtures.
- Rotate compromised credentials and protect backups.
- Use TLS for public API traffic and verify access to merchant resources.

## 6. Payment integrity

Represent amounts as integer zatoshis with checked arithmetic. Allocate unique invoice addresses. Deduplicate observations using output-level identifiers. Validate chain identity, synchronization and confirmation thresholds. Reconcile reorganizations and never treat stale or incomplete observations as proof of settlement. Confirmation policy must be documented and tested.

## 7. Webhook security

Authenticate notifications using signatures over the payload and relevant metadata. Define timestamp tolerance, event identifiers, replay protection, retry behavior and secret rotation. Recipients must verify signatures and process events idempotently. Restrict outbound destinations to mitigate SSRF. Exact protocols require an ADR and tests.

## 8. Secure development

Use reviewed pull requests, signed commits, locked dependencies and automated formatting, linting and tests. Introduce dependency vulnerability checks, secret scanning and release integrity verification. Test authorization, malformed inputs, overflow, replay, reorganization and recovery scenarios. These controls are planned until configured and verified.

## 9. Reporting vulnerabilities

Do not open public issues containing exploitable details, secrets or personal information. Use GitHub private vulnerability reporting if enabled on the repository Security tab. If unavailable, request a private reporting channel from the maintainers without disclosing vulnerability details publicly. A dedicated contact and private reporting configuration must be established before production release.

Include affected versions, impact, reproducible steps using test data and suggested mitigation if available. Never access other users' data or disrupt live services. Coordinate disclosure with maintainers; no fixed response time or bounty is promised at this stage.

## 10. Incident response

Triage reports privately, assess impact, contain exposure, prepare and test fixes, notify affected operators as appropriate, and publish an advisory when safe. Rotate affected credentials and document recovery guidance. Avoid disclosing reporter identity without consent.

## 11. Release readiness

Before a production release, validate the threat model, private reporting channel, dependency checks, access controls, backup and recovery, payment reconciliation and end-to-end tests on a representative network. Obtain independent security review where feasible. Document supported versions and known limitations.
