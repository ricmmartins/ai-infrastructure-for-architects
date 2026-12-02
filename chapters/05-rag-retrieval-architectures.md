# Capítulo 5: RAG e arquiteturas de retrieval

RAG é uma decisão sobre onde fica a verdade e quanta latência você aceita para chegar até ela. Um banco de vetores com um LLM na frente é só uma das formas de implementar essa decisão.

---

## Por que existe

O conhecimento de um modelo fica congelado no momento do treinamento. O RAG traz informação externa na hora da geração. Para o arquiteto, isso é um trade-off entre latência, frescor, custo e precisão.

---

## Fluxo

![Fluxo básico de RAG](../assets/ch5-rag-flow.svg)

A pergunta chega, o retrieval busca documentos, os documentos entram no contexto e o modelo gera. O retrieval está no caminho da latência: cada milissegundo de busca é um milissegundo que o usuário espera.

---

## Padrões

![Padrões de RAG](../assets/ch5-rag-patterns.svg)

| Padrão              | Complexidade | Latência   | Precisão     | Quando usar                          | Quando não usar                     |
|--------------------|--------------|-----------|-------------|--------------------------------------|-------------------------------------|
| RAG simples        | Baixa        | Baixa     | Média       | Conhecimento estático, FAQs          | Perguntas que exigem precisão alta  |
| Busca híbrida      | Média        | Média     | Alta        | Maioria dos casos de produção        | Volume baixo em que o simples basta |
| Agentic RAG        | Alta         | Alta      | Muito alta  | Perguntas complexas, multi-hop       | SLA agressivo de latência            |
| Graph RAG          | Alta         | Média-Alta| Alta        | Dados com relacionamentos fortes     | Dados sem estrutura de grafo        |

---

## Decisões

Onde fica o índice? Um serviço gerenciado (Azure AI Search, hoje chamado Foundry IQ na Microsoft Learn) reduz operação e cobra por consulta. Self-hosted dá controle e acrescenta operação. Em volume baixo, o gerenciado quase sempre ganha.

Estratégia de retrieval: busca só vetorial é rápida, mas perde correspondências exatas. A busca híbrida melhora a precisão na maioria dos casos. O reranking aumenta ainda mais a precisão e soma 100–300 ms.

Frescor: dados que quase não mudam aceitam reindexação periódica. Dados que mudam com frequência precisam de indexação incremental. Dados em tempo real raramente cabem no RAG tradicional sem um cache de vida curta.

Cada retrieval soma em geral 50–200 ms, e o agentic RAG pode multiplicar tanto o número de retrievals quanto a latência.

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          | O que quebra se errar                     |
|--------------------------------------|---------------------------------------|-------------------------------------------|
| Conhecimento interno da empresa      | RAG com busca híbrida                 | Só fine-tuning: os dados ficam desatualizados |
| Dados que mudam o tempo todo         | RAG com indexação incremental         | Fine-tuning: lento demais                 |
| Necessidade de citar fontes           | RAG                                   | Sem RAG: o modelo inventa a fonte         |
| Tarefa puramente generativa          | Sem RAG                               | RAG: latência sem benefício               |
| Volume muito alto + dados estáticos  | Avaliar fine-tuning ou cache          | RAG puro: o custo por consulta sobe       |

---

## Checklist

- [ ] Consigo explicar por que o RAG põe latência no caminho crítico?
- [ ] Sei a diferença entre RAG simples, com busca híbrida e agentic?
- [ ] Tenho critério para decidir entre gerenciado e self-hosted?
- [ ] Entendo o trade-off entre frescor dos dados e complexidade de indexação?
- [ ] Consigo mapear uma arquitetura de RAG para Azure?

---

Próximo: Agentes e sistemas agentic, onde o sistema deixa de só responder e passa a agir.
