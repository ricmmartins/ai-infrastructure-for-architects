# Chapter 2: Training vs inference vs agents

An architecture designed only around inference will struggle with training. One designed only around training will let an agent run up the bill.

---

## The most common mistake

Treating AI as "an application that uses GPUs." That produces architectures that work reasonably well for one mode and break in the other two.

---

## System trade-offs

![System Trade-offs between Training, Inference and Agents](../assets/ch2-system-tradeoffs.svg)

| Dimension         | Training                          | Inference                              | Agents                                   |
|-------------------|-----------------------------------|----------------------------------------|------------------------------------------|
| Load pattern      | Batch, long, predictable          | Online, bursty, latency-sensitive      | Multi-step, variable, with side effects  |
| Compute           | High utilization, collective ops  | Prefill (compute-bound) + Decode (memory-bound) | Multiple inference calls                 |
| Networking        | InfiniBand / NVLink critical      | Low latency, high throughput           | Calls to tools + external APIs           |
| State             | Checkpoints + optimizer state     | KV cache (session)                     | Long-term memory + context               |
| Fault tolerance   | Checkpoint and resume mandatory   | Retry and model fallback               | Orchestration + human-in-the-loop        |
| Cost model        | GPU-hours                         | Cost per million tokens                | Tokens × number of steps                |
| Scale             | Scale-up + scale-out              | Mainly scale-out                       | Orchestration and isolation              |

---

## Training

Training is a large batch job whose goal is to keep GPUs busy for hours or weeks.

The architect decides the number of GPUs per node, the interconnect (NVLink vs InfiniBand), the parallelism strategy and the checkpoint frequency. A high-bandwidth network becomes a requirement, storage has to absorb large bursts of writes, and GPU-hours dominate the cost.

---

## Inference

Inference is an online service that has to balance TTFT and throughput.

Prefill is compute-bound and decode is memory-bound. Continuous batching raises throughput and can raise latency. Disaggregated serving improves both, at the price of more network complexity. The architect picks the engine and the quantization, and decides whether disaggregated serving is worth that complexity.

---

## Agents

An agent is a loop that makes several model calls, invokes tools and keeps state, which is a different thing from a smarter inference call.

One inference call costs 1×. An agent with 8 steps and 3 tools can easily cost 10–20× in tokens and latency. The architect decides where orchestration runs, how much long-term memory is needed, when a human approves an action and how tools are isolated.

---

## Decision framework

![Decision Framework: Which mode to prioritize?](../assets/ch2-decision-framework.svg)

1. Does the system need to create new models, or only serve existing ones?
2. Is response latency critical, or does throughput matter more?
3. Are there side effects?
4. What cost per interaction is acceptable?
5. Can the data leave the perimeter?

---

## When to use and when not to use

| Need                                 | Primary focus      | What breaks if mixed wrong               |
|--------------------------------------|--------------------|------------------------------------------|
| Train or fine-tune a large model     | Training           | Same cluster as inference: long jobs compete with the SLA |
| Chat API with latency SLA            | Inference          | Agent without step control: cost and latency explode |
| Multi-step process with tools        | Agents             | No step observability: nobody can tell why cost rose |
| Mix of training and serving          | Separate clusters  | One cluster that "does everything" does neither well |
| Low volume, fast time to market      | Managed inference  | Complex self-hosting from day one: operations with no return |

---

## Checklist

- [ ] Can I explain the networking difference between training and inference?
- [ ] Do I understand why disaggregated serving exists?
- [ ] Can I estimate the cost amplification of an agent?
- [ ] Do I have a framework to decide whether the system should be training-first, inference-first or agent-first?
- [ ] Can I map these trade-offs to Azure decisions?

---

Next: Compute, memory and connectivity, where system trade-offs meet HBM, NVLink and InfiniBand.
