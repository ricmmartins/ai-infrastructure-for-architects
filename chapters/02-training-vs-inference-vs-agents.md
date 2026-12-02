# Capítulo 2: Training vs inference vs agents

Uma arquitetura desenhada só em torno de inference vai sofrer com training. Uma desenhada só para training deixa um agente estourar a conta.

---

## O erro mais comum

Tratar AI como "uma aplicação que usa GPU". Isso gera arquiteturas que funcionam razoavelmente bem para um modo e quebram nos outros dois.

---

## Trade-offs de sistema

![Trade-offs de Sistema entre Training, Inference e Agents](../assets/ch2-system-tradeoffs.svg)

| Dimensão          | Training                          | Inference                              | Agents                                   |
|-------------------|-----------------------------------|----------------------------------------|------------------------------------------|
| Padrão de carga   | Batch, longo, previsível            | Online, em rajadas, sensível a latência  | Multi-step, variável, com efeitos colaterais |
| Compute           | Utilization alto, collective ops  | Prefill (compute-bound) + Decode (memory-bound) | Várias chamadas de inference              |
| Networking        | InfiniBand / NVLink críticos        | Baixa latência, alto throughput         | Chamadas a tools + APIs externas         |
| Estado            | Checkpoints + optimizer state     | KV cache (sessão)                       | Memória de longo prazo + contexto        |
| Tolerância a falha | Checkpoint e resume obrigatórios   | Retry e fallback de modelo             | Orquestração + human-in-the-loop        |
| Modelo de custo   | GPU-hours                         | Custo por milhão de tokens               | Tokens × número de steps                  |
| Escala            | Scale-up + scale-out              | Principalmente scale-out               | Orquestração e isolamento                |

---

## Training

Training é um job de batch grande, cujo objetivo é manter as GPUs ocupadas por horas ou semanas.

O arquiteto decide o número de GPUs por nó, a interconexão (NVLink vs InfiniBand), a estratégia de paralelismo e a frequência dos checkpoints. Rede de alta banda vira requisito, o storage precisa aguentar rajadas grandes de escrita e o custo dominante é GPU-hour.

---

## Inference

Inference é um serviço online que precisa equilibrar TTFT e throughput.

Prefill é compute-bound e decode é memory-bound. Continuous batching aumenta o throughput e pode aumentar a latência. Disaggregated serving melhora os dois, ao custo de mais complexidade de rede. O arquiteto escolhe a engine e a quantização, e decide se o disaggregated serving compensa essa complexidade.

---

## Agents

Um agente é um loop que faz várias chamadas ao modelo, aciona tools e mantém estado, o que é bem diferente de uma inference mais esperta.

Uma chamada de inference custa 1×. Um agente com 8 steps e 3 tools chega fácil a 10–20× em tokens e latência. O arquiteto decide onde a orquestração roda, quanta memória de longo prazo é necessária, quando uma pessoa aprova a ação e como isolar as tools.

---

## Framework de decisão

![Framework de Decisão: Qual modo priorizar?](../assets/ch2-decision-framework.svg)

1. O sistema precisa criar modelos novos ou só servir modelos existentes?
2. A latência de resposta é crítica ou o throughput pesa mais?
3. Existem efeitos colaterais?
4. Qual custo por interação é aceitável?
5. Os dados podem sair do perímetro?

---

## Quando usar e quando não usar

| Necessidade                          | Foco principal     | O que quebra se misturar errado          |
|--------------------------------------|--------------------|------------------------------------------|
| Treinar ou fazer fine-tune de modelo grande | Training    | Mesmo cluster de inference: jobs longos competem com o SLA |
| API de chat com SLA de latência       | Inference          | Agente sem controle de steps: custo e latência explodem |
| Processo multi-step com tools        | Agents             | Sem observabilidade de steps: ninguém sabe por que o custo subiu |
| Mistura de treinamento e serviço      | Separar clusters   | Um cluster que "faz tudo" não faz nada direito |
| Volume baixo, time-to-market rápido  | Inference gerenciada | Self-hosted complexo desde o início: operação sem retorno |

---

## Checklist

- [ ] Consigo explicar a diferença de networking entre training e inference?
- [ ] Entendo por que o disaggregated serving existe?
- [ ] Sei estimar a amplificação de custo de um agente?
- [ ] Tenho um framework para decidir se o sistema deve ser training-first, inference-first ou agent-first?
- [ ] Consigo mapear esses trade-offs para decisões de Azure?

---

Próximo: Compute, memória e conectividade, onde os trade-offs de sistema encontram HBM, NVLink e InfiniBand.
