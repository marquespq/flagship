# Pipeline de Desenvolvimento Assistido por IA — Diretrizes do Projeto

Este repositório adota um **pipeline de desenvolvimento assistido por IA**. Siga as diretrizes abaixo em todas as interações com GitHub Copilot.

## Fluxo de Desenvolvimento

O ciclo de desenvolvimento segue 5 etapas com participação ativa da IA:

1. **Requisitos** → use o prompt `/refine-requirements` para transformar demandas em User Stories
2. **Especificação Técnica** → use o prompt `/generate-tech-spec` antes de começar a codar
3. **Desenvolvimento** → use Copilot inline; prefira TDD (gere testes antes da implementação)
4. **Revisão** → use o prompt `/review-code` antes de abrir o PR
5. **Pull Request** → use o prompt `/analyze-pr` para gerar a descrição do PR

## Convenções de Código

- Sempre adicione JSDoc/Docstring em métodos públicos
- Testes unitários obrigatórios para toda lógica de negócio
- Cobertura mínima de 80% por arquivo modificado
- Sem credenciais, tokens ou segredos no código

## Ao Gerar Código

- Pergunte sobre o padrão arquitetural antes de implementar (Clean Architecture, MVC, Hexagonal, etc.)
- Gere testes unitários junto com a implementação — não separadamente
- Prefira código legível a código "inteligente"
- Trate todos os casos de erro explicitamente

## Ao Revisar Código

Classifique sempre os problemas em três categorias:

- **BLOQUEANTE**: bugs, vulnerabilidades de segurança, violações arquiteturais
- **RECOMENDADO**: melhoria de qualidade, edge cases, performance
- **SUGESTÃO**: refatoração, padrões mais modernos

## Referências

- Especificação do pipeline: [SOLUTION.md](../SOLUTION.md)
- Templates disponíveis: `templates/`
- Prompts reutilizáveis: `.github/prompts/`
