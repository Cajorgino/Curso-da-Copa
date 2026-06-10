# Prompt — Feature 03: Pesos

Implemente a **Feature 03 — Pesos** do IAPredict.

## Leia antes

- `.llm/feature_03.md`
- Seção `peso_torneio` e `peso_recencia` em `.llm/prd.md`

## Tarefa

Criar/ajustar `src/pesos.py`:

1. Ler `silver_jogos`.
2. Calcular `peso_torneio` (1/2/3) pela classificação canônica de torneios.
3. Calcular `peso_recencia = 0.5 ** (idade_anos / 5)` com `DATA_REF = 2026-06-11`.
4. Gravar `silver_ponderado` com `peso_amostra = peso_torneio * peso_recencia`.

## Verificação

```sql
SELECT peso_torneio, COUNT(*) FROM silver_ponderado GROUP BY peso_torneio;
SELECT MIN(peso_recencia), MAX(peso_recencia) FROM silver_ponderado;
```

Execute `python src/pesos.py`.
