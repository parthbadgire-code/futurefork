# FutureFork 🍴

> **Simulate &gt; Compare &gt; Decide.**
> *Not just what to do, but what could happen if you choose differently.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-blue.svg?style=for-the-badge)](https://python.org)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg?style=for-the-badge)](https://fastapi.tiangolo.com)
[![React 18](https://img.shields.io/badge/Frontend-React_18_+_Vite-61DAFB.svg?style=for-the-badge)](https://react.dev)
[![OR-Tools](https://img.shields.io/badge/Optimization-Google_OR--Tools-FF6F00.svg?style=for-the-badge)](https://developers.google.com/optimization)

---

## 🌟 What is FutureFork?

Big money decisions are where cash-flow plans quietly break. A college buys 40 GPU lab PCs, a startup hires two senior engineers, a person takes a ₹1.2L laptop on EMI or loses their job for three months, and the reserve is gone before anyone noticed.

**FutureFork** turns a plain-English money decision into a set of financially rigorous alternatives, evaluated against **your own transaction history**:

1. **Upload your data**: a bank or UPI statement, an institute ERP ledger, or a startup P&L, as CSV, TSV or Excel. FutureFork reads most real exports as they are (see [What files work](#-what-files-work)), proposes a column mapping, and compiles a 12-month cash-flow baseline (**Node 0**).
2. **Describe the decision** in plain English: *"Buy 40 GPU lab PCs for ₹60L without dropping below ₹25L"*, *"Hire 2 engineers at 20L per year each"*, *"What if my salary drops 20% for 6 months?"*. Indian notation (₹, lakh, crore, k, "50 hazar") is understood, and FutureFork shows you what it understood before solving.
3. **Fork into strategies**: the decision is branched into competing options that fit its kind (see [Decisions and forks](#-decisions-and-forks)).
4. **Solve and stress-test**: Google OR-Tools CP-SAT finds the best schedule for each fork that respects your emergency floor. A vectorized NumPy Monte Carlo engine then replays it 300 times under shocks such as late income, emergency expenses and spending drift.
5. **Compare and decide**: explore the forks on an interactive scenario tree, inspect month-by-month cash-flow matrices, and read an AI explanation whose numbers are verified against the engine output.

### Who it's for

| User type | Typical input | Example decision |
|---|---|---|
| **Individual** | Bank / UPI statement | *"Buy a ₹1.2L laptop on 12-month EMI without dropping below ₹30k emergency savings"* |
| **Institute** | College ERP expense ledger | *"Buy 40 GPU lab PCs for ₹60L without dropping below ₹25L treasury reserve"* |
| **Startup** | P&L / burn CSV | *"Hire 2 engineers at 20L per year each"*, *"What if revenue falls 30% for 3 months?"* |

### 🛡️ The Golden Rule

> **AI agents interpret and explain. Mathematical models calculate and validate.**
> The LLM never invents, estimates, or changes a number shown on screen. Every balance, risk percentage, interest figure and runway estimate comes from **Google OR-Tools CP-SAT**, the deterministic metric engine, or the **NumPy Monte Carlo simulator**. An automated **Numeric Guard** checks every number in an AI explanation against the computed facts and rejects any explanation that doesn't match.

---

## 🍴 Decisions and Forks

Every decision is evaluated against **Node 0 (Baseline)**, your historical 12-month trajectory with no change, plus forks that depend on the kind of decision:

| Kind | Examples | Forks |
|---|---|---|
| **One-time cost** | buy a car, a trip, pay off a debt, save ₹3L by March | Upfront, EMI, Phased, Trim & Buy |
| **Recurring cost** | hire engineers, a subscription, higher rent, a SIP | As Planned, Delay the Start, Phase It In, Trim to Fund It |
| **Income change** | pay cut, job loss, a raise, revenue drop, a one-off bonus or sale | Ride It Out, Trim Spending |

| Fork | What the solver decides |
|---|---|
| **Upfront** | The earliest month the full payment fits without breaching the emergency floor (zero interest) |
| **EMI / Loan** | Instalment schedule with interest and optional down payment. Loans longer than 12 months use the standard reducing-balance EMI and report the principal still owed after the 12 months |
| **Phased** | 50/50 tranches, with the earliest safe month for the first one |
| **Trim & Buy / Trim to Fund It / Trim Spending** | The minimum-pain cut per flexible category (capped at 35%). Fixed categories such as salaries, rent and utilities are never touched |
| **As Planned / Ride It Out** | The change exactly as described, with no other adjustments |
| **Delay the Start** | The earliest start month that keeps you above the floor |
| **Phase It In** | 50% of the recurring cost for the first 3 months, then the full amount |

The parser understands the amount, the minimum balance ("without dropping below ₹1L", "keeping ₹20L in reserve", "minimum balance of 40k"), timing ("next month", "in December", "in 2 months"), duration ("for 3 months"), per-month and per-year amounts, quantities ("2 engineers at 20L each"), loan tenure, down payment and interest rate. If an amount is missing, it asks for it; prompts that aren't about money are politely declined.

### Metrics per fork

All metrics come from [`engine/metrics.py`](engine/metrics.py) and [`engine/simulator.py`](engine/simulator.py):

- **Lowest balance** and the month it occurs
- **Months below the emergency floor**
- **Cash-out risk (%)**: the probability of the balance going below ₹0 across the Monte Carlo runs
- **Survival score (%)**: a composite of solvency and how well the emergency floor is preserved
- **P10 / P50 / P90 lowest balance**: the worst-case, typical and best-case balance troughs
- **Runway (months)**: how long the ending balance lasts at the average monthly burn
- **Total purchase cost, financing interest and trim savings**

### Monte Carlo shocks (300 runs per fork)

1. **Inflow delay**: revenue, fees or salary slips from month *t* to *t+1*.
2. **Emergency outflow**: unexpected repair, medical or capital expenses.
3. **Category drift**: Gaussian spending drift on flexible categories, sized from each category's historical volatility.

---

## 📄 What Files Work

FutureFork reads real exports as they are, with no reformatting needed:

- **Formats**: CSV, TSV, semicolon- or pipe-separated text, and Excel `.xlsx` (old `.xls`: save as `.xlsx` or `.csv`)
- **Bank export quirks**: account-info lines above the header, totals rows, padded or messy headers
- **Amount styles**: one signed amount column, separate debit/credit or withdrawal/deposit columns, an amount plus a Dr/Cr or Income/Expense type column, or "Dr"/"Cr" written after each value
- **Number formats**: ₹, Rs., $, Indian grouping (1,23,456.78), European decimals (1.234,56) and negatives in brackets
- **Dates**: day-first and month-first (detected per file), "01 Apr 2024", "Apr-2024" and ISO dates
- **Opening balance**: inferred from a running-balance column when present; otherwise you can enter it
- **History length**: the latest 12 months are used. Shorter files are projected forward from your average monthly income and spending, and projected months are marked with `*` in the UI
- **Expenses-only files**: enter your monthly income at upload

Anything FutureFork had to assume is shown under **About your data** before you decide.

**Units and currency**: scales in headers ("Amount (USD mn)", "in lakhs", "₹ Cr", "'000") and in cells (1.2M, 3 lakh, 5 crore, 750k) are expanded; USD, EUR and GBP files are converted to ₹ with an exchange rate you confirm at upload.

**Known limits**: a prompt with two decisions ("sell my car and buy a new one") models only the first; the 12-month view replays the calendar months of your data rather than starting from today.

---

## 🧾 ITR Helper (Income Tax Return)

A second tool at `/app/tax` helps Indian residents prepare their income-tax return for **FY 2025-26 (AY 2026-27)**, with FY 2026-27 available for planning.

- **Who**: salaried people (ITR-1 / ITR-2) and presumptive freelancers or small businesses (ITR-4, sections 44ADA / 44AD).
- **What you get**:
  - the old and new regimes computed side by side, with the line-by-line working
  - a one-line verdict and whether you get a refund or still owe tax
  - the right ITR form, with the reasons
  - tax-saving moves for next year, each recomputed by the engine
  - a step-by-step guide for the e-filing portal, listing the value for each field with copy buttons and a JSON summary download
- **Rules**: `engine/tax/rules.py` holds one frozen table per year and cites its sources. The calculation covers the slabs, the ₹75k / ₹50k standard deduction, the 87A rebate with marginal relief, surcharge with marginal relief, 4% cess, HRA, Chapter VI-A deductions, 111A / 112A equity gains, presumptive income, TDS and advance tax, the 234F late fee, and due dates.
- **Belated returns**: after the due date the old regime is no longer available (section 115BAC(6)), and the verdict says so.
- **Golden Rule**: the AI only writes the plain-English summary, and the Numeric Guard checks every ₹ and % against the tax engine's report.
- **Not covered**: FutureFork doesn't file the return (that needs ERI registration with the Income Tax Department) and doesn't prepare ITR-3. Treat the result as guidance and check it against your AIS / Form 26AS.

---

## 🏗️ System Architecture

```
+---------------------------------------------------------------------------------+
|                        FRONTEND (React 18 + TypeScript + Vite)                  |
|   - UploadIngestor: CSV upload, column-mapping review, Node 0 commit            |
|   - DecisionInput: plain-English decision prompt                                |
|   - ScenarioTree: baseline + fork cards with live solve status                  |
|   - CashFlowMatrix: month-by-month balances vs. emergency floor                 |
|   - CompareWorkbench: tabs for overview, Crisis Playground and cash flow       |
|   - ExplanationPanel: AI narrative checked by the Numeric Guard                 |
+---------------------------------------+-----------------------------------------+
                                        | REST API / JSON
+---------------------------------------v-----------------------------------------+
|                           BACKEND (FastAPI + SQLAlchemy)                        |
|   - Routes: /datasets/inspect, /datasets/commit, /decisions, /run, /compare     |
|   - Orchestration: background runner, per-fork status, result cache            |
|   - Storage: SQLite (local) / PostgreSQL via Supabase (cloud)                   |
+--------------------+------------------------------------+-----------------------+
                     |                                    |
+--------------------v-------------+     +----------------v-----------------------+
|          AI LAYER                |     |   OPTIMIZATION & SIMULATION ENGINE     |
|   - Mapper: CSV column mapping   |     |   - Ingestor: any CSV/Excel -> 12 mo.  |
|   - Parser: ₹ / lakh / crore NLP |     |   - Change appliers: 4 fork transforms |
|   - Scenario: 4-fork (LangGraph) |     |   - CP-SAT cash-flow solver            |
|   - Explainer + Numeric Guard    |     |   - Vectorized NumPy Monte Carlo (300) |
|   (LLM optional; regex fallback) |     |   - Deterministic risk metrics         |
+----------------------------------+     +----------------------------------------+
```

**Layer boundaries**

- **Engine** (`engine/`, `data/ingestor.py`): pure Python. It never calls HTTP, a database or an LLM.
- **AI layer** (`ai/`): parses text and explains results. It is not allowed to compute or modify metrics. Every agent has a deterministic regex/template fallback, so the app works fully offline without an API key.
- **Backend** (`backend/`): the coordinator. It holds state, runs background jobs and caches results. If the engine can't evaluate a fork, that fork is marked `failed`; the backend never substitutes placeholder numbers.
- **Frontend** (`frontend/`): talks to the backend only through the REST API. It can also run on labelled placeholder data for UI-only work.
- **Contracts** (`contracts/`): [`schemas.py`](contracts/schemas.py) is the source of truth and is enforced as FastAPI response models. [`types.ts`](contracts/types.ts) mirrors it, and [`openapi.json`](contracts/openapi.json) is generated with `python scripts/export_openapi.py`.

---

## 🔁 Request Flow

| Step | Endpoint | What happens |
|---|---|---|
| – | `POST /auth/google` · `GET /auth/me` · `POST /auth/logout` | Google Sign-In. Every other endpoint (except `/health`, `/ping`, `/auth/config`) needs the session cookie |
| 0 | `GET /datasets` | List datasets: the three shared samples plus your own uploads |
| 1 | `POST /datasets/inspect` | Upload a CSV/TSV/Excel file (up to 10 MB). Returns the proposed column mapping, a 5-row preview, warnings and an `upload_id` (15-minute TTL) |
| 2 | `POST /datasets/commit` | Confirm or edit the mapping. Compiles the 12-month **Node 0** baseline |
| 3 | `POST /decisions` | Parse the plain-English decision into a structured spec |
| 4 | `POST /decisions/{id}/scenarios` | Generate the baseline plus the forks for the decision's kind |
| 5 | `POST /decisions/{id}/run` | Dispatch CP-SAT and Monte Carlo evaluation in the background |
| 6 | `GET /runs/{run_id}` | Poll progress and per-fork status |
| 7 | `GET /decisions/{id}/compare` | Side-by-side results plus the guarded AI explanation |
| 8 | `POST /decisions/{id}/stress` | Crisis Playground: re-test every fork under late income, a surprise bill, higher spending, an income drop or a different floor (a few ms) |
| 9 | `POST /scenarios/{id}/branch` | Branch a child fork off any scenario |
| 10 | `GET /me/decisions` | Your saved decisions, newest first (the workspace's **History** panel) |

Interactive API docs: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## 🚀 Quick Start

### Prerequisites
- **Python 3.11+**
- **Node.js 18+** with **pnpm** or npm
- *Optional*: Docker with Docker Compose

### Option A: Docker Compose

```bash
git clone https://github.com/team-futurelabs/futurefork.git
cd futurefork
docker compose up --build
```

- Web app: [http://localhost:5173](http://localhost:5173)
- API and interactive docs: [http://localhost:8000/docs](http://localhost:8000/docs)

### Option B: Local development

#### 1. Backend & Engine

```bash
git clone https://github.com/team-futurelabs/futurefork.git
cd futurefork

python -m venv venv
source venv/bin/activate            # Windows: .\venv\Scripts\activate
pip install -r backend/requirements.txt

cp .env.example .env                # optional: add OPENAI_API_KEY or GROQ_API_KEY
python backend/main.py              # http://localhost:8000
```

On first start the backend applies the database migrations (Alembic) and seeds the three sample datasets. It uses SQLite by default; to use PostgreSQL, create a database and set `DATABASE_URL=postgresql+psycopg2://user:password@localhost:5432/dbname` in `.env`.

#### Sign-in

FutureFork accounts use Google Sign-In; decisions and uploads are saved per user and appear under **History**.

1. In [Google Cloud Console](https://console.cloud.google.com/apis/credentials), create an OAuth client ID of type **Web application** and add `http://localhost:5173` under *Authorized JavaScript origins* (no redirect URI or secret needed).
2. Put the client ID in `.env` as `GOOGLE_CLIENT_ID`, and set a random `SESSION_SECRET`.
3. For local work without Google, `AUTH_DEV_LOGIN=1` adds **Continue as local developer** to the sign-in page (never available in production).

No API key? No problem. Without `OPENAI_API_KEY` or `GROQ_API_KEY`, every AI agent falls back to deterministic regex parsing and template explanations.

#### 2. Frontend

```bash
cd frontend
cp .env.example .env
pnpm install                        # or: npm install
pnpm dev                            # http://localhost:5173 (landing) · /app (workspace)
```

The site has two routes: `/` is the landing page (a three.js robot, loaded lazily, with a flat SVG fallback and a static pose for reduced motion) and `/app` is the workspace. Links like `/app?demo=sample_personal&prompt=…` load a sample dataset, run the prompt through the real pipeline and start a guided tour. When hosting the built `dist/` on a static host, rewrite unknown paths to `index.html` so `/app` deep links work.

The frontend talks to the live backend by default. For UI-only work without a backend, set `VITE_USE_MOCKS=true`; the header then shows a **Mock data** badge, and every number is a placeholder.

### Sample datasets

The three CSVs in [`data/samples/`](data/samples/) are ready to use from the **Upload & Build** tab, with no upload needed:

| Dataset id | File | Represents |
|---|---|---|
| `sample_personal` | `personal_upi.csv` | An individual's 12-month bank / UPI statement |
| `sample_institute` | `institute_erp_1.8cr.csv` | A college ERP expense ledger (~₹1.8 Cr annual budget), running at a deficit |
| `sample_startup` | `startup_pnl.csv` | A startup P&L / burn statement, burning cash |

Regenerate them with `python data/make_finance_samples.py`.

---

## ⚙️ Configuration

Set these in `.env` at the repo root (see [`.env.example`](.env.example)):

| Variable | Default | Purpose |
|---|---|---|
| `ENVIRONMENT` | `development` | `production` hides exception details in API error responses |
| `CORS_ORIGINS` | `http://localhost:5173,…` | Comma-separated allowed frontend origins (`*` allows any origin, without credentials) |
| `DATABASE_URL` | `sqlite:///./futurefork.db` | SQLite locally, or a Postgres/Supabase connection string (`postgresql+psycopg2://…`) |
| `GOOGLE_CLIENT_ID` | *(empty)* | Google Sign-In OAuth client ID (required in production) |
| `SESSION_SECRET` | *(random in dev)* | Signs the session cookie (required in production; a random dev value signs everyone out on restart) |
| `SESSION_TTL_DAYS` | `7` | Session length |
| `COOKIE_SAMESITE` / `COOKIE_SECURE` | `lax` / on in production | Use `none` + `1` when the frontend and API are on different domains |
| `AUTH_DEV_LOGIN` | `0` | `1` enables a development sign-in without Google (ignored in production) |
| `OPENAI_API_KEY` / `GROQ_API_KEY` | *(empty)* | Optional LLM for mapping, parsing and explanations |
| `FUTUREFORK_OFFLINE` | *(unset)* | `1` forces the offline regex/template agents even when a key is set |
| `NUM_SIMULATION_RUNS` | `300` | Monte Carlo runs per fork |
| `RANDOM_SEED` | `42` | Seed for reproducible simulations |
| `CACHE_ENABLED` | `true` | Reuse results for identical dataset + fork + simulation settings |

Frontend (`frontend/.env`): `VITE_API_URL` (default `http://localhost:8000`) and `VITE_USE_MOCKS` (default `false`).

---

## 🧪 Testing

```bash
# Engine, ingestor & API tests (offline, throwaway database)
pytest

# Full end-to-end pipeline: upload -> inspect -> commit -> decide -> 4 forks -> compare
python scripts/e2e.py                       # in-process, no server needed
python scripts/e2e.py --url http://...      # against a deployed API
python scripts/e2e.py --csv path/to.csv     # with your own CSV

# AI evaluation suite (offline, includes Numeric Guard checks)
python ai/evals/test_prompts.py

# Frontend type-check & production build
cd frontend && pnpm run build
```

---

## 🧩 Adding a New Fork Type

1. **Transformer** ([`engine/changes.py`](engine/changes.py)): add `apply_<fork>(instance, goal, params)` that returns a modified `PurchaseGoal`. Add the fork to `BRANCH_TYPES`, `_BRANCH_ALIASES`, the `appliers` map in `apply_financial_change`, and the decision kinds it applies to in `FORKS_BY_KIND`.
2. **Solver** ([`engine/solver.py`](engine/solver.py)): add `solve_<fork>_branch(instance, goal)` that builds the CP-SAT model, and dispatch to it from `solve_financial_scenario`. `evaluate_financial_branch` then runs the Monte Carlo step automatically.
3. **Scenario agent** ([`ai/agents/scenario.py`](ai/agents/scenario.py)): add a `(decision_kind, fork)` entry to `_FORK_METADATA`.
4. **Parser** ([`ai/agents/parser.py`](ai/agents/parser.py)): teach it the keywords that indicate the new financing preference.
5. **Explainer** ([`ai/agents/explainer.py`](ai/agents/explainer.py)): make sure the fork's metrics are added to the Numeric Guard's allowed facts.
6. **Contracts & UI**: add the branch to `BranchType` in [`contracts/schemas.py`](contracts/schemas.py) and both `types.ts` copies, and give it a colour and label in `frontend/src/theme/forks.ts` (used by every component).
7. **Tests**: add cases to `engine/tests/test_financial_solver.py`, `backend/tests/test_api.py` and `ai/evals/test_prompts.py`.

---

## 📁 Repository Structure

```
futurefork/
├── ai/                          # AI layer (LLM optional, regex fallbacks)
│   ├── agents/
│   │   ├── mapper.py            # CSV column-mapping agent
│   │   ├── parser.py            # Decision parser (₹ / lakh / crore aware)
│   │   ├── scenario.py          # 4-fork scenario fan-out
│   │   └── explainer.py         # Explanations + Numeric Guard
│   ├── catalog.py               # Financial decision catalog
│   ├── llm.py                   # LLM wrapper (OpenAI / Groq) with telemetry
│   └── evals/test_prompts.py    # AI evaluation benchmark
├── backend/                     # FastAPI server
│   ├── main.py                  # App, CORS, error handling
│   ├── settings.py              # Environment / .env configuration
│   ├── api/routes.py            # REST endpoints
│   ├── orchestration/           # Background runner, cache, engine/AI bridge
│   ├── db/                      # SQLAlchemy models, repository, sample seeding
│   └── tests/                   # API tests
├── contracts/                   # API schemas (Pydantic), TypeScript mirror, OpenAPI
├── data/
│   ├── normalize.py             # Read any CSV/Excel, detect columns, parse amounts & dates
│   ├── ingestor.py              # Table -> 12-month FinancialProblemInstance
│   ├── make_finance_samples.py  # Sample CSV generator
│   └── samples/                 # Personal, institute & startup CSVs
├── engine/                      # Optimization & simulation engine
│   ├── model.py                 # Domain dataclasses (PurchaseGoal, schedules, results)
│   ├── changes.py               # Fork transformers
│   ├── solver.py                # OR-Tools CP-SAT cash-flow solver
│   ├── simulator.py             # Vectorized NumPy Monte Carlo
│   ├── metrics.py               # Deterministic risk metrics
│   └── tests/                   # Engine tests
├── frontend/                    # React 18 + TypeScript + Tailwind + three.js
│   └── src/
│       ├── pages/               # Landing (/) and Workspace (/app)
│       ├── landing/             # Landing sections, copy, and the three.js robot (robot/)
│       ├── components/          # UploadIngestor, ScenarioTree, CashFlowMatrix, ... + fx/ (tilt, reveal)
│       ├── demo/GuidedTour.tsx  # Coach-mark tour after a guided demo run
│       ├── theme/forks.ts       # Fork colours, labels, ₹ formatting, chart theme
│       ├── api/client.ts        # REST client
│       ├── contracts/types.ts   # Frontend type contracts
│       └── mocks/fixtures.ts    # Offline mock data
├── docs/                        # Architecture, decisions (ADRs), pitch & demo
├── scripts/                     # e2e.py pipeline check, export_openapi.py
├── Dockerfile                   # Backend image
├── docker-compose.yml           # Backend + frontend for local use
└── render.yaml                  # Render deployment spec
```

---

## 🤝 Contributing & Community

FutureFork is open source under the [MIT License](LICENSE).
- Read the [Contributing Guidelines](CONTRIBUTING.md).
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).
- Want to help? Pick up an item from [Good First Issues](docs/GOOD_FIRST_ISSUES.md).

---

## 📜 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

**Team FutureLabs** | CodeSprint 2026
