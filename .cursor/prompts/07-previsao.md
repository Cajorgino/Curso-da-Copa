# Prompt — Feature 07: Previsão

Implemente a **Feature 07 — Previsão** do IAPredict.

## Leia antes

- `.llm/feature_07.md`

## Tarefa

Criar/ajustar `src/previsao.py`:

1. `prever_jogo()` usando modelos `.pkl` e ELO de `silver_elo_atual`.
2. Para Copa: `peso_torneio=3`, `peso_recencia=1.0`.
3. Reutilizar `poisson.probabilidades_resultado` para V/E/D.
4. Gravar `previsoes` (72 jogos Copa) e `experimentos_mae` (configs de meia-vida).

## Verificação

```sql
SELECT COUNT(*) FROM previsoes;
SELECT config, mae FROM experimentos_mae;
```

Execute `python src/previsao.py`.
