# Chapter 3: Compute, memory and connectivity
## HBM, NVLink, InfiniBand and scale decisions

> "Does the model fit in HBM? That is the first question an AI architect needs to answer."

---

## Why this chapter exists

The previous chapters set out the three modes and their system trade-offs. This one goes down to the hardware and interconnect level, where architecture decisions become concrete.

The architect does not need the details of the attention kernel. What the architect needs to understand:

- Why HBM is the scarcest resource
- When scale-up (NVLink) is enough and when scale-out (InfiniBand) is required
- How those choices affect cost, latency and resilience

---

## The memory hierarchy that matters

![GPU Memory Hierarchy for AI](../assets/ch3-memory-hierarchy.svg)

For the architect, memory in AI comes down to one rule: what does not fit in HBM does not exist for the model during inference.

| Layer           | Typical capacity      | Speed          | What lives here                     |
|-----------------|-----------------------|----------------|-------------------------------------|
| Registers/SM    | Very small            | Extremely high | Temporary computation data          |
| L2 Cache        | Tens of MB            | Very high      | Data reuse                          |
| HBM             | 80–192 GB per GPU    | High           | Weights + KV cache + activations    |
| Host Memory     | TBs                   | Low            | Offloading (rarely used)            |

In practice:
- The KV cache consumes HBM in proportion to context size and batch size.
- That limits how many simultaneous users one GPU can serve.
- PagedAttention and quantization exist because of this limit.

---

## Scale-up vs scale-out

![Scale-up vs Scale-out in AI](../assets/ch3-scale-up-vs-scale-out.svg)

| Aspect               | Scale-up (NVLink)                  | Scale-out (InfiniBand / Ethernet)     |
|----------------------|------------------------------------|---------------------------------------|
| Where it happens     | Inside the node (8 GPUs on ND H100 v5; 4 on ND GB200/GB300 v6, with NVLink across the NVL72 rack) | Between nodes                         |
| Bandwidth            | Extremely high (900 GB/s+)        | High, but lower (400–800 Gb/s per GPU) |
| Latency              | Very low                          | Higher                                |
| Best for             | Tensor parallel, large models     | Data parallel, large clusters         |
| Limit                | Number of GPUs in the node        | Almost unlimited                      |
| Relative cost        | Included in the node              | Dedicated network infrastructure      |

Rule of thumb:
- Models that fit in 1 to 8 GPUs: prioritize scale-up (NVLink).
- Larger models or training at scale: scale out with InfiniBand.

---

## Architect decisions

### 1. How many GPUs does the model need?
- If it fits in 1 GPU (with quantization), inference stays simple and complexity stays low.
- If it needs tensor parallelism, it needs NVLink or an equivalent.
- If it needs pipeline plus data parallelism, it needs InfiniBand.

### 2. Which interconnect do I need?
| Scenario                         | Recommended interconnect     |
|----------------------------------|----------------------------|
| Medium model inference           | NVLink inside the node      |
| Large model training             | InfiniBand                 |
| Scaled inference cluster         | High-performance Ethernet or InfiniBand |
| Multi-agent with tools           | Regular network (the GPU is not the bottleneck) |

### 3. Impact on Azure
- ND-series VMs (H100, H200, GB200, GB300) already come with NVLink and InfiniBand options.
- The SKU choice sets the scale-up ceiling.
- For scale-out, the decision is whether to use AKS, Azure Batch, Slurm via CycleCloud or managed Foundry.

---

## When to use and when not to use

| Situation                             | Recommendation                        | Reason                                      |
|--------------------------------------|---------------------------------------|---------------------------------------------|
| Model fits in 1 GPU                  | Simple scale-up                       | Lower complexity and cost                   |
| Large model, inference               | Tensor parallel + NVLink              | Avoids network overhead                     |
| Training a model > 70B               | Scale-out + InfiniBand                | Collective communication is the bottleneck  |
| Multi-node inference cluster         | Scale-out                             | Horizontal throughput                       |
| Limited network budget               | Avoid InfiniBand if possible          | High-performance Ethernet may be enough     |

---

## Chapter checklist

- [ ] Do I understand why HBM is the scarcest resource in inference?
- [ ] Can I explain the difference between NVLink and InfiniBand to a stakeholder?
- [ ] Do I know when a model requires tensor parallelism?
- [ ] Can I map these decisions to Azure SKUs (ND-series)?
- [ ] Do I understand how context size affects HBM consumption?

---

## What comes next

Chapter 4 covers inference at scale: prefill vs decode, continuous batching, PagedAttention and disaggregated serving. It turns hardware knowledge into service architecture decisions.
