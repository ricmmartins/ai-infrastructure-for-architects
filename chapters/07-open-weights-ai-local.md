# Capítulo 7: Open weights e AI local
## Quando o self-hosting faz sentido e como desenhar arquiteturas híbridas

> "Open weights dão mais controle. Se também custam menos, depende de como você opera."

---

## O que são open weights

Open weights são modelos com os pesos disponíveis publicamente (Llama, Mistral, Gemma, Phi e outros). Você pode baixá-los, rodá-los localmente ou na sua infraestrutura e, em muitos casos, fazer fine-tuning.

Para o arquiteto, a pergunta útil é: em quais cenários o controle a mais justifica a complexidade operacional?

---

## Quando open weights fazem sentido

![Quando usar Open Weights](../assets/ch7-decision-open-weights.svg)

| Fator                        | Favorece open weights              | Favorece API fechada          |
|------------------------------|------------------------------------|-------------------------------|
| Data residency / compliance  | Dados não podem sair             | Dados podem ir para a API     |
| Volume muito alto            | Custo por token menor em escala    | Volume baixo ou médio         |
| Necessidade de fine-tuning   | Você controla o modelo            | Fine-tuning limitado          |
| Latência extremamente baixa   | Pode rodar mais perto do usuário   | Depende da região da API      |
| Equipe e operação             | Tem capacidade de operar GPU       | Quer minimizar operação       |
| Time-to-market               | Mais lento no início               | Muito mais rápido             |

---

## Arquitetura híbrida

A maioria das empresas maduras usa os dois.

![Arquitetura Híbrida: Closed + Open Weights](../assets/ch7-hybrid-architecture.svg)

Um padrão comum:
- Modelo fechado (Foundry / Azure OpenAI) para tarefas complexas ou que exigem alta qualidade
- Open weights self-hosted para tarefas de alto volume, dados sensíveis ou otimização de custo
- Um router (ou política) que decide o caminho de cada requisição

---

## Engines e quantização

| Engine       | Melhor para                  | Observação                          |
|--------------|------------------------------|------------------------------------|
| vLLM         | Alto throughput              | PagedAttention, muito usado        |
| SGLang       | Baixa latência + saída estruturada | Bom para agentes             |
| Ollama       | Desenvolvimento local        | Simples, não é para produção pesada |
| llama.cpp    | CPU / edge                   | Quantização agressiva               |

A quantização reduz o tamanho do modelo e o consumo de HBM, e assim modelos maiores rodam em menos GPUs, com alguma perda de qualidade.

---

## Decisões do arquiteto

1. Que parte do tráfego pode ir para open weights?
2. Onde rodar? (AKS + GPU, VMs, catálogo de modelos do Foundry)
3. Como versionar e atualizar os modelos?
4. Qual é o fallback se o modelo local falhar?
5. Como medir a qualidade em comparação com o modelo fechado?

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          |
|--------------------------------------|---------------------------------------|
| Dados altamente sensíveis             | Open weights                          |
| Volume baixo, precisa entregar rápido | API fechada                           |
| Alto volume + dados mistos           | Arquitetura híbrida                   |
| Fine-tuning frequente                | Open weights                          |
| Equipe pequena sem experiência em GPU | Comece com API e evolua depois        |

---

## Checklist do capítulo

- [ ] Consigo explicar quando open weights são uma decisão de arquitetura, e não só de custo?
- [ ] Entendo o padrão de arquitetura híbrida?
- [ ] Conheço as principais engines e quando usar cada uma?
- [ ] Tenho um framework para decidir entre API e self-hosting?
- [ ] Consigo mapear isso para Azure (Foundry + AKS/ND-series)?

---

## O que vem a seguir

O Capítulo 7 fecha a Parte II (padrões centrais). O Capítulo 8 abre a Parte III (padrões de arquitetura no Azure), começando pelo Microsoft Foundry e pelos padrões de agentes.
