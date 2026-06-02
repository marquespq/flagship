## Resumo

<!--
  Descreva em 2-3 frases o que esta PR entrega e por quê.
  Exemplo: "Implementa o endpoint POST /users para criação de usuários com validação de e-mail único.
  Necessário para a US-42 do sprint atual."
-->

## Story / Ticket Relacionado

- Closes #<!-- número da issue -->

## Tipo de Mudança

- [ ] Nova funcionalidade (non-breaking change)
- [ ] Correção de bug (non-breaking change)
- [ ] Breaking change (altera comportamento existente)
- [ ] Refatoração (sem mudança de comportamento)
- [ ] Documentação

## Mudanças Realizadas

<!--
  Liste as mudanças por arquivo ou componente.
  Exemplo:
  - **src/users/users.service.ts**: Adicionado método `create()` com validação de e-mail
  - **src/users/users.controller.ts**: Novo endpoint POST /users
  - **src/users/users.spec.ts**: Testes unitários para o serviço de usuários
-->

| Arquivo / Componente | O que foi alterado |
| -------------------- | ------------------ |
|                      |                    |

## Análise de Impacto

- [ ] Altera contrato de API pública (requer atualização de documentação)
- [ ] Requer migração de banco de dados (incluir script em `migrations/`)
- [ ] Altera lógica de autenticação ou autorização
- [ ] Impacta outros serviços (listar abaixo)
- [ ] Altera variáveis de ambiente (atualizar `.env.example`)

**Serviços impactados:** <!-- listar ou "nenhum" -->

## Como Testar

<!--
  Descreva como o revisor pode validar esta PR localmente.
  Exemplo:
  1. `npm install && npm run migrate`
  2. POST /users com body `{ "email": "test@example.com", "name": "Test" }`
  3. Esperar resposta 201 com o usuário criado
-->

1.
2.
3.

## Checklist

- [ ] Código segue os padrões do projeto (ESLint/Prettier/checkstyle)
- [ ] Testes unitários adicionados ou atualizados
- [ ] Cobertura de testes ≥ 80% nos arquivos modificados
- [ ] Nenhum segredo, token ou credencial no código
- [ ] Nenhum `console.log` / `print` de debug esquecido
- [ ] Nenhum `TODO` / `FIXME` não resolvido introduzido
- [ ] Documentação (JSDoc/Docstring) adicionada em métodos públicos
- [ ] `README` ou documentação atualizada (se aplicável)
- [ ] Revisão de segurança realizada (OWASP Top 10 checado)

## Screenshots / Evidências

<!-- Se aplicável, adicione screenshots, logs ou outputs relevantes -->

---

> **Dica:** Use o prompt `/analyze-pr` do GitHub Copilot para gerar automaticamente o resumo, lista de mudanças e análise de impacto desta PR.
