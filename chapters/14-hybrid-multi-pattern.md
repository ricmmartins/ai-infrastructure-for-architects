# Capítulo 14: Arquiteturas híbridas e multi-padrão

Arquiteturas reais costumam combinar vários padrões. O trabalho do arquiteto é definir onde cada padrão começa e termina, e o que acontece na fronteira.

---

## Por que híbridos aparecem

Sistemas de produção misturam modelos fechados e open weights, RAG e agentes, serviços gerenciados e self-hosting. Cada combinação resolve um problema e cria outro. O erro comum é espalhar a lógica de decisão pelo sistema em vez de mantê-la num lugar só.

---

## Padrões híbridos comuns

![Padrões Híbridos Comuns](../assets/ch14-hybrid-patterns.svg)

| Padrão híbrido         | Quando usar                              | Benefício principal               | Quando não vale a pena                |
|------------------------|------------------------------------------|----------------------------------|----------------------------------------|
| Fechado + aberto       | Volume alto + qualidade nos casos difíceis | Custo otimizado                | Volume baixo ou equipe pequena         |
| RAG + agente           | Tarefas que precisam de dados e ação    | Mais capacidade                  | Tarefa simples que a inference resolve |
| Gerenciado + self-hosted | Transição ou controle seletivo        | Equilíbrio entre operação e controle | Sem critério claro de roteamento   |
| Separação prefill/decode | Clusters grandes de inference          | Utilização melhor                | Clusters pequenos                      |

A maioria dos híbridos só se justifica depois que você mede um problema que o padrão simples não resolve.

---

## O router como fronteira

![Composição de Padrões](../assets/ch14-composition.svg)

Um router (ou camada de orquestração) é onde a maioria das decisões de padrão deve acontecer:

- Qual modelo usar?
- Precisa de RAG?
- Deve ir para um agente?
- Qual pool de inference?

Manter essa lógica num lugar só evita que cada serviço invente a sua regra e facilita medir custo, latência e qualidade por caminho.

---

## Princípios que seguram a complexidade

Fronteiras claras: cada padrão tem uma responsabilidade definida. Se você não consegue dizer numa frase o que um caminho faz, ele provavelmente está fazendo demais.

Observabilidade na fronteira: meça custo, latência e qualidade em cada caminho. Sem isso, não dá para saber se o híbrido está compensando ou só somando trabalho de operação.

Fallback: mantenha um caminho simples para quando o complexo falhar. Agentes e routers complexos falham, e o sistema precisa continuar funcionando.

Evolução gradual: comece simples e só acrescente o próximo padrão quando houver evidência de que o atual não dá conta.

---

## Quando usar e quando não usar

| Situação                              | Abordagem                             | Motivo principal                  |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Otimizar custo em volume alto        | Fechado + aberto com router           | Break-even mensurável             |
| Tarefas complexas com dados          | RAG + agente                          | Capacidade                        |
| Equipe em transição                    | Gerenciado + self-hosted              | Risco controlado                  |
| Sistema ainda pequeno                | Evite híbridos                        | Complexidade prematura            |
| Requisitos muito diferentes por requisição | Router bem definido              | Decisão centralizada              |

---

## Checklist

- [ ] Consigo identificar quando um sistema realmente precisa de mais de um padrão?
- [ ] A lógica de roteamento está num lugar só ou espalhada?
- [ ] Cada caminho tem observabilidade de custo e qualidade?
- [ ] Existe um fallback simples?
- [ ] Consigo explicar por que o híbrido é necessário, além de interessante?

---

Este capítulo fecha a Parte IV. Próximo: Estudos de caso, onde os padrões encontram restrições reais.
