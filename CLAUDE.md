# CLAUDE.md

> **Este projeto usa Cursor.** O guia principal está em [AGENTS.md](AGENTS.md).

Para compatibilidade com ferramentas que leem `CLAUDE.md`, o resumo abaixo aponta para a estrutura Cursor.

## Cursor (recomendado)

- **Guia do agent:** [AGENTS.md](AGENTS.md)
- **Regras:** `.cursor/rules/` (core, pipeline, dashboard)
- **Prompts por etapa:** `.cursor/prompts/01-bronze.md` … `09-dashboard.md`
- **Skill:** `.cursor/skills/iapredict-pipeline/SKILL.md`
- **Specs detalhadas:** `.llm/prd.md` + `.llm/feature_NN.md`

## Fluxo

Para cada feature: ler prompt → implementar em `src/` → rodar script → Verificação (SQL) → próxima etapa.

Features **04 (ELO)** e **08 (Monte Carlo)**: plano antes do código.

## Regras inegociáveis

Ver `.cursor/rules/iapredict-core.mdc` e `.llm/prd.md` (anti-leakage, parâmetros canônicos, idioma português nas colunas).
