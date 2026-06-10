# Prompt — Feature 02: Silver

Implemente a **Feature 02 — Silver** do IAPredict.

## Leia antes

- `.llm/feature_02.md`
- Regra anti-leakage em `.llm/prd.md`

## Tarefa

Criar/ajustar `src/silver.py`:

1. Ler `bronze_jogos`; padronizar nomes (`strip` + dicionário vazio inicial).
2. Remover duplicatas exatas; criar `eh_amistoso = (torneio == 'Friendly')`.
3. **Split:** `gols_casa IS NULL` → `silver_copa2026` (72 jogos); resto com `data >= 2006` → `silver_jogos`.
4. Gravar ambas (DROP+CREATE+COPY).

## Critérios de aceite

- `silver_jogos`: sem Copa 2026, sem gols nulos, min data >= 2006.
- `silver_copa2026`: exatamente 72 linhas.

## Verificação

```sql
SELECT COUNT(*) FROM silver_copa2026;
SELECT COUNT(*) FROM silver_jogos WHERE gols_casa IS NULL;
SELECT MIN(data) FROM silver_jogos;
```

Execute `python src/silver.py` e confirme no banco.
