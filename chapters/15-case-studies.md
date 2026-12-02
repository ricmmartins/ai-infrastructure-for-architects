# Capítulo 15: Estudos de caso

Um padrão faz sentido quando você vê o que quebra se a decisão oposta for tomada.

---

## Caso 1: Inference de alto volume

Uma empresa atende cerca de 2.000 requisições por minuto num modelo de suporte. O TTFT precisa ficar abaixo de 400 ms, e o custo por milhão de tokens não pode passar de um teto definido.

![Case Study: Inference em Escala](../assets/ch15-case-inference.svg)

| Aspecto              | Decisão                              | Motivo                              | O que quebraria com a escolha oposta          |
|----------------------|---------------------------------------|-------------------------------------|----------------------------------------------|
| Engine               | vLLM no AKS                           | Continuous batching + PagedAttention | Foundry gerenciado: custo por token mais alto em volume |
| Arquitetura          | Disaggregated (prefill + decode)      | Otimizar TTFT e throughput          | Pool único: o TTFT sobe ou a utilização cai |
| Hardware             | ND-series H100                        | HBM + NVLink                        | SKU sem HBM suficiente: OOM ou quantização agressiva |
| Escala               | Autoscaling por utilização            | Controle de custo                   | Escala fixa: paga GPU ociosa ou perde requisições |
| Modelo               | FP8                                   | Cabe na HBM                         | FP16: menos requisições por GPU             |

Ordem de grandeza: um cluster de dezenas de GPUs. Sem disaggregated serving, o TTFT piorava cerca de 2× em prompts longos. O time aceitou a complexidade operacional em troca de um custo por token competitivo.

---

## Caso 2: Agente com RAG controlado

Um sistema interno responde perguntas sobre políticas e abre tickets. O volume é moderado, mas há risco de ações indesejadas e de o custo explodir.

![Case Study: Agent com RAG](../assets/ch15-case-agent.svg)

| Aspecto              | Decisão                              | Motivo                              | O que quebraria com a escolha oposta          |
|----------------------|---------------------------------------|-------------------------------------|----------------------------------------------|
| Padrão               | Agente + RAG                          | Precisa de dados e de ações          | Só inference: não executa a ação          |
| Limite               | No máximo 6 steps                    | Controlar a amplificação             | Sem limite: custo por execução 10–20× maior |
| Tools                | Limitadas e auditadas                 | Menos efeitos colaterais            | Tools amplas: risco de ações sem auditoria |
| HITL                 | Para ações que alteram dados         | Segurança                            | Sem HITL: ações críticas sem aprovação     |
| Observabilidade      | Custo por execução + steps            | Visibilidade                        | Só métricas de infra: ninguém sabe por que o custo subiu |

Ordem de grandeza: sem o limite de steps, uma execução podia custar o mesmo que 15–20 chamadas de inference simples. O limite mantém o custo previsível.

---

## Caso 3: Híbrido (fechado + aberto)

Dados sensíveis não podem sair do perímetro. O resto do tráfego tem volume alto e pode usar um modelo fechado.

| Aspecto              | Decisão                              | Motivo                              | O que quebraria com a escolha oposta          |
|----------------------|---------------------------------------|-------------------------------------|----------------------------------------------|
| Router               | Classificação de dados                | Data residency                      | Sem router: ou tudo sai ou tudo fica caro   |
| Caminho sensível     | Open weights self-hosted              | Os dados ficam dentro               | Tudo no Foundry: residency violada          |
| Caminho geral        | Modelo fechado                        | Qualidade                           | Tudo self-hosted: operação e custo fixo altos |
| Fallback             | Caminho simples sempre disponível      | Resiliência                         | Sem fallback: uma falha no router para o sistema |

Ordem de grandeza: o caminho self-hosted só se paga acima de um volume estável que amortize as GPUs. Abaixo disso, o custo fixo não compensa.

---

## Lições

Comece simples e só acrescente complexidade depois de medir um problema que o padrão atual não resolve.

Limites explícitos (steps, tools, custo) são mais confiáveis do que confiar que o modelo vai se comportar.

A observabilidade precisa cobrir o nível do agente, além da infraestrutura. Sem isso, o FinOps chega tarde.

O router costuma ser o lugar das decisões mais importantes, então mantenha a lógica lá.

---

## Checklist

- [ ] Consigo dizer o que quebraria em cada caso se a decisão oposta tivesse sido tomada?
- [ ] Tenho uma ordem de grandeza de custo ou escala para cada caso?
- [ ] Sei quando o disaggregated serving vale a complexidade?
- [ ] Consigo propor limites claros para um agente antes de ele ir para produção?
- [ ] Reconheço o papel do router em arquiteturas híbridas?

---

Próximo: Matrizes de decisão e checklists, ferramentas prontas para usar em reunião.
