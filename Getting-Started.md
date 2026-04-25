# Getting Started with IPv7

## Installation

### From Source (Recommended)

```bash
git clone https://github.com/46y9qkpkjc-ui/ipv7-stack.git
cd ipv7-stack
cargo build --release
```

### Prerequisites

- Rust 1.70+
- Cargo
- Linux/macOS/Windows

### Verify Installation

```bash
cargo test --release
# Output: test result: ok. 20 passed
```

## Quick Start

### 1. Create an IPv7 Packet

```bash
cargo run --example packet_parser -- create-packet
```

### 2. Parse a Packet

```bash
cargo run --example packet_parser -- parse-packet
```

### 3. Test SPV Validation

```bash
cargo run --example spv_validation
```

### 4. Run Router Demo

```bash
cargo run --example router_demo
```

## Understanding the Architecture

### Core Components

1. **Packet** (`packet.rs`)
   - 40-byte IPv7 header
   - Optional Variable-Length Identity Block (VLIB)
   - Payload data

2. **Identity Block** (`identity.rs`)
   - Hierarchical identity strings
   - Format: `eit_xxx/service.location.provider.tenant.role.trust.scope`
   - JSON-serializable

3. **Source-Provider Validation** (`spv.rs`)
   - Ed25519 signature verification
   - Provider key registry
   - Policy enforcement

4. **Cryptography** (`crypto.rs`)
   - Ed25519 signatures
   - SHA-256 hashing
   - Ephemeral tokens

5. **Router** (`router.rs`)
   - Three-stage pipeline
   - Fast path (trust checking)
   - Validation path (SPV)
   - Routing path (policy enforcement)

6. **Reputation** (`reputation.rs`)
   - Trust levels (VeryLow/Low/Medium/High/VeryHigh)
   - Violation/success tracking
   - Scope-based reputation

## First Implementation: Packet Creation

### Step 1: Create a Basic Packet

```rust
use ipv7_stack::packet::Ipv7Packet;
use ipv7_stack::identity::IdentityBuilder;

// Create identity
let identity = IdentityBuilder::new()
    .service("webservice")
    .location("us-west")
    .provider("isp1")
    .build()?;

// Create packet
let packet = Ipv7Packet::builder()
    .source(identity)
    .dest_id("client-123")
    .payload(b"Hello IPv7")
    .build()?;

println!("{:?}", packet);
```

### Step 2: Serialize the Packet

```rust
let bytes = packet.serialize()?;
println!("Packet size: {} bytes", bytes.len());
```

### Step 3: Deserialize the Packet

```rust
let packet2 = Ipv7Packet::deserialize(&bytes)?;
assert_eq!(packet.header.source_id, packet2.header.source_id);
```

## Next Steps

- Read [[Protocol Overview]] to understand IPv7 design
- Review [[Implementation]] for detailed module documentation
- Check [[Deployment]] for production setup
- Join [[Community & Contributing]] to get involved

## Common Issues

### "Rust not found"

Install from https://rustup.rs/

### "Test failures"

Run with verbose output:
```bash
cargo test -- --nocapture
```

### "Compilation errors"

Ensure Rust 1.70+:
```bash
rustc --version
rustup update
```

## Need Help?

- **Questions**: [GitHub Discussions](https://github.com/46y9qkpkjc-ui/ipv7-stack/discussions)
- **Issues**: [GitHub Issues](https://github.com/46y9qkpkjc-ui/ipv7-stack/issues)
- **Email**: ak.nadar@apexadversary.com