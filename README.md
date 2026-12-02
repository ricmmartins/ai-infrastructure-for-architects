# AI for Architects

Um handbook de system design e infraestrutura de AI para arquitetos.

Available in English: [Read in English](https://github.com/ricmmartins/ai-infrastructure-for-architects/tree/en-us)

Material prático para arquitetos (cloud, solution, enterprise) que precisam entender como sistemas de AI realmente funcionam e decidir com consciência, sem virar desenvolvedores.

Projeto irmão do [AI for Infra Pros](https://www.ai4infra.com/).

![AI for Architects](assets/ai4architects.png "AI for Architects")

## Para quem é

Arquitetos que trabalham com clientes avançados em AI e precisam:

- Entender trade-offs reais de latência, throughput, custo, resiliência e data residency
- Conversar no mesmo nível desses clientes
- Desenhar arquiteturas de propósito
- Justificar decisões sem depender de hype

## Estrutura

### Parte I: Fundamentos
1. [Por que AI é diferente](chapters/01-por-que-ai-e-diferente.md)
2. [Training vs Inference vs Agents](chapters/02-training-vs-inference-vs-agents.md)
3. [Compute, memória e conectividade](chapters/03-compute-memoria-conectividade.md)

### Parte II: Padrões centrais
4. [Inference em escala](chapters/04-inference-em-escala.md)
5. [RAG e arquiteturas de retrieval](chapters/05-rag-retrieval-architectures.md)
6. [Agentes e sistemas agentic](chapters/06-agents-sistemas-agentic.md)
7. [Open weights e AI local](chapters/07-open-weights-ai-local.md)

### Parte III: Padrões no Azure
8. [Microsoft Foundry e padrões de agentes](chapters/08-microsoft-foundry-agentes.md)
9. [Padrões de compute no Azure](chapters/09-compute-patterns-azure.md)
10. [Rede, storage e padrões de dados](chapters/10-networking-storage-data.md)
11. [Landing zones e governança para AI](chapters/11-landing-zones-governanca.md)

### Parte IV: Frameworks de decisão
12. [Custo, FinOps e observabilidade](chapters/12-cost-finops-observabilidade.md)
13. [Segurança, privacidade e compliance em AI](chapters/13-security-privacy-compliance.md)
14. [Arquiteturas híbridas e multi-padrão](chapters/14-hybrid-multi-pattern.md)

### Parte V: Prática
15. [Estudos de caso](chapters/15-case-studies.md)
16. [Matrizes de decisão e checklists](chapters/16-decision-matrices-checklists.md)
17. [Glossário visual para arquitetos](chapters/17-glossario-visual.md)

## Como usar

Leia em ordem se estiver construindo a base. No dia a dia, vá direto para as matrizes de decisão e checklists do Capítulo 16.

Para cada conceito, pergunte como ele afeta compute, rede, storage, latência, custo e risco.

## Diagramas

Todos os diagramas seguem o skill [svg-diagrams-skill](https://github.com/ricmmartins/svg-diagrams-skill).

## Contribua

Pull requests com melhorias, novos casos ou diagramas são bem-vindos.

## Autor

[Ricardo Martins](https://github.com/ricmmartins), Principal Cloud & AI Solutions Engineer na Microsoft.
