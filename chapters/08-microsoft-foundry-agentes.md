# Capítulo 8: Microsoft Foundry e padrões de agentes

O Foundry tira a operação de GPU da sua mesa. Algumas decisões continuam com você: os limites do agente, a data residency e quando o custo de um loop de tools justifica o risco.

---

## O que a plataforma realmente abstrai

O Foundry entrega modelos, orquestração de agentes e avaliação em um ambiente gerenciado. Isso encurta o caminho até o primeiro agente funcionando. As decisões que afetam custo, risco e qualidade continuam sendo suas.

![Visão geral do Microsoft Foundry para Arquitetos](../assets/ch8-foundry-overview.svg)

| Camada              | O que a plataforma faz                    | O que continua sendo seu problema          |
|---------------------|-------------------------------------------|--------------------------------------------|
| Catálogo de modelos | Disponibiliza modelos fechados e abertos  | Escolher o modelo e o ponto de roteamento  |
| Agent Service       | Roda o loop, as tools e a memória         | Definir limites de steps, tools e HITL     |
| Evaluation          | Oferece métricas de qualidade e segurança   | Decidir quais métricas importam para o negócio |
| Infraestrutura      | Provisiona compute, rede e identidade     | Isolamento, governança e data residency    |

Na prática, a maioria dos times usa o Foundry para entregar o primeiro agente e só sai dele quando o custo por execução, ou a necessidade de controlar a inference, passa do que a plataforma resolve.

---

## Padrões de agentes e quando cada um quebra

![Padrões de Agentes no Foundry](../assets/ch8-agent-patterns.svg)

| Padrão              | Complexidade | Controle | Quando funciona                        | Quando quebra                              |
|--------------------|--------------|----------|----------------------------------------|--------------------------------------------|
| Agente único       | Baixa        | Alto     | Tarefa bem definida, poucas tools      | Precisa de especialização ou contexto longo |
| Agente + tools     | Média        | Alto     | Maioria dos casos de negócio            | Tools com efeitos colaterais e sem HITL    |
| Multi-agent        | Alta         | Médio    | Processo com etapas bem separadas      | A coordenação custa mais do que entrega    |

Comece com um agente único ou um agente com tools. Multi-agent só vale depois que você medir que um agente sozinho não mantém a qualidade, ou que o custo de contexto está explodindo.

---

## Foundry vs self-managed: o trade-off real

| Critério                     | Foundry                          | AKS + vLLM/SGLang                     |
|------------------------------|----------------------------------|---------------------------------------|
| Tempo até o primeiro agente  | Dias                             | Semanas                               |
| Controle da inference        | Limitado                         | Total (quantização, batching, cache)  |
| Operação de GPU              | Baixa                            | Alta                                  |
| Custo em volume alto e estável| Pode ficar mais caro             | Costuma ficar menor                   |
| Data residency / isolamento  | Depende da configuração           | Total                                 |

O Foundry ganha quando a equipe é pequena ou o volume ainda não justifica operar GPU. O self-managed ganha quando o custo por milhão de tokens, ou a exigência de que os dados fiquem no perímetro, vira o problema principal.

---

## Governança que importa

Três coisas quebram agentes em produção:

1. Tools com efeitos colaterais sem aprovação humana.
2. Nenhum limite de steps, e o custo cresce sem teto.
3. Observabilidade que cobre o modelo, mas não o loop inteiro.

Mesmo no Foundry você precisa de custo por execução, número de steps, taxa de falha das tools e um caminho de fallback simples.

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          | Motivo principal                     |
|--------------------------------------|---------------------------------------|--------------------------------------|
| Primeiro agente, equipe pequena      | Foundry                               | Velocidade de entrega                |
| Volume alto, custo por token importa | AKS + engine open source              | Controle da utilização               |
| Dados sensíveis que não podem sair    | Self-managed ou híbrido                | Data residency                       |
| Precisa de fine-tuning profundo      | Avaliar self-managed                  | O Foundry tem limites de customização  |
| Requisitos de rede muito específicos  | Self-managed                          | Controle do isolamento               |

---

## Checklist

- [ ] Sei o que o Foundry tira da minha mesa e o que continua sendo meu problema?
- [ ] Limite de steps e HITL estão definidos antes de o agente ir para produção?
- [ ] Consigo justificar Foundry vs self-managed com números de volume ou requisitos de dados?
- [ ] O custo por execução é observável?
- [ ] Existe um fallback simples se o loop de tools falhar?

---

Próximo capítulo: Padrões de compute no Azure, onde as decisões de plataforma encontram as escolhas concretas de SKU e orquestração.
