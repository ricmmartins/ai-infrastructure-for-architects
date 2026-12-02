# Chapter 8: Microsoft Foundry and agent patterns

Foundry takes GPU operations off your plate. Some decisions stay with you: agent limits, data residency and when the cost of a tool loop justifies the risk.

---

## What the platform actually abstracts

Foundry gives you models, agent orchestration and evaluation in a managed environment. That shortens the time to a first working agent. The decisions that affect cost, risk and quality are still yours.

![Microsoft Foundry overview for Architects](../assets/ch8-foundry-overview.svg)

| Layer               | What the platform does                    | What remains your problem                  |
|---------------------|-------------------------------------------|--------------------------------------------|
| Model catalog       | Makes closed and open models available    | Choosing the model and the routing point   |
| Agent Service       | Runs the loop, tools and memory           | Defining step limits, tools and HITL       |
| Evaluation          | Offers quality and safety metrics         | Deciding which metrics matter for the business |
| Infrastructure      | Provisions compute, network and identity  | Isolation, governance and data residency   |

In practice, most teams use Foundry to ship the first agent and only move off it when the cost per execution, or the need to control inference, outgrows what the platform solves.

---

## Agent patterns and when each one breaks

![Agent Patterns in Foundry](../assets/ch8-agent-patterns.svg)

| Pattern             | Complexity | Control | When it works                          | When it breaks                             |
|---------------------|------------|---------|----------------------------------------|--------------------------------------------|
| Single agent        | Low        | High    | Well-defined task, few tools           | Needs specialization or long context       |
| Agent + tools       | Medium     | High    | Most business cases                    | Tools with side effects and no HITL        |
| Multi-agent         | High       | Medium  | Process with clearly separated stages  | Coordination costs more than it delivers   |

Start with a single agent or an agent with tools. Multi-agent is only worth it after you have measured that a single agent cannot keep quality up, or that context cost is exploding.

---

## Foundry vs self-managed: the real trade-off

| Criterion                    | Foundry                          | AKS + vLLM/SGLang                     |
|------------------------------|----------------------------------|---------------------------------------|
| Time to first agent          | Days                             | Weeks                                 |
| Inference control            | Limited                          | Full (quantization, batching, cache)  |
| GPU operations               | Low                              | High                                  |
| Cost at high, stable volume  | Can become more expensive        | Usually becomes lower                 |
| Data residency / isolation   | Depends on configuration         | Full                                  |

Foundry wins when the team is small or the volume does not yet justify operating GPUs. Self-managed wins when cost per million tokens, or a requirement that data stay inside the perimeter, becomes the main problem.

---

## Governance that matters

Three things break agents in production:

1. Tools with side effects and no human approval.
2. No step limit, so cost grows without a ceiling.
3. Observability that covers the model but not the whole loop.

Even on Foundry you need cost per execution, number of steps, tool failure rate and a simple fallback path.

---

## When to use and when not to use

| Situation                             | Recommendation                        | Main reason                          |
|--------------------------------------|---------------------------------------|--------------------------------------|
| First agent, small team              | Foundry                               | Delivery speed                       |
| High volume where cost per token matters | AKS + open-source engine          | Control over utilization             |
| Sensitive data that cannot leave     | Self-managed or hybrid                | Data residency                       |
| Needs deep fine-tuning               | Evaluate self-managed                 | Foundry has customization limits     |
| Very specific network requirements   | Self-managed                          | Control over isolation               |

---

## Checklist

- [ ] Do I know what Foundry takes off my plate and what stays my problem?
- [ ] Are step limits and HITL defined before the agent goes to production?
- [ ] Can I justify Foundry vs self-managed with volume numbers or data requirements?
- [ ] Is cost per execution observable?
- [ ] Is there a simple fallback if the tool loop fails?

---

Next chapter: Compute patterns on Azure, where platform decisions meet concrete SKU and orchestration choices.
