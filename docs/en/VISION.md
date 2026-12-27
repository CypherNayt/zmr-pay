# ZMR Pay — Project Vision

## 1. Vision

Make private, decentralized and non-custodial cryptocurrency payments accessible to merchants and customers worldwide.

## 2. Mission

Build an open-source, self-hosted payment gateway for Zecnero (ZMR), enabling real-world payments while preserving privacy, security and financial sovereignty.

## 3. Problem Statement

Cryptocurrency payment solutions often rely on custodial intermediaries, centralized infrastructure or complex integrations. Merchants need a practical way to accept payments without surrendering control of their funds or unnecessarily exposing customer information.

## 4. Target Audience

- Merchants accepting ZMR for goods and services.
- Developers integrating payments into applications.
- Individuals seeking private payment options.
- Operators deploying independent payment infrastructure.

## 5. Core Principles

- **Financial sovereignty:** merchants retain exclusive control of their spending keys.
- **Privacy:** collect and retain only necessary information.
- **Decentralization:** enable independent, self-hosted deployments.
- **Security:** consider security throughout the development lifecycle.
- **Open source:** encourage transparent development and community contributions.
- **Accessibility:** support international users and clear documentation.

## 6. Product Objectives

Provide reliable invoice management, payment detection, confirmation tracking and integration interfaces without requiring custody of merchant funds.

## 7. MVP Scope

- Invoice creation and unique payment addresses.
- Watch-only wallet integration.
- Deposit detection and confirmation tracking.
- Invoice expiration and handling of partial, excess and late payments.
- Blockchain reorganization handling and idempotent processing.
- REST API and merchant authentication.
- Signed webhooks with retry support.
- Self-hosted deployment and health monitoring.

## 8. Out of Scope for the MVP

- Custodial services and management of merchant spending keys.
- Fiat conversion, exchange services and swaps.
- Escrow, lending and automatic refunds.
- Advanced analytics, merchant dashboard and hosted checkout.
- E-commerce plugins and point-of-sale integrations.

Future capabilities must remain consistent with the non-custodial mission. Custody of merchant spending keys is not a planned extension.

### Business Boundary

![ZMR Pay Business Boundary](../assets/diagrams/vision/business-boundary.svg)

[Editable Excalidraw source](../assets/diagrams/vision/business-boundary.excalidraw)

The diagram illustrates the proposed responsibility boundaries. Merchant spending keys remain outside ZMR Pay. Viewing keys and payment metadata still require protection.

## 9. Success Criteria

- A merchant can deploy ZMR Pay and create an invoice.
- A customer can pay the invoice using ZMR.
- Incoming deposits are detected and tracked reliably.
- Merchants receive authenticated payment notifications.
- Duplicate observations and blockchain reorganizations are handled safely.
- Merchants retain exclusive control of spending keys.
- Developers can integrate through a documented API.

## 10. Long-Term Vision

Potential extensions include a merchant dashboard, checkout interface, e-commerce plugins, SDKs, point-of-sale integrations, recurring invoices and multilingual interfaces.

## 11. Project Independence and Governance

ZMR Pay is an independent community project, not an official Zecnero or ZecMail product. Development decisions should be transparent and documented through User Stories, acceptance criteria and Architecture Decision Records (ADRs).

The project is dual-licensed under MIT OR Apache-2.0.
