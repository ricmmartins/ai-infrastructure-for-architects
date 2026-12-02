# Chapter 7: Open weights and local AI
## When self-hosting makes sense and how to design hybrid architectures

> "Open weights give you more control. Whether they also cost less depends on how you operate them."

---

## What open weights are

Open weights are models whose weights are publicly available (Llama, Mistral, Gemma, Phi and others). You can download them, run them locally or on your own infrastructure and, in many cases, fine-tune them.

For the architect, the useful question is: in which scenarios does the extra control justify the operational complexity?

---

## When open weights make sense

![When to use Open Weights](../assets/ch7-decision-open-weights.svg)

| Factor                       | Favors open weights                | Favors a closed API           |
|------------------------------|------------------------------------|-------------------------------|
| Data residency / compliance  | Data cannot leave                  | Data can go to the API        |
| Very high volume             | Lower cost per token at scale      | Low or medium volume          |
| Need for fine-tuning         | You control the model              | Limited fine-tuning           |
| Extremely low latency        | Can run closer to the user         | Depends on the API region     |
| Team and operations          | Has the capacity to operate GPUs   | Wants to minimize operations  |
| Time to market               | Slower at the start                | Much faster                   |

---

## Hybrid architecture

Most mature companies use both.

![Hybrid Architecture: Closed + Open Weights](../assets/ch7-hybrid-architecture.svg)

A common pattern:
- A closed model (Foundry / Azure OpenAI) for complex or high-quality tasks
- Self-hosted open weights for high-volume tasks, sensitive data or cost optimization
- A router (or policy) that decides which path each request takes

---

## Engines and quantization

| Engine       | Best for                     | Note                               |
|--------------|------------------------------|------------------------------------|
| vLLM         | High throughput              | PagedAttention, widely used        |
| SGLang       | Low latency + structured output | Good for agents                 |
| Ollama       | Local development            | Simple, not for heavy production   |
| llama.cpp    | CPU / edge                   | Aggressive quantization            |

Quantization reduces model size and HBM consumption, so larger models run on fewer GPUs, at some cost in quality.

---

## Architect decisions

1. What share of traffic can go to open weights?
2. Where should it run? (AKS + GPU, VMs, Foundry model catalog)
3. How are models versioned and updated?
4. What is the fallback if the local model fails?
5. How is quality measured against the closed model?

---

## When to use and when not to use

| Situation                             | Recommendation                        |
|--------------------------------------|---------------------------------------|
| Highly sensitive data                | Open weights                          |
| Low volume, need to deliver fast     | Closed API                            |
| High volume + mixed data             | Hybrid architecture                   |
| Frequent fine-tuning                 | Open weights                          |
| Small team without GPU experience    | Start with an API, evolve later       |

---

## Chapter checklist

- [ ] Can I explain when open weights are an architecture decision and not only a cost decision?
- [ ] Do I understand the hybrid architecture pattern?
- [ ] Do I know the main engines and when to use each one?
- [ ] Do I have a framework to decide between an API and self-hosting?
- [ ] Can I map this to Azure (Foundry + AKS/ND-series)?

---

## What comes next

Chapter 7 closes Part II (core patterns). Chapter 8 opens Part III (Azure architecture patterns), starting with Microsoft Foundry and agent patterns.
