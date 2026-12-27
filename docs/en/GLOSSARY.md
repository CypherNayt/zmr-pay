# ZMR Pay — Domain Glossary

## 1. Purpose

This document defines the ubiquitous language of ZMR Pay. Contributors should use these terms consistently across source code, documentation, APIs, tests and business specifications.

English is the canonical language of the domain.

## 2. Actors

### Merchant

An individual or organization accepting ZMR payments through ZMR Pay. The merchant retains control over their spending keys.

### Customer

An individual or organization paying an invoice.

### Operator

An individual or organization deploying, configuring and maintaining a ZMR Pay instance.

### Integrator

A developer or service integrating with the ZMR Pay API.

## 3. Monetary Concepts

### ZMR

The native cryptocurrency of the Zecnero blockchain.

### Zatoshi

The smallest atomic monetary unit of ZMR.

1 ZMR = 100,000,000 zatoshis.

### Monetary Amount

A non-negative quantity of ZMR represented internally as an integer number of zatoshis. Floating-point arithmetic must not be used for monetary calculations.

### Expected Amount

The monetary amount requested by an invoice.

### Received Amount

The total amount of detected, canonical deposits associated with an invoice.

### Confirmed Amount

The total amount of associated canonical deposits satisfying the required confirmation threshold.

### Outstanding Amount

The remaining amount required to satisfy an invoice. Whether a calculation uses received or confirmed amounts must be explicit.

### Overpayment

A situation where the received or confirmed amount exceeds the expected amount.

### Partial Payment

A situation where a positive amount has been received but the expected amount has not yet been reached.

## 4. Invoice Concepts

### Invoice

A payment request created by a merchant for a specific monetary amount. An invoice has a unique identifier, a payment address, an expected amount and an expiration policy.

### Invoice ID

A unique identifier assigned to an invoice by ZMR Pay.

### Payment Address

A Zecnero receiving address associated with an invoice. Payment addresses must not be reused across invoices.

### Expiration

The point in time after which an invoice is no longer open for normal payment processing. Expiration does not prevent blockchain deposits.

### Late Payment

A payment received after the invoice expiration deadline. The precise rule used to determine lateness must be defined in the business specifications.

## 5. Blockchain Concepts

### Transaction

An operation submitted to the Zecnero blockchain. A transaction may contain multiple outputs and may produce multiple deposits.

### Transaction ID (TxID)

A cryptographic identifier of a blockchain transaction.

### Deposit

An incoming monetary output detected by a wallet. A deposit is a blockchain observation, not an invoice.

### Deposit ID

A unique identifier of an incoming output. It must distinguish multiple deposits originating from the same blockchain transaction.

### Payment

The business-level association and accounting of one or more deposits toward an invoice.

#### Payment Flow

![ZMR Pay Payment Flow](../assets/diagrams/domain/payment-flow.svg)

[Editable Excalidraw source](../assets/diagrams/domain/payment-flow.excalidraw)

An invoice may receive multiple deposits, potentially from different transactions. A transaction identifier alone is therefore insufficient to identify every deposit.

### Block

A collection of transactions included in the blockchain.

### Block Height

The position of a block within the blockchain.

### Block Hash

A cryptographic identifier of a specific block.

### Confirmation

A measure of the depth of a transaction within the current canonical blockchain.

### Confirmation Threshold

The minimum number of confirmations required before a deposit is considered confirmed. The production threshold remains to be specified.

### Blockchain Reorganization (Reorg)

A change in the canonical blockchain that may invalidate previously observed blocks or deposits, or reduce their confirmation count.

### Shielded Pool

A privacy-preserving transaction pool supported by the blockchain, such as Sapling or Orchard. Supported pools depend on the network and protocol rules.

## 6. Wallet Concepts

### Wallet

Software responsible for managing blockchain addresses, keys and transaction information.

### Watch-Only Wallet

A wallet capable of observing incoming funds without having the private keys required to spend them.

### Spending Key

A cryptographic secret authorizing the spending of funds. ZMR Pay must never require access to spending keys.

### Incoming Viewing Key

A cryptographic key enabling the observation of incoming shielded payments. Viewing keys are sensitive information.

### Diversifier Index

An index used in shielded address derivation.

### Wallet Synchronization

The process of scanning blockchain data to discover relevant wallet transactions and deposits.

### Scan Cursor

An opaque checkpoint used to resume deposit retrieval. Cursor behavior during reorganizations must be validated before production use.

## 7. Integration Concepts

### Payment Observer

A component responsible for retrieving blockchain payment observations.

### Address Provider

A component responsible for allocating payment addresses.

### Webhook

An HTTP notification sent to an external system when a relevant business event occurs.

### Webhook Signature

A cryptographic authentication mechanism allowing a recipient to verify a webhook's authenticity and integrity.

### Idempotency

The property that processing the same operation multiple times does not produce unintended duplicate effects.

### Domain Event

An immutable representation of something meaningful that has occurred within the business domain.

## 8. Proposed Invoice States

The following states form an initial domain model. Their exact transitions and business rules must be defined through User Stories and acceptance criteria.

| State | Meaning |
|-------|---------|
| Pending | Awaiting payment |
| PartiallyPaid | Insufficient amount received |
| Confirming | Expected amount received but not sufficiently confirmed |
| Paid | Expected amount sufficiently confirmed |
| Expired | Payment deadline has passed |

Overpayment, late payment and blockchain reorganization are additional business conditions that may affect invoice processing. They must not be ignored or silently discarded.

### Invoice Lifecycle

![ZMR Pay Invoice Lifecycle](../assets/diagrams/domain/invoice-lifecycle.svg)

[Editable Excalidraw source](../assets/diagrams/domain/invoice-lifecycle.excalidraw)

> This diagram represents a provisional domain model, not an exhaustive state machine. Expiration and settlement may ultimately be modeled independently. Reorganizations can reverse previously observed payment states. State transitions will be refined through User Stories and acceptance criteria.

## 9. Development Terminology

### Epic

A collection of related business capabilities.

### User Story

A description of a requirement from the perspective of an actor and their expected benefit.

### Acceptance Criteria

Verifiable conditions that a User Story must satisfy.

### Architecture Decision Record (ADR)

A document recording an architectural decision, its context and its consequences.

### Minimum Viable Product (MVP)

The smallest usable version delivering the essential business capabilities of ZMR Pay.
