# Prompt — Feature 04: ELO

Implemente a **Feature 04 — ELO** do IAPredict.

## IMPORTANTE

Apresente o **plano de implementação** antes de gerar código. Aguarde confirmação.

## Leia antes

- `.llm/feature_04.md`
- Fórmulas ELO em `.llm/prd.md`

## Tarefa

Criar/ajustar `src/elo.py`:

1. Processar `silver_ponderado` em ordem `(data, id)`.
2. Todos os times começam em 1500; HFA=100 se não neutro; K=20/40/60 por `peso_torneio`.
3. Gravar ELO **pré-jogo** em `silver_elo_pre_jogo` e snapshot final em `silver_elo_atual`.

## Verificação

```sql
SELECT COUNT(*) FROM silver_elo_pre_jogo;
SELECT selecao, elo FROM silver_elo_atual ORDER BY elo DESC LIMIT 10;
```

Execute `python src/elo.py`.
