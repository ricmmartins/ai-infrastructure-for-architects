# Capítulo 9: Padrões de compute no Azure

O padrão de compute que você escolhe define quanto controle e quanto trabalho de operação você vai carregar nos próximos 12 meses, e uma escolha errada custa caro para desfazer.

---

## Os três padrões

![Padrões de Compute no Azure para AI](../assets/ch9-compute-patterns.svg)

| Padrão                  | Melhor para                     | Controle | Operação | Quando quebra                          |
|------------------------|---------------------------------|----------|-----------|----------------------------------------|
| Gerenciado (Foundry)   | Velocidade e equipe pequena    | Baixo    | Baixa     | Volume alto ou controle fino da inference |
| AKS + engine           | Equilíbrio entre controle e operação | Alto | Média     | Equipe sem maturidade em Kubernetes/GPU |
| HPC (Slurm via CycleCloud ou Azure Batch) | Training em larga escala       | Muito alto| Alta     | Inference online ou jobs curtos        |

A maioria dos times começa no gerenciado e só migra quando o custo por token ou a necessidade de customizar a inference começa a doer.

---

## ND-series: o que realmente importa

As VMs ND-series (H100, H200, GB200, GB300) são a base. O arquiteto precisa saber três coisas sobre elas:

- Quanta HBM cada GPU tem (se o modelo cabe sem quantização agressiva).
- Se há NVLink (scale-up dentro do nó).
- Se há opção de InfiniBand (scale-out entre nós).

Para inference que cabe numa VM, InfiniBand é quase sempre desperdício. A exceção é inference de modelos muito grandes distribuída entre VMs: a Microsoft posiciona a ND GB300 v6 para inference de alta vazão. Para training distribuído de modelos grandes, InfiniBand é obrigatório. Uma SKU errada aqui trava o design por meses.

---

## AKS + vLLM / SGLang

Use este padrão quando precisar de continuous batching, PagedAttention e controle da quantização sem montar um cluster HPC.

Decisões que mudam o resultado:

- Tamanho do node pool e estratégia de autoscaling (nós de GPU demoram para subir).
- Como fazer rollout de um modelo novo sem derrubar requisições em andamento.
- Observabilidade da utilização de GPU e da taxa de acerto do KV cache.

Sem isso, o cluster fica caro e subutilizado. Com isso, o custo por token em volume alto consegue competir com o Foundry.

---

## CycleCloud / Slurm

Este padrão atende jobs que duram horas ou dias e precisam de gang scheduling e InfiniBand. Ele não atende inference online. O overhead operacional é alto e só se paga quando um job de training não pode se dar ao luxo de recomeçar do zero.

O CycleCloud não é scheduler. Ele provisiona e escala a infraestrutura HPC, e você opera o scheduler (Slurm, PBS Pro, LSF, Grid Engine ou HTCondor). O CycleCloud Workspace for Slurm, do Marketplace, entrega CycleCloud, Slurm, rede e storage juntos. Se você não quer operar scheduler nenhum, o Azure Batch é scheduler como serviço, sem cobrança além de VMs, storage e rede, e roda jobs MPI acoplados, inclusive training multi-nó. Fontes: [CycleCloud](https://learn.microsoft.com/azure/cyclecloud/overview) e [Azure Batch](https://learn.microsoft.com/azure/batch/batch-technical-overview) na Microsoft Learn, verificadas em 30/11/2026.

---

## Framework de decisão

![Decisão de Compute Pattern](../assets/ch9-decision-compute.svg)

Pergunte nesta ordem:

1. O workload principal é training, ou inference e agentes?
2. Quanto controle sobre a engine de inference você realmente precisa?
3. A equipe opera Kubernetes ou Slurm hoje?
4. O volume atual ou projetado justifica a complexidade?

Se a resposta da 3 for não e o volume ainda for baixo, fique no gerenciado. Dá para migrar depois. Começar self-managed sem capacidade de operar gera dívida rápido.

---

## Quando usar e quando não usar

| Situação                              | Padrão recomendado                    | Motivo principal                  |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Começar rápido, equipe pequena        | Foundry                               | Velocidade de entrega             |
| Inference em escala com controle     | AKS + vLLM/SGLang                     | Utilização e custo por token      |
| Training de modelo grande            | Slurm via CycleCloud, ou Azure Batch  | InfiniBand + scheduling           |
| Mistura de inference e training      | Ambientes separados                   | Perfis de carga diferentes        |
| Equipe sem experiência em GPU          | Gerenciado                            | Risco operacional                 |

---

## Checklist

- [ ] Sei a diferença prática entre os três padrões e quando cada um quebra?
- [ ] Consigo justificar AKS + vLLM vs Foundry com volume ou requisito de controle?
- [ ] Entendo por que InfiniBand quase nunca vale para inference?
- [ ] Tenho uma regra para não começar self-managed sem capacidade de operar?
- [ ] Consigo explicar a escolha para um stakeholder sem listar serviços?

---

Próximo capítulo: Rede, storage e padrões de dados, onde rede e dados passam a afetar o tempo de training, a latência do RAG e a viabilidade do scale-out.
