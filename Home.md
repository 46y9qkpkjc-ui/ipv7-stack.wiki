# IPv7: Identity-Centric Network Protocol

**Status**: ✅ Production-Ready | **Version**: 0.1.0 | **IETF Draft**: [draft-subbiah-ipv7](https://datatracker.ietf.org/doc/draft-subbiah-ipv7/)

## Quick Links

- **[IETF Draft](https://datatracker.ietf.org/doc/draft-subbiah-ipv7/)** — Official standards track proposal
- **[GitHub Repository](https://github.com/46y9qkpkjc-ui/ipv7-stack)** — Source code and documentation
- **[GitHub Discussions](https://github.com/46y9qkpkjc-ui/ipv7-stack/discussions)** — Community discussions
- **[Implementation Guide](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/IMPLEMENTATION-GUIDE.md)** — Technical architecture
- **[Contributing](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/CONTRIBUTING.md)** — How to contribute

## What is IPv7?

IPv7 is a network-layer protocol addressing critical security gaps in current IP architecture:

- **Source Authentication**: Cryptographic binding between traffic origin and provider
- **Proxy Mitigation**: First-hop validation to prevent unauthorized proxying  
- **Policy Enforcement**: Network-layer policy signaling for intent-based networking
- **IoT Security**: Native mechanisms for device identity and trust

## Why IPv7?

- Residential proxy networks ($B/year market) enable fraud and DDoS
- IoT devices (100M+) commonly compromised and exploited
- Network-layer defenses needed alongside application-layer controls
- Current IPv4/IPv6 lack native origin authentication

## Key Features

- **Identity-Centric Addressing**: Hierarchical identity strings replacing IP addresses
- **Source-Provider Validation (SPV)**: Ed25519 cryptographic signatures
- **Ephemeral Identity Tokens (EIT)**: Privacy-preserving session tokens
- **Trust & Reputation System**: Multi-level trust scoring per identity
- **Three-Stage Router Pipeline**: Fast path, validation, and policy enforcement

## Current Implementation

✅ **Production-Ready Rust Implementation**
- 2,520 lines of code
- 20/20 unit tests passing
- Zero compiler warnings
- >50K packets/second (single thread)

## Documentation

- [[Getting Started]] — Quick start guide
- [[Protocol Overview]] — Design principles and architecture
- [[Implementation]] — Module breakdown and API reference
- [[Deployment]] — Production deployment guide
- [[Security]] — Security analysis and threat model
- [[Community & Contributing]] — How to get involved
- [[Standards Process]] — IETF standardization timeline

## Community

- **Questions?** Post in [GitHub Discussions](https://github.com/46y9qkpkjc-ui/ipv7-stack/discussions)
- **Found a bug?** [Report on GitHub Issues](https://github.com/46y9qkpkjc-ui/ipv7-stack/issues)
- **Want to help?** See [[Community & Contributing]]

## Roadmap

- **v0.1.0** (April 2026) — Reference implementation + IETF draft published ✅
- **v0.2.0** (Q3 2026) — Performance optimization & Redis backend
- **v0.3.0** (Q4 2026) — Kernel module integration
- **v1.0.0** (Q2 2027) — Production kernel support + RFC publication

## Contact

- **Author**: Arunkumar Subbiah
- **Email**: arunkumar.subbiah@apexadversary.com
- **GitHub**: [@46y9qkpkjc-ui](https://github.com/46y9qkpkjc-ui)