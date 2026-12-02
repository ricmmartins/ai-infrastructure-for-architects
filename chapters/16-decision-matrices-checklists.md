# Capítulo 16: Matrizes de decisão e checklists
## Ferramentas para o dia a dia do arquiteto

> "Este handbook existe para ajudar você a decidir melhor e mais rápido."

---

## Como usar este capítulo

As matrizes e checklists abaixo reúnem os capítulos anteriores. Use como ponto de partida em reuniões de design e revisões de arquitetura, ou quando precisar justificar uma decisão.

---

## Matriz de modo

![Matriz de Decisão de Modo](../assets/ch16-mode-decision.svg)

| Necessidade                          | Modo recomendado     | Complexidade | Custo relativo |
|--------------------------------------|----------------------|--------------|----------------|
| Resposta única, sem estado            | Inference simples    | Baixa        | 1×             |
| Precisa de dados externos atualizados| RAG                  | Média        | 1,5–3×         |
| Vários passos ou ações               | Agente (com limites) | Alta         | 5–20×          |
| Dados e ações juntos                 | Agente + RAG         | Alta         | 8–25×          |

---

## Matriz de compute

| Cenário                              | Padrão recomendado          | Observação                     |
|--------------------------------------|----------------------------|--------------------------------|
| Começar rápido                       | Foundry / gerenciado       | Menos operação                  |
| Inference em escala com controle     | AKS + vLLM/SGLang          | Equilíbrio entre controle e operação |
| Training em larga escala             | Slurm via CycleCloud, ou Batch | Jobs longos                    |
| Alto volume + dados sensíveis        | Híbrido (gerenciado + self-hosted) | Um router toma a decisão |

---

## Matriz de open weights

| Fator                        | Favorece open weights | Favorece API fechada |
|------------------------------|-----------------------|----------------------|
| Data residency               | Sim                   | Não                  |
| Volume muito alto            | Sim                   | Não                  |
| Time-to-market               | Não                   | Sim                  |
| Necessidade de fine-tuning   | Sim                   | Não                  |
| Equipe pequena               | Não                   | Sim                  |

---

## Checklist de design de inference

- [ ] O modelo cabe na HBM disponível (com quantização)?
- [ ] Prefill e decode estão ajustados para o perfil de carga?
- [ ] O continuous batching está ligado?
- [ ] Existe estratégia de autoscaling?
- [ ] TTFT e throughput estão sendo medidos?
- [ ] O custo por milhão de tokens está dentro do esperado?

---

## Checklist de design de agentes

- [ ] Existe um número máximo de steps?
- [ ] As tools têm o menor privilégio possível?
- [ ] Ações críticas têm uma pessoa no loop?
- [ ] O custo por execução é observável?
- [ ] Existe fallback para um caminho simples?
- [ ] Steps e tool calls estão sendo registrados?

---

## Checklist de arquitetura híbrida

- [ ] O router tem critérios claros de decisão?
- [ ] Cada caminho tem a sua observabilidade?
- [ ] Existe fallback?
- [ ] A complexidade extra se justifica?
- [ ] A equipe consegue operar a solução?

---

## Checklist de segurança e compliance

- [ ] Dados sensíveis têm um caminho definido (self-hosted ou isolado)?
- [ ] Private endpoints estão em uso onde fazem sentido?
- [ ] As ações dos agentes são auditadas?
- [ ] As definições do Azure Policy cobrem GPUs e regiões?
- [ ] A classificação dos dados orienta o roteamento?

---

## Checklist de FinOps

- [ ] Os workloads de AI têm tags?
- [ ] Existem alertas de custo?
- [ ] A utilização de GPU é monitorada?
- [ ] Os agentes têm limite de custo ou de steps?
- [ ] Os modelos são revisados de tempos em tempos (custo vs qualidade)?

---

## O que vem a seguir

O Capítulo 17, o último, é o glossário visual para arquitetos, que reúne os principais conceitos e diagramas do handbook.
