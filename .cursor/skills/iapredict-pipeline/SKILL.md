---
name: iapredict-pipeline
description: Implementa e executa o pipeline medallion IAPredict (bronze→Monte Carlo→Streamlit). Use ao trabalhar em src/*.py, rodar etapas do pipeline, validar tabelas no Supabase, ou quando o usuário mencionar features 01–09, anti-leakage, ELO, Poisson ou Monte Carlo da Copa 2026.
---

# IAPredict Pipeline

## Antes de codar

1. Ler `.llm/prd.md` (parâmetros canônicos e dicionário).
2. Ler `.llm/feature_NN.md` da etapa atual.
3. Etapas **04** e **08**: apresentar plano e aguardar confirmação.

## Workflow por etapa

```
- [ ] Ler spec + prompt (.cursor/prompts/NN-*.md)
- [ ] Implementar/ajustar src/<modulo>.py
- [ ] Rodar: python src/<modulo>.py
- [ ] Executar Verificação (SQL) da spec no banco
- [ ] Só então avançar para NN+1
```

## Ordem e comandos

| # | Comando | Verificação |
|---|---------|-------------|
| 01 | `python src/bronze.py` | ~49450 linhas; 72 gols nulos |
| 02 | `python src/silver.py` | 72 copa; silver >= 2006 |
| 03 | `python src/pesos.py` | pesos 1/2/3 + recência |
| 04 | `python src/elo.py` | ELO pré-jogo sequencial |
| 05 | `python src/gold.py` | gold_atributos join |
| 06 | `python src/treino.py` | .pkl + metricas_validacao |
| 07 | `python src/previsao.py` | previsoes + experimentos |
| 08 | `python src/monte_carlo.py` | gold_probabilidades_copa |
| 09 | `streamlit run app.py` | 3 páginas OK |

## Copa 2026 — três fontes

1. Jogos de grupo (72): `silver_copa2026`
2. Rótulos A–L: `data/grupos_copa2026.csv`
3. Mata-mata M73–M104: `data/calendario_copa2026.csv`

## Referências

- Specs completas: `.llm/feature_01.md` … `feature_09.md`
- Prompts Cursor: `.cursor/prompts/01-bronze.md` … `09-dashboard.md`
- Postgres: `.agents/skills/supabase-postgres-best-practices/SKILL.md`
