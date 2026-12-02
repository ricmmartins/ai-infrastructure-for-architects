# Capítulo 10: Rede, storage e padrões de dados

Em AI, rede e storage decidem se o training termina a tempo, se o RAG cabe no SLA de latência e se o custo de dados explode. Eles entram no design como requisito, e não como commodity a dimensionar depois.

---

## Por que pesa mais aqui

Em workloads tradicionais, você dimensiona rede e storage depois. Em AI, eles entram no design desde o início, porque:

- Training distribuído é limitado pela banda entre GPUs.
- O RAG soma latência de retrieval, que compete com o tempo de geração.
- Checkpoints grandes e frequentes viram custo e viram risco quando um job precisa ser retomado.

---

## Padrões de dados

![Padrões de Dados para AI](../assets/ch10-data-patterns.svg)

| Tipo de dado         | Característica                    | Serviço típico                  | O que quebra se errar              |
|----------------------|---------------------------------|---------------------------------|------------------------------------|
| Dados de training    | Alto volume, alto throughput    | Blob / ADLS                     | Job lento ou custo de egresso     |
| Checkpoints          | Escritas grandes e frequentes   | Blob                            | Perda de progresso ou custo alto  |
| Vetores / RAG        | Baixa latência de busca           | Azure AI Search (Foundry IQ)    | Latência total acima do SLA        |
| Artefatos de modelo  | Versionamento e rollback        | Blob + tags                     | Deploy que não consegue reverter  |

Defina o ciclo de vida dos checkpoints desde o primeiro job. Sem ele, o storage cresce sem controle.

---

## Rede por modo

![Considerações de Rede para AI](../assets/ch10-network-considerations.svg)

| Modo          | Requisito real                     | Decisão típica                     | Exagero quando                      |
|---------------|------------------------------------|-------------------------------------|-------------------------------------|
| Training      | Banda alta + baixa latência        | InfiniBand                          | Clusters pequenos ou inference      |
| Inference     | Latência até o usuário             | Private Link + proximidade          | InfiniBand                          |
| RAG           | Latência até o vector store         | Co-localização quando possível       | Vector store em outra região         |
| Agentes       | Chamadas a vários sistemas           | Observabilidade e governança         | Rede aberta sem controle            |

InfiniBand para inference é o erro mais comum. O custo sobe e o ganho de latência é desprezível perto do tempo de decode.

---

## Decisões que importam

Onde colocar o vector store do RAG? Perto do modelo, ele reduz latência; num serviço gerenciado, reduz operação. A escolha depende do SLA e do volume. Em volume baixo, o gerenciado quase sempre ganha.

Para training, prefira ler direto do Blob/ADLS. Copiar os dados para o cluster antes do job soma tempo e custo sem benefício claro na maioria dos casos.

Private endpoints para Storage, AI Search e Foundry são o padrão em ambientes enterprise. Exposição pública que ninguém precisa traz risco sem ganho de performance.

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          | Motivo principal                  |
|--------------------------------------|---------------------------------------|-----------------------------------|
| Training em larga escala             | InfiniBand + Blob de alto throughput  | Banda entre nós                   |
| RAG com SLA agressivo de latência    | Vector store co-localizado            | Menos idas e voltas               |
| Dados sensíveis                       | Private endpoints                     | Isolamento                        |
| RAG de volume baixo                  | Serviço gerenciado                    | Menos operação                    |
| Muitos checkpoints                   | Ciclo de vida agressivo               | Controle de custo                 |

---

## Checklist

- [ ] Sei por que InfiniBand quase nunca vale para inference?
- [ ] O ciclo de vida dos checkpoints está definido?
- [ ] Consigo explicar como o vector store afeta a latência do RAG?
- [ ] Private endpoints são o padrão ou ainda são exceção?
- [ ] Consigo estimar se o storage vai ser um custo relevante?

---

Próximo capítulo: Landing zones e governança, a base que impede cada time de inventar o seu próprio jeito de fazer a mesma coisa.
