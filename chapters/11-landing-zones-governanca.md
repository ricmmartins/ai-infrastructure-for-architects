# Chapter 11: Landing zones and governance for AI

A good landing zone leaves room for innovation. What it prevents is each team inventing its own way of doing the same thing and leaving debt or risk for the rest of the company to pay.

---

## Why AI needs specific governance

AI workloads add three problems that traditional landing zones did not cover well:

- GPU cost that grows fast and is hard to predict.
- Agents that take actions with side effects.
- Data that cannot leave a defined perimeter.

Without guardrails, the first team that puts an agent in production sets the standard (or the lack of one) for everyone after it.

---

## Structure

![Landing Zone for AI](../assets/ch11-landing-zone.svg)

| Layer               | Responsibility                            | What happens if it fails              |
|---------------------|-------------------------------------------|---------------------------------------|
| Management          | Global policies                           | Expensive SKUs released without control |
| Platform            | Identity, network, monitoring             | Each workload invents its own         |
| Shared services     | AI Search, Storage, Key Vault             | Duplication and inconsistency         |
| Workloads           | Inference, training, agents               | Weak isolation or invisible cost      |

Separating platform from workloads lets the AI team move without asking permission for every resource, as long as it stays within the guardrails.

---

## Layers that matter

![Governance Layers for AI](../assets/ch11-governance-layers.svg)

Policies: restrict regions and GPU SKUs, and require cost tags. Without them, the first H100 cluster shows up in a test subscription.

Identity: managed identity and least privilege for agents and tools. Agents with broad permissions are the newest risk vector.

Network: private endpoints as the standard. Exposing AI Search or Storage publicly adds risk with no measurable gain in most cases.

Observability and cost: every AI workload needs visibility into cost per execution or per job, and agents need tracing of steps and tool calls. Without that, FinOps arrives too late.

---

## Practical decisions

| Decision                             | Recommendation                            | Why                                    |
|--------------------------------------|-------------------------------------------|----------------------------------------|
| How many subscriptions?              | Separate by environment and criticality   | Isolates cost and risk                 |
| Who creates GPU resources?           | Policy + RBAC                             | Avoids cost surprises                  |
| Sensitive data                       | Dedicated subscription or resource group  | Clear perimeter                        |
| Network standard                     | Hub-spoke or Virtual WAN + Private Link   | Consistency                            |
| Observability                        | Centralized from the start                | Cost and risk visible early            |

---

## When to use and when not to use

| Situation                             | Approach                              | Main reason                       |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Several AI teams                     | Structured landing zone               | Avoids divergence                 |
| Small pilot project                  | Can start simpler                     | Speed                             |
| Strong compliance requirements       | Strict governance from the start      | Regulatory risk                   |
| Fast growth expected                 | Invest in the landing zone early      | Fixing it later costs more        |

---

## Checklist

- [ ] Can I explain to a stakeholder what the landing zone prevents?
- [ ] Do I know the minimum GPU policies and tags?
- [ ] Do agents and tools have least privilege defined?
- [ ] Are private endpoints the standard, or still an exception?
- [ ] Is cost per AI workload visible before the first month in production?

---

This chapter closes Part III. Next: Cost, FinOps and observability, where architecture decisions meet the number the business actually sees.
