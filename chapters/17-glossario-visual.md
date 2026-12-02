# Chapter 17: Visual glossary for architects

If you can explain these concepts clearly, you can hold your own with advanced clients.

---

## Handbook map

![Handbook Concept Map](../assets/ch17-glossary-overview.svg)

---

## Glossary

| Term                     | Definition for the architect                                    | Chapter |
|--------------------------|----------------------------------------------------------------|---------|
| Prefill                  | Phase that processes the entire prompt (compute-bound)         | 4       |
| Decode                   | Phase that generates tokens one by one (memory-bound)          | 4       |
| Continuous batching      | Adds and removes requests on the fly for better utilization    | 4       |
| PagedAttention           | Manages the KV cache like memory pages                         | 4       |
| Disaggregated serving    | Splits prefill and decode into separate pools                  | 4       |
| HBM                      | High Bandwidth Memory, the scarcest resource in inference      | 3       |
| NVLink                   | High-bandwidth interconnect inside the node (scale-up)         | 3       |
| InfiniBand               | Low-latency network between nodes (scale-out)                  | 3       |
| KV cache                 | Memory that holds the context state during generation          | 3, 4    |
| RAG                      | Retrieval-augmented generation                                 | 5       |
| Agent                    | System that runs a perception-planning-action loop             | 6       |
| Open weights             | Models whose weights are publicly available                    | 7       |
| Quantization             | Lowering weight precision to save memory                       | 7       |
| TTFT                     | Time to first token                                            | 4       |
| HITL                     | Human-in-the-loop                                              | 6, 13   |
| Landing zone             | Base governance and platform structure on Azure                | 11      |

---

## Questions the architect should be able to answer

1. What is the difference between prefill and decode, and why does it matter?
2. When does disaggregated serving make sense?
3. Why is HBM the most critical resource in inference?
4. When is an agent justified, and how do you control its cost?
5. In which situations are open weights the right choice?
6. How do you design a hybrid architecture without needless complexity?
7. What are the main cost drivers of an AI system?
8. How do you handle data residency in an AI architecture?

---

## Closing

This handbook is for architects who need to understand how AI systems actually work and make deliberate decisions without becoming developers or operators.

The earlier chapters give the depth; this glossary is the quick reference.

You got what this handbook set out to give if you can:
- Talk at the same level as advanced clients
- Justify architecture decisions with clear trade-offs
- Avoid unnecessary complexity
- Design systems that balance capability, cost and risk

For the operational side (deployment, troubleshooting, GPUs, IaC, monitoring), see the sibling project [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros).

---

End of the handbook: AI for Architects

Repository: https://github.com/ricmmartins/ai-infrastructure-for-architects
