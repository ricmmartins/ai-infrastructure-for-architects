# Chapter 15: Case studies

A pattern makes sense once you see what breaks when the opposite decision is taken.

---

## Case 1: High-volume inference

A company serves about 2,000 requests per minute to a support model. TTFT has to stay below 400 ms, and cost per million tokens cannot exceed a set ceiling.

![Case Study: Inference at Scale](../assets/ch15-case-inference.svg)

| Aspect               | Decision                              | Reason                              | What would break with the opposite choice |
|----------------------|---------------------------------------|-------------------------------------|----------------------------------------------|
| Engine               | vLLM on AKS                           | Continuous batching + PagedAttention | Managed Foundry: higher cost per token at volume |
| Architecture         | Disaggregated (prefill + decode)      | Optimize TTFT and throughput        | Single pool: TTFT rises or utilization falls |
| Hardware             | ND-series H100                        | HBM + NVLink                        | SKU without enough HBM: OOM or aggressive quantization |
| Scale                | Autoscaling by utilization            | Cost control                        | Fixed scale: pays for idle GPUs or drops requests |
| Model                | FP8                                   | Fits in HBM                         | FP16: fewer requests per GPU             |

Order of magnitude: a cluster of dozens of GPUs. Without disaggregated serving, TTFT got about 2× worse on long prompts. The team accepted the operational complexity in exchange for a competitive cost per token.

---

## Case 2: Controlled agent with RAG

An internal system answers questions about policies and opens tickets. Volume is moderate, but there is a risk of unwanted actions and of cost exploding.

![Case Study: Agent with RAG](../assets/ch15-case-agent.svg)

| Aspect               | Decision                              | Reason                              | What would break with the opposite choice |
|----------------------|---------------------------------------|-------------------------------------|----------------------------------------------|
| Pattern              | Agent + RAG                           | Needs data and actions              | Inference only: cannot take the action   |
| Limit                | At most 6 steps                       | Control amplification               | No limit: cost per execution 10–20× higher |
| Tools                | Limited and audited                   | Fewer side effects                  | Broad tools: risk of unaudited actions   |
| HITL                 | For actions that change data          | Security                            | No HITL: critical actions without approval |
| Observability        | Cost per execution + steps            | Visibility                          | Infra metrics only: nobody knows why cost rose |

Order of magnitude: without the step limit, one execution could cost as much as 15–20 simple inference calls. The limit keeps cost predictable.

---

## Case 3: Hybrid (closed + open)

Sensitive data cannot leave the perimeter. The rest of the traffic is high-volume and can use a closed model.

| Aspect               | Decision                              | Reason                              | What would break with the opposite choice |
|----------------------|---------------------------------------|-------------------------------------|----------------------------------------------|
| Router               | Data classification                   | Data residency                      | No router: either everything leaves or everything is expensive |
| Sensitive path       | Self-hosted open weights              | Data stays inside                   | Everything in Foundry: residency violated |
| General path         | Closed model                          | Quality                             | Everything self-hosted: high fixed operations and cost |
| Fallback             | Simple path always available          | Resilience                          | No fallback: a router failure stops the system |

Order of magnitude: the self-hosted path only pays off above a stable volume that amortizes the GPUs. Below that, the fixed cost is not worth it.

---

## Lessons

Start simple, and add complexity only after you measure a problem the current pattern does not solve.

Explicit limits (steps, tools, cost) are more reliable than trusting the model to behave.

Observability has to cover the agent level as well as the infrastructure. Without it, FinOps arrives too late.

The router is often where the most important decisions happen, so keep the logic there.

---

## Checklist

- [ ] Can I say what would break in each case if the opposite decision had been taken?
- [ ] Do I have an order of magnitude for cost or scale in each case?
- [ ] Do I know when disaggregated serving is worth the complexity?
- [ ] Can I propose clear limits for an agent before it goes to production?
- [ ] Do I recognize the role of the router in hybrid architectures?

---

Next: Decision matrices and checklists, tools ready to use in meetings.
