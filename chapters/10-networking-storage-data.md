# Chapter 10: Networking, storage and data patterns

In AI, network and storage decide whether training finishes on time, whether RAG meets the latency SLA and whether data costs explode. They are design inputs, not commodities to size later.

---

## Why it matters more here

In traditional workloads you size network and storage later. In AI they enter the design from the start, because:

- Distributed training is limited by bandwidth between GPUs.
- RAG adds retrieval latency that competes with generation time.
- Large, frequent checkpoints turn into cost and into risk when a job has to resume.

---

## Data patterns

![Data Patterns for AI](../assets/ch10-data-patterns.svg)

| Data type            | Characteristic                    | Typical service                 | What breaks if wrong               |
|----------------------|---------------------------------|---------------------------------|------------------------------------|
| Training data        | High volume, high throughput    | Blob / ADLS                     | Slow job or egress cost            |
| Checkpoints          | Large and frequent writes       | Blob                            | Lost progress or high cost         |
| Vector / RAG         | Low search latency              | Azure AI Search (Foundry IQ)    | Total latency above the SLA        |
| Model artifacts      | Versioning and rollback         | Blob + tags                     | A deployment that cannot roll back |

Define a checkpoint lifecycle from the first job. Without it, storage grows without control.

---

## Network by mode

![Network Considerations for AI](../assets/ch10-network-considerations.svg)

| Mode          | Real requirement                   | Typical decision                   | Overkill when                       |
|---------------|------------------------------------|-------------------------------------|-------------------------------------|
| Training      | High bandwidth + low latency       | InfiniBand                          | Small clusters or inference        |
| Inference     | Latency to the user                | Private Link + proximity            | InfiniBand                          |
| RAG           | Latency to the vector store        | Co-location when possible           | Vector store in another region     |
| Agents        | Calls to multiple systems          | Observability and governance        | Open network without control       |

InfiniBand for inference is the most common mistake. Cost goes up and the latency gain is negligible next to decode time.

---

## Decisions that matter

Where should the RAG vector store live? Close to the model, it reduces latency; in a managed service, it reduces operations. The choice depends on the SLA and on volume. At low volume, managed almost always wins.

For training, prefer reading directly from Blob/ADLS. Copying data to the cluster before the job adds time and cost with no clear benefit in most cases.

Private endpoints for Storage, AI Search and Foundry are the standard in enterprise environments. Public exposure that nobody needs adds risk with no performance gain.

---

## When to use and when not to use

| Situation                             | Recommendation                        | Main reason                       |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Large-scale training                 | InfiniBand + high-throughput Blob     | Bandwidth between nodes           |
| RAG with an aggressive latency SLA   | Co-located vector store               | Fewer round trips                 |
| Sensitive data                       | Private endpoints                     | Isolation                         |
| Low-volume RAG                       | Managed service                       | Less operations work              |
| Many checkpoints                     | Aggressive lifecycle                  | Cost control                      |

---

## Checklist

- [ ] Do I know why InfiniBand is almost never worth it for inference?
- [ ] Is a lifecycle defined for checkpoints?
- [ ] Can I explain how the vector store affects RAG latency?
- [ ] Are private endpoints the standard, or still an exception?
- [ ] Can I estimate whether storage will be a relevant cost?

---

Next chapter: Landing zones and governance, the foundation that stops each team from inventing its own way of doing the same thing.
