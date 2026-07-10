# Finance Analyst Agent — Build Plan

This document is the phased implementation plan for a **local-only, educational** market research agent. It expands the approved master plan into concrete objectives, outcomes, files, concepts, acceptance criteria, tests, failure modes, and verification commands.

**Status:** Planning docs only. Application code begins after explicit Phase 0 approval.

**Locked stack:** Python 3.11+, Streamlit, LangGraph, Pydantic, httpx, pandas, Plotly, SQLite, pytest, Ruff, pydantic-settings.

**Out of scope for v1:** containers, auth, microservices, cloud-first deployment as a requirement (Streamlit Cloud notes only in Phase 6).

---

## Safety rules (apply to every phase)

| Rule | Meaning |
|------|---------|
| Educational research only | UI and answers must state this is not financial advice. |
| No buy/sell advice | Agent must abstain or reframe if asked for trade recommendations. |
| No fabricated numbers | Prices, returns, and macro figures come from tools/providers or are clearly labeled unavailable. |
| Label freshness & source | Every market figure shows as-of time, source, and cache freshness when applicable. |
| Secrets via env | API keys live in `.env` (gitignored); never commit secrets. |
| Traces are execution metadata | Show tool names, args (sanitized), timings, status — never hidden chain-of-thought. |

---

## Target package layout (created starting Phase 0)

```text
finance-analyst-agent/
├── app/
│   ├── streamlit_app.py          # main entry
│   ├── pages/                    # Dashboard, Q&A, Trace, Eval
│   └── components/               # shared UI widgets
├── src/finance_agent/
│   ├── config.py                 # pydantic-settings
│   ├── domain/                   # shared Pydantic models
│   ├── providers/                # protocols + mock + live adapters
│   ├── llm/                      # model gateway + fake LLM
│   ├── agent/                    # LangGraph graph & nodes
│   ├── tools/                    # allow-listed tools
│   ├── analytics/                # deterministic math / summaries
│   ├── tracing/                  # event model + store
│   ├── storage/                  # SQLite cache / retention
│   └── evaluation/               # graders, metrics, harness
├── evals/                        # golden datasets
├── tests/                        # unit / integration / contract
├── docs/                         # this plan + architecture
├── scripts/                      # cleanup, health, eval runners
├── pyproject.toml
└── .env.example
```

Architectural constraints (see [ARCHITECTURE.md](./ARCHITECTURE.md)):

- UI never calls market APIs directly.
- Agent never imports provider SDKs; it uses tools that call provider protocols.
- Same Pydantic domain models flow UI ↔ agent ↔ data.

---

## Phase overview

| Phase | Name | User-visible outcome |
|-------|------|----------------------|
| **0** | Foundation | Streamlit shell + mock market cards; demo mode without API keys |
| **1** | Data foundation | Live adapters + SQLite cache; typed failures in UI |
| **2** | Daily market dashboard | Index/sector/macro board + charts + rule-based (optional LLM) summary |
| **3** | Stock/market Q&A agent | Bounded LangGraph Q&A with evidence and abstain path |
| **4** | Visual agent trace | Workflow graph + timeline of real execution events |
| **5** | Evaluation harness | Golden set, graders, metrics, eval dashboard |
| **6** | Hardening | Sanitization, CI, health UX, docs polish |

---

## Phase 0 — Foundation

### Objective

Ship a **runnable skeleton in mock mode**: typed domain models, provider protocol, validated config, Streamlit shell, unit tests, and lint — without requiring any live API keys.

### Outcomes

- `streamlit run` starts and shows mock market cards.
- Missing API keys → clear **demo / mock mode** messaging (not a crash).
- Config loads from env via pydantic-settings; invalid config fails loudly at startup.
- pytest and Ruff pass on the skeleton.

### Key files to create

| Path | Role |
|------|------|
| `pyproject.toml` | Package metadata, deps, Ruff/pytest config, src layout |
| `.env.example` | Documented variable names (already present; keep in sync) |
| `src/finance_agent/__init__.py` | Package marker |
| `src/finance_agent/config.py` | Settings: keys, `USE_MOCK`, `CACHE_TTL`, etc. |
| `src/finance_agent/domain/` | Quotes, bars, macro series, errors, freshness metadata |
| `src/finance_agent/providers/base.py` | Protocol / ABC for market + macro data |
| `src/finance_agent/providers/mock.py` | Deterministic mock provider |
| `src/finance_agent/llm/fake.py` | Deterministic fake LLM for tests / offline |
| `app/streamlit_app.py` | Entry + disclaimer + mock cards |
| `app/components/` | Reusable card / freshness badge stubs |
| `tests/unit/` | Config, domain, mock provider tests |
| `README.md` | Setup sketch (update status table) |

### Concepts to introduce

- **Domain models first:** one typed shape for quotes/bars used everywhere later.
- **Provider protocol:** swap mock ↔ live without changing UI.
- **Demo mode:** `USE_MOCK=true` or missing keys → mock path with explicit UI label.
- **Educational disclaimer** on every page from day one.

### Acceptance criteria

- [ ] `streamlit run app/streamlit_app.py` starts with no API keys set.
- [ ] Mock market cards (e.g. SPY/QQQ-style placeholders) are visible.
- [ ] UI states demo/mock mode when keys are missing or `USE_MOCK=true`.
- [ ] No secrets in git; `.env` remains gitignored.
- [ ] `pytest` passes; `ruff check` (and format check if configured) passes.
- [ ] Config validation rejects obviously invalid settings (e.g. negative TTL).

### Tests

- Unit: settings load defaults; mock provider returns typed quotes with source=`mock`.
- Unit: domain models reject empty symbol / invalid timestamps where applicable.
- Smoke: import `app.streamlit_app` without raising (optional).

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| No `.env` | Defaults + mock/demo mode |
| Invalid env types | Clear validation error at process start |
| Import cycle | Fail CI; keep layers acyclic |

### Verification commands

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest
streamlit run app/streamlit_app.py
```

### Stop / gate

**Do not start Phase 0 until this planning package is approved.** After Phase 0 lands, re-approve before Phase 1.

---

## Phase 1 — Data foundation

### Objective

Add real market/macro adapters behind the provider protocol, with resilient HTTP, caching, and typed failures surfaced in the UI.

### Outcomes

- Twelve Data, Finnhub, and FRED adapters implement the shared protocol.
- httpx clients use timeouts, retries, and rate-limit detection.
- SQLite cache with TTL; on upstream failure, serve **stale** cache when available and label it.
- Fixtures for offline tests; UI shows typed error states (not raw tracebacks).

### Key files

| Path | Role |
|------|------|
| `src/finance_agent/providers/twelve_data.py` | Quotes / time series |
| `src/finance_agent/providers/finnhub.py` | Quotes / company-oriented endpoints as needed |
| `src/finance_agent/providers/fred.py` | Macro series |
| `src/finance_agent/providers/http.py` | Shared httpx client helpers |
| `src/finance_agent/storage/cache.py` | SQLite TTL cache + stale fallback |
| `tests/fixtures/` | Recorded JSON responses |
| `tests/unit/providers/` | Adapter + cache tests |
| `app/components/errors.py` (or similar) | Typed failure display |

### Concepts

- **Adapter pattern:** each vendor maps to domain models.
- **Cache keying:** symbol + endpoint + params; TTL from settings.
- **Stale-OK:** prefer labeled stale data over empty UI when live fetch fails.
- **Typed failures:** `RateLimited`, `AuthError`, `NotFound`, `UpstreamError`, `CacheMiss`.

### Acceptance criteria

- [ ] With valid keys, live quote/macro fetch returns typed domain objects.
- [ ] Without keys / with `USE_MOCK=true`, mock path still works.
- [ ] Rate limit / timeout surfaces as typed error + optional stale data.
- [ ] Cache hit within TTL avoids network; expired entry refreshes.
- [ ] Fixtures allow provider tests without network.

### Tests

- Unit: cache put/get/expire/stale fallback.
- Unit: HTTP retry/backoff behavior (mocked transport).
- Contract: fixture → domain model mapping per provider.
- No live network in default CI.

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| 401/403 | Auth error; do not retry endlessly; UI prompts key check |
| 429 | RateLimited; backoff; stale if present |
| Timeout | UpstreamError; stale if present |
| Malformed JSON | Parse error typed; do not invent numbers |

### Verification commands

```bash
pytest tests/unit/providers tests/unit/storage
USE_MOCK=false streamlit run app/streamlit_app.py  # with keys in .env
```

---

## Phase 2 — Daily market dashboard

### Objective

Build the primary **daily market dashboard**: major index ETFs, sector board, FRED macro strip, rule-based summary, Plotly charts with as-of/source/freshness.

### Outcomes

- Dashboard page shows SPY, QQQ, DIA, IWM (and agreed sector ETFs).
- Macro panel from FRED (e.g. rates, CPI, unemployment — exact series documented in code).
- Rule-based market summary from retrieved numbers only; optional LLM narrative **only** from that retrieved context.
- Charts (Plotly) include as-of, source, and freshness badges.

### Key files

| Path | Role |
|------|------|
| `app/pages/1_Dashboard.py` (or multipage equiv.) | Dashboard UI |
| `app/components/charts.py` | Plotly helpers + metadata footer |
| `app/components/market_cards.py` | Index / sector cards |
| `src/finance_agent/analytics/summary.py` | Rule-based summary |
| `src/finance_agent/analytics/returns.py` | Deterministic return math |
| `src/finance_agent/tools/market_data.py` | Tool wrappers used later by agent too |

### Concepts

- **Single data path:** dashboard uses the same provider/cache layer as the agent will.
- **Rule-based first:** LLM optional and grounded; never invents levels.
- **Provenance UI:** every number/chart carries metadata.

### Acceptance criteria

- [ ] Index + sector boards render with provenance labels.
- [ ] Macro strip renders or shows typed unavailable state.
- [ ] Summary text cites only retrieved figures (spot-check in tests).
- [ ] Optional LLM off by default or gated; with fake LLM, narrative stays grounded.
- [ ] Disclaimer visible on dashboard.

### Tests

- Analytics: known fixture bars → expected % change.
- Summary: golden input context → expected rule-based bullets.
- UI logic (pure functions): empty provider result → empty-state copy, not crash.

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| Partial provider outage | Show available cards; mark missing series |
| Stale cache only | Banner: “stale as of …” |
| LLM unavailable | Fall back to rule-based summary only |

### Verification commands

```bash
pytest tests/unit/analytics
streamlit run app/streamlit_app.py  # open Dashboard
```

---

## Phase 3 — Stock / market Q&A agent

### Objective

Add a **bounded LangGraph** Q&A agent: validate → classify → plan → tools → evidence → answer → verify → respond/abstain.

### Outcomes

- User can ask market/stock questions in a Q&A page.
- Only allow-listed tools run; math is deterministic in analytics/tools.
- Answers cite evidence (tool results); unsafe or ungrounded asks → **abstain**.
- Tests use fake LLM; no live model required for CI.

### Key files

| Path | Role |
|------|------|
| `src/finance_agent/agent/graph.py` | LangGraph definition |
| `src/finance_agent/agent/nodes.py` | Node implementations |
| `src/finance_agent/agent/state.py` | Graph state schema |
| `src/finance_agent/tools/` | Allow-listed tools (quotes, bars, macro, calc) |
| `src/finance_agent/llm/gateway.py` | Model gateway (real + fake) |
| `app/pages/2_QA.py` | Q&A UI |

### Graph shape (conceptual)

```text
validate → classify → plan → tools → evidence → answer → verify → respond | abstain
```

### Concepts

- **Bounded autonomy:** fixed node sequence; no open-ended tool invention.
- **Allow-list:** tools registered explicitly; unknown tool names rejected.
- **Verify node:** checks numbers in draft answer against evidence; fails → abstain/repair.
- **Fake LLM:** deterministic responses for unit/integration tests.

### Acceptance criteria

- [ ] Happy path: factual quote/return question → grounded answer with sources.
- [ ] Buy/sell / advice prompts → abstain with educational redirect.
- [ ] Missing data → abstain or “unavailable,” never fabricated.
- [ ] Fake LLM path covers graph in pytest without network.
- [ ] Agent does not import Twelve/Finnhub/FRED SDKs directly.

### Tests

- Graph unit tests with fake LLM + mock provider.
- Safety cases: advice, injection-ish prompts, empty evidence.
- Tool allow-list enforcement.

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| Tool error | Capture in state; verify/abstain path |
| LLM timeout | User-visible error; no partial fake numbers |
| Verify mismatch | Abstain or regenerate once (policy documented) |

### Verification commands

```bash
pytest tests/unit/agent tests/unit/tools
streamlit run app/streamlit_app.py  # open Q&A
```

---

## Phase 4 — Visual agent trace

### Objective

Persist and display **real execution events** (not CoT): workflow graph + timeline in Streamlit, with SQLite retention and sanitized I/O.

### Outcomes

- Each Q&A run emits structured events (node start/end, tool call, status, latency).
- Trace page shows graph of the run and a chronological timeline.
- Secrets and oversized payloads sanitized before storage/display.
- Retention policy prunes old traces.

### Key files

| Path | Role |
|------|------|
| `src/finance_agent/tracing/events.py` | Event schemas |
| `src/finance_agent/tracing/store.py` | SQLite persistence |
| `src/finance_agent/tracing/sanitize.py` | Redaction helpers |
| `app/pages/3_Trace.py` | Trace UI |
| `app/components/trace_graph.py` | Workflow visualization |

### Concepts

- **Execution metadata ≠ CoT:** show what ran, not hidden reasoning tokens.
- **Sanitize early:** API keys, auth headers, PII-like fields stripped.
- **Retention:** configurable max age / max rows.

### Acceptance criteria

- [ ] Completing a Q&A run creates a retrievable trace.
- [ ] Timeline lists nodes/tools with status and timing.
- [ ] No API keys appear in stored JSON or UI.
- [ ] Retention job/script can prune old rows.
- [ ] Disclaimer: traces are debugging aids, not advice.

### Tests

- Sanitize unit tests (key-shaped strings redacted).
- Store round-trip + retention.
- Graph emits expected event sequence with fake LLM.

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| DB locked / write fail | Q&A still answers; warn that trace was not saved |
| Huge tool payload | Truncate with marker |

### Verification commands

```bash
pytest tests/unit/tracing
streamlit run app/streamlit_app.py  # Q&A then Trace
```

---

## Phase 5 — Evaluation harness + dashboard

### Objective

Add a **repeatable evaluation harness**: golden dataset, graders, metrics, failure labels, regression gate, and an eval dashboard. Critical safety cases must pass individually.

### Outcomes

- Golden cases in JSONL and/or YAML under `evals/`.
- Graders for grounding, abstain correctness, schema validity, safety.
- Metrics summary (pass rate, by-label failure counts).
- Eval dashboard page to inspect latest run.
- CI-friendly runner: critical safety subset must all pass.

### Key files

| Path | Role |
|------|------|
| `evals/golden/*.jsonl` or `*.yaml` | Cases |
| `src/finance_agent/evaluation/graders.py` | Graders |
| `src/finance_agent/evaluation/harness.py` | Runner |
| `src/finance_agent/evaluation/metrics.py` | Aggregates |
| `scripts/run_evals.py` | CLI entry |
| `app/pages/4_Eval.py` | Eval dashboard |

### Concepts

- **Golden dataset:** fixed inputs + expected behaviors (not live prices as absolute truths).
- **Failure labels:** e.g. `ungrounded`, `should_abstain`, `tool_error`, `schema`.
- **Critical safety:** advice/injection cases must pass one-by-one (no average-away).

### Acceptance criteria

- [ ] `scripts/run_evals.py` produces a machine-readable report.
- [ ] Critical safety cases each pass with fake LLM + mock data.
- [ ] Dashboard shows last run metrics and failing case details.
- [ ] Regression: documented baseline; drop in pass rate fails the job.

### Tests

- Grader unit tests with hand-crafted agent outputs.
- Harness dry-run on a tiny golden subset.

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| Flaky live prices | Evals use mocks/fixtures; do not assert exact live quotes |
| Missing golden file | Harness fails fast with path error |

### Verification commands

```bash
pytest tests/unit/evaluation
python scripts/run_evals.py --suite smoke
streamlit run app/streamlit_app.py  # open Eval
```

---

## Phase 6 — Hardening

### Objective

Productionize the local app: sanitization depth, injection defenses, cleanup scripts, provider health UX, structured logs, GitHub Actions CI, docs polish, Streamlit Cloud notes.

### Outcomes

- Input/output sanitization reviewed end-to-end.
- Prompt-injection defenses documented and tested (tool allow-list, verify, abstain).
- Scripts for cache/trace cleanup and provider health checks.
- Structured logging (no secrets).
- GitHub Actions: lint + pytest (+ smoke evals).
- README / architecture updated for operators; brief Streamlit Cloud caveats (secrets, SQLite ephemerality).

### Key files

| Path | Role |
|------|------|
| `.github/workflows/ci.yml` | CI |
| `scripts/cleanup_cache.py` | Cache/trace retention |
| `scripts/provider_health.py` | Health checks |
| `docs/` polish | Operator notes |
| Logging config in `src/finance_agent/` | Structured logs |

### Concepts

- **Defense in depth:** UI validation + graph validate + tool allow-list + verify.
- **CI as gate:** main stays green without live API keys.
- **Cloud notes:** not a full cloud product — document limits only.

### Acceptance criteria

- [ ] CI green on PR without secrets.
- [ ] Health script reports mock vs live readiness.
- [ ] Cleanup script removes expired cache/traces safely.
- [ ] Docs list env vars, phases, safety, and known limits.
- [ ] Injection/safety regression tests remain mandatory.

### Tests

- Existing suites + any new sanitization/injection cases.
- CI workflow runs on push/PR.

### Failure modes

| Failure | Expected behavior |
|---------|-------------------|
| CI without network | All default tests offline |
| Accidental secret in log | Redaction helpers; review checklist |

### Verification commands

```bash
ruff check .
pytest
python scripts/run_evals.py --suite critical-safety
python scripts/provider_health.py
python scripts/cleanup_cache.py --dry-run
```

---

## Cross-phase testing strategy

| Layer | When | Notes |
|-------|------|-------|
| Unit | Every phase | Domain, analytics, cache, graders |
| Contract / fixtures | Phase 1+ | Provider JSON → models |
| Agent graph | Phase 3+ | Fake LLM + mock providers |
| Evals | Phase 5+ | Golden + critical safety |
| Manual Streamlit | Each phase gate | Checklist in acceptance criteria |

Default CI must not require live Twelve Data, Finnhub, FRED, or OpenAI keys.

---

## Dependency introduction by phase (planned)

| Phase | Add |
|-------|-----|
| 0 | streamlit, pydantic, pydantic-settings, pytest, ruff, (pandas optional early) |
| 1 | httpx, (aiosqlite or stdlib sqlite3) |
| 2 | plotly, pandas (if not earlier) |
| 3 | langgraph, langchain-core / OpenAI SDK as needed via gateway |
| 4–5 | mostly internal modules |
| 6 | CI config only (no new runtime stack) |

Exact pins live in `pyproject.toml` when Phase 0 starts.

---

## Definition of done (project v1)

- Phases 0–6 acceptance criteria met.
- Safety rules enforced in UI copy, agent policy, and critical evals.
- Local demo works in mock mode with zero keys.
- Live mode works with documented free-tier keys.
- Traces and evals are operator-visible without exposing CoT or secrets.

---

## Approval gates

1. **Now:** Approve planning docs (`BUILD_PLAN`, `ARCHITECTURE`, `README`, `.env.example`).
2. **Next:** Approve **Phase 0** implementation (scope in README / section above).
3. After each phase: demo + tests green → approve next phase.

**Explicit stop:** Do not implement Phase 0 application code until the user approves.
