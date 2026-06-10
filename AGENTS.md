# IAPredict — Guia para o Cursor Agent

Pipeline de ML para previsão probabilística da Copa do Mundo 2026. Construído com **Prompt-Driven Development no Cursor**: cada etapa tem um prompt em `.cursor/prompts/` e uma spec detalhada em `.llm/feature_NN.md`.

## O que é este projeto

Estima gols esperados (Poisson), converte em probabilidades e simula o torneio 1000× (Monte Carlo). O resultado compete contra palpites humanos num bolão.

Arquitetura **medallion** (`bronze → silver → gold`), materializada como tabelas no Supabase/PostgreSQL.

## Pipeline (ordem obrigatória)

| # | Etapa | Script | Saída |
|---|-------|--------|-------|
| 01 | Bronze | `src/bronze.py` | `bronze_jogos` |
| 02 | Silver | `src/silver.py` | `silver_jogos`, `silver_copa2026` |
| 03 | Pesos | `src/pesos.py` | `silver_ponderado` |
| 04 | ELO | `src/elo.py` | `silver_elo_pre_jogo`, `silver_elo_atual` |
| 05 | Gold | `src/gold.py` | `gold_atributos` |
| 06 | Treino | `src/treino.py` | `models/*.pkl`, `metricas_validacao` |
| 07 | Previsão | `src/previsao.py` | `previsoes`, `experimentos_mae` |
| 08 | Monte Carlo | `src/monte_carlo.py` | `gold_probabilidades_copa` |
| 09 | Dashboard | `app.py` | app Streamlit (3 páginas) |

## Como trabalhar no Cursor

1. Leia `.llm/prd.md` para parâmetros canônicos e dicionário de dados.
2. Use o prompt da etapa: `.cursor/prompts/NN-*.md` (ou peça "implemente a feature NN").
3. Para etapas **04 (ELO)** e **08 (Monte Carlo)**: apresente o plano antes de codar.
4. Implemente em `src/<modulo>.py` seguindo as convenções abaixo.
5. Execute `python src/<modulo>.py` e rode a **Verificação (SQL)** da spec.
6. Só avance para a próxima etapa quando a verificação passar.

Skill do projeto: `.cursor/skills/iapredict-pipeline/SKILL.md`.

## Regras inegociáveis

- **Anti-leakage:** os 72 jogos da Copa 2026 (`gols_casa IS NULL`) ficam em `silver_copa2026` e **nunca** entram no treino.
- **Janela temporal:** histórico em `silver_jogos` só com `data >= 2006-01-01`.
- **Idioma:** colunas e tabelas em português; valores de `torneio` e nomes de seleção ficam em inglês (como no CSV).
- **Banco:** gravar via `DATABASE_URL` + `COPY` (não MCP para carga em massa).
- **Parâmetros canônicos:** reproduzir exatamente os valores em `.llm/prd.md` (ELO, pesos, Poisson, Monte Carlo).

## Convenções de código

- Um módulo por etapa em `src/`, executável como `python src/<x>.py`.
- Imports flat: `from db import get_engine` (não pacote).
- `src/db.py`: `get_engine()` (SQLAlchemy) e `get_raw_connection()` (psycopg2 para COPY).
- Escrita idempotente: `DROP TABLE IF EXISTS` + `CREATE` + `COPY ... FROM STDIN`.
- Cada script imprime relatório/inventário ao final.
- `app.py` faz `sys.path.insert(0, "src")` para imports.

## Ambiente

```bash
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env   # preencher DATABASE_URL
```

Variáveis: `DATABASE_URL` (pooler Supabase porta 6543), `CSV_PATH` (default `data/results.csv`).

## Dados

- `data/results.csv` — ~49.450 jogos internacionais (1872→2026).
- `data/grupos_copa2026.csv` — grupos A–L (referência fixa).
- `data/calendario_copa2026.csv` — mata-mata M73–M104 (slots simbólicos).

## Skills Supabase (referência)

Em `.agents/skills/`: `supabase` e `supabase-postgres-best-practices` — consultar ao modelar schema e queries.
