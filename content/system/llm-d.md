# llm-d

**Category**: system

**Summary**: llm-d is an open-source distributed inference platform that spans multiple vLLM instances, adding cross-node KV cache sharing, storage offloading, and disaggregated prefill/decode to scale inference beyond what a single vLLM server can handle.

**Sources**: Native KV Cache Offloading to Any Filesystem with llm-d.md

**Last updated**: 2026-04-25

---

## Overview

llm-d is a distributed inference platform built on top of vLLM. It is designed to coordinate a fleet of vLLM instances — potentially spanning many physical nodes — into a single serving system with shared state, particularly around KV cache reuse.

A central motivation is that vLLM's KV cache is local to each instance. In a naive multi-replica deployment, a prefix cached on replica A is invisible to replica B; the second request for the same prefix incurs a full prefill. llm-d addresses this by introducing shared KV cache infrastructure across the fleet.

## Key Capabilities

### Cross-Replica KV Cache Sharing

llm-d enables KV cache entries written by one vLLM instance to be read by another. This is implemented via the [[kv-cache-offloading]] filesystem (FS) backend, which stores KV blocks to a shared filesystem that all nodes can access. New nodes joining the cluster benefit from existing cache entries immediately.

### Storage KV Offloading

The FS backend plugs into vLLM's native Offloading Connector. It stores KV blocks as files using standard POSIX operations, making it filesystem-agnostic (IBM Storage Scale, CephFS, NVMe-backed FS, cloud storage with FS mount). See [[kv-cache-offloading]] for full details and benchmarks.

### Elastic Scaling

Because KV cache is stored on shared persistent storage, scale-down events do not flush the cache. Replicas can be added or removed without losing cached prefixes, making the system more elastic under variable load.

## Architecture Notes

- **vLLM as the engine**: llm-d does not replace vLLM's compute path; it extends it with shared infrastructure.
- **Offloading Connector**: The integration point is vLLM's Offloading Connector API, introduced around early 2026.
- **Routing**: llm-d includes routing logic to direct requests toward replicas that already hold the relevant KV prefix in memory (CPU DRAM or GPU HBM), reducing storage access latency. [unsourced — inferred from source context]

## Deployment

The FS backend requires a `pip install` and a directory path to shared storage. Configurable parameters include storage block size (in tokens) and number of I/O worker threads. Detailed setup is in the llm-d well-lit path guide (see source).

Tested storage backends include IBM Storage Scale, CephFS, and locally-mounted NVMe drives.

## Next Steps (as of source date 2026-02-10)

- Tiered storage offload (storage as a second tier behind CPU DRAM)
- NIXL backend integration
- Object storage offloading (without requiring a filesystem mount)
- GPU Direct Storage (GDS) support

## Related pages

- [[kv-cache-offloading]]
- [[kv-cache]]
- [[llm-d-fs-kv-offloading]]
