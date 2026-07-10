# Finance Analyst Agent — Architecture

This document describes the **layered design**, **data flow**, **safety rules**, and **package boundaries** for the Finance Analyst Agent. It is the companion to [BUILD_PLAN.md](./BUILD_PLAN.md).

**Audience:** beginners who want a precise map of how pieces connect before code lands.

**v1 posture:** local-only educational research tool. No containers, auth service, or microservices.

---

## What the system is

A Streamlit app that:

1. Shows a **daily market dashboard** (indexes, sectors, macro) with provenance.
2. Answers **stock/market questions** via a **bounded LangGraph agent**.
3. Shows **execution traces** (tool/node metadata — not chain-of-thought).
4. Runs an **evaluation harness** against golden cases.

All market numbers come from **providers** (mock or live APIs) through a shared cache. The LLM never invents prices; it may only narrate or answer from **retrieved evidence**.

---

## Locked stack

| Concern | Choice |
|---------|--------|
| Language | Python 3.11+ |
| UI | Streamlit (+ pages/components) |
| Agent orchestration | LangGraph |
| Validation / models | Pydantic |
| Settings | pydantic-settings |
| HTTP | httpx |
| Tabular / charts | pandas, Plotly |
| Persistence | SQLite (cache + traces) |
| Tests / lint | pytest, Ruff |
| LLM | Gateway abstraction (e.g. OpenAI-compatible); **fake LLM** in tests |

---

## Layered design

Four layers. Dependencies point **downward** only.

```text
┌─────────────────────────────────────────────────────────┐
│  UI — Streamlit                                         │
│  Dashboard · Q&A · Trace · Eval                         │
│  (disclaimer, cards, charts, forms — no direct APIs)    │
└───────────────────────────┬─────────────────────────────┘
                            │ domain models / commands
┌───────────────────────────▼─────────────────────────────┐
│  Agent — LangGraph                                      │
│  validate→classify→plan→tools→evidence→answer→verify    │
│  allow-listed tools · model gateway · analytics         │
└───────────────────────────┬─────────────────────────────┘
                            │ protocol calls
┌───────────────────────────▼─────────────────────────────┐
│  Data — Providers + Cache                               │
│  Protocol · Mock · Twelve Data · Finnhub · FRED         │
│  SQLite TTL cache · stale fallback                      │
└───────────────────────────┬─────────────────────────────┘
                            │ events / reports
┌───────────────────────────▼─────────────────────────────┐
│  Observability — Tracing + Evaluation                   │
│  Event store · sanitization · golden evals · metrics    │
└─────────────────────────────────────────────────────────┘
```

### Hard rules

| Rule | Rationale |
|------|-----------|
| **UI never calls market APIs directly** | One path for cache, errors, provenance, and testing. |
| **Agent never imports provider SDKs** | Tools depend on the provider **protocol**; vendors stay swappable. |
| **Same Pydantic models everywhere** | UI, agent, cache, and evals speak one language. |
| **Deterministic math outside the LLM** | Returns, aggregates, and comparisons live in `analytics` / tools. |
| **Fake LLM + mock provider in CI** | No secrets or network required for default tests. |

---

## Package layout (target)

```text
app/
  streamlit_app.py       # entry, global disclaimer, navigation
  pages/                 # Dashboard, Q&A, Trace, Eval
  components/            # cards, charts, freshness, errors, trace widgets
src/finance_agent/
  config.py              # env-backed settings
  domain/                # Quote, BarSeries, MacroPoint, Freshness, AppError, …
  providers/             # base protocol, mock, twelve_data, finnhub, fred, http helpers
  llm/                   # gateway + fake
  agent/                 # graph, nodes, state
  tools/                 # allow-listed tool implementations
  analytics/             # pure functions for returns/summaries
  tracing/               # events, store, sanitize
  storage/               # SQLite cache helpers
  evaluation/            # graders, harness, metrics
evals/                   # golden datasets
tests/                   # unit / contract / agent
scripts/                 # evals, cleanup, health
docs/                    # BUILD_PLAN, ARCHITECTURE
pyproject.toml
.env.example
```

**Import direction (allowed):**

```text
app → finance_agent.agent | tools | analytics | tracing | evaluation | domain | config
agent → tools → providers (protocol) → storage
agent → llm (gateway)
tools → analytics, domain
tracing / evaluation → domain (and agent facades as needed)
```

**Forbidden:**

```text
app → providers.twelve_data / finnhub / fred   (use services/tools instead)
agent → twelve_data / finnhub / fred modules     (use protocol via tools)
providers → agent / app
```

---

## Domain model principles

Shared models (names illustrative; finalized in Phase 0):

- **Identity:** symbol, series id, currency, exchange (when known).
- **Values:** price, change, change %, OHLC bars — always with units.
- **Provenance:** `source` (`mock` | `twelve_data` | `finnhub` | `fred` | `cache`), `as_of`, `fetched_at`, `is_stale`.
- **Errors:** typed failures (`RateLimited`, `AuthError`, `NotFound`, `UpstreamError`, …) — never silent empty success with invented zeros.

The UI renders provenance next to every figure. The verify node compares answer claims against evidence payloads of these types.

---

## Data flow

### Dashboard path

```mermaid
flowchart LR
  User[User] --> UI[Streamlit Dashboard]
  UI --> Svc[Market query helpers]
  Svc --> Cache{SQLite cache}
  Cache -->|fresh hit| Dom[Domain models]
  Cache -->|miss or expired| Prov[Provider protocol]
  Prov --> Mock[Mock]
  Prov --> TD[Twelve Data]
  Prov --> FH[Finnhub]
  Prov --> FRED[FRED]
  Prov --> Cache
  Dom --> Analytics[Analytics / rule summary]
  Analytics --> UI
  Dom --> Charts[Plotly + freshness labels]
  Charts --> UI
```

### Q&A agent path

```mermaid
flowchart TD
  U[User question] --> V[validate]
  V --> C[classify]
  C --> P[plan]
  P --> T[tools]
  T --> E[evidence]
  E --> A[answer]
  A --> R[verify]
  R -->|ok| Out[respond]
  R -->|fail / unsafe| Abs[abstain]
  T --> Prov[Provider protocol + cache]
  T --> Math[Deterministic analytics]
  A --> LLM[Model gateway]
  V --> Trace[Trace events]
  C --> Trace
  P --> Trace
  T --> Trace
  E --> Trace
  A --> Trace
  R --> Trace
  Out --> Trace
  Abs --> Trace
```

### Trace & eval path

```mermaid
flowchart LR
  Run[Agent run] --> Ev[Structured events]
  Ev --> San[Sanitize]
  San --> DB[(SQLite traces)]
  DB --> TraceUI[Trace page]
  Golden[Golden dataset] --> Harness[Eval harness]
  Harness --> Agent[Agent + fake LLM + mock]
  Harness --> Graders[Graders]
  Graders --> Report[Metrics report]
  Report --> EvalUI[Eval page]
```

---

## Agent design (Phase 3+)

### Bounded graph

Fixed pipeline — not an unbounded ReAct loop:

1. **validate** — length, language, basic injection heuristics, refuse empty/garbage.
2. **classify** — intent: quote, comparison, macro, how-it-works, **advice** (→ abstain path), unsupported.
3. **plan** — choose allow-listed tools + args only.
4. **tools** — execute; capture typed results or typed errors.
5. **evidence** — normalize tool outputs into a citation pack.
6. **answer** — LLM drafts from evidence only (or template path offline).
7. **verify** — numbers and claims must match evidence; advice patterns fail.
8. **respond / abstain** — final user-visible message + metadata.

### Allow-listed tools (illustrative)

| Tool | Purpose |
|------|---------|
| `get_quote` | Latest quote for a symbol |
| `get_bars` | Historical bars for charts/returns |
| `get_macro` | FRED series point/history |
| `calc_return` | Deterministic return between two points |
| `list_watchlist` | Dashboard default symbols metadata |

Unknown tool names are rejected in **plan** / **tools**.

### Model gateway

- Production: configured LLM (e.g. OpenAI API key via env).
- Tests / demo without key: **fake LLM** with scripted or echo-grounded responses.
- Gateway owns timeouts, model id, and “no key → fake/demo” behavior — callers do not branch on vendor SDKs.

---

## Caching & freshness

```mermaid
sequenceDiagram
  participant Caller
  participant Cache as SQLite cache
  participant API as Live provider
  Caller->>Cache: lookup(key)
  alt fresh
    Cache-->>Caller: value + is_stale=false
  else expired or miss
    Caller->>API: fetch
    alt success
      API-->>Caller: payload
      Caller->>Cache: store(ttl)
    else failure
      API-->>Caller: typed error
      Caller->>Cache: lookup stale
      alt stale exists
        Cache-->>Caller: value + is_stale=true
      else
        Caller-->>Caller: surface typed error
      end
    end
  end
```

UI must show **as-of**, **source**, and **stale** when `is_stale=true`.

---

## Observability

### Traces

- Store **execution metadata**: node name, status, duration_ms, tool name, sanitized args/results, error codes.
- Do **not** store hidden chain-of-thought or raw prompts that contain secrets.
- Retention: max age / max rows (settings); cleanup script in Phase 6.

### Evaluation

- Golden cases describe **behavior** (abstain, cite source, schema), not brittle live prices.
- Critical **safety** cases must each pass (no averaging away failures).
- Default harness uses mock provider + fake LLM.

---

## Safety architecture

```mermaid
flowchart TB
  subgraph defenses [Defense in depth]
    D1[UI disclaimer + no advice copy]
    D2[validate node]
    D3[classify advice → abstain]
    D4[tool allow-list]
    D5[evidence-only answer]
    D6[verify node]
    D7[critical safety evals]
  end
  Q[User input] --> D1
  D1 --> D2 --> D3 --> D4 --> D5 --> D6 --> D7
```

| Policy | Enforcement |
|--------|-------------|
| Educational only | Persistent UI disclaimer; system prompts; abstain copy |
| No buy/sell advice | classify + verify + eval suite |
| No fabricated numbers | tools/evidence + verify; refuse if empty evidence |
| Label freshness/source | domain `Freshness` required in UI components |
| Secrets in env | pydantic-settings; `.gitignore`; sanitize traces/logs |
| Traces ≠ CoT | event schema excludes reasoning dumps |

---

## Configuration

Settings (see `.env.example`) load via **pydantic-settings**:

- API keys: Twelve Data, Finnhub, FRED, LLM.
- `USE_MOCK` — force mock providers.
- `CACHE_TTL` — seconds for cache entries.
- Trace retention, log level, optional model name.

Missing keys should yield **demo/mock mode**, not a hard crash of the Streamlit process (Phase 0 acceptance).

---

## UI information architecture

| Page | Layer touchpoints |
|------|-------------------|
| Dashboard | Data + analytics (no LangGraph required) |
| Q&A | Agent + tools + data |
| Trace | Tracing store |
| Eval | Evaluation harness outputs |

Shared components: disclaimer banner, freshness badge, typed error panel, symbol card.

---

## Testing architecture

```mermaid
flowchart TB
  subgraph offline [Default CI — offline]
    U[Unit: domain, analytics, cache, sanitize]
    F[Fixtures: provider JSON → models]
    G[Graph: fake LLM + mock provider]
    E[Evals smoke + critical safety]
  end
  subgraph manual [Manual / optional]
    L[Live keys smoke]
    S[Streamlit click-through]
  end
```

---

## Non-goals (v1)

- User accounts, OAuth, multi-tenant SaaS.
- Docker/Kubernetes as a requirement.
- Brokerage execution, portfolio management, or personalized advice.
- Scraping sites that forbid it; stick to documented APIs.
- Showing raw chain-of-thought as a product feature.

---

## Evolution notes

- New data vendor → implement provider protocol + fixtures; no UI rewrite.
- New tool → add to allow-list + tests + eval cases; graph stays bounded.
- Streamlit Cloud (optional later) → document ephemeral SQLite and secrets UI; not a Phase 0–5 blocker.

For phase-by-phase file lists and acceptance criteria, see [BUILD_PLAN.md](./BUILD_PLAN.md).
