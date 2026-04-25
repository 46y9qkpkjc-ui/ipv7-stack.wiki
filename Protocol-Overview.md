# IPv7 Protocol Overview

## Design Principles

IPv7 is designed around three core principles:

1. **Identity-Centric**: Source identity drives all policy and routing decisions
2. **Cryptographically Bound**: Source claims about origin are cryptographically verified
3. **Trust-Based**: Network-layer trust signals enable intent-based networking

## Problem Statement

### Current IPv4/IPv6 Limitations

- **No Source Authentication**: IP addresses can be spoofed or hidden
- **Proxy Opacity**: Traffic can be routed through proxies, masking true origin
- **Policy Blindness**: Routers have no visibility into traffic intent or origin trust
- **IoT Vulnerability**: Device compromise goes undetected at network layer

### IPv7 Solutions

- **Source-Provider Validation (SPV)**: Cryptographic signatures bind traffic to source network
- **Hierarchical Identity**: Service, location, provider, tenant, and role-based identity
- **Trust Signaling**: Per-identity reputation and trust scores
- **Policy Enforcement**: Three-stage router pipeline for intent-based routing

## Packet Structure

### IPv7 Header (40 bytes)

```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version| Traffic Class |           Flow Label                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Payload Length        |  Next Header  |   Hop Limit   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                                 |
|                         Source (8 bytes)                        |
|                                                                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                                 |
|                      Destination (8 bytes)                      |
|                                                                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Trust     |                  Reserved (15 bytes)             |
|    Lvl       |                                                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Fields

- **Version**: 7 (4 bits)
- **Traffic Class**: QoS marking (8 bits)
- **Flow Label**: Flow identifier (20 bits)
- **Payload Length**: Data payload size (16 bits)
- **Next Header**: Protocol type (8 bits)
- **Hop Limit**: TTL equivalent (8 bits)
- **Source ID**: Source identity hash (64 bits)
- **Destination ID**: Destination identity hash (64 bits)
- **Trust Level**: VeryLow/Low/Medium/High/VeryHigh (8 bits)
- **Reserved**: Extension space (120 bits)

## Identity Representation

### Hierarchical Identity String

```
eiT_abc123/service.location.provider.tenant.role.trust.scope
```

**Components**:
- **EIT**: Ephemeral Identity Token (32-byte random value)
- **Service**: Application identifier (e.g., "webserver", "iot-sensor")
- **Location**: Geographic/logical location (e.g., "us-west", "eu-central")
- **Provider**: Network provider (e.g., "isp1", "cloud-aws")
- **Tenant**: Organization/customer (e.g., "acme-corp", "tenant-42")
- **Role**: Identity role (e.g., "client", "proxy", "backbone")
- **Trust**: Trust level (VeryHigh/High/Medium/Low/VeryLow)
- **Scope**: Reputation scope (Local/Regional/Global)

### Identity Hashing

Identities are hashed to 64-bit values for packet headers:

```
source_id = SHA256(identity_string)[0:8]
```

## Source-Provider Validation (SPV)

### Signature Scheme

- **Algorithm**: Ed25519 (IETF-standardized, NIST-approved)
- **Key Size**: 32 bytes (256 bits)
- **Signature Size**: 64 bytes
- **Public Key**: Registered per provider

### Validation Process

1. Router receives packet with source identity and SPV signature
2. Look up provider public key in registry
3. Verify: `Verify(public_key, packet_data, signature)`
4. If valid: Accept packet, record trust level
5. If invalid: Drop packet (or log for analysis)

## Trust & Reputation System

### Trust Levels

```rust
enum TrustLevel {
    VeryLow = 0,    // Untrusted, drop most traffic
    Low = 1,        // Quarantined, rate-limited
    Medium = 2,     // Standard handling
    High = 3,       // Privileged routing
    VeryHigh = 4,   // Maximum privileges
}
```

### Reputation Tracking

Per-identity reputation entry:

```rust
struct ReputationEntry {
    trust_level: TrustLevel,
    success_count: u32,      // Successful packets
    violation_count: u32,    // Failed validations or attacks
    last_updated: Timestamp,
}
```

### Scope Levels

- **Local**: Per-router reputation
- **Regional**: Across geographic region
- **Global**: Network-wide reputation (via gossip protocol)

## Three-Stage Router Pipeline

### Stage 1: Fast Path (Trust Checking)

- Check source identity against local trust cache
- If cached as VeryHigh: accept immediately
- If cached as VeryLow: drop immediately
- Otherwise: proceed to Stage 2

### Stage 2: Validation Path (SPV)

- Extract SPV signature and public key reference
- Look up provider key in registry
- Verify signature cryptographically
- Update reputation entry
- Determine trust level

### Stage 3: Routing Path (Policy Enforcement)

- Apply per-trust-level policies
- VeryHigh: Forward with priority queuing
- High: Forward normally
- Medium: Forward with rate limiting
- Low: Queue with jitter, sample for analysis
- VeryLow: Drop

## Cryptographic Guarantees

### What IPv7 Provides

✅ **Source Authentication**: Can verify packet origin
✅ **Tamper Detection**: Cannot modify packet header without invalidating signature
✅ **Replay Prevention**: EIT tokens are single-use, timestamps prevent replay
✅ **Forward Secrecy**: Old EIT compromises don't affect new tokens

### What IPv7 Does NOT Provide

❌ **Confidentiality**: IPv7 is not encrypted (use TLS/QUIC for encryption)
❌ **Perfect Privacy**: Identity may reveal service/provider information
❌ **DDoS Immunity**: SPV validation doesn't prevent volumetric attacks

## Use Cases

### Botnet Mitigation

Infected IoT devices are detected via:
- Sudden change in traffic pattern
- SPV validation failures
- Trust level downgrade

Network can isolate compromised devices at Layer 3.

### Interactive Media

Real-time applications (VoIP, gaming) require:
- Low-latency routing (Fast Path)
- Priority queuing (VeryHigh/High trust)
- Jitter protection

### Streaming Video

Bulk content requires:
- Medium/High trust handling
- Rate limiting per content type
- Congestion signaling

## Standards Track Status

- **IETF Draft**: [draft-subbiah-ipv7](https://datatracker.ietf.org/doc/draft-subbiah-ipv7/)
- **Status**: Standards Track (submitted April 25, 2026)
- **Expires**: October 27, 2026
- **Next Version**: draft-subbiah-ipv7-01 (planned August 2026)

## Further Reading

- See [[Getting Started]] for implementation examples
- See [[Implementation]] for module-by-module breakdown
- See [[Deployment]] for production deployment guide
- See [[Security]] for threat model and cryptographic analysis