# Prompt — Feature 08: Monte Carlo

Implemente a **Feature 08 — Monte Carlo** do IAPredict.

## IMPORTANTE

Apresente o **plano de implementação** antes de gerar código. Aguarde confirmação.

## Leia antes

- `.llm/feature_08.md`
- Seções Copa 2026 e Monte Carlo em `.llm/prd.md`
- `data/grupos_copa2026.csv` e `data/calendario_copa2026.csv`

## Tarefa

Criar/ajustar `src/monte_carlo.py`:

1. Simular N=1000 torneios (seed=42): grupos → 8 melhores terceiros → mata-mata.
2. Fontes: `silver_copa2026`, grupos CSV, calendário CSV, `prever_jogo`.
3. Desempate grupo: pontos → saldo → gols pró → sorteio.
4. Mata-mata neutro; empate → 50/50.
5. Gravar `gold_probabilidades_copa` com prob por fase + `prob_campea`.

## Verificação

```sql
SELECT selecao, ROUND(prob_campea::numeric, 4) FROM gold_probabilidades_copa ORDER BY prob_campea DESC LIMIT 12;
```

Execute `python src/monte_carlo.py`.
