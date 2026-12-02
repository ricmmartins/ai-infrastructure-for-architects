# Chapter 4: Inference at scale

A good inference architecture gets more out of the GPUs it already has before it asks for more.

For the operational side of running and troubleshooting these engines in production, see [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros).

---

## The problem the architect needs to solve

LLM inference has two phases with very different requirements, so it does not behave like a normal request-response. Ignoring that difference leads to clusters that are expensive and underused.

---

## Prefill vs decode

![Prefill vs Decode](../assets/ch4-prefill-decode.svg)

| Phase      | What it does                       | Bottleneck       | Main impact           |
|------------|------------------------------------|------------------|-----------------------|
| Prefill    | Processes the entire prompt at once | Compute (FLOPs)  | Time to first token (TTFT) |
| Decode     | Generates one token at a time      | Memory (KV cache) | Throughput (tokens/s) |

Long prompts load prefill. Long generations load decode and HBM. A single GPU pool rarely optimizes both phases at the same time.

---

## Continuous batching

The system adds and removes requests from the batch as they arrive and finish, instead of waiting for a full batch.

It raises GPU utilization. The trade-off is that individual requests can get slower if the batch grows too large.

Continuous batching is almost always the right choice in production. The limit is how much extra latency you accept.

---

## PagedAttention

PagedAttention manages the KV cache in pages, much like virtual memory. It reduces HBM fragmentation and allows larger batches and longer contexts on the same GPU. Modern engines such as vLLM are built on it.

Engines that implement PagedAttention (vLLM, SGLang) serve more users per GPU than naive implementations.

---

## Disaggregated serving

![Disaggregated Serving](../assets/ch4-disaggregated-serving.svg)

Disaggregated serving splits GPUs into two pools: one for prefill, tuned for compute, and one for decode, tuned for memory and throughput.

It pays off when prompt sizes vary a lot, when TTFT and throughput both need to improve, and in large clusters (dozens or hundreds of GPUs).

The cost is complexity: the KV cache has to move between pools, and orchestration gets more sophisticated. In small clusters it often does not pay off.

---

## Speculative decoding

A smaller, faster model guesses several tokens, and the large model verifies them. This can raise throughput by 1.5–2.5×. It adds complexity and latency on the critical path, and it works better for some kinds of generation than others.

Use it when throughput is the bottleneck and you can operate two models.

---

## Decision framework

| Priority                    | Recommended pattern               | Complexity   |
|-----------------------------|-----------------------------------|--------------|
| Lowest TTFT                 | Optimized prefill + small batch   | Medium       |
| Highest throughput          | Continuous batching + PagedAttention | Low-Medium |
| Both (TTFT + throughput)    | Disaggregated serving             | High         |
| Cost per token              | Quantization + aggressive batching | Medium      |
| Operational simplicity      | Managed engine (Foundry)          | Low          |

---

## When to use and when not to use

| Situation                             | Recommendation                        | What breaks if wrong                      |
|--------------------------------------|---------------------------------------|-------------------------------------------|
| Small cluster (< 8 GPUs)             | Continuous batching + PagedAttention  | Disaggregated: complexity with no gain    |
| Large cluster + aggressive TTFT SLA  | Disaggregated serving                 | Single pool: TTFT or utilization suffers  |
| Low volume                           | Managed service                       | Self-managed: operations with no return   |
| Need for maximum throughput          | Speculative decoding + batching       | Without speculative decoding: throughput left on the table |
| Team new to inference                 | Avoid disaggregated serving at first  | Starting complex: operational debt        |

---

## Checklist

- [ ] Can I explain the difference between prefill and decode to a stakeholder?
- [ ] Do I understand why continuous batching raises utilization?
- [ ] Do I know when disaggregated serving is worth the complexity?
- [ ] Can I map these patterns to engines (vLLM, SGLang, Foundry)?
- [ ] Do I understand how these choices affect cost per million tokens?

---

Next: RAG and retrieval architectures, how retrieval enters the latency path and what the architect decides.
