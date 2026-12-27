---
id: EP-04
title: Zecnero Wallet Integration
status: proposed
priority: MVP
milestone: v0.2.0
language: en
source_version: 1
---

# EP-04 — Zecnero Wallet Integration

## 1. Context

Regtest using zecnerod 1.0.2 and wallet 0.4.2 validated local authenticated JSON-RPC, watch-only allocation, a 5 ZMR Sapling deposit and one/21 confirmations. The official integration documentation describes Orchard deposits for Mainnet and post-NU2 Testnet. Mainnet-compatible Orchard, wallet ownership/provenance checks, pagination and real reorganization recovery remain open.

## 2. Objective

Implement outbound integration contracts that provide trusted addresses, validated deposit observations and coherent chain evidence to EP-02 and EP-03 while keeping the gateway non-custodial.

## 3. Business Value

Merchants can operate an independent payment gateway with safe monitoring and deterministic recovery. Developers can test domain rules without binding business logic to wallet JSON or network infrastructure.

## 4. Scope

- [ ] Communicate with the Wallet RPC
- [ ] Use a Watch-Only Wallet
- [ ] Verify Wallet Synchronization
- [ ] Resume Wallet Observation After Interruption

## 5. Out of Scope

Spending, withdrawals, key custody, refund automation, direct wallet cryptography, public HTTP API (EP-05), webhook delivery (EP-06), production operational infrastructure (EP-10).

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-EP-04-001 | Only permitted authenticated read/allocation operations, with strict request/response validation and bounded retry. |
| BR-EP-04-002 | Provision an isolated, verified merchant watch-only wallet; spending keys remain external. |
| BR-EP-04-003 | Receiving allocation is scoped and exclusive, including recovery from unknown outcomes. |
| BR-EP-04-004 | New settlement requires coherent, fresh and complete canonical evidence. |
| BR-EP-04-005 | Durable scoped checkpoints and idempotent replay preserve coverage; confirmation refresh is separate. |
| BR-EP-04-006 | No mainnet use before Orchard, synchronization, recovery and security validation. |

## 7. Domain Concepts

Application ports: AddressProvider, PaymentObserver, NodeEvidenceProvider, ObservationCheckpointStore. Proposed infrastructure adapters: WalletRpcClient, node read-only client, typed DTO mapping, credential provider and ObserverWorker. These names are architectural proposals, not established Rust interfaces. Initial local Regtest endpoints: wallet 127.0.0.1:28735 (Bearer token), node 127.0.0.1:28443 (cookie authentication). Ports are configurable; these are experiment settings only.

### Observed RPC contract

The successful Regtest request used method list_deposits and params minconf=21, limit=100. Response contained deposits, catching_up=false, final=true, horizon_height=105, scanned_height=125, minconf=21, more=false and next_cursor. One deposit held value=500000000, confirmations=21, height=105, pool=sapling, address, block_hash, diversifier_index, id, label, output_index, txid, in_address_book, and nullable memo/spent. The exact meanings of fields, cursor parameters, status and allocation methods need versioned contract tests. No method is inferred from CLI naming.

## 8. User Stories

| ID | Title | Priority | Status |
|---|---|---|---|
| [US-015](../user-stories/US-015-wallet-rpc-client.md) | Communicate with the Wallet RPC | MVP | proposed |
| [US-016](../user-stories/US-016-watch-only-wallet.md) | Use a Watch-Only Wallet | MVP | proposed |
| [US-017](../user-stories/US-017-wallet-synchronization.md) | Verify Wallet Synchronization | MVP | proposed |
| [US-018](../user-stories/US-018-resume-wallet-observation.md) | Resume Wallet Observation After Interruption | MVP | proposed |

## 9. Dependencies

| Dependency | Reason | Blocking? |
|---|---|---|
| [EP-01](EP-01-domain-foundations.md) | Validated amount/address/output identity | Yes |
| [EP-02](EP-02-invoice-management.md) | AddressProvider and merchant-scoped allocation | Contract collaboration |
| [EP-03](EP-03-payment-detection-settlement.md) | Observer, accounting and reconciliation contracts | Contract collaboration |
| EP-10 | Durable checkpoint storage/operational recovery | Yes before production |

Develop ports jointly with EP-02/EP-03, using fake adapters first. Implement US-015 and US-016, then US-017 and US-018. Complete end-to-end Orchard and recovery validation before production.

## 10. Security and Privacy

Require trusted wallet provisioning evidence, private authenticated endpoints, least privilege and protected secret files. Avoid arbitrary RPC forwarding and unsafe mutations. Never expose spending keys, wallet tokens or viewing keys in code, fixtures or logs. Mark incomplete or divergent observations as unavailable.

## 11. Risks and Open Questions

| Risk | Mitigation or decision |
|---|---|
| RPC compatibility | Pin and test wallet/node release combinations; actual full integration guide could not be retrieved during drafting. |
| Ambiguous wallet ownership or capability | Document verified provisioning and binding; reject unverifiable readiness. |
| Sapling-only local proof | Validate Orchard with representative protocol rules before production. |
| Cursor/filter confusion | Keep distinct scoped cursors; verify pagination and recovery contract. |
| Stale chain, restart or fork | Reconcile coherent canonical evidence; test real recovery. |
| Credential compromise | Protect and rotate secrets, prevent arbitrary endpoints and methods. |

## 12. Acceptance Criteria

- [ ] All four stories meet their criteria at applicable levels.
- [ ] Domain tests can run without a real wallet or node; adapter tests verify contract errors and secret handling.
- [ ] Isolated Regtest payment and actual Orchard integration are reproducibly documented.
- [ ] Wallet/node interruption and durable replay preserve checkpoint consistency, address exclusivity and accurate accounting.
- [ ] No gateway component can request or use merchant spending keys.

## 13. Definition of Done

- [ ] Four stories reviewed and implemented.
- [ ] Relevant Rust, RPC contract, integration and recovery tests pass.
- [ ] Supported versions, secrets handling and watch-only setup documented.
- [ ] Representative Orchard and actual restart/reorg behavior validated before production.
- [ ] CI, security review, ADRs and diagrams updated.

## 14. Diagrams

![Proposed wallet integration ports and adapters](../../assets/diagrams/architecture/wallet-integration.svg)

[Editable Excalidraw source](../../assets/diagrams/architecture/wallet-integration.excalidraw)

Application calls ports implemented by infrastructure adapters. The merchant spending wallet is outside ZMR Pay. All components and deployment settings shown are proposed except local Regtest observations.

## 15. References

- [Vision](../VISION.md)
- [Roadmap](../ROADMAP.md)
- [Glossary](../GLOSSARY.md)
- [EP-02](EP-02-invoice-management.md)
- [EP-03](EP-03-payment-detection-settlement.md)
- [Zecnero RPC documentation](https://docs.zecnero.org/docs/integrators/rpc)
- [Shielded deposits](https://docs.zecnero.org/docs/integrators/shielded-deposits)
- [Wallet exchange integration guide (official link; exact method details still need review)](https://gitlab.com/zecnero/zecnero-wallet/-/blob/main/docs/exchange-integration.md)
