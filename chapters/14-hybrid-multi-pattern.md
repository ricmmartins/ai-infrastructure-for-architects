# Chapter 14: Hybrid and multi-pattern architectures

Real architectures usually combine several patterns. The architect's job is to define where each pattern starts and ends, and what happens at the boundary.

---

## Why hybrids appear

Production systems mix closed models and open weights, RAG and agents, managed services and self-hosting. Each combination solves one problem and creates another. The common mistake is spreading the decision logic across the system instead of keeping it in one place.

---

## Common hybrid patterns

![Common Hybrid Patterns](../assets/ch14-hybrid-patterns.svg)

| Hybrid pattern          | When to use                              | Main benefit                     | When it is not worth it                |
|-------------------------|------------------------------------------|----------------------------------|----------------------------------------|
| Closed + open           | High volume + quality on hard cases      | Optimized cost                   | Low volume or small team               |
| RAG + agent             | Tasks that need data and action          | More capability                  | A simple task that inference solves    |
| Managed + self-hosted   | Transition or selective control          | Balance of operations and control | No clear routing criterion            |
| Prefill/decode split    | Large inference clusters                 | Better utilization               | Small clusters                         |

Most hybrids are only justified once you have measured a problem the simple pattern does not solve.

---

## The router as the boundary

![Pattern Composition](../assets/ch14-composition.svg)

A router (or orchestration layer) is where most pattern decisions should happen:

- Which model to use?
- Does it need RAG?
- Should it go to an agent?
- Which inference pool?

Keeping that logic in one place stops each service from inventing its own rule, and it makes cost, latency and quality easier to measure per path.

---

## Principles that keep complexity down

Clear boundaries: each pattern has a defined responsibility. If you cannot say in one sentence what a path does, it is probably doing too much.

Observability at the boundary: measure cost, latency and quality on each path. Without it, you cannot tell whether the hybrid is paying off or just adding operations work.

Fallback: keep a simple path for when the complex one fails. Agents and complex routers do fail, and the system has to keep working.

Gradual evolution: start simple, and add the next pattern only when there is evidence the current one falls short.

---

## When to use and when not to use

| Situation                             | Approach                              | Main reason                       |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Optimize cost at high volume         | Closed + open with a router           | Measurable break-even             |
| Complex tasks with data              | RAG + agent                           | Capability                        |
| Team in transition                   | Managed + self-hosted                 | Controlled risk                   |
| System still small                   | Avoid hybrids                         | Premature complexity              |
| Very different requirements per request | Well-defined router                 | Centralized decision              |

---

## Checklist

- [ ] Can I tell when a system really needs more than one pattern?
- [ ] Is the routing logic in one place or spread out?
- [ ] Does each path have cost and quality observability?
- [ ] Is there a simple fallback?
- [ ] Can I explain why the hybrid is necessary, beyond being interesting?

---

This chapter closes Part IV. Next: Case studies, where the patterns meet real constraints.
