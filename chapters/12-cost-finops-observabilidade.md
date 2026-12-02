# Chapter 12: Cost, FinOps and observability

In AI, cost is a design variable you set up front. Choices about model, context, steps and utilization change it by orders of magnitude.

---

## Main drivers

![Main Cost Drivers in AI](../assets/ch12-cost-drivers.svg)

| Driver              | What it influences                        | Architect's lever                      |
|---------------------|-------------------------------------------|----------------------------------------|
| Compute (GPU)       | Utilization, GPU type, usage time         | Batching, quantization, right-sizing   |
| Tokens              | Input/output size, agent steps            | Limit context and steps                |
| Data & storage      | Training data volume, vector DB           | Lifecycle, retention                   |
| Network             | Egress, data transfer                     | Co-location, Private Link              |

---

## Cost model by mode

| Mode          | Main cost unit                 | How to control it                        |
|---------------|--------------------------------|------------------------------------------|
| Training      | GPU-hours                      | Job duration, parallelism efficiency     |
| Inference     | Cost per million tokens        | Model, quantization, batching            |
| Agents        | Tokens × steps                 | Step limit, tool choice                  |
| RAG           | Retrieval + tokens             | Index quality, reranking                 |

---

## Observability

![Observability Layers for AI](../assets/ch12-observability-layers.svg)

Three levels:

1. Infrastructure: GPU utilization, latency, errors.
2. Model: tokens per request, TTFT, quality.
3. Agent / application: number of steps, tool calls, cost per execution.

Without the third level, nobody can tell why an agent's cost exploded.

---

## FinOps practices

Consistent tagging shows cost by team or product. Budgets and alerts prevent surprises. Right-sizing GPUs cuts waste. Step limits on agents keep amplification in check. Evaluating models periodically lets you switch to a cheaper one when quality allows.

---

## When to use and when not to use

| Situation                             | Approach                              | What breaks if you skip it             |
|--------------------------------------|---------------------------------------|----------------------------------------|
| High-volume inference                | Optimize utilization and quantization | You pay for idle GPUs or a bigger model than needed |
| Agents in production                 | Strict step limits + observability    | Cost per execution with no ceiling     |
| Frequent training                    | Watch GPU-hours closely               | Long jobs with no visibility           |
| Pilot project                        | Accept higher cost at the start       | Optimizing too early delays delivery   |
| Need for predictability              | Managed models + limits               | Self-managed without the capacity to run it: surprises |

---

## Checklist

- [ ] Can I identify the main cost drivers of an AI system?
- [ ] Do I know how the cost model differs between training, inference and agents?
- [ ] Do I understand why agent observability differs from traditional observability?
- [ ] Do I have FinOps practices that apply to AI workloads?
- [ ] Can I estimate how an architecture decision affects cost?

---

Next: Security, privacy and compliance, where sensitive data and agents with side effects change the design.
