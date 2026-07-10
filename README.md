# Finance Analyst Agent

Educational **market-intelligence** app: free financial-data APIs, a Streamlit daily market dashboard, stock/market Q&A, visual agent tool-call traces, and an evaluation dashboard.

> **Disclaimer:** This project is for learning and research only. It does **not** provide personalized investment advice, execute trades, predict guaranteed returns, or tell you to buy or sell securities.

## Status

| Phase | Name | Status |
|-------|------|--------|
| Planning | Docs (`BUILD_PLAN`, `ARCHITECTURE`, README, `.env.example`) | Done |
| 0 | Foundation (mock mode shell) | Not started |
| 1 | Data foundation (Twelve Data / Finnhub / FRED) | Not started |
| 2 | Daily market dashboard | Not started |
| 3 | Stock/market Q&A agent (LangGraph) | Not started |
| 4 | Visual agent trace | Not started |
| 5 | Evaluation harness + dashboard | Not started |
| 6 | Hardening and portfolio polish | Not started |

Implementation proceeds **one phase at a time** after explicit approval. See [docs/BUILD_PLAN.md](docs/BUILD_PLAN.md).

## Stack

- Python 3.11+
- Streamlit, LangGraph, Pydantic / pydantic-settings
- httpx, pandas, Plotly
- SQLite (cache, traces, eval runs)
- pytest, Ruff

## Documentation

- [Build plan (Phases 0–6)](docs/BUILD_PLAN.md)
- [Architecture](docs/ARCHITECTURE.md)

## Setup (after Phase 0)

Commands will be confirmed when Phase 0 lands. Expected shape:

```bash
cd finance-analyst-agent
python3.11 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env   # add keys locally; never commit .env
pytest -q
streamlit run app/streamlit_app.py
```

Without API keys the app is intended to run in **demo/mock mode**.

## Environment variables

See [`.env.example`](.env.example) for names only:

- `TWELVE_DATA_API_KEY`
- `FINNHUB_API_KEY`
- `FRED_API_KEY`
- `OPENAI_API_KEY`

## License

MIT — see [LICENSE](LICENSE).
