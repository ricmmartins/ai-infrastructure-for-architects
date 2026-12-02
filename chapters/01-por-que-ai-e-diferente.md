# Chapter 1: Why AI is different
## Mental models for architects

The best AI system I have seen was designed by an architect, not a data scientist. That architect understood early that an AI workload does not behave like a regular application.

This handbook is the sibling project of [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros). That material covers operations, deployment and troubleshooting; this one covers architecture decisions.

---

## The meeting that changes the conversation

You are on a call with an advanced digital-native client. They talk about continuous batching, PagedAttention, disaggregated serving, agent loops and open weights as everyday terms. On the other side of the table, the traditional infrastructure team still thinks in terms of "spin up an API and put a load balancer in front of it."

The infrastructure team knows plenty about technology. What it lacks is a mental model for how AI systems behave.

This chapter builds that mental model, so an architect can talk at the same level as those clients without becoming an ML developer.

---

## What changes when the system is AI

![Mental Model: Traditional Application vs AI Workload](../assets/ch1-mental-model.svg)

In a traditional application, the architect designs a fairly predictable flow: a request arrives, business logic processes it, a response goes out. State lives in the database, compute is CPU, the network is standard Ethernet, and cost grows roughly in line with load.

AI breaks that model in three places:

1. The "code" is not deterministic in the same way. The model is a static artifact (weights) that produces probabilistic outputs.
2. The dominant compute moves from CPU to GPU, with specialized memory (HBM), high-bandwidth interconnect (NVLink, InfiniBand) and collective communication patterns (all-reduce).
3. There are three different modes of operation, and each one needs its own architecture.

---

## The three fundamental modes

![Three Fundamental Modes of AI](../assets/ch1-three-modes.svg)

| Mode       | Nature                    | Duration         | State                   | Main bottleneck       | Cost model           |
|------------|---------------------------|------------------|-------------------------|-----------------------|----------------------|
| Training   | Batch, offline            | Hours to weeks   | Checkpoints + gradients | Multi-GPU communication | GPU-hours            |
| Inference  | Online, interactive       | Milliseconds     | KV cache (temporary)    | Latency + throughput  | Tokens               |
| Agents     | Multi-step loops          | Seconds to min.  | Memory + tools + state  | Token amplification   | Tokens × steps        |

Rule of thumb: never design a "generic AI" architecture. Start by asking which mode you are optimizing for.

---

## Why this matters for the architect

The architect does not need to write the training loop or the attention kernel. What the architect does need to know:

- When a 200 ms latency requirement makes disaggregated serving necessary.
- Why an agent with 5 steps can cost 10–20× more than a simple inference call.
- Why self-hosted open weights only make sense above a certain volume or under data residency constraints.
- How to map those requirements to Azure decisions (Foundry, ND-series, AKS + vLLM, private endpoints).

These are system design decisions, and they set the shape of the architecture long before anyone writes code.

For the operational side (running the cluster, GPU troubleshooting, IaC), see [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros).

---

## Essential mental models

| AI concept           | Architectural equivalent          | Why the mapping helps                       |
|----------------------|-----------------------------------|---------------------------------------------|
| Model (weights)      | Versioned artifact               | Has a lifecycle and storage, and can be replaced |
| Training             | Large-scale batch job             | Must tolerate faults and needs checkpointing |
| Inference            | High-performance API              | Latency SLA, scale-out, observability       |
| KV cache             | Specialized session cache         | Consumes memory and affects throughput      |
| Agent loop           | Workflow with state and side effects | Amplifies cost and failure risk          |
| Open weights         | Binary you control                | Enables self-hosting, fine-tuning and quantization |
| RAG                  | Retrieval + generation            | Adds a data layer to the critical path      |

---

## When to use and when not to use

| Situation                             | Recommended approach               | Why                                           |
|--------------------------------------|------------------------------------|-----------------------------------------------|
| Low volume, generic task              | Closed API (Foundry / Azure OpenAI) | Lower operational overhead                    |
| Data cannot leave the perimeter      | Self-hosted open weights           | Data residency and compliance                 |
| Extremely low latency                | Optimized inference (disaggregated)| Prefill and decode have different requirements |
| Multi-step process with tools        | Agent with controlled orchestration | Measure the cost amplification first         |
| Training a large model               | Multi-node cluster + InfiniBand    | Communication is the bottleneck               |

---

## Checklist

- [ ] What are the three fundamental modes of AI, and how do they differ in state, duration and cost?
- [ ] Why does an inference architecture not serve training (and the other way around)?
- [ ] What is cost amplification in agentic systems?
- [ ] When do open weights stop being "cheaper" and become an architecture decision?
- [ ] How would you explain the difference between a traditional system and an AI workload to a non-technical stakeholder?

---

Next: Training vs Inference vs Agents, the system trade-offs that change the architecture decision.
