# Chapter 9: Compute patterns on Azure

The compute pattern you choose sets how much control and how much operations work you carry for the next 12 months, and a wrong choice is expensive to undo.

---

## The three patterns

![Compute Patterns on Azure for AI](../assets/ch9-compute-patterns.svg)

| Pattern                 | Best for                        | Control | Operations | When it breaks                         |
|-------------------------|---------------------------------|---------|------------|----------------------------------------|
| Managed (Foundry)       | Speed and a small team         | Low     | Low        | High volume or fine control over inference |
| AKS + engine            | Balance of control and operations | High    | Medium     | Team without Kubernetes/GPU maturity   |
| HPC (Slurm via CycleCloud, or Azure Batch) | Large-scale training           | Very high| High     | Online inference or short jobs         |

Most teams start managed and only migrate when cost per token or the need to customize inference starts to hurt.

---

## ND-series: what actually matters

ND-series VMs (H100, H200, GB200, GB300) are the foundation. The architect needs to know three things about them:

- How much HBM each GPU has (whether the model fits without aggressive quantization).
- Whether there is NVLink (scale-up inside the node).
- Whether there is an InfiniBand option (scale-out between nodes).

For inference that fits in one VM, InfiniBand is almost always wasted. The exception is very large models served across VMs: Microsoft positions ND GB300 v6 for high-throughput inference. For distributed training of large models, InfiniBand is mandatory. A wrong SKU here locks the design for months.

---

## AKS + vLLM / SGLang

Use this pattern when you need continuous batching, PagedAttention and control over quantization without building an HPC cluster.

Decisions that change the outcome:

- Node pool size and autoscaling strategy (GPU nodes take time to come up).
- How to roll out a new model without dropping in-flight requests.
- Observability of GPU utilization and KV cache hit rate.

Without these, the cluster ends up expensive and underused. With them, cost per token at high volume can compete with Foundry.

---

## CycleCloud / Slurm

This pattern serves jobs that run for hours or days and need gang scheduling and InfiniBand. It does not serve online inference. The operational overhead is high, and it only pays off when a training job cannot afford to restart from zero.

CycleCloud is not a scheduler. It provisions and scales the HPC infrastructure, and you run the scheduler (Slurm, PBS Pro, LSF, Grid Engine or HTCondor). CycleCloud Workspace for Slurm, a Marketplace solution, deploys CycleCloud, Slurm, networking and storage together. If you don't want to run a scheduler at all, Azure Batch is scheduling as a service, with no charge beyond VMs, storage and networking, and it runs tightly coupled MPI jobs, including multi-node training. Sources: [CycleCloud](https://learn.microsoft.com/azure/cyclecloud/overview) and [Azure Batch](https://learn.microsoft.com/azure/batch/batch-technical-overview) on Microsoft Learn, checked November 30, 2026.

---

## Decision framework

![Compute Pattern Decision](../assets/ch9-decision-compute.svg)

Ask in this order:

1. Is the main workload training, or inference and agents?
2. How much control over the inference engine do you really need?
3. Does the team operate Kubernetes or Slurm today?
4. Does the current or projected volume justify the complexity?

If the answer to 3 is no and volume is still low, stay managed. You can migrate later. Starting self-managed without the capacity to operate it creates debt quickly.

---

## When to use and when not to use

| Situation                             | Recommended pattern                   | Main reason                       |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Start fast, small team               | Foundry                               | Delivery speed                    |
| Inference at scale with control      | AKS + vLLM/SGLang                     | Utilization and cost per token    |
| Large model training                 | Slurm via CycleCloud, or Azure Batch  | InfiniBand + scheduling           |
| Mix of inference and training        | Separate environments                 | Different load profiles           |
| Team without GPU experience          | Managed                               | Operational risk                  |

---

## Checklist

- [ ] Do I know the practical difference between the three patterns and when each one breaks?
- [ ] Can I justify AKS + vLLM vs Foundry with volume or control requirements?
- [ ] Do I understand why InfiniBand is almost never worth it for inference?
- [ ] Do I have a rule against starting self-managed without the capacity to operate it?
- [ ] Can I explain the choice to a stakeholder without listing services?

---

Next chapter: Networking, storage and data patterns, where network and data start to affect training time, RAG latency and whether scale-out is viable.
