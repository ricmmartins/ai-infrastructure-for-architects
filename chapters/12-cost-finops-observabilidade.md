# Capítulo 12: Custo, FinOps e observabilidade

Em AI, o custo é uma variável de design que você define logo no começo. Escolhas de modelo, contexto, steps e utilização mudam esse custo em ordens de grandeza.

---

## Principais fatores de custo

![Principais Drivers de Custo em AI](../assets/ch12-cost-drivers.svg)

| Fator               | O que influencia                          | Alavanca do arquiteto                  |
|---------------------|-------------------------------------------|----------------------------------------|
| Compute (GPU)       | Utilização, tipo de GPU, tempo de uso     | Batching, quantização, right-sizing    |
| Tokens              | Tamanho de entrada e saída, steps do agente | Limitar contexto e steps             |
| Dados e storage     | Volume dos dados de training, vector DB   | Ciclo de vida, retenção                |
| Rede                | Egresso, transferência de dados            | Co-localização, Private Link            |

---

## Modelo de custo por modo

| Modo          | Unidade principal de custo     | Como controlar                           |
|---------------|--------------------------------|------------------------------------------|
| Training      | GPU-hours                      | Duração do job, eficiência do paralelismo |
| Inference     | Custo por milhão de tokens      | Modelo, quantização, batching           |
| Agentes       | Tokens × steps                  | Limite de steps, escolha das tools      |
| RAG           | Retrieval + tokens             | Qualidade do índice, reranking         |

---

## Observabilidade

![Camadas de Observabilidade para AI](../assets/ch12-observability-layers.svg)

Três níveis:

1. Infraestrutura: utilização de GPU, latência, erros.
2. Modelo: tokens por requisição, TTFT, qualidade.
3. Agente / aplicação: número de steps, tool calls, custo por execução.

Sem o terceiro nível, ninguém consegue dizer por que o custo de um agente explodiu.

---

## Práticas de FinOps

Tags consistentes mostram o custo por time ou produto. Orçamentos e alertas evitam surpresas. Right-sizing de GPU corta desperdício. Limite de steps nos agentes segura a amplificação. Avaliar os modelos de tempos em tempos permite trocar por uma opção mais barata quando a qualidade aguenta.

---

## Quando usar e quando não usar

| Situação                              | Abordagem                             | O que quebra se não fizer               |
|--------------------------------------|---------------------------------------|---------------------------------------|
| Inference de alto volume             | Otimizar utilização e quantização      | Você paga GPU ociosa ou um modelo maior que o necessário |
| Agentes em produção                   | Limites rígidos de steps + observabilidade | Custo por execução sem teto            |
| Training frequente                   | Acompanhar GPU-hours de perto         | Jobs longos sem visibilidade          |
| Projeto piloto                       | Aceitar custo maior no início          | Otimizar cedo demais atrasa a entrega |
| Necessidade de previsibilidade       | Modelos gerenciados + limites         | Self-managed sem capacidade de operar: surpresas |

---

## Checklist

- [ ] Consigo identificar os principais fatores de custo de um sistema de AI?
- [ ] Sei como o modelo de custo muda entre training, inference e agentes?
- [ ] Entendo por que a observabilidade de agentes é diferente da tradicional?
- [ ] Tenho práticas de FinOps que se aplicam a workloads de AI?
- [ ] Consigo estimar como uma decisão de arquitetura afeta o custo?

---

Próximo: Segurança, privacidade e compliance, onde dados sensíveis e agentes com efeitos colaterais mudam o design.
