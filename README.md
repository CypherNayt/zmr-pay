
# ZMR Pay

> Private payments. Your keys. Your freedom.

An open-source, self-hosted, non-custodial payment gateway
for Zecnero (ZMR), built in Rust.

## Languages

English |
Français |
Deutsch |
Italiano |
Español |
简体中文 |
Русский |
العربية

## Project Status

> **Early development — Not ready for production.**
>
> ZMR Pay is currently in Sprint 0, focusing on technical
> validation, project foundations and business specifications.

## What is ZMR Pay?

ZMR Pay aims to enable merchants, developers and individuals
to accept private cryptocurrency payments using Zecnero,
without relying on centralized payment processors or
third-party custodians.

Merchants retain full control of their funds and private keys.

## Our Principles

- Privacy by design
- Non-custodial architecture
- Self-hosted infrastructure
- Open-source development
- Security by design
- Financial sovereignty
- Community-driven development
- International accessibility

## Planned Features

- [ ] Payment invoice creation
- [ ] Unique payment addresses
- [ ] Automatic payment detection
- [ ] Payment confirmation tracking
- [ ] Partial and excess payment handling
- [ ] Blockchain reorganization handling
- [ ] Watch-only wallet integration
- [ ] REST API
- [ ] Signed webhooks
- [ ] Merchant dashboard
- [ ] Payment checkout pages
- [ ] E-commerce integrations
- [ ] Multilingual support

## Technology Stack

| Component | Technology |
|-----------|------------|
| Core | Rust |
| HTTP API | Axum (proposed) |
| Database | PostgreSQL (proposed) |
| Blockchain | Zecnero |
| Wallet integration | Zecnero Wallet RPC |
| Architecture | Hexagonal Architecture |
| Version control | Git |
| CI/CD | GitHub Actions |

## Development Philosophy

ZMR Pay follows established software engineering practices:

- Domain-Driven Design (DDD)
- Test-Driven Development (TDD)
- Behavior-Driven Development (BDD)
- Hexagonal Architecture
- SOLID principles
- Conventional Commits
- GitHub Flow

Business requirements are documented through Epics,
User Stories and acceptance criteria.

Architectural decisions are documented through
Architecture Decision Records (ADRs).

## Documentation

- [Project Vision](docs/en/VISION.md)
- [Roadmap](docs/en/ROADMAP.md)
- [Domain Glossary](docs/en/GLOSSARY.md)
- [Translation Policy](docs/TRANSLATIONS.md)

English is the canonical language for business and
technical specifications.

## Contributing

Contributions are welcome, regardless of technical background.

You can contribute through:

- Software development
- Testing
- Security research
- Documentation
- Translation
- User experience design
- Community feedback

Please read our [Contributing Guidelines](CONTRIBUTING.md)
and [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

ZMR Pay is designed to operate without access to merchants'
private spending keys.

Please refer to our [Security Policy](SECURITY.md)
for responsible vulnerability disclosure.

## Independence

ZMR Pay is an independent community project.

It is not an official product of Zecnero or ZecMail.

## License

Licensed under either of:

- [MIT License](LICENSE-MIT)
- [Apache License, Version 2.0](LICENSE-APACHE)

at your option.

Unless explicitly stated otherwise, contributions submitted
for inclusion in this project shall be dual-licensed as above.

---

Built for privacy. Built for freedom. Built by the community.

