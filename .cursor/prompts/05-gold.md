# Prompt — Feature 05: Gold

Implemente a **Feature 05 — Atributos Gold** do IAPredict.

## Leia antes

- `.llm/feature_05.md`

## Tarefa

Criar/ajustar `src/gold.py`:

1. Join `silver_ponderado` + `silver_elo_pre_jogo` → `gold_atributos`.
2. Colunas: dados do jogo + `elo_casa`, `elo_visitante`, `dif_elo`, pesos, `eh_amistoso`.
3. Apenas histórico (`silver_jogos` via ponderado) — sem Copa 2026.

## Verificação

```sql
SELECT COUNT(*) FROM gold_atributos;
SELECT MIN(data), MAX(data) FROM gold_atributos;
```

Execute `python src/gold.py`.
