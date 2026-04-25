# Autoscaling LLM Inference

**Category**: ops

**Summary**: Standard Kubernetes autoscaling metrics (CPU, GPU utilization, throughput) give misleading signals for LLM inference; queue-depth metrics reflecting client-perceived load are more reliable, but slow instance startup times (~3 minutes for a large model) require conservative threshold and stabilization window design.

**Sources**: Go big or go OOM: the art of scaling vLLM.md

**Last updated**: 2026-04-25

---

## Why Standard Autoscaling Metrics Fail

LLM inference has unusual resource behavior that makes conventional autoscaling signals unreliable:

**GPU utilization**: A well-configured LLM serving instance runs at near-100% GPU utilization by design — continuous batching keeps the GPU busy whenever there is any work. Scaling up based on GPU utilization would trigger constantly, even when the system is handling load comfortably. High GPU utilization is a sign of efficiency, not overload.

**GPU memory (vRAM)**: KV cache memory fluctuates naturally as requests arrive and complete. High vRAM utilization often indicates healthy batching — many concurrent sequences being processed efficiently — rather than a capacity problem. Host memory, used primarily for the request queue, is typically large and rarely the bottleneck.

**Throughput (tokens/sec or requests/sec)**: Throughput plateaus once an instance reaches saturation. Beyond that point, additional requests pile up in the queue while throughput stays flat. A throughput metric cannot distinguish between "serving load efficiently" and "queue is growing out of control."

## The Right Signal: Queue Depth

When an instance is overloaded, the client experiences growing response latency — requests wait longer and longer before processing begins. This is directly measurable via vLLM's Prometheus metrics:

- **`vllm:num_requests_waiting`**: Number of requests currently queued, waiting to be scheduled onto the GPU.
- **`vllm:request_queue_time_seconds`**: How long requests spend in the queue before processing starts.

Both reflect client-perceived load. Queue size is simpler to reason about and tune; queue time is more directly interpretable in terms of SLO impact. Neither is perfect — both are influenced by sequence length distribution — but both are far more reliable overload signals than GPU utilization or throughput.

## Kubernetes HPA Configuration

AI21's HPA configuration for vLLM-backed JLM serving:

```yaml
deployment:
  autoscaling:
    minReplicas: 2
    maxReplicas: 10
    metrics:
      metric:
        name: vllm:num_requests_waiting
      target:
        value: 1000
```

Scale-up triggers when mean `vllm:num_requests_waiting` across all pods exceeds 1000. The threshold was determined empirically — 1000 pending requests corresponds to the point where queue wait times start impacting training job timeouts for their specific workload.
(source: Go big or go OOM: the art of scaling vLLM.md)

## The Startup Latency Problem

vLLM instances take approximately **~3 minutes** to initialize for a large model (32B, H100 SXM) — loading weights onto GPU HBM, profiling memory layout, and compiling CUDA kernels and graphs. This fundamentally shapes autoscaling design:

**Scale-up thresholds must be forgiving**: If the threshold is too aggressive (triggers too late), new instances won't be ready before requests start timing out. The threshold should be set to trigger while the system can still absorb queued requests for the duration of a cold start.

**Scale-down must be conservative**: A 15-minute stabilization window prevents thrashing. Spinning down an instance only to re-provision it minutes later wastes the 3-minute startup cost repeatedly and creates availability gaps.

**Minimum replicas matter**: Set a minimum replica count high enough to absorb sudden bursts while new instances spin up. Relying on autoscaling to go from 0→N under a traffic spike will fail.

## Client-Side Configuration

Autoscaling is only effective if clients are configured to tolerate the scale-up window:

- **Request timeouts**: Must account for queue time during scale-up. Timeouts set too short cause clients to fail and retry, amplifying load on an already-stressed system.
- **Retry policy**: Use exponential backoff between retries. Linear or aggressive retry on a backed-up system creates a retry storm that prevents recovery.

## Summary of Design Principles

| Decision | Recommendation | Reason |
|---|---|---|
| Autoscaling metric | `vllm:num_requests_waiting` or `vllm:request_queue_time_seconds` | Reflects client-perceived load; GPU util and throughput are unreliable |
| Scale-up threshold | Set empirically based on timeout SLO + startup latency | Too tight = scale-up arrives too late |
| Scale-down window | 15 minutes or longer | Startup cost (~3 min) makes thrashing expensive |
| Minimum replicas | ≥2; enough to absorb a burst during cold start | Prevents availability gap on sudden load |
| Client timeouts | Account for scale-up delay | Short timeouts amplify load via retries |

## Related pages

- [[vllm]]
- [[tensor-parallelism-inference]]
