# Chapter 13: Security, privacy and compliance

In AI, risk comes from who accesses the system and also from what the system decides to do with data and tools.

---

## What changes

Sensitive data can go to external models. Agents take actions with side effects. Probabilistic decisions are harder to audit. Prompt injection is a new attack vector. These risks belong in the design from the start, not after launch.

---

## Layers

![Security Layers in AI Systems](../assets/ch13-security-layers.svg)

| Layer                   | What it protects                       | Example controls                     |
|-------------------------|----------------------------------------|--------------------------------------|
| Identity and access     | Who can invoke models and agents       | RBAC, managed identity, Entra ID     |
| Network and isolation   | Where data travels                     | Private endpoints, VNet              |
| Data                    | Where data lives and how it is protected | Encryption, classification, residency |
| Application / agent     | What the system can do                 | Tool limits, HITL, auditing          |

---

## Data residency

![Data Residency Decision](../assets/ch13-data-residency.svg)

| Scenario                             | Recommended approach                  | What breaks if wrong                   |
|--------------------------------------|---------------------------------------|----------------------------------------|
| Data can go to a managed service     | Foundry / Azure OpenAI with Private Link | Self-hosting nobody needed: extra operations |
| Data cannot leave the perimeter      | Self-hosted open weights              | Everything through an API: residency violated |
| Mixed data                           | Hybrid architecture with routing      | No router: either everything leaves or everything is expensive |
| Strong regulatory requirements       | Isolation + auditing + encryption     | Weak controls: compliance risk         |

---

## Agent risks

| Risk                         | Mitigation                                 |
|------------------------------|--------------------------------------------|
| Tool with a critical side effect | Human-in-the-loop or approval          |
| Prompt injection             | Input isolation + validation               |
| Privilege amplification      | Least privilege on tools                   |
| No audit trail               | Log steps, tool calls and decisions        |

---

## Architect decisions

1. Which data can leave the perimeter?
2. Which tools can an agent call without human approval?
3. How do you audit what an agent did?
4. Does the model need network isolation?
5. Is there a data classification that affects the model choice?

---

## When to use and when not to use

| Situation                             | Recommendation                        | What breaks if you skip it             |
|--------------------------------------|---------------------------------------|----------------------------------------|
| Highly sensitive data                | Self-hosting or strong isolation      | Data leaves the perimeter              |
| Agents with critical actions         | Mandatory HITL                        | Actions run without approval           |
| Regulated environment                | Private networking + auditing         | Exposure or a missing audit trail      |
| Rapid prototyping                    | Accept more risk for a while          | Rigid controls delay validation        |
| Production with mixed data           | Routing based on classification       | Everything on one path: risk or cost   |

---

## Checklist

- [ ] Can I map the security layers of an AI system?
- [ ] Do I know when data residency forces the choice of open weights?
- [ ] Do I understand the risks specific to agents?
- [ ] Do I have criteria for where to put a human in the loop?
- [ ] Can I propose security controls that keep the system usable?

---

Next: Hybrid and multi-pattern architectures, how to combine patterns without spreading complexity everywhere.
