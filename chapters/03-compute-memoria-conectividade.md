# Capítulo 3: Compute, memória e conectividade
## HBM, NVLink, InfiniBand e as decisões de escala

> "O modelo cabe na HBM? Essa é a primeira pergunta que um arquiteto de AI precisa responder."

---

## Por que este capítulo existe

Os capítulos anteriores apresentaram os três modos e os seus trade-offs de sistema. Este desce para o nível de hardware e interconexão, onde as decisões de arquitetura ficam concretas.

O arquiteto não precisa conhecer o detalhe do kernel de attention. O que precisa entender:

- Por que HBM é o recurso mais escasso
- Quando scale-up (NVLink) basta e quando é preciso scale-out (InfiniBand)
- Como essas escolhas afetam custo, latência e resiliência

---

## A hierarquia de memória que importa

![Hierarquia de Memória em GPU para AI](../assets/ch3-memory-hierarchy.svg)

Para o arquiteto, memória em AI se resume a uma regra: o que não cabe na HBM não existe para o modelo durante a inference.

| Camada          | Capacidade típica     | Velocidade     | O que vive aqui                     |
|-----------------|---------------------|----------------|-------------------------------------|
| Registers/SM    | Muito pequena       | Extremamente alta | Dados temporários de computação   |
| L2 Cache        | Dezenas de MB       | Muito alta     | Reuso de dados                      |
| HBM             | 80–192 GB por GPU    | Alta           | Pesos + KV cache + ativações      |
| Host Memory     | TBs                 | Baixa          | Offloading (raramente usado)        |

Na prática:
- O KV cache consome HBM na proporção do tamanho do contexto e do batch.
- Isso limita quantos usuários simultâneos uma GPU consegue atender.
- PagedAttention e quantização existem por causa desse limite.

---

## Scale-up vs scale-out

![Scale-up vs Scale-out em AI](../assets/ch3-scale-up-vs-scale-out.svg)

| Aspecto              | Scale-up (NVLink)                  | Scale-out (InfiniBand / Ethernet)     |
|----------------------|------------------------------------|---------------------------------------|
| Onde acontece        | Dentro do nó (8 GPUs na ND H100 v5; 4 na ND GB200/GB300 v6, com NVLink no rack NVL72) | Entre nós                              |
| Banda                | Extremamente alta (900 GB/s+)      | Alta, mas menor (400–800 Gb/s por GPU) |
| Latência             | Muito baixa                        | Mais alta                             |
| Melhor para          | Tensor parallel, modelos grandes   | Data parallel, clusters grandes       |
| Limite               | Número de GPUs no nó               | Quase ilimitado                       |
| Custo relativo       | Incluso no nó                     | Infraestrutura de rede dedicada       |

Regra prática:
- Modelos que cabem em 1 a 8 GPUs: priorize scale-up (NVLink).
- Modelos maiores ou training em escala: scale-out com InfiniBand.

---

## Decisões de arquiteto

### 1. Quantas GPUs o modelo precisa?
- Se cabe em 1 GPU (com quantização), a inference fica simples e a complexidade, baixa.
- Se precisa de tensor parallel, precisa de NVLink ou equivalente.
- Se precisa de pipeline mais data parallel, precisa de InfiniBand.

### 2. Qual interconexão eu preciso?
| Cenário                          | Interconexão recomendada     |
|----------------------------------|----------------------------|
| Inference de modelo médio        | NVLink no nó                |
| Training de modelo grande        | InfiniBand                 |
| Cluster de inference em escala   | Ethernet de alta performance ou InfiniBand |
| Multi-agent com tools            | Rede comum (o gargalo não é a GPU) |

### 3. Impacto em Azure
- As VMs ND-series (H100, H200, GB200, GB300) já vêm com NVLink e opções de InfiniBand.
- A escolha do SKU define o teto de scale-up.
- Para scale-out, a decisão é entre AKS, Azure Batch, Slurm via CycleCloud ou Foundry gerenciado.

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          | Motivo                                      |
|--------------------------------------|---------------------------------------|---------------------------------------------|
| Modelo cabe em 1 GPU                 | Scale-up simples                      | Menor complexidade e custo                  |
| Modelo grande, inference             | Tensor parallel + NVLink              | Evita overhead de rede                      |
| Training de modelo > 70B             | Scale-out + InfiniBand                | A comunicação coletiva é o gargalo       |
| Cluster de inference multi-nó       | Scale-out                             | Throughput horizontal                       |
| Orçamento de rede limitado           | Evitar InfiniBand se possível         | Ethernet de alta performance pode bastar    |

---

## Checklist do capítulo

- [ ] Entendo por que HBM é o recurso mais escasso em inference?
- [ ] Consigo explicar a diferença entre NVLink e InfiniBand para um stakeholder?
- [ ] Sei quando um modelo exige tensor parallel?
- [ ] Consigo mapear essas decisões para SKUs do Azure (ND-series)?
- [ ] Entendo como o tamanho do contexto afeta o consumo de HBM?

---

## O que vem a seguir

O Capítulo 4 trata de inference em escala: prefill vs decode, continuous batching, PagedAttention e disaggregated serving. É ali que o conhecimento de hardware vira decisão de arquitetura de serviço.
