# Pipeline de Desenvolvimento Assistido por IA

> **Documento Técnico — Arquitetura e Plano de Implementação**
> Versão 1.0 · Junho de 2026

---

## Sumário

1. [Visão Geral da Solução](#1-visão-geral-da-solução)
2. [Arquitetura](#2-arquitetura)
3. [Fluxo TO-BE](#3-fluxo-to-be)
   - [Etapa 1 — Requisitos](#etapa-1--requisitos)
   - [Etapa 2 — Especificação Técnica](#etapa-2--especificação-técnica)
   - [Etapa 3 — Desenvolvimento](#etapa-3--desenvolvimento)
   - [Etapa 4 — Revisão](#etapa-4--revisão)
   - [Etapa 5 — Pull Request](#etapa-5--pull-request)
4. [Métricas de Eficiência](#4-métricas-de-eficiência)
5. [Templates Reutilizáveis](#5-templates-reutilizáveis)
6. [Plano de Implementação](#6-plano-de-implementação)

---

## 1. Visão Geral da Solução

### 1.1 Problema Atual

Equipes de engenharia de software enfrentam gargalos recorrentes que comprometem velocidade e qualidade de entrega:

| Ponto de Dor | Impacto Observado |
|---|---|
| Requisitos vagos ou ambíguos | Retrabalho nas fases de desenvolvimento e QA |
| Falta de padronização em especificações técnicas | Decisões arquiteturais inconsistentes entre times |
| Revisão de código manual e demorada | Ciclo de PR longo; bugs escapam para produção |
| Documentação produzida ao final (ou nunca) | Onboarding lento; conhecimento concentrado em pessoas |
| Ausência de critérios claros de aceitação | Histórias mal definidas geram reaberturas de tickets |

O modelo atual (AS-IS) é predominantemente **reativo**: a IA, quando utilizada, é empregada de forma pontual e não sistemática, sem integração com o fluxo de desenvolvimento.

### 1.2 Objetivos do Pipeline

1. **Inserir IA como participante ativo** em cada etapa do ciclo de desenvolvimento — do levantamento de requisitos até a geração de documentação pós-merge.
2. **Padronizar** a forma como a equipe interage com ferramentas de IA, eliminando uso ad hoc e não rastreável.
3. **Reduzir lead time** de features e bugs através de automação de tarefas cognitivas repetitivas.
4. **Elevar a qualidade** com revisões automatizadas de código, cobertura de testes e checagem de padrões arquiteturais.
5. **Criar ativos reutilizáveis** (prompts, templates, guias) que possam ser adotados por outros times.

### 1.3 Benefícios Esperados

| Dimensão | Benefício |
|---|---|
| **Velocidade** | Redução de 30–50% no tempo de escrita de User Stories, specs e testes unitários |
| **Qualidade** | Aumento da cobertura de testes e detecção precoce de bugs antes do merge |
| **Consistência** | Especificações e código gerados a partir de templates padronizados |
| **Onboarding** | Documentação inline automática reduz curva de aprendizado em novos projetos |
| **Rastreabilidade** | Cada artefato gerado por IA referencia o requisito ou história de origem |

### 1.4 Critérios de Sucesso

- Lead time médio de features reduzido em ≥ 25% após Fase 2 (Validação).
- Cobertura de testes automatizados ≥ 80% nos repositórios participantes do piloto.
- ≥ 90% das User Stories entregues com critérios de aceitação completos antes do início do desenvolvimento.
- Tempo médio de revisão de PR reduzido em ≥ 30%.
- Score de satisfação do desenvolvedor (DevEx survey) ≥ 4,0 / 5,0 após Fase 3 (Expansão).

---

## 2. Arquitetura

### 2.1 Componentes

| Componente | Papel no Pipeline |
|---|---|
| **Product Owner (PO)** | Fornece demandas brutas; valida User Stories e critérios de aceitação gerados pela IA |
| **Desenvolvedor** | Operador principal do pipeline; aciona prompts, revisa saídas da IA, faz merge |
| **GitHub Copilot** | Assistente inline no IDE — geração de código, testes, documentação e refatoração |
| **ChatGPT / Copilot Agent** | Agente de raciocínio para especificações, revisão de arquitetura e análise de PRs |
| **Repositório Git** | Fonte de verdade do código; gatilho de automações via webhooks e GitHub Actions |
| **Pipeline CI/CD** | Executa testes, análise estática, checagem de cobertura e publica artefatos |
| **Ferramenta de Documentação** | Agrega e publica documentação gerada (ex.: Confluence, GitHub Pages, Notion) |

### 2.2 Diagrama de Arquitetura

```mermaid
flowchart TD
    PO["🧑‍💼 Product Owner\n(Demanda bruta)"]
    DEV["👩‍💻 Desenvolvedor"]
    COP["🤖 GitHub Copilot\n(IDE inline)"]
    AGENT["🧠 ChatGPT / Copilot Agent\n(Raciocínio & specs)"]
    GIT["📦 Repositório Git\n(GitHub)"]
    CICD["⚙️ Pipeline CI/CD\n(GitHub Actions)"]
    DOC["📚 Ferramenta de\nDocumentação"]

    PO -- "Demanda / Épico" --> AGENT
    AGENT -- "User Stories + Critérios\nde Aceitação + Casos de Teste" --> PO
    PO -- "Story aprovada" --> DEV

    DEV -- "Prompt de especificação" --> AGENT
    AGENT -- "Spec Técnica / API Contract\n/ Estrutura de Banco" --> DEV

    DEV -- "Contexto de código" --> COP
    COP -- "Código gerado\nTestes / Mocks\nDocs inline" --> DEV

    DEV -- "git push / PR" --> GIT
    GIT -- "Trigger" --> CICD
    CICD -- "Build / Tests / Lint\nCobertura" --> GIT

    GIT -- "PR aberto" --> AGENT
    AGENT -- "Revisão de PR\nChecklist / Resumo\nSugestões" --> DEV

    DEV -- "PR mergeado" --> GIT
    GIT -- "Docs geradas" --> DOC
```

### 2.3 Responsabilidades: IA vs. Humano

| Atividade | Responsável IA | Responsável Humano |
|---|---|---|
| Transformar demanda em User Story | Gera rascunho | Valida e aprova |
| Escrever critérios de aceitação | Gera lista | Revisa e ajusta |
| Criar especificação técnica | Gera documento | Valida decisões arquiteturais |
| Gerar contrato de API | Propõe contrato (OpenAPI) | Revisa e versiona |
| Gerar código de feature | Sugere implementação | Revisa, ajusta e commita |
| Criar testes unitários / integração | Gera cobertura base | Complementa casos de borda |
| Revisar pull request | Análise estática + semântica | Decisão final de aprovação |
| Gerar documentação técnica | Produz conteúdo | Publica e mantém |

---

## 3. Fluxo TO-BE

### Etapa 1 — Requisitos

**Objetivo:** Transformar demandas brutas do PO em artefatos estruturados e prontos para desenvolvimento.

**Participantes:** PO, ChatGPT/Copilot Agent

**Processo:**

```
PO descreve a demanda em linguagem natural
        ↓
Agente gera User Story no formato padrão
        ↓
Agente propõe Critérios de Aceitação (Given/When/Then)
        ↓
Agente gera Casos de Teste de alto nível
        ↓
PO revisa, ajusta e aprova
        ↓
Story entra no backlog refinado
```

**Prompt de entrada (exemplo):**

```
Temos uma demanda: o usuário precisa conseguir recuperar a senha via e-mail.
Gere:
1. Uma User Story no formato "Como [persona], quero [ação], para [benefício]"
2. Os critérios de aceitação no formato Given/When/Then
3. Os principais casos de teste
```

**Saídas esperadas:**
- User Story completa com persona, ação e benefício
- ≥ 3 critérios de aceitação no formato BDD
- ≥ 5 casos de teste cobrindo fluxo feliz, erros e edge cases

---

### Etapa 2 — Especificação Técnica

**Objetivo:** Gerar artefatos técnicos que orientem o desenvolvimento antes do início da codificação.

**Participantes:** Desenvolvedor, ChatGPT/Copilot Agent

**Processo:**

```
Dev recebe Story aprovada
        ↓
Dev aciona agente com contexto da Story + stack tecnológica
        ↓
Agente gera Documento de Especificação Técnica
        ↓
Agente propõe Arquitetura da solução (componentes, camadas)
        ↓
Agente gera Contrato de API (OpenAPI/JSON Schema)
        ↓
Agente propõe Estrutura de Banco de Dados (DDL ou schema)
        ↓
Dev revisa e valida; spec vira contrato de entrega
```

**Saídas esperadas:**
- Documento técnico com: contexto, decisões arquiteturais, dependências e riscos
- Diagrama de componentes (textual ou Mermaid)
- Contrato de API em formato OpenAPI 3.x
- DDL ou schema de banco com comentários de campo

---

### Etapa 3 — Desenvolvimento

**Objetivo:** Acelerar a escrita de código com qualidade e cobertura desde o início.

**Participantes:** Desenvolvedor, GitHub Copilot

**Práticas:**

| Atividade | Como utilizar o Copilot |
|---|---|
| **Gerar código de feature** | Fornecer a assinatura do método + comentário de intenção; Copilot completa a implementação |
| **Criar testes unitários** | Abrir o arquivo de implementação e solicitar `generate unit tests for this class` |
| **Criar mocks e stubs** | Pedir geração de mocks a partir da interface ou contrato de API |
| **Documentação inline** | Usar `/** ... */` como gatilho; Copilot preenche JSDoc/Javadoc/Docstring |
| **Refatoração** | Selecionar bloco + `refactor this to follow [padrão]` no chat do Copilot |

**Boas práticas de prompt no IDE:**

1. Sempre fornecer contexto de arquivos relacionados antes de solicitar geração.
2. Especificar o padrão arquitetural esperado (ex.: "use repository pattern").
3. Pedir testes antes da implementação (TDD assistido por IA).
4. Revisar toda saída gerada — Copilot não substitui o julgamento do desenvolvedor.

---

### Etapa 4 — Revisão

**Objetivo:** Detectar problemas antes do PR com análise automatizada de qualidade.

**Participantes:** Desenvolvedor, ChatGPT/Copilot Agent, Pipeline CI/CD

**Processo:**

```
Dev finaliza implementação localmente
        ↓
Dev submete código ao Copilot Agent para revisão prévia
        ↓
Agente analisa:
  • Aderência aos padrões do time
  • Cobertura de casos de erro
  • Possíveis bugs lógicos
  • Vulnerabilidades de segurança (OWASP Top 10)
  • Performance (N+1, chamadas desnecessárias)
        ↓
Dev aplica correções sugeridas
        ↓
Dev abre PR → CI/CD executa análise estática (SonarQube, ESLint, etc.)
```

**Prompt de revisão (exemplo):**

```
Revise o código abaixo considerando:
1. Aderência ao padrão [Clean Architecture / MVC / etc.]
2. Tratamento de erros e edge cases
3. Possíveis vulnerabilidades de segurança
4. Oportunidades de melhoria de performance
5. Legibilidade e nomenclatura

[COLAR CÓDIGO AQUI]
```

**Saídas esperadas:**
- Lista de issues críticos (bloqueiam o merge)
- Lista de sugestões (não bloqueantes)
- Score de qualidade estimado

---

### Etapa 5 — Pull Request

**Objetivo:** Gerar um PR completo, rastreável e com contexto suficiente para revisão rápida.

**Participantes:** Desenvolvedor, ChatGPT/Copilot Agent, Revisor humano

**Processo:**

```
Dev commita as alterações
        ↓
Dev solicita ao agente geração da descrição do PR
        ↓
Agente gera:
  • Resumo executivo do que foi feito
  • Lista de mudanças por arquivo/componente
  • Impacto em outros sistemas/módulos
  • Checklist de qualidade
        ↓
Dev cola a descrição no PR do GitHub
        ↓
Revisor humano valida com contexto completo
        ↓
Merge após aprovação
```

**Template de PR gerado por IA:**

```markdown
## Resumo
[Descrição em 2-3 frases do que esta PR entrega e por quê]

## Mudanças
- **[Arquivo/Componente]**: [o que foi alterado e motivo]
- **[Arquivo/Componente]**: [o que foi alterado e motivo]

## Impactos
- [ ] Altera contrato de API público
- [ ] Requer migração de banco de dados
- [ ] Altera comportamento de autenticação/autorização
- [ ] Impacta outros serviços (listar quais)

## Checklist
- [ ] Testes unitários adicionados/atualizados
- [ ] Cobertura de testes ≥ 80%
- [ ] Sem segredos ou credenciais no código
- [ ] Documentação atualizada
- [ ] Revisão de segurança realizada
```

---

## 4. Métricas de Eficiência

### KPIs do Pipeline

| # | KPI | Definição | Fórmula | Forma de Coleta |
|---|---|---|---|---|
| 1 | **Lead Time** | Tempo entre criação da story e deploy em produção | `data_deploy − data_criação_story` | GitHub Issues + pipeline de deploy |
| 2 | **Tempo de Desenvolvimento** | Tempo entre início do desenvolvimento e abertura do PR | `data_pr_aberto − data_in_progress` | Status de ticket (Jira/Linear/GitHub Projects) |
| 3 | **Tempo de Revisão** | Tempo entre abertura do PR e aprovação/merge | `data_merge − data_pr_aberto` | GitHub API — Pull Requests |
| 4 | **Taxa de Bugs em Produção** | Nº de bugs reportados em produção por sprint | `bugs_produção / total_stories_entregues × 100` | Sistema de ticketing + labels |
| 5 | **Cobertura de Testes** | Percentual de linhas cobertas por testes automatizados | `(linhas_cobertas / linhas_totais) × 100` | SonarQube / Codecov / relatório de CI |
| 6 | **Tempo de Onboarding** | Dias até novo desenvolvedor fazer primeiro PR autônomo | `data_primeiro_pr − data_início` | Registro manual + GitHub API |

### Linha de Base (AS-IS) vs. Meta (TO-BE)

| KPI | AS-IS (estimado) | Meta TO-BE |
|---|---|---|
| Lead Time | 10–15 dias | ≤ 8 dias |
| Tempo de Desenvolvimento | 3–5 dias | ≤ 2 dias |
| Tempo de Revisão | 2–3 dias | ≤ 1 dia |
| Taxa de Bugs em Produção | ~15% das stories | ≤ 5% |
| Cobertura de Testes | ~50% | ≥ 80% |
| Tempo de Onboarding | 30+ dias | ≤ 15 dias |

### Dashboard Recomendado

Consolidar as métricas em dashboard semanal (GitHub Insights + Grafana ou Datadog) com:
- Gráfico de tendência de lead time (últimas 8 sprints)
- Histograma de tempo de revisão por reviewer
- Gauge de cobertura de testes por repositório
- Contagem de bugs em produção por sprint

---

## 5. Templates Reutilizáveis

### 5.1 Template — User Story

```
## User Story

**Título:** [Nome curto e descritivo]

**Como** [persona / tipo de usuário],
**quero** [ação / funcionalidade],
**para** [benefício / resultado esperado].

---

## Critérios de Aceitação

**Cenário 1 — [Nome do cenário]**
- **Dado** [contexto inicial]
- **Quando** [ação executada]
- **Então** [resultado esperado]

**Cenário 2 — [Nome do cenário de erro]**
- **Dado** [contexto inicial]
- **Quando** [ação executada]
- **Então** [resultado esperado]

---

## Notas Técnicas

- [Dependências, restrições técnicas, sistemas impactados]

## Story Points

[estimativa]
```

---

### 5.2 Template — Especificação Técnica

```
## Especificação Técnica

**Feature:** [Nome]
**Autor:** [Nome]
**Data:** [DD/MM/AAAA]
**Story relacionada:** [link]

---

## 1. Contexto

[Descrição do problema a ser resolvido e por que esta solução foi escolhida]

## 2. Arquitetura da Solução

[Diagrama textual ou Mermaid dos componentes envolvidos]

## 3. Contrato de API

### POST /endpoint

**Request:**
```json
{
  "campo": "tipo"
}
```

**Response 200:**
```json
{
  "campo": "tipo"
}
```

**Erros:**
| Código | Mensagem |
|---|---|
| 400 | [descrição] |
| 404 | [descrição] |

## 4. Estrutura de Banco

```sql
CREATE TABLE nome_tabela (
  id UUID PRIMARY KEY,
  campo VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## 5. Decisões Arquiteturais

| Decisão | Alternativas consideradas | Justificativa |
|---|---|---|

## 6. Riscos e Dependências

| Risco | Probabilidade | Mitigação |
|---|---|---|
```

---

### 5.3 Prompt — Geração de Código

```
Contexto:
- Stack: [linguagem, framework, versão]
- Padrão arquitetural: [Clean Architecture / MVC / Hexagonal / etc.]
- Arquivo relacionado: [colar código do contrato/interface]

Tarefa:
Implemente [descrição da função/classe/módulo] com os seguintes requisitos:
1. [requisito funcional]
2. [requisito funcional]
3. Trate os seguintes erros: [lista de erros esperados]
4. Siga as convenções de nomenclatura do projeto
5. Adicione JSDoc/Docstring em todos os métodos públicos

Gere também os testes unitários cobrindo fluxo feliz e casos de erro.
```

---

### 5.4 Prompt — Revisão de Código

```
Revise o código abaixo e forneça feedback estruturado em três categorias:

**BLOQUEANTE** (deve ser corrigido antes do merge):
- Bugs lógicos
- Vulnerabilidades de segurança (OWASP Top 10)
- Violações graves de arquitetura

**RECOMENDADO** (melhora qualidade, mas não bloqueia):
- Melhorias de performance
- Legibilidade e nomenclatura
- Casos de erro não tratados

**SUGESTÃO** (opcional, visão de longo prazo):
- Oportunidades de refatoração
- Padrões mais modernos

Stack: [linguagem/framework]
Padrão esperado: [Clean Architecture / etc.]

[COLAR CÓDIGO AQUI]
```

---

### 5.5 Prompt — Geração de Testes

```
Com base no código abaixo, gere testes automatizados que cubram:

1. **Fluxo feliz**: todos os cenários de sucesso esperados
2. **Erros de entrada**: validações de campos obrigatórios, tipos inválidos
3. **Erros de integração**: falhas em dependências externas (banco, APIs, etc.)
4. **Edge cases**: valores limite, strings vazias, null/undefined

Framework de testes: [Jest / JUnit / PyTest / etc.]
Use mocks para: [listar dependências externas]
Nomenclatura: `should [comportamento esperado] when [condição]`

[COLAR CÓDIGO AQUI]
```

---

### 5.6 Prompt — Análise de Pull Request

```
Analise o Pull Request abaixo e gere:

1. **Resumo executivo** (2-3 frases): o que esta PR entrega
2. **Lista de mudanças**: por arquivo, descreva o que foi alterado e por quê
3. **Análise de impacto**: quais outros sistemas, endpoints ou fluxos são afetados
4. **Checklist de qualidade**:
   - [ ] Testes adicionados/atualizados
   - [ ] Sem credenciais ou dados sensíveis
   - [ ] Sem TODO/FIXME não resolvidos
   - [ ] Documentação atualizada
5. **Riscos identificados**: o que pode quebrar se esta PR for mergeada

Diff da PR:
[COLAR DIFF AQUI]
```

---

## 6. Plano de Implementação

### Visão Geral do Roadmap

```mermaid
gantt
    title Roadmap — Pipeline de IA
    dateFormat  YYYY-MM-DD
    section Fase 1 · Piloto
    Seleção do time e setup         :2026-07-01, 14d
    Treinamento e onboarding        :2026-07-08, 14d
    Execução do piloto (1 sprint)   :2026-07-15, 21d
    section Fase 2 · Validação
    Coleta de métricas              :2026-08-05, 14d
    Análise e ajustes               :2026-08-12, 14d
    section Fase 3 · Expansão
    Rollout para outros times       :2026-09-01, 30d
    Refinamento de templates        :2026-09-15, 21d
    section Fase 4 · Padronização
    Guia de adoção                  :2026-10-01, 21d
    Integração ao processo oficial  :2026-10-15, 21d
```

---

### Fase 1 — Piloto

**Objetivo:** Validar o pipeline com um time pequeno e controlado em um sprint real.

**Duração estimada:** 5–6 semanas

**Atividades:**
1. Selecionar 1 time de 3–5 desenvolvedores + 1 PO
2. Escolher 1 repositório ativo como ambiente de piloto
3. Configurar GitHub Copilot nas IDEs dos participantes
4. Definir acesso ao ChatGPT / Copilot Agent
5. Executar 1 sprint completo utilizando os prompts e templates das Seções 3 e 5
6. Registrar métricas baseline (AS-IS) na primeira semana

**Riscos:**
| Risco | Mitigação |
|---|---|
| Resistência cultural ao uso de IA | Workshop de conscientização antes do piloto |
| Outputs de IA com baixa qualidade no início | Revisão obrigatória por desenvolvedor sênior |
| Ferramentas não disponíveis (licenças) | Garantir licenças de Copilot antes do início |

**Critérios de Sucesso:**
- ≥ 80% das stories do sprint com critérios de aceitação gerados via IA
- Pelo menos 1 PR com descrição gerada via template de IA
- Time consegue operar os prompts sem auxílio externo ao final do sprint

---

### Fase 2 — Validação

**Objetivo:** Medir os resultados do piloto, coletar feedback qualitativo e quantitativo, e ajustar o processo.

**Duração estimada:** 4 semanas

**Atividades:**
1. Coletar métricas TO-BE do sprint piloto (lead time, cobertura, tempo de revisão)
2. Aplicar survey de satisfação com o time (DevEx)
3. Realizar retrospectiva focada no uso do pipeline de IA
4. Refinar prompts e templates com base no feedback coletado
5. Documentar lições aprendidas e antipadrões identificados
6. Produzir relatório comparativo AS-IS vs. TO-BE para apresentação à liderança

**Riscos:**
| Risco | Mitigação |
|---|---|
| Métricas insuficientes por sprint muito curto | Coletar dados de ao menos 2 sprints antes de concluir |
| Viés de confirmação na coleta | Usar dados quantitativos como evidência primária |

**Critérios de Sucesso:**
- Lead time reduzido em ≥ 15% em relação ao baseline
- Score de satisfação ≥ 3,5 / 5,0
- Relatório aprovado pela liderança para expansão

---

### Fase 3 — Expansão

**Objetivo:** Estender o pipeline para outros times e repositórios, refinando com base na diversidade de contextos.

**Duração estimada:** 6–8 semanas

**Atividades:**
1. Apresentar resultados do piloto para os demais times
2. Adaptar templates para diferentes stacks tecnológicas do portfólio
3. Criar canal dedicado (Slack/Teams) para compartilhamento de prompts e dicas
4. Executar sessões de pair programming com IA para novos membros
5. Identificar Champions de IA em cada time (multiplicadores internos)
6. Monitorar métricas de forma contínua no dashboard

**Riscos:**
| Risco | Mitigação |
|---|---|
| Variação de qualidade entre times | Revisões periódicas de outputs por Tech Leads |
| Sobrecarga dos Champions | Limitar responsabilidade e distribuir carga |
| Ferramentas não se adequam a stacks específicas | Identificar limitações early e documentar workarounds |

**Critérios de Sucesso:**
- ≥ 3 times utilizando o pipeline de forma autônoma
- Biblioteca de prompts com ≥ 20 prompts catalogados e avaliados
- Lead time médio do portfólio reduzido em ≥ 25%

---

### Fase 4 — Padronização

**Objetivo:** Institucionalizar o pipeline como parte do processo oficial de desenvolvimento da empresa.

**Duração estimada:** 4–6 semanas

**Atividades:**
1. Publicar **Guia de Adoção** (Este documento + exemplos práticos por stack)
2. Integrar templates ao repositório central de boas práticas do time
3. Incluir o pipeline no onboarding de novos desenvolvedores
4. Configurar GitHub Actions para sugerir uso dos prompts automaticamente ao abrir PR
5. Realizar review anual do pipeline para incorporar evoluções das ferramentas de IA
6. Definir processo de governança para atualização de prompts e templates

**Riscos:**
| Risco | Mitigação |
|---|---|
| Processos se tornarem burocracia | Manter templates leves e opcionais onde possível |
| Ferramentas de IA evoluem e invalidam prompts | Revisão semestral obrigatória do catálogo |
| Dependência excessiva da IA | Reforçar nas diretrizes que IA é assistente, não substituto |

**Critérios de Sucesso:**
- 100% dos novos desenvolvedores passam pelo onboarding do pipeline
- Guia de adoção publicado e acessível a toda a engenharia
- Processo de revisão periódica formalizado no calendário do time
- Todos os KPIs da Seção 4 monitorados e reportados mensalmente

---

## Considerações Finais

Este documento define a arquitetura, o fluxo operacional e o plano de adoção de um **Pipeline de Desenvolvimento Assistido por IA** orientado à produtividade, qualidade e rastreabilidade.

Os princípios fundamentais que devem guiar a implementação são:

1. **IA como copiloto, não piloto automático.** Todo output de IA deve ser revisado por um humano antes de ser incorporado ao produto.
2. **Melhoria contínua dos prompts.** Prompts são código — devem ser versionados, revisados e melhorados iterativamente.
3. **Métricas como bússola.** Decisões sobre o pipeline devem ser orientadas por dados, não percepções.
4. **Adoção gradual.** Forçar adoção total antes da validação gera resistência e resultados ruins.
5. **Documentação como artefato de primeira classe.** A IA só consegue gerar código de qualidade quando o contexto é bem documentado — o que por si só já melhora a engenharia.

---

*Documento gerado em: junho de 2026*
*Próxima revisão prevista: dezembro de 2026*
