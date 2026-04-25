# IPv7 Deployment Guide

## Quick Links

- **Full Guide**: [DEPLOYMENT.md](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/DEPLOYMENT.md) (5,000+ lines)
- **Kernel Integration**: [KERNEL-INTEGRATION.md](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/docs/KERNEL-INTEGRATION.md)
- **Benchmarking**: [BENCHMARKING.md](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/docs/BENCHMARKING.md)
- **Troubleshooting**: [TROUBLESHOOTING.md](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/docs/TROUBLESHOOTING.md)

## Deployment Options

### Option 1: Standalone Router (Recommended for Testing)

Run IPv7 as a standalone router process:

```bash
cargo build --release
cargo run --release -- router-demo
```

**Use case**: Testing, development, proof-of-concept
**Performance**: >50K packets/second (single thread)
**Complexity**: Low

### Option 2: Docker Container (Production-Ready)

Deploy IPv7 in Docker:

```bash
docker build -t ipv7-router .
docker run -p 8080:8080 ipv7-router
```

**Use case**: Cloud deployment, Kubernetes integration
**Performance**: >40K packets/second (containerized)
**Complexity**: Medium

### Option 3: Kubernetes Cluster

Deploy as Kubernetes service:

```bash
kubectl apply -f k8s/ipv7-deployment.yaml
kubectl apply -f k8s/ipv7-service.yaml
```

**Use case**: Large-scale distributed deployment
**Performance**: Scales horizontally
**Complexity**: High

### Option 4: Linux Kernel Module (Future)

Integrate directly into kernel (v0.3.0+):

```bash
make -C module
sudo insmod ipv7.ko
```

**Status**: In development (v0.3.0)
**Use case**: Production network stack
**Performance**: Optimal
**Complexity**: Very high

## Configuration

### Environment Variables

```bash
# SPV validation (enabled by default)
IPV7_REQUIRE_SPV=true

# Trust level thresholds
IPV7_MIN_TRUST_LEVEL=2  # Medium or higher

# Reputation tracking
IPV7_TRACK_REPUTATION=true

# Performance
IPV7_THREAD_POOL_SIZE=4
IPV7_PACKET_BUFFER_SIZE=10000
```

### Policy Files

Define SPV policies in `policies.yaml`:

```yaml
policies:
  - name: "trusted-providers"
    allowed_providers:
      - "isp1"
      - "isp2"
    min_trust_level: 3  # High
    drop_on_failure: true
```

## Network Integration

### Layer 3 Integration

IPv7 packets flow through:
1. **Ingress**: Receive IPv7 packet
2. **Validation**: SPV and trust checking (our responsibility)
3. **Routing**: Forward to destination
4. **Egress**: Send packet out

### Monitoring & Metrics

IPv7 exports Prometheus metrics:

```
packets_received_total
packets_accepted_total
packets_dropped_total
spv_validation_failures
trust_level_distribution
```

## Security Checklist

- [ ] Ed25519 keys properly generated and backed up
- [ ] SPV validation enabled
- [ ] Min trust level set appropriately
- [ ] Reputation database regularly backed up
- [ ] Logs collected and monitored
- [ ] Network ACLs restrict IPv7 traffic to authorized sources
- [ ] Regular security audits scheduled

## Performance Tuning

### For High Throughput

```bash
# Increase buffer sizes
IPV7_PACKET_BUFFER_SIZE=100000

# Use multiple threads
IPV7_THREAD_POOL_SIZE=8

# Disable detailed logging
RUST_LOG=warn
```

### For Low Latency

```bash
# Enable fast path (trust cache)
IPV7_FAST_PATH_CACHE=true
IPV7_CACHE_TTL=3600  # 1 hour

# Single thread (no context switching)
IPV7_THREAD_POOL_SIZE=1
```

## Backup & Recovery

### Backup Procedure

```bash
# Backup reputation database
cp -r data/reputation_db backups/reputation_db.$(date +%s)

# Backup configuration
cp config/policies.yaml backups/policies.yaml.$(date +%s)

# Backup logs
tar czf backups/logs.$(date +%s).tar.gz logs/
```

### Recovery

```bash
# Restore from backup
cp backups/reputation_db.TIMESTAMP/* data/reputation_db/
cp backups/policies.yaml.TIMESTAMP config/policies.yaml

# Restart service
sudo systemctl restart ipv7
```

## Logging

IPv7 logs to `stdout` and files:

```bash
# Set log level
RUST_LOG=debug cargo run --release

# Or via environment
export RUST_LOG=ipv7=debug,info
```

Log levels: `trace`, `debug`, `info`, `warn`, `error`

## Support & Troubleshooting

See [[Troubleshooting]] for common issues.

For deployment-specific help:
- **GitHub Issues**: [Report a bug](https://github.com/46y9qkpkjc-ui/ipv7-stack/issues)
- **Email**: ak.nadar@apexadversary.com

## Next: Benchmarking

After deployment, see [BENCHMARKING.md](https://github.com/46y9qkpkjc-ui/ipv7-stack/blob/main/docs/BENCHMARKING.md) to measure performance.
