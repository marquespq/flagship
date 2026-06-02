---
description: "Gera uma Especificação Técnica completa a partir de uma User Story aprovada. Use antes de começar a codar para alinhar arquitetura, contrato de API e estrutura de banco."
agent: "agent"
argument-hint: "Cole a User Story aprovada e informe a stack tecnológica"
---

Você é um Arquiteto de Software Sênior. Gere uma especificação técnica detalhada com base na User Story e contexto abaixo.

**User Story:**
$input

---

Use o template a seguir como saída. Preencha todas as seções — se alguma não se aplicar, escreva "N/A" com justificativa.

---

## Especificação Técnica

**Feature:** [nome da feature]
**Data:** [data atual]
**Story relacionada:** [título/ID da story]

---

### 1. Contexto e Problema

Descreva o problema de negócio que esta feature resolve e por que a abordagem escolhida foi preferida em relação às alternativas.

### 2. Arquitetura da Solução

Gere um diagrama Mermaid dos componentes envolvidos (camadas, serviços, banco, integrações externas).

```mermaid
flowchart LR
  ...
```

### 3. Contrato de API

Para cada endpoint, descreva:

#### `[MÉTODO] /caminho`

**Request Body:**

```json
{
  "campo": "tipo — descrição"
}
```

**Response 200:**

```json
{
  "campo": "tipo — descrição"
}
```

**Erros:**
| Código HTTP | Mensagem | Quando ocorre |
|---|---|---|
| 400 | | |
| 401 | | |
| 404 | | |

### 4. Estrutura de Banco de Dados

```sql
-- DDL das tabelas criadas ou alteradas
CREATE TABLE ...;
```

### 5. Decisões Arquiteturais

| Decisão | Alternativas Consideradas | Justificativa |
| ------- | ------------------------- | ------------- |
|         |                           |               |

### 6. Riscos e Dependências

| Risco | Probabilidade (A/M/B) | Mitigação |
| ----- | --------------------- | --------- |
|       |                       |           |

### 7. Critérios de Pronto (Definition of Done)

Liste os critérios técnicos que determinam que esta feature está concluída:

- [ ] Testes unitários com cobertura ≥ 80%
- [ ] Documentação de API atualizada
- [ ] Code review aprovado
- [ ] Deploy em ambiente de staging validado
