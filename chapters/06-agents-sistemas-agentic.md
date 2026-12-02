# Capítulo 6: Agentes e sistemas agentic
## Percepção, planejamento, ação e a amplificação de custo

> "Um agente pode multiplicar custo e risco a cada passo, e isso faz dele um sistema diferente de uma chamada de inference."

---

## O que é um agente, para o arquiteto

Um agente é um sistema que:
1. Percebe o estado atual
2. Planeja o próximo passo
3. Age (chama um modelo, uma tool ou outro sistema)
4. Repete até atingir o objetivo ou um limite

Diferente de uma inference simples, o agente mantém estado, toma decisões intermediárias e pode causar efeitos colaterais.

---

## O loop fundamental

![Loop básico de um Agent](../assets/ch6-agent-loop.svg)

Cada volta no loop consome:
- Tokens (custo)
- Tempo (latência)
- Uma chance de falha ou de comportamento inesperado

---

## Amplificação de custo e latência

![Amplificação de Custo em Agents](../assets/ch6-cost-amplification.svg)

| Tipo de sistema          | Chamadas de modelo | Custo relativo | Latência relativa |
|--------------------------|--------------------|----------------|------------------|
| Inference simples        | 1                  | 1×             | 1×               |
| Agente com 5 steps       | 5–8                | 8–12×          | 5–10×            |
| Agente com tools         | 8–15               | 12–20×         | 8–15×            |
| Multi-agent              | 15–40              | 20–50×         | 15–30×           |

A regra do arquiteto: defina um número máximo de steps e acompanhe o custo por execução.

---

## Tipos de memória

| Tipo              | Duração     | Uso típico                     | Impacto arquitetural          |
|-------------------|-------------|--------------------------------|-------------------------------|
| Curto prazo       | Sessão     | Contexto da conversa           | KV cache / janela de contexto |
| Longo prazo       | Persistente | Preferências, histórico        | Vector DB ou banco            |
| Episódica         | Por tarefa  | Passos anteriores do agente    | Estado da orquestração       |

---

## Tools e efeitos colaterais

Tools são o jeito de o agente mexer no mundo real: APIs, bancos de dados, sistemas internos.

Decisões do arquiteto:
- Quais tools o agente pode chamar?
- Elas são idempotentes?
- Uma pessoa aprova as ações críticas?
- Como limitar o raio de impacto de uma tool que se comporta mal?

---

## Multi-agent

Vários agentes especializados podem melhorar a qualidade, mas aumentam muito a complexidade e o custo.

Considere quando houver:
- Tarefas que exigem especialidades muito diferentes
- Casos que ganham com debate ou verificação cruzada
- Sistemas em que separar responsabilidades reduz risco

Evite:
- Na maioria dos casos, no começo
- Quando custo e latência forem críticos

---

## Framework de decisão

| Pergunta                              | Se sim                            | Se não                        |
|---------------------------------------|-----------------------------------|-------------------------------|
| A tarefa exige vários passos?          | Considere um agente               | Use inference simples         |
| Existem efeitos colaterais?           | Adicione controles e HITL         | Pode ser mais autônomo        |
| O custo por execução precisa ser previsível? | Limite steps + observabilidade | Monitore e ajuste depois     |
| Precisa de memória de longo prazo?    | Adicione um store externo         | O contexto da sessão basta    |

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          |
|--------------------------------------|---------------------------------------|
| Tarefa de um único passo              | Inference simples                     |
| Processo com 3–7 passos bem definidos | Agente com limite de steps            |
| Ações que alteram sistemas externos   | Agente + human-in-the-loop            |
| Necessidade de máxima autonomia       | Multi-agent (com cuidado)             |
| Orçamento de custo apertado           | Evite agentes ou limite bastante      |

---

## Checklist do capítulo

- [ ] Consigo explicar a diferença entre inference e agente para um stakeholder?
- [ ] Entendo o efeito de amplificação de custo?
- [ ] Sei quando colocar uma pessoa no loop?
- [ ] Tenho um framework para decidir se preciso de multi-agent?
- [ ] Consigo mapear um agente para o Microsoft Foundry ou para uma orquestração própria?

---

## O que vem a seguir

O Capítulo 7 trata de open weights e AI local: quando o self-hosting faz sentido, quais são os trade-offs reais e como desenhar arquiteturas híbridas.
