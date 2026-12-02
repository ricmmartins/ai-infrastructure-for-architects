# Capítulo 1: Por que AI é diferente
## Modelos mentais para arquitetos

O melhor sistema de AI que eu já vi foi desenhado por um arquiteto, não por um cientista de dados. Esse arquiteto entendeu cedo que um workload de AI não se comporta como uma aplicação comum.

Este handbook é o projeto irmão do [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros). Aquele material cobre operação, deployment e troubleshooting; este cobre decisões de arquitetura.

---

## A reunião que muda a conversa

Você está numa call com um cliente digital native avançado. Eles falam de continuous batching, PagedAttention, disaggregated serving, agent loops e open weights como termos do dia a dia. Do outro lado da mesa, o time de infraestrutura tradicional ainda pensa em "subir uma API e colocar um load balancer na frente".

O time de infraestrutura sabe muito de tecnologia. O que falta é um modelo mental de como sistemas de AI se comportam.

Este capítulo monta esse modelo mental, para que o arquiteto converse no mesmo nível desses clientes sem precisar virar desenvolvedor de ML.

---

## O que muda quando o sistema é AI

![Mental Model: Aplicação Tradicional vs Workload de AI](../assets/ch1-mental-model.svg)

Em uma aplicação tradicional, o arquiteto desenha um fluxo bem previsível: a requisição chega, a lógica de negócio processa, a resposta sai. O estado fica no banco de dados, o compute é CPU, a rede é Ethernet padrão e o custo cresce mais ou menos junto com a carga.

AI quebra esse modelo em três pontos:

1. O "código" não é determinístico da mesma forma. O modelo é um artefato estático (pesos) que produz saídas probabilísticas.
2. O compute dominante sai da CPU e vai para a GPU, com memória especializada (HBM), interconexão de alta banda (NVLink, InfiniBand) e padrões de comunicação coletiva (all-reduce).
3. Existem três modos de operação diferentes, e cada um pede a sua própria arquitetura.

---

## Os três modos fundamentais

![Três Modos Fundamentais de AI](../assets/ch1-three-modes.svg)

| Modo       | Natureza                  | Duração          | Estado                  | Gargalo principal     | Modelo de custo      |
|------------|---------------------------|------------------|-------------------------|-----------------------|----------------------|
| Training   | Batch, offline            | Horas a semanas  | Checkpoints + gradients | Comunicação multi-GPU  | GPU-hours            |
| Inference  | Online, interativo        | Milissegundos    | KV cache (temporário)    | Latência + throughput   | Tokens               |
| Agents     | Loops multi-step          | Segundos a min.  | Memória + tools + estado | Amplificação de tokens   | Tokens × steps       |

Regra prática: nunca desenhe uma arquitetura "genérica de AI". Comece perguntando qual modo você está otimizando.

---

## Por que isso importa para o arquiteto

O arquiteto não precisa escrever o loop de treinamento nem o kernel de attention. O que o arquiteto precisa saber:

- Quando um requisito de latência de 200 ms torna o disaggregated serving necessário.
- Por que um agente com 5 steps pode custar 10–20× mais que uma chamada simples de inference.
- Por que open weights self-hosted só fazem sentido acima de um certo volume ou sob restrição de data residency.
- Como mapear esses requisitos para decisões de Azure (Foundry, ND-series, AKS + vLLM, private endpoints).

São decisões de system design, e elas definem o formato da arquitetura muito antes de alguém escrever código.

Para a parte operacional (operar o cluster, troubleshooting de GPU, IaC), veja o [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros).

---

## Modelos mentais essenciais

| Conceito de AI       | Equivalente arquitetural          | Por que o mapeamento ajuda                  |
|----------------------|-----------------------------------|---------------------------------------------|
| Modelo (pesos)       | Artefato versionado               | Tem ciclo de vida e storage, e pode ser substituído |
| Training             | Job de batch em larga escala      | Precisa tolerar falha e precisa de checkpointing |
| Inference            | API de alta performance           | SLA de latência, scale-out, observabilidade  |
| KV cache             | Cache de sessão especializado    | Consome memória e afeta throughput          |
| Agent loop           | Workflow com estado e efeitos colaterais | Amplifica custo e risco de falha     |
| Open weights         | Binário que você controla        | Permite self-host, fine-tune e quantização   |
| RAG                  | Retrieval + geração              | Põe uma camada de dados no caminho crítico  |

---

## Quando usar e quando não usar

| Situação                              | Abordagem recomendada              | Por quê                                      |
|--------------------------------------|------------------------------------|-----------------------------------------------|
| Volume baixo, tarefa genérica         | API fechada (Foundry / Azure OpenAI) | Menor overhead operacional                    |
| Dados não podem sair do perímetro    | Open weights self-hosted           | Data residency e compliance                   |
| Latência extremamente baixa          | Inference otimizada (disaggregated)| Prefill e decode têm requisitos diferentes    |
| Processo multi-step com tools        | Agent com orquestração controlada | Meça antes a amplificação de custo             |
| Treinamento de modelo grande         | Cluster multi-node + InfiniBand    | A comunicação é o gargalo                    |

---

## Checklist

- [ ] Quais são os três modos fundamentais de AI e como eles diferem em estado, duração e custo?
- [ ] Por que uma arquitetura de inference não serve para training (e vice-versa)?
- [ ] O que é amplificação de custo em sistemas agentic?
- [ ] Quando open weights deixam de ser "mais baratos" e passam a ser uma decisão de arquitetura?
- [ ] Como você explicaria a diferença entre um sistema tradicional e um workload de AI para um stakeholder não técnico?

---

Próximo: Training vs Inference vs Agents, os trade-offs de sistema que mudam a decisão de arquitetura.
