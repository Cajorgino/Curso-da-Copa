# Prompt — Feature 06: Treino Poisson

Implemente a **Feature 06 — Treino Poisson** do IAPredict.

## Leia antes

- `.llm/feature_06.md`
- Seção Treino Poisson em `.llm/prd.md`

## Tarefa

Criar/ajustar `src/treino.py` e `src/poisson.py`:

1. Dois GLM Poisson (statsmodels): gols casa e visitante.
2. 6 atributos: `elo_casa, elo_visitante, dif_elo, neutro, peso_torneio, peso_recencia`.
3. `var_weights = peso_torneio * peso_recencia`; excluir amistosos.
4. Split temporal: treino `< 2024`, teste `>= 2024`.
5. Salvar `models/modelo_poisson_*.pkl`, `colunas_atributos.pkl` e tabela `metricas_validacao`.

## Verificação

Confirmar arquivos `.pkl` e métricas no holdout (~60% acurácia vs ~47% baseline mandante).

Execute `python src/treino.py`.
