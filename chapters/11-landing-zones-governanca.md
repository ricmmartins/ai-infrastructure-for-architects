# Capítulo 11: Landing zones e governança para AI

Uma boa landing zone deixa espaço para inovar. O que ela impede é cada time inventar o seu próprio jeito de fazer a mesma coisa e deixar dívida ou risco para o resto da empresa pagar.

---

## Por que AI precisa de governança específica

Workloads de AI trazem três problemas que as landing zones tradicionais não cobriam bem:

- Custo de GPU que cresce rápido e é difícil de prever.
- Agentes que executam ações com efeitos colaterais.
- Dados que não podem sair de um perímetro definido.

Sem guardrails, o primeiro time que coloca um agente em produção define o padrão (ou a falta dele) para todos os outros.

---

## Estrutura

![Landing Zone para AI](../assets/ch11-landing-zone.svg)

| Camada              | Responsabilidade                          | O que acontece se falhar              |
|---------------------|-------------------------------------------|---------------------------------------|
| Management          | Políticas globais                         | SKUs caras liberadas sem controle     |
| Platform            | Identidade, rede, monitoramento           | Cada workload inventa o seu           |
| Shared services     | AI Search, Storage, Key Vault             | Duplicação e inconsistência            |
| Workloads           | Inference, training, agentes              | Isolamento fraco ou custo invisível   |

Separar plataforma e workloads permite que o time de AI ande sem pedir permissão para cada recurso, desde que fique dentro dos guardrails.

---

## Camadas que importam

![Camadas de Governança para AI](../assets/ch11-governance-layers.svg)

Políticas: restrinja regiões e SKUs de GPU e exija tags de custo. Sem isso, o primeiro cluster de H100 aparece numa subscription de teste.

Identidade: managed identity e menor privilégio para agentes e tools. Agentes com permissão ampla são o vetor de risco mais novo.

Rede: private endpoints como padrão. Expor AI Search ou Storage publicamente traz risco sem ganho mensurável na maioria dos casos.

Observabilidade e custo: todo workload de AI precisa mostrar o custo por execução ou por job, e agentes precisam de rastreio de steps e tool calls. Sem isso, o FinOps chega tarde.

---

## Decisões práticas

| Decisão                              | Recomendação                              | Por quê                                 |
|--------------------------------------|-------------------------------------------|----------------------------------------|
| Quantas subscriptions?               | Separar por ambiente e criticidade        | Isola custo e risco                    |
| Quem cria recursos de GPU?           | Policy + RBAC                             | Evita surpresa de custo                |
| Dados sensíveis                      | Subscription ou resource group dedicado   | Perímetro claro                        |
| Padrão de rede                       | Hub-spoke ou Virtual WAN + Private Link   | Consistência                           |
| Observabilidade                      | Centralizada desde o início                | Custo e risco visíveis cedo            |

---

## Quando usar e quando não usar

| Situação                              | Abordagem                             | Motivo principal                  |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Vários times de AI                    | Landing zone estruturada              | Evita divergência                 |
| Projeto piloto pequeno               | Pode começar mais simples             | Velocidade                        |
| Requisitos fortes de compliance      | Governança rígida desde o início        | Risco regulatório                 |
| Crescimento rápido esperado           | Invista na landing zone cedo          | Corrigir depois custa mais        |

---

## Checklist

- [ ] Consigo explicar para um stakeholder o que a landing zone evita?
- [ ] Sei quais políticas de GPU e tags são o mínimo?
- [ ] Agentes e tools têm menor privilégio definido?
- [ ] Private endpoints são o padrão ou ainda são exceção?
- [ ] O custo por workload de AI aparece antes do primeiro mês em produção?

---

Este capítulo fecha a Parte III. Próximo: Custo, FinOps e observabilidade, onde as decisões de arquitetura encontram o número que o negócio realmente vê.
