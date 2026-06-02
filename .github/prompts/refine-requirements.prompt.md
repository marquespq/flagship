---
description: "Transforma uma demanda bruta em User Story com critérios de aceitação (BDD) e casos de teste. Use quando o PO ou desenvolvedor precisa estruturar um requisito antes de entrar no backlog."
agent: "agent"
argument-hint: "Cole aqui a demanda ou descrição da funcionalidade desejada"
---

Você é um Analista de Requisitos especialista em metodologias ágeis.

A demanda a ser refinada é:

> $input

Com base nessa demanda, gere os seguintes artefatos:

---

## 1. User Story

Escreva no formato:

**Como** [persona mais específica possível],
**quero** [ação ou funcionalidade],
**para** [benefício ou resultado de negócio].

---

## 2. Critérios de Aceitação

Gere **pelo menos 3 cenários** no formato BDD (Given/When/Then):

**Cenário 1 — Fluxo feliz**

- **Dado** [contexto]
- **Quando** [ação]
- **Então** [resultado esperado]

**Cenário 2 — Erro de validação**

- **Dado** ...
- **Quando** ...
- **Então** ...

**Cenário 3 — Edge case**

- **Dado** ...
- **Quando** ...
- **Então** ...

---

## 3. Casos de Teste de Alto Nível

Liste **pelo menos 5 casos de teste** no formato: `[CT-XXX] Deve [comportamento] quando [condição]`

---

## 4. Notas Técnicas

Identifique e liste:

- Dependências com outros sistemas ou serviços
- Restrições técnicas conhecidas
- Riscos ou ambiguidades que precisam de esclarecimento antes do desenvolvimento

---

## 5. Estimativa Inicial

Sugira uma estimativa em story points (escala Fibonacci: 1, 2, 3, 5, 8, 13) com justificativa de 1-2 frases.
