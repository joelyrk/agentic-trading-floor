# Agentic Trading Floor

A multi-agent paper-trading application built with the OpenAI Agents SDK and Model Context Protocol (MCP). Four strategy agents share research, request market data, operate paper accounts, and expose their activity through a FastAPI backend and Vite frontend.

This is an educational simulation. It does not place real orders and is not financial advice.

## Product tour

### Auditable live-agent overview

![Credentialed Massive EOD overview showing portfolio controls, live agent results, and portfolio history](media/screenshots/overview.jpg)

![Live service health, evidence-backed recommendations, and observed run telemetry](media/screenshots/overview-audit.jpg)

### Point-in-time replay lab

![Replay lab showing the sealed-outcome boundary](media/screenshots/replay-lab.jpg)

### Published experiment comparison

![Experiment registry disclosing deterministic offline proxy limitations](media/screenshots/experiments.jpg)

## Architecture

Models research and propose; deterministic code owns policy, accounting,
persistence, and paper execution. See [ARCHITECTURE.md](ARCHITECTURE.md) for the
detailed runtime, data-contract, and operating-mode documentation.

```mermaid
flowchart LR
    UI[Vite decision console] -->|same-origin /api| API[FastAPI]
    API --> DB[(SQLite audit store)]
    API --> REPLAY[Point-in-time replay evaluator]
    SCHED[Scheduler] --> TRADERS[Four strategy agents]
    TRADERS --> RESEARCH[Research agent]
    TRADERS --> MARKET[Typed market MCP]
    RESEARCH --> SEARCH[Project-owned bounded Tavily MCP]
    TRADERS --> PROPOSALS[Structured proposals]
    PROPOSALS --> RISK[Deterministic risk engine]
    RISK -->|approved only| EXEC[Atomic paper execution]
    RISK -->|approved or rejected| DB
    EXEC --> DB
    MARKET -->|Massive EOD or explicit simulator| DB
```

- `backend/`: agents, MCP servers, paper accounts, market data, tracing, and API
- `frontend/`: Vite/TypeScript dashboard
- `evals/`: immutable replay fixtures, deterministic baselines, metrics, and reports
- `backend/migrations.py`: transactional SQLite schema history
- `SECURITY.md`: threat model, access controls, backup/restore, and retention
- `build-plan.md`: priority-ordered roadmap and acceptance gates

All agents use the project-owned typed market MCP server. Behind it, the configured provider is either Massive's previous-close endpoint (`end_of_day`) or the deterministic simulator (`simulated`). The application never probes progressively more privileged Massive endpoints and never silently changes to synthetic prices.

Trader agents cannot mutate accounts. They return validated `TradingDecision` output containing a research brief and zero or more proposals. Deterministic services fetch and persist the exact observation, reduce an oversized request to the largest policy-compliant whole-share quantity when at least one share is permitted, evaluate every risk rule, and only execute a persisted approval. The immutable proposal retains the requested quantity while the risk decision and paper order record the approved quantity. Paper execution uses stable IDs and a single SQLite transaction for cash, holdings, the transaction record, its observation, the order, result, and audit log.

Research is a versioned, point-in-time contract rather than free-form analysis. Each material recommendation cites a structured claim; each claim links to canonicalized source records containing publisher, title, publication/retrieval times, a bounded supporting excerpt and SHA-256 hash, confidence, stance, and caveats. Future publications, broken citations, duplicate URLs/content, conflicting dates, and disallowed domains are rejected before a proposal can reach risk review. Only concise evidence and rationale are stored—private chain-of-thought is neither requested nor exposed.

The live research path uses a project-owned Tavily adapter that requests at most five basic news results, disables raw page content and generated answers, caps snippets and total response bytes, and constructs source metadata in deterministic code. Research synthesis and trader recommendations use smaller model-owned schemas; malformed or policy-invalid research stops that agent before trade analysis.

Runtime dependencies are supervised under stable names. Each MCP subprocess must initialize and list its tools within a bounded startup check; requests use bounded timeout/retry with exponential backoff, and repeated failures open a persisted circuit. Subprocess stderr and stored errors are length-bounded and credential-redacted. Cycle records link model/prompt/market/run metadata to trace IDs and decision IDs, while sensitive trace input and output capture is disabled.

## Requirements

- Python 3.12
- `uv`
- Node.js 22+
- npm

## Safe demo in one command

The default container stack is seeded, simulated, read-only, and requires no
provider credentials:

```bash
docker compose up --build
```

Open `http://localhost:8080`. The API seeds four paper accounts, auditable
approved/rejected proposals, service telemetry, and the published offline
experiment once in its `demo-data` volume. Every mutating HTTP method is
rejected, the scheduler is not started, and the UI labels the mode. Stop with
`docker compose down`; add `-v` only when you deliberately want to discard the
demo database.

## Development setup

```bash
cp .env.example .env
uv sync
cd frontend
npm ci
```

The API and credential-free evaluator need no keys in simulated mode. The live
scheduler needs at least `OPENAI_API_KEY` and `TAVILY_API_KEY`. Market data is
configured explicitly:

```dotenv
# Simulated development
APP_MODE=standard
MARKET_DATA_MODE=simulated
MARKET_DATA_FALLBACK=fail_closed

# Or Massive's end-of-day previous close
MARKET_DATA_MODE=end_of_day
MASSIVE_API_KEY=...
MARKET_DATA_FALLBACK=fail_closed
```

`MARKET_DATA_FALLBACK` accepts `fail_closed`, `explicit_simulator`, or `last_known_good`. `fail_closed` is the default, including whenever Massive is configured. An explicit simulator fallback is returned with `source=simulator`, `mode=simulated`, and degraded health; it is never presented as Massive data. `last_known_good` is process-local and is re-evaluated against the freshness threshold before every use.

`MARKET_DATA_FRESHNESS_SECONDS` defaults to 300 seconds for simulated observations and four days for EOD observations so a Friday close remains usable over an ordinary weekend. `MARKET_DATA_CACHE_SECONDS` defaults to one hour for EOD observations and zero for simulated data; cache hits retain the original source and retrieval timestamp, and a new provider request is made after expiry. `MARKET_DATA_TIMEOUT_SECONDS` defaults to 10 seconds. Massive timeouts, HTTP 429 responses, and HTTP 5xx responses are retried twice by default with exponential backoff beginning at `MARKET_DATA_RETRY_BACKOFF_SECONDS=0.5`; authentication, entitlement, and other failures are not retried. `MARKET_DATA_MAX_RETRIES` controls the bounded retry count. This phase supports only `simulated` and `end_of_day`; requesting `delayed` or `real_time`, or requesting EOD without a key, fails startup with an actionable configuration error.

All four traders use one configurable model by default:

```dotenv
MODEL_NAME=gpt-5.4-mini
RESEARCH_MODEL_NAME=gpt-4.1-mini-2025-04-14
USE_MANY_MODELS=false
```

`MODEL_NAME` defaults to `gpt-5.4-mini` for trading decisions. Bounded, tool-free research synthesis uses the pinned non-reasoning `RESEARCH_MODEL_NAME`, which defaults to `gpt-4.1-mini-2025-04-14`; cycle telemetry and traces identify both models. `USE_MANY_MODELS=true` retains the fixed four-provider comparison roster for trading and ignores `MODEL_NAME`; the corresponding provider keys are then required. Research continues to require the configured research model's credentials.

Each research and trader stage gets one budget-accounted repair attempt when
the provider returns malformed structured output. Proposal generation receives
only material, cited evidence claim IDs. Invalid evidence references and missing
market observations are skipped per proposal so they cannot erase other valid
paper decisions; the skips remain visible as run warnings.

The Agents SDK exports traces with `OPENAI_API_KEY`. If the OpenAI account has
multiple projects, set `OPENAI_PROJECT_ID` (and, when needed,
`OPENAI_ORG_ID`) in `.env`, then select that same project on the Platform
Traces page. Trace metadata is intentionally string-valued to match the ingest
API contract; paper decision IDs remain in the local audit telemetry linked by
the trace ID.

Optional Pushover delivery requires both `PUSHOVER_USER` and `PUSHOVER_TOKEN`.
Only those two provider credentials are forwarded to the isolated notification
subprocess. Models never trigger notifications directly. After deterministic
policy review, decision outcomes and one run summary enter an idempotent SQLite
outbox and are delivered with bounded retries. A missing credential or rejected
Pushover request remains auditable as a failed outbox event and a degraded
notification service rather than a successful disabled delivery.

Risk policy is configured with these optional environment variables:

```dotenv
RISK_MAX_POSITION_PERCENTAGE=0.30
RISK_MAX_SYMBOL_CONCENTRATION=0.30
RISK_MAX_SECTOR_CONCENTRATION=0.50
RISK_MINIMUM_CASH_RESERVE=500
RISK_MAXIMUM_ORDER_NOTIONAL=2500
RISK_MAXIMUM_DAILY_TURNOVER=5000
RISK_MAXIMUM_DRAWDOWN=0.25
RISK_ALLOWED_UNIVERSE=AAPL,MSFT,NVDA
RISK_ALLOWED_MARKET_MODES=end_of_day,simulated
RISK_SECTOR_MAP={"AMZN":"consumer_discretionary","BRK.B":"financials","COIN":"financials","FUTU":"financials","GOOGL":"communication_services","INSW":"energy","META":"communication_services","NVDA":"technology","RDDT":"communication_services","RBLX":"communication_services","TLT":"fixed_income"}
RISK_HUMAN_APPROVAL_ENABLED=false
RISK_HUMAN_APPROVAL_NOTIONAL=2000
AUTOMATED_REPLAY=false
```

An empty allowed universe permits any syntactically valid ticker. The built-in strategies' symbols have deterministic default sector classifications; setting `RISK_SECTOR_MAP` replaces that map for a deployment. Sector classification never trusts the model, and unmapped symbols share the conservative `unclassified` bucket. Quantity-dependent order-notional, turnover, cash-reserve, position, symbol, and sector limits deterministically reduce oversized proposals; non-quantity failures such as stale data, a disallowed symbol, overselling, or the drawdown kill switch still reject the proposal. Human approval is off by default and is bypassed only when `AUTOMATED_REPLAY=true`; that replay setting does not bypass any deterministic risk rule.

Research source policy is optional and deterministic:

```dotenv
# Empty means all valid HTTP(S) domains are allowed.
RESEARCH_ALLOWED_DOMAINS=reuters.com,sec.gov
# Deny rules take precedence and include subdomains.
RESEARCH_DENIED_DOMAINS=example.invalid
```

The research schema is version `1.0`; live agent runs persist `researcher-v1` and `trader-v1` prompt versions with the research record. The decision cutoff is injected into both prompts. Source publication times must be at or before that cutoff, and source retrieval must precede proposal creation.

Runtime reliability and per-trader cycle budgets are configurable:

```dotenv
MCP_STARTUP_TIMEOUT_SECONDS=20
MCP_REQUEST_TIMEOUT_SECONDS=30
MCP_MAX_RETRIES=2
MCP_RETRY_BACKOFF_SECONDS=0.5
MCP_CIRCUIT_FAILURE_THRESHOLD=3
MCP_CIRCUIT_RESET_SECONDS=60

SCHEDULER_MODE=daily_utc
SCHEDULER_DAILY_TIME_UTC=22:30
AGENT_MAX_CONCURRENCY=1

CYCLE_MAX_TURNS=8
CYCLE_MAX_TOKENS=40000
CYCLE_MAX_WALL_SECONDS=180
CYCLE_MAX_SPEND_USD=5
MODEL_MAX_RETRIES=4
MODEL_INPUT_COST_PER_MILLION=0
MODEL_OUTPUT_COST_PER_MILLION=0
RESEARCH_MODEL_INPUT_COST_PER_MILLION=0
RESEARCH_MODEL_OUTPUT_COST_PER_MILLION=0
```

Research and trading token usage are priced separately before their costs are combined in cycle telemetry. If the research-specific rates are omitted, they inherit the trader rates to remain conservatively estimated rather than silently undercounted. Existing cycle rows are not recalculated because historical telemetry does not contain a per-stage token split.

The standard EOD profile runs once on UTC weekdays at `22:30` UTC (06:30 the
following day in Singapore), after the U.S. regular close in both daylight and
standard time. The four traders run sequentially by default so they do not
burst model requests together. Research briefs are capped at five sources and
eight claims, with short supporting excerpts. Eligible model failures use the
OpenAI client's bounded retry policy, including server `Retry-After` guidance
and exponential backoff with jitter. Set `SCHEDULER_MODE=interval` only for a
deliberate intraday provider configuration; `RUN_EVERY_N_MINUTES` then controls
the interval.

In standard mode the overview also exposes **Run EOD cycle** for an intentional
manual run. It requires browser confirmation and reserves the observed market
snapshot before launching the same sequential, budgeted orchestration used by
the scheduler. A shared SQLite lock rejects overlapping runs, idempotency keys
make request retries safe, and an already-consumed market timestamp is refused.
The durable run record includes its manual/scheduled trigger, requester class,
timestamps, data mode, market timestamp, outcome, and safe error summary. Demo
mode disables the control, and public API mode still requires write
authentication.

Failed or interrupted manual and scheduled runs can be retried from the overview
against their already-audited snapshot only when no cycle succeeded and no paper
proposal was produced. Every retry is stored as a new manual run linked to the
original through `retry_of`; successful or potentially decision-producing attempts
remain non-retryable.

`SHUTDOWN_GRACE_SECONDS` defaults to 30. SIGINT/SIGTERM stops new scheduler
cycles, gives the active cycle that bounded grace period, then cancels it and
persists an `interrupted` status. Startup also closes orphaned `running` cycle
records left by a prior process failure.

Token and request counts come from the model provider's usage response. Cost is estimated from the configured per-million-token rates because this project can route to several providers and models; rates default to zero instead of embedding prices that may become stale. Configure the highest selected model rates to keep mixed research/trader estimates conservative. Completed requests whose provider response omits token usage are recorded with `usage_status=unavailable`, rather than being presented as genuine zero-token calls. The token/spend hook stops before another model request once a budget is exhausted, the final response is checked again before any proposal reaches deterministic execution, and the wall-time budget encloses MCP startup and the full agent run. Structured research uses Chat Completions with `max_completion_tokens=2500` and one model turn per attempt; tool-using traders retain Responses. The provider-facing research schema uses only simple JSON types, then deterministic Pydantic validation applies all identifier, length, count, and confidence bounds before evidence can reach a trader. Compatible third-party Chat providers retain the legacy `max_tokens` setting. Bounded failure diagnostics persist redacted provider response/request IDs, output item types, per-response token totals, and raw-usage availability without storing prompts or model output. Provider-side output exhaustion is reported as `output_limit_exceeded` and as a completed request with unavailable usage, rather than as a zero-request failure.

## Run

Open three terminals in the project root.

Trading scheduler:

```bash
uv run python -m backend.trading_floor
```

Read-only API:

```bash
uv run uvicorn backend.api:app --port 8000
```

Frontend:

```bash
cd frontend
npm run dev
```

Vite normally serves the dashboard at `http://localhost:5173`.

For the credentialed container profile, first configure the untracked `.env`,
then run `docker compose --profile live up --build scheduler live-api live-frontend`.
The isolated live dashboard is at `http://localhost:8081`; it shares `live-data`
between the scheduler and API. The default read-only demo may remain at `8080`.
Provider secrets are supplied only to backend containers and never built into or
sent to the frontend.

For a recruiter-facing deployment, set `PUBLIC_SHOWCASE=true` together with
`APP_MODE=standard` and `API_ACCESS_MODE=public`. This rejects all public HTTP
mutations while the separate credentialed scheduler continues its daily AI
cycle. Follow the VPS, HTTPS, persistence, verification, backup, and update
runbook in [`docs/SHOWCASE_DEPLOYMENT.md`](docs/SHOWCASE_DEPLOYMENT.md).

## Market-data contract

Every observation includes `symbol`, `price`, `currency`, `market_timestamp`, `retrieved_at`, `source`, `mode`, `is_stale`, and `provider_endpoint`. Timestamps are timezone-aware UTC values, and future-dated market observations are rejected. The exact observation behind each holding valuation is returned by the trader API and stored in `market_observations`; each new paper transaction also embeds and references its execution observation.

`GET /api/market` reports the effective and configured provider/mode, fallback policy, last successful observation, freshness threshold, degraded state, and a credential-safe error summary. The dashboard labels EOD, delayed, real-time, and simulated modes explicitly. These labels describe data quality, not whether the paper-trading scheduler is placing real trades—it never does.

`GET /api/traders/{name}/decisions` returns the complete proposal, rule-level risk decision, paper order, and execution chain. When human approval policy is active, `POST /api/decisions/{decision_id}/approve` records explicit approval and submits that approved paper order idempotently. This endpoint only affects the local paper account; it has no broker integration.

`GET /api/evidence/{proposal_id}` returns the citation-linked research brief and prompt versions together with the exact market observation, rule-level risk decision, paper order, and execution result. The dashboard’s recommendation drill-down consumes this endpoint and links only to canonical source URLs; it shows concise evidence and never model chain-of-thought.

`GET /api/health` returns the current cycle ID, per-server state, last success/error, safe diagnostic summary, latency, circuit state, market-data freshness, request/token usage, estimated cost, MCP failure rate, and cycle success rate. The dashboard sidebar presents the same attributable service view; each completed decision's evidence drill-down includes its trace ID, model, prompt version, market mode, latency, tokens, and estimated cost.

The API defaults to `API_ACCESS_MODE=local`. If it is deliberately made public,
startup requires a 32-character-or-longer `API_AUTH_TOKEN`; mutating requests
require Bearer authentication and all requests are rate-limited per direct
client. Public deployment also requires TLS and an edge rate limiter. See
[`SECURITY.md`](SECURITY.md) for the threat model and operational limits.

The Phase 6 decision console organizes the same records around portfolio versus starting value, drawdown, turnover, risk-limit utilization, evidence, approved and rejected proposals, attributable service health, and cycle cost/latency. It includes explicit loading, empty, and error states, keyboard-operable native controls, responsive layouts, and contrast-aware light and dark themes. The API publishes a versioned OpenAPI contract (`1.0.0`), and a test verifies every literal frontend API method/path against it to prevent route drift.

Massive credentialed tests are not part of the default suite. Provider behavior is tested with deterministic fakes for success, authentication failure, entitlement failure, timeout, malformed responses, empty market days, and weekend previous-close handling.

## Replay evaluation

Run the credential-free, point-in-time evaluation with:

```bash
uv run python -m evals.runner
```

It verifies immutable fixture hashes and no-look-ahead boundaries, evaluates 30
historical scenarios against five simple baselines, and includes a deterministic
single-agent versus multi-agent workflow ablation. Machine-readable JSON, a
concise Markdown report, and an idempotent retry checkpoint are written below
`evals/results/`. See [`evals/README.md`](evals/README.md) for schemas,
methodology, metric definitions, provenance, and limitations. This offline
evaluation tests replay infrastructure; it does not establish investment merit.
The versioned published result is documented in [`EVALUATION.md`](EVALUATION.md).

The Replay Lab consumes the same immutable fixtures. `GET /api/replay/scenarios`
contains decision-time inputs only. `POST /api/replays` persists a completed
decision while keeping `outcome=null`; only the separate
`POST /api/replays/{replay_id}/reveal` action exposes the outcome. Replay IDs are
stable and retries cannot erase an already revealed record. The Experiments
screen runs and compares versioned reports across model labels, prompt versions,
and single-agent/multi-agent architecture proxies, including benchmark-relative
return, drawdown, turnover, estimated cost, and latency.

## Reliability and quality gates

Every database is advanced through numbered, transactional migrations. The
supported integrity, online backup, atomic restore, corruption recovery, and
retention workflows are documented in [`SECURITY.md`](SECURITY.md). Database
and backup files remain untracked runtime artifacts.

GitHub Actions runs the default credential-free test suite, Python compilation,
Ruff format/lint checks, the frontend unit checks, TypeScript checking and
production build, a tracked-source secret scan, and locked Python/npm dependency
audits. Local equivalents are:

```bash
uv run ruff format --check backend evals tests scripts
uv run ruff check backend evals tests scripts
uv run pytest
uv run python -m compileall -q backend
uv run python scripts/check_secrets.py
cd frontend && npm test && npm run typecheck && npm run build
```

System topology and data contracts are in [`ARCHITECTURE.md`](ARCHITECTURE.md).
Deployment and threat boundaries are in [`SECURITY.md`](SECURITY.md). Portfolio
media capture requirements are in [`media/README.md`](media/README.md), and a
sanitized example cycle is under [`docs/traces/`](docs/traces/).
