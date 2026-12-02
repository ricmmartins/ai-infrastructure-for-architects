# Chapter 5: RAG and retrieval architectures

RAG is a decision about where the truth lives and how much latency you accept to reach it. A vector database with an LLM in front is only one way to implement that decision.

---

## Why it exists

A model's knowledge is frozen at training time. RAG brings in external information at generation time. For the architect, that is a trade-off among latency, freshness, cost and precision.

---

## Flow

![Basic RAG flow](../assets/ch5-rag-flow.svg)

A query arrives, retrieval fetches documents, the documents go into the context and the model generates. Retrieval sits on the latency path: every millisecond spent searching is a millisecond the user waits.

---

## Patterns

![RAG patterns](../assets/ch5-rag-patterns.svg)

| Pattern             | Complexity | Latency    | Precision    | When to use                          | When not to use                     |
|---------------------|------------|------------|--------------|--------------------------------------|-------------------------------------|
| Simple RAG          | Low        | Low        | Medium       | Static knowledge, FAQs               | Queries that need high precision    |
| Hybrid search       | Medium     | Medium     | High         | Most production cases                | Low volume where simple is enough   |
| Agentic RAG         | High       | High       | Very high    | Complex queries, multi-hop           | Aggressive latency SLA              |
| Graph RAG           | High       | Medium-High| High         | Data with strong relationships       | Data without graph structure        |

---

## Decisions

Where does the index live? A managed service (Azure AI Search, now called Foundry IQ on Microsoft Learn) reduces operations and charges per query. Self-hosting gives control and adds operations. At low volume, managed almost always wins.

Retrieval strategy: pure vector search is fast but misses exact matches. Hybrid search improves precision in most cases. Reranking raises precision further and adds 100–300 ms.

Freshness: data that barely changes can live with periodic reindexing. Data that changes often needs incremental indexing. Real-time data rarely fits traditional RAG without a short-lived cache.

Each retrieval typically adds 50–200 ms, and agentic RAG can multiply both the number of retrievals and the latency.

---

## When to use and when not to use

| Situation                             | Recommendation                        | What breaks if wrong                      |
|--------------------------------------|---------------------------------------|-------------------------------------------|
| Internal company knowledge           | Hybrid RAG                            | Fine-tuning only: the data goes stale     |
| Data that changes constantly         | RAG with incremental indexing         | Fine-tuning: too slow                     |
| Need to cite sources                 | RAG                                   | Without RAG: the model invents the source |
| Purely generative task               | No RAG                                | RAG: latency with no benefit              |
| Very high volume + static data       | Evaluate fine-tuning or a cache       | Pure RAG: cost per query rises            |

---

## Checklist

- [ ] Can I explain why RAG puts latency on the critical path?
- [ ] Do I know the difference between simple, hybrid and agentic RAG?
- [ ] Do I have a criterion to decide between managed and self-hosted?
- [ ] Do I understand the trade-off between data freshness and indexing complexity?
- [ ] Can I map a RAG architecture to Azure?

---

Next: Agents and agentic systems, where the system stops only answering and starts acting.
