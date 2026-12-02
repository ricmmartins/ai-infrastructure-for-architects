# Capítulo 4: Inference em escala

Uma boa arquitetura de inference tira mais das GPUs que já tem antes de pedir mais GPU.

Para a parte operacional de como rodar e investigar problemas dessas engines em produção, veja o [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros).

---

## O problema que o arquiteto precisa resolver

Inference de LLM tem duas fases com requisitos muito diferentes, então ela não se comporta como um request-response comum. Ignorar essa diferença leva a clusters caros e subutilizados.

---

## Prefill vs decode

![Prefill vs Decode](../assets/ch4-prefill-decode.svg)

| Fase       | O que faz                          | Gargalo          | Impacto principal     |
|------------|------------------------------------|------------------|-----------------------|
| Prefill    | Processa o prompt inteiro de uma vez | Compute (FLOPs)  | Time to first token (TTFT) |
| Decode     | Gera um token por vez              | Memória (KV cache) | Throughput (tokens/s) |

Prompts longos pesam no prefill. Gerações longas pesam no decode e na HBM. Um único pool de GPU raramente otimiza as duas fases ao mesmo tempo.

---

## Continuous batching

O sistema adiciona e remove requisições do batch conforme elas chegam e terminam, em vez de esperar um batch completo.

Isso aumenta a utilização da GPU. O trade-off é que requisições individuais podem ficar mais lentas se o batch crescer demais.

Continuous batching é quase sempre a escolha certa em produção. O limite é quanta latência extra você aceita.

---

## PagedAttention

O PagedAttention gerencia o KV cache em páginas, como a memória virtual de um sistema operacional. Ele reduz a fragmentação da HBM e permite batches maiores e contextos mais longos na mesma GPU. Engines modernas como o vLLM são construídas sobre ele.

Engines que implementam PagedAttention (vLLM, SGLang) atendem mais usuários por GPU do que implementações ingênuas.

---

## Disaggregated serving

![Disaggregated Serving](../assets/ch4-disaggregated-serving.svg)

O disaggregated serving separa as GPUs em dois pools: um para prefill, ajustado para compute, e outro para decode, ajustado para memória e throughput.

Vale a pena quando o tamanho dos prompts varia muito, quando TTFT e throughput precisam melhorar juntos e em clusters grandes (dezenas ou centenas de GPUs).

O custo é complexidade: o KV cache precisa passar de um pool para o outro e a orquestração fica mais sofisticada. Em clusters pequenos, muitas vezes não compensa.

---

## Speculative decoding

Um modelo menor e mais rápido adivinha vários tokens, e o modelo grande confere. Isso pode aumentar o throughput em 1,5–2,5×. Também adiciona complexidade e latência no caminho crítico, e funciona melhor em alguns tipos de geração do que em outros.

Use quando o throughput for o gargalo e você tiver como operar dois modelos.

---

## Framework de decisão

| Prioridade                  | Padrão recomendado              | Complexidade |
|-----------------------------|----------------------------------|--------------|
| Menor TTFT                  | Prefill otimizado + batch pequeno | Média       |
| Maior throughput            | Continuous batching + PagedAttention | Baixa-Média |
| Os dois (TTFT + throughput) | Disaggregated serving            | Alta         |
| Custo por token             | Quantização + batching agressivo | Média       |
| Simplicidade operacional    | Engine gerenciada (Foundry)      | Baixa        |

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          | O que quebra se errar                     |
|--------------------------------------|---------------------------------------|-------------------------------------------|
| Cluster pequeno (< 8 GPUs)           | Continuous batching + PagedAttention  | Disaggregated: complexidade sem ganho     |
| Cluster grande + SLA agressivo de TTFT | Disaggregated serving                 | Pool único: TTFT ou utilização sofrem     |
| Volume baixo                         | Serviço gerenciado                    | Self-managed: operação sem retorno        |
| Necessidade de máximo throughput     | Speculative decoding + batching       | Sem speculative decoding: throughput desperdiçado |
| Equipe sem experiência em inference   | Evitar disaggregated no início         | Começar complexo: dívida operacional       |

---

## Checklist

- [ ] Consigo explicar a diferença entre prefill e decode para um stakeholder?
- [ ] Entendo por que continuous batching aumenta a utilização?
- [ ] Sei quando o disaggregated serving vale a complexidade?
- [ ] Consigo mapear esses padrões para engines (vLLM, SGLang, Foundry)?
- [ ] Entendo como essas escolhas afetam o custo por milhão de tokens?

---

Próximo: RAG e arquiteturas de retrieval, como o retrieval entra no caminho da latência e o que o arquiteto decide.
