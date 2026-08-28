# Leandro Pereira - O Tchê da IA 🧉🚀

Bem-vindo ao repositório central de skills, prompts e automações projetadas para transformar a forma como times de produto e tecnologia trabalham. 

Este espaço é a extensão prática da mentalidade de um *Generative Leader*: sair do achismo e da teoria ágil de prateleira para ir direto ao dado, à métrica de fluxo e à ação. Aqui, você não vai encontrar prompts genéricos para "escrever um e-mail". As ferramentas documentadas neste repositório são sistemas de raciocínio avançado que ajudam Agile Coaches, Product Managers e líderes técnicos a resolverem disfunções reais de ponta a ponta.

## 🎯 O que você vai encontrar aqui

Este repositório é dividido pelas principais disciplinas da agilidade e gestão de produto. Cada diretório contém skills desenhadas para modelos de fronteira (com forte otimização para o Claude e seus *Artifacts*) ou para rodar em fluxos automatizados (como n8n) integrados ao Jira, GetNave e outras fontes de dados.

### 📊 Métricas de Fluxo & Delivery
* **[Diagnóstico de Fluxo com IA](./metricas-de-fluxo-e-delivery/diagnostico-de-fluxo-com-ia/SKILL.md) — ✅ Disponível:** Analisa exportações de quadros Kanban/Scrum para encontrar gargalos, filas disfarçadas e quebras de fluxo, gerando um plano de ação tático. Entrega, antes de qualquer texto, um artefato interativo de 2 abas: **Raio-X da Sprint** (KPIs de throughput, lead time P75/P85/P95, WIP e aging, com série histórica das últimas 6 sprints/janelas) e **Diagnóstico & Plano de Ação** (aging por coluna com bandas de saúde por percentil, "fila disfarçada", hipóteses de causa raiz ranqueadas e plano de ação em 3 horizontes). Testada com dados reais de board Kanban.
* ~~**Raio-X da Sprint:** Skill para consolidar throughput, lead time e aging em um painel interativo antes da retrospectiva.~~ *(incorporado como a primeira aba da skill acima — deixou de ser uma skill separada a partir da v4)*

### 🚀 Produto & Discovery
* **Continuous Discovery:** Agentes para sintetizar entrevistas com usuários, extrair oportunidades e mapear dores não atendidas.
* **Escrita de Épicos e Histórias:** Estruturas de prompt que garantem critérios de aceite testáveis, fatiamento correto de valor e conexão com a estratégia.

### 🧭 Estratégia & Alinhamento
* **Criação e Desdobramento de OKRs:** Assistentes para validar se seus Key Results medem impacto real (outcomes) ou apenas entrega de tarefas (outputs).
* **Gestão de Portfólio:** Sistemas de prompt para análise de dependências, simulação de limites de WIP organizacionais e visão tática de Flight Levels.

## 🧠 Como utilizar as Skills

Cada skill documentada (arquivos `.md`) funciona como um sistema autônomo. Elas contêm:
1. **Contexto e Persona:** A posição que a IA deve assumir (ex: *Enterprise Agile Coach*).
2. **Inputs claros:** Os dados necessários (CFD, planilhas de exportação, notas de discovery).
3. **Regras de rigor:** Restrições severas para a IA não alucinar dados, não culpar indivíduos e cruzar informações corretamente.
4. **Formato de saída:** Estruturas acionáveis para aplicação imediata nas cerimônias do time.

Sinta-se à vontade para clonar, adaptar para o contexto do seu time e integrar em arquiteturas multi-agentes.

## 🤝 Contribuições

Pull requests são bem-vindos. Se você desenvolveu uma automação ou refinou um prompt que destrava gargalos de fluxo ou melhora a comunicação de produto, abra uma submissão. A regra de ouro é: a entrega da IA deve ser uma decisão acionável, não apenas um texto bonito.

---
*Criado por Leandro Pereira — Conectando IA, Agilidade e Liderança em Produto.*
