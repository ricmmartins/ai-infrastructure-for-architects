# Capítulo 13: Segurança, privacidade e compliance

Em AI, o risco vem de quem acessa o sistema e também do que o sistema decide fazer com os dados e as tools.

---

## O que muda

Dados sensíveis podem ir para modelos externos. Agentes executam ações com efeitos colaterais. Decisões probabilísticas são mais difíceis de auditar. Prompt injection é um vetor de ataque novo. Esses riscos entram no design desde o começo, e não depois do lançamento.

---

## Camadas

![Camadas de Segurança em Sistemas de AI](../assets/ch13-security-layers.svg)

| Camada                  | O que protege                          | Exemplos de controle                     |
|-------------------------|----------------------------------------|------------------------------------------|
| Identidade e acesso     | Quem pode invocar modelos e agentes    | RBAC, managed identity, Entra ID         |
| Rede e isolamento       | Por onde os dados trafegam             | Private endpoints, VNet                  |
| Dados                   | Onde os dados ficam e como são protegidos | Criptografia, classificação, residency |
| Aplicação / agente       | O que o sistema pode fazer             | Limite de tools, HITL, auditoria         |

---

## Data residency

![Decisão de Data Residency](../assets/ch13-data-residency.svg)

| Cenário                              | Abordagem recomendada                 | O que quebra se errar                  |
|--------------------------------------|---------------------------------------|----------------------------------------|
| Dados podem ir para serviço gerenciado | Foundry / Azure OpenAI com Private Link | Self-hosting que ninguém precisava: operação extra |
| Dados não podem sair do perímetro    | Open weights self-hosted              | Tudo por API: residency violada        |
| Dados mistos                         | Arquitetura híbrida com roteamento     | Sem router: ou tudo sai ou tudo fica caro |
| Requisitos regulatórios fortes       | Isolamento + auditoria + criptografia | Controles fracos: risco de compliance  |

---

## Riscos de agentes

| Risco                        | Mitigação                                  |
|------------------------------|-------------------------------------------|
| Tool com efeito colateral crítico | Human-in-the-loop ou aprovação        |
| Prompt injection             | Isolamento da entrada + validação         |
| Amplificação de privilégio    | Menor privilégio nas tools                 |
| Falta de trilha de auditoria | Registrar steps, tool calls e decisões    |

---

## Decisões do arquiteto

1. Quais dados podem sair do perímetro?
2. Quais tools um agente pode chamar sem aprovação humana?
3. Como auditar o que um agente fez?
4. O modelo precisa de isolamento de rede?
5. Existe uma classificação de dados que afeta a escolha do modelo?

---

## Quando usar e quando não usar

| Situação                              | Recomendação                          | O que quebra se não fizer               |
|--------------------------------------|---------------------------------------|---------------------------------------|
| Dados altamente sensíveis             | Self-hosting ou isolamento forte      | Os dados saem do perímetro            |
| Agentes com ações críticas           | HITL obrigatório                      | Ações executadas sem aprovação        |
| Ambiente regulado                    | Rede privada + auditoria              | Exposição ou falta de trilha          |
| Prototipagem rápida                  | Aceitar mais risco por um tempo       | Controles rígidos atrasam a validação  |
| Produção com dados mistos             | Roteamento baseado em classificação    | Tudo no mesmo caminho: risco ou custo |

---

## Checklist

- [ ] Consigo mapear as camadas de segurança de um sistema de AI?
- [ ] Sei quando a data residency força a escolha por open weights?
- [ ] Entendo os riscos específicos de agentes?
- [ ] Tenho critérios para decidir onde colocar uma pessoa no loop?
- [ ] Consigo propor controles de segurança que mantenham o sistema usável?

---

Próximo: Arquiteturas híbridas e multi-padrão, como combinar padrões sem espalhar complexidade por todo lado.
