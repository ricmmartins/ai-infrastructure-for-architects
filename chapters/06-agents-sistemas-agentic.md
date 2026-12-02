# Chapter 6: Agents and agentic systems
## Perception, planning, action and cost amplification

> "An agent can multiply cost and risk at every step, which makes it a different system from a single inference call."

---

## What an agent is, for the architect

An agent is a system that:
1. Perceives the current state
2. Plans the next step
3. Acts (calls a model, a tool or another system)
4. Repeats until it reaches the goal or a limit

Unlike simple inference, an agent keeps state, makes intermediate decisions and can cause side effects.

---

## The fundamental loop

![Basic Agent loop](../assets/ch6-agent-loop.svg)

Each turn of the loop consumes:
- Tokens (cost)
- Time (latency)
- A chance of failure or unexpected behavior

---

## Cost and latency amplification

![Cost Amplification in Agents](../assets/ch6-cost-amplification.svg)

| System type              | Model calls | Relative cost | Relative latency |
|--------------------------|-------------|---------------|------------------|
| Simple inference         | 1           | 1×            | 1×               |
| Agent with 5 steps       | 5–8         | 8–12×         | 5–10×            |
| Agent with tools         | 8–15        | 12–20×        | 8–15×            |
| Multi-agent              | 15–40       | 20–50×        | 15–30×           |

The architect's rule: set a maximum number of steps and track cost per execution.

---

## Types of memory

| Type              | Duration    | Typical use                    | Architectural impact          |
|-------------------|-------------|--------------------------------|-------------------------------|
| Short-term        | Session     | Conversation context           | KV cache / context window     |
| Long-term         | Persistent  | Preferences, history           | Vector DB or database         |
| Episodic          | Per task    | Previous agent steps           | Orchestration state           |

---

## Tools and side effects

Tools are how the agent touches the real world: APIs, databases, internal systems.

Decisions for the architect:
- Which tools can the agent call?
- Are they idempotent?
- Does a person approve critical actions?
- How do you limit the blast radius of a tool that misbehaves?

---

## Multi-agent

Several specialized agents can improve quality, but they raise complexity and cost sharply.

Consider it for:
- Tasks that need very different expertise
- Cases that benefit from debate or cross-checking
- Systems where separating responsibilities reduces risk

Avoid it:
- In most cases at the start
- When cost and latency are critical

---

## Decision framework

| Question                              | If yes                            | If no                         |
|---------------------------------------|-----------------------------------|-------------------------------|
| Does the task require multiple steps? | Consider an agent                 | Use simple inference          |
| Are there side effects?               | Add controls and HITL             | It can be more autonomous     |
| Does cost per execution need to be predictable? | Limit steps + observability | Monitor and adjust later      |
| Do you need long-term memory?         | Add an external store             | Session context is enough     |

---

## When to use and when not to use

| Situation                             | Recommendation                        |
|--------------------------------------|---------------------------------------|
| Single-step task                     | Simple inference                      |
| Process with 3–7 well-defined steps | Agent with a step limit               |
| Actions that change external systems | Agent + human-in-the-loop             |
| Need for maximum autonomy            | Multi-agent (with care)               |
| Tight cost budget                    | Avoid agents or limit them strictly   |

---

## Chapter checklist

- [ ] Can I explain the difference between inference and an agent to a stakeholder?
- [ ] Do I understand the cost amplification effect?
- [ ] Do I know when to put a human in the loop?
- [ ] Do I have a framework to decide whether I need multi-agent?
- [ ] Can I map an agent to Microsoft Foundry or to custom orchestration?

---

## What comes next

Chapter 7 covers open weights and local AI: when self-hosting makes sense, what the real trade-offs are and how to design hybrid architectures.
