# Capítulo 17: Glossário visual para arquitetos

Se você consegue explicar estes conceitos com clareza, consegue conversar de igual para igual com clientes avançados.

---

## Mapa do handbook

![Mapa de Conceitos do Handbook](../assets/ch17-glossary-overview.svg)

---

## Glossário

| Termo                    | Definição para o arquiteto                                      | Capítulo |
|--------------------------|----------------------------------------------------------------|---------|
| Prefill                  | Fase que processa o prompt inteiro (compute-bound)             | 4       |
| Decode                   | Fase que gera tokens um a um (memory-bound)                    | 4       |
| Continuous batching      | Põe e tira requisições do batch em tempo real para melhorar a utilização | 4 |
| PagedAttention           | Gerencia o KV cache como páginas de memória                    | 4       |
| Disaggregated serving    | Separa prefill e decode em pools diferentes                    | 4       |
| HBM                      | High Bandwidth Memory, o recurso mais escasso em inference     | 3       |
| NVLink                   | Interconexão de alta banda dentro do nó (scale-up)            | 3       |
| InfiniBand               | Rede de baixa latência entre nós (scale-out)                  | 3       |
| KV cache                 | Memória que guarda o estado do contexto durante a geração    | 3, 4    |
| RAG                      | Retrieval-augmented generation                                 | 5       |
| Agente                   | Sistema que executa um loop de percepção, planejamento e ação  | 6       |
| Open weights             | Modelos com os pesos disponíveis publicamente                  | 7       |
| Quantização             | Redução da precisão dos pesos para economizar memória          | 7       |
| TTFT                     | Time to first token (tempo até o primeiro token)               | 4       |
| HITL                     | Human-in-the-loop (uma pessoa aprova a ação)                   | 6, 13   |
| Landing zone             | Estrutura base de governança e plataforma no Azure            | 11      |

---

## Perguntas que o arquiteto deve saber responder

1. Qual a diferença entre prefill e decode, e por que isso importa?
2. Quando faz sentido usar disaggregated serving?
3. Por que a HBM é o recurso mais crítico em inference?
4. Quando um agente se justifica, e como controlar o seu custo?
5. Em que situações open weights são a escolha certa?
6. Como desenhar uma arquitetura híbrida sem complexidade à toa?
7. Quais são os principais fatores de custo de um sistema de AI?
8. Como tratar data residency numa arquitetura de AI?

---

## Encerramento

Este handbook é para arquitetos que precisam entender como sistemas de AI realmente funcionam e decidir com consciência, sem virar desenvolvedores ou operadores.

Os capítulos anteriores trazem a profundidade; este glossário é a referência rápida.

O handbook cumpriu o seu papel se você conseguir:
- Conversar no mesmo nível de clientes avançados
- Justificar decisões de arquitetura com trade-offs claros
- Evitar complexidade desnecessária
- Desenhar sistemas que equilibram capacidade, custo e risco

Para a parte operacional (deployment, troubleshooting, GPU, IaC, monitoramento), veja o projeto irmão [AI for Infra Pros](https://github.com/ricmmartins/ai-for-infra-pros).

---

Fim do handbook: AI for Architects

Repositório: https://github.com/ricmmartins/ai-infrastructure-for-architects
