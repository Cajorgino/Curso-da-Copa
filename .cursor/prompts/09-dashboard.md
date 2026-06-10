# Prompt — Feature 09: Dashboard Streamlit

Implemente a **Feature 09 — Dashboard** do IAPredict.

## Leia antes

- `.llm/feature_09.md`

## Tarefa

Criar/ajustar `app.py`, `src/bandeiras.py` e `simular_torneio_detalhado` em `src/monte_carlo.py`:

### 3 páginas

1. **Probabilidades** — top 12 de `gold_probabilidades_copa`; Altair ordenado por `%`.
2. **Simulação ao vivo** — torneio completo a cada clique (sem cache).
3. **Explorador** — dois times + neutro → xG e prob V/E/D.

### Requisitos

- Bandeiras (`com_bandeira`) em toda exibição de seleção.
- `DATABASE_URL` via `.env` ou `st.secrets`.
- Cache: engine/modelos (`cache_resource`); probabilidades (`cache_data`).

## Verificação

```bash
streamlit run app.py
```

Navegue as 3 páginas e confirme que página 1 bate com o SQL top 12.
