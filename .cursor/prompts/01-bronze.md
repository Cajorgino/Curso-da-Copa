# Prompt — Feature 01: Bronze

Implemente a **Feature 01 — Bronze** do IAPredict.

## Leia antes

- `.llm/prd.md` (dicionário de colunas, convenções COPY)
- `.llm/feature_01.md` (spec completa)

## Tarefa

Criar/ajustar `src/bronze.py` e infraestrutura compartilhada se faltar:

1. `src/db.py` com `get_engine()` e `get_raw_connection()` lendo `DATABASE_URL`.
2. Ler `data/results.csv` (env `CSV_PATH`, default `data/results.csv`).
3. Renomear colunas para português; `gols_*` → Int64 nullable; `neutro` → bool.
4. Gravar `bronze_jogos` (DROP+CREATE+COPY).
5. Imprimir inventário (linhas, tipos, % nulos).

## Critérios de aceite

- ~49.450 linhas; colunas em português; 72 jogos Copa com gols nulos.

## Verificação

```sql
SELECT COUNT(*) FROM bronze_jogos;
SELECT COUNT(*) FROM bronze_jogos WHERE gols_casa IS NULL;
```

Execute `python src/bronze.py` e confirme a verificação no banco.
