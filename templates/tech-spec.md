# Especificação Técnica

> **Instrução:** Preencha este template antes de iniciar o desenvolvimento de uma feature.
> Dica: use o prompt `/generate-tech-spec` no GitHub Copilot para preencher automaticamente a partir da User Story aprovada.

---

## Identificação

| Campo                 | Valor                              |
| --------------------- | ---------------------------------- |
| **Feature**           | [Nome da feature]                  |
| **Autor**             | [nome]                             |
| **Revisores**         | [nomes dos revisores técnicos]     |
| **Data**              | [DD/MM/AAAA]                       |
| **Status**            | [Rascunho / Em revisão / Aprovada] |
| **Story relacionada** | [US-XXX — link]                    |

---

## 1. Contexto e Problema

Descreva:

- O problema de negócio que esta feature resolve
- Por que esta solução foi escolhida em relação às alternativas
- Qual o impacto esperado para o usuário final

---

## 2. Arquitetura da Solução

### 2.1 Diagrama de Componentes

```mermaid
flowchart LR
  Client["Cliente\n(Browser / App)"]
  API["API Layer"]
  Service["Business\nService"]
  Repo["Repository"]
  DB[("Banco de Dados")]

  Client -- "HTTP Request" --> API
  API --> Service
  Service --> Repo
  Repo --> DB
```

### 2.2 Descrição dos Componentes

| Componente | Responsabilidade | Tecnologia |
| ---------- | ---------------- | ---------- |
|            |                  |            |

---

## 3. Contrato de API

### `[MÉTODO] /caminho/do/endpoint`

**Descrição:** [o que este endpoint faz]

**Headers obrigatórios:**

```
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**

```json
{
  "campo": "string — descrição do campo",
  "campo_obrigatorio": "number — descrição (obrigatório)"
}
```

**Response 200 — Sucesso:**

```json
{
  "id": "uuid",
  "campo": "valor"
}
```

**Respostas de Erro:**

| Código HTTP | Código de Negócio | Mensagem | Quando ocorre                             |
| ----------- | ----------------- | -------- | ----------------------------------------- |
| 400         | VALIDATION_ERROR  |          | Campo inválido ou ausente                 |
| 401         | UNAUTHORIZED      |          | Token ausente ou expirado                 |
| 404         | NOT_FOUND         |          | Recurso não encontrado                    |
| 409         | CONFLICT          |          | Conflito de dados (ex.: e-mail duplicado) |
| 500         | INTERNAL_ERROR    |          | Erro inesperado no servidor               |

---

## 4. Estrutura de Banco de Dados

### 4.1 Novas Tabelas / Coleções

```sql
CREATE TABLE nome_tabela (
  id          UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
  campo       VARCHAR(255)  NOT NULL,
  campo_opt   TEXT,
  created_at  TIMESTAMP     NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP     NOT NULL DEFAULT NOW()
);

-- Índices
CREATE INDEX idx_nome_tabela_campo ON nome_tabela(campo);
```

### 4.2 Alterações em Tabelas Existentes

```sql
ALTER TABLE tabela_existente
  ADD COLUMN novo_campo VARCHAR(100);
```

### 4.3 Dados de Seed (se aplicável)

```sql
INSERT INTO nome_tabela (campo) VALUES ('valor_inicial');
```

---

## 5. Decisões Arquiteturais

| Decisão                  | Alternativas Consideradas | Justificativa                                     |
| ------------------------ | ------------------------- | ------------------------------------------------- |
| [Ex.: usar UUID como PK] | [Auto-increment inteiro]  | [Facilita distribuição e evita enumeração de IDs] |

---

## 6. Riscos e Dependências

| Risco                | Probabilidade        | Impacto              | Mitigação           |
| -------------------- | -------------------- | -------------------- | ------------------- |
| [descrição do risco] | Alta / Média / Baixa | Alto / Médio / Baixo | [ação de mitigação] |

**Dependências externas:**

- [ ] [Serviço / API / equipe] — status: [disponível / em desenvolvimento / bloqueado]

---

## 7. Plano de Testes

| Tipo de Teste | Ferramenta                | Cobertura Esperada |
| ------------- | ------------------------- | ------------------ |
| Unitário      | [Jest / JUnit / PyTest]   | ≥ 80% das linhas   |
| Integração    | [Supertest / RestAssured] | Todos os endpoints |
| E2E           | [Playwright / Cypress]    | Fluxo principal    |

---

## 8. Definition of Done (DoD)

- [ ] Todos os testes passando (unitários + integração)
- [ ] Cobertura de testes ≥ 80% nos arquivos modificados
- [ ] Code review aprovado por ≥ 1 revisor
- [ ] Documentação de API atualizada (Swagger / OpenAPI)
- [ ] Deploy realizado em ambiente de staging
- [ ] Validado pelo PO em staging
- [ ] Sem issues bloqueantes no SonarQube / análise estática

---

## Histórico de Revisões

| Versão | Data         | Autor  | Alteração      |
| ------ | ------------ | ------ | -------------- |
| 1.0    | [DD/MM/AAAA] | [nome] | Versão inicial |
