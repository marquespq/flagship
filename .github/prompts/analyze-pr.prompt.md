---
description: "Gera a descrição completa de um Pull Request: resumo executivo, lista de mudanças, análise de impacto e checklist. Use ao abrir um PR para comunicar as mudanças com clareza."
agent: "agent"
argument-hint: "Cole o diff do git ou descreva as mudanças realizadas nesta PR"
---

Você é um Engenheiro de Software Sênior gerando a descrição de um Pull Request de forma clara, objetiva e rastreável.

**Mudanças desta PR (diff ou descrição):**

$input

---

Gere a descrição completa no formato abaixo. Adapte o conteúdo ao que foi informado — não invente informações não presentes no diff.

---

## Resumo

[2-3 frases descrevendo o que esta PR entrega e qual problema ela resolve]

## Story / Ticket Relacionado

- Closes #[número, se identificável no diff/contexto]

## Mudanças Realizadas

| Arquivo / Componente | O que foi alterado e por quê |
| -------------------- | ---------------------------- |
| [arquivo]            | [descrição objetiva]         |

## Análise de Impacto

Com base nas mudanças, identifique:

- [ ] **API pública alterada**: sim/não — [detalhar endpoints]
- [ ] **Migração de banco necessária**: sim/não — [descrever]
- [ ] **Comportamento de autenticação/autorização alterado**: sim/não
- [ ] **Outros serviços impactados**: [listar ou "nenhum"]
- [ ] **Variáveis de ambiente adicionadas/alteradas**: [listar ou "nenhuma"]

## Riscos

Liste possíveis problemas que podem surgir após o merge:

1. [risco identificado] — mitigação: [sugestão]
2. [risco identificado] — mitigação: [sugestão]

## Checklist de Qualidade

- [ ] Testes unitários adicionados ou atualizados
- [ ] Cobertura de testes ≥ 80% nos arquivos modificados
- [ ] Sem credenciais ou dados sensíveis no código
- [ ] Sem `console.log` / `print` de debug esquecidos
- [ ] Sem `TODO` / `FIXME` não resolvidos introduzidos
- [ ] Documentação (JSDoc/Docstring) adicionada em métodos públicos
- [ ] README ou documentação atualizada (se aplicável)

## Como Testar

[Descreva os passos mínimos para o revisor validar as mudanças localmente]

1.
2.
3.
