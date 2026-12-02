# Chapter 16: Decision matrices and checklists
## Tools for the architect's daily work

> "This handbook is meant to help you make better decisions, faster."

---

## How to use this chapter

The matrices and checklists below pull together the previous chapters. Use them as a starting point in design meetings and architecture reviews, or when you need to justify a decision.

---

## Mode matrix

![Mode Decision Matrix](../assets/ch16-mode-decision.svg)

| Need                                 | Recommended mode     | Complexity | Relative cost |
|--------------------------------------|----------------------|------------|---------------|
| Single response, no state            | Simple inference     | Low        | 1×            |
| Needs up-to-date external data       | RAG                  | Medium     | 1.5–3×       |
| Multiple steps or actions            | Agent (with limits)  | High       | 5–20×         |
| Data plus actions                    | Agent + RAG          | High       | 8–25×         |

---

## Compute matrix

| Scenario                             | Recommended pattern         | Note                           |
|--------------------------------------|----------------------------|--------------------------------|
| Start fast                           | Foundry / managed          | Less operations work           |
| Inference at scale with control      | AKS + vLLM/SGLang          | Balance of control and operations |
| Large-scale training                 | Slurm via CycleCloud, or Batch | Long jobs                      |
| High volume + sensitive data         | Hybrid (managed + self-hosted) | A router makes the decision |

---

## Open weights matrix

| Factor                       | Favors open weights | Favors a closed API |
|------------------------------|---------------------|-------------------|
| Data residency               | Yes                 | No                |
| Very high volume             | Yes                 | No                |
| Time to market               | No                  | Yes               |
| Need for fine-tuning         | Yes                 | No                |
| Small team                   | No                  | Yes               |

---

## Inference design checklist

- [ ] Does the model fit in the available HBM (with quantization)?
- [ ] Are prefill and decode tuned for the load profile?
- [ ] Is continuous batching on?
- [ ] Is there an autoscaling strategy?
- [ ] Are TTFT and throughput being measured?
- [ ] Is cost per million tokens within expectations?

---

## Agent design checklist

- [ ] Is there a maximum number of steps?
- [ ] Do tools have the least privilege possible?
- [ ] Do critical actions have a human in the loop?
- [ ] Is cost per execution observable?
- [ ] Is there a fallback to a simple path?
- [ ] Are steps and tool calls being logged?

---

## Hybrid architecture checklist

- [ ] Does the router have clear decision criteria?
- [ ] Does each path have its own observability?
- [ ] Is there a fallback?
- [ ] Is the extra complexity justified?
- [ ] Can the team operate the solution?

---

## Security and compliance checklist

- [ ] Does sensitive data have a defined path (self-hosted or isolated)?
- [ ] Are private endpoints used where they make sense?
- [ ] Are agent actions audited?
- [ ] Do Azure Policy definitions cover GPUs and regions?
- [ ] Does data classification drive routing?

---

## FinOps checklist

- [ ] Are AI workloads tagged?
- [ ] Are there cost alerts?
- [ ] Is GPU utilization monitored?
- [ ] Do agents have a cost or step limit?
- [ ] Are models reviewed periodically (cost vs quality)?

---

## What comes next

Chapter 17, the last one, is the visual glossary for architects, which pulls together the main concepts and diagrams of the handbook.
