# GraphEcon

A self-learning GraphRAG (Graph Retrieval-Augmented Generation) system that monitors economic news, maintains a Neo4j knowledge graph of market states, and generates structured market predictions — running locally on a MacBook Pro M2 Max.

**Not a trading system.** Built to understand *why* markets move structurally, and to catch signals before they become mainstream narrative.

---

## What It Does

GraphEcon runs 4x daily on weekdays (7AM, 12PM, 6PM, 10PM) and:

1. Pulls headlines from RSS feeds (BBC Business, CoinDesk, Fed Press, Investing.com)
2. Uses Claude Haiku to generate targeted search queries from those headlines
3. Searches the web via a local SearXNG instance
4. Maps news to graph nodes via Haiku (JSON output → Neo4j)
5. Runs structural analysis and prediction generation via a local llama3.1:8b model
6. Sends briefings via HTML email + Discord Embed

At 10PM nightly, a separate Gemini Flash reviewer checks recent predictions against actual market data (yfinance) and flags incorrect node states for correction.

---

## How It Works — Core Design Principle

**Nodes are states, not events.**

```
Wrong: "Iran attacked Hormuz today"  (event node)
Right: Strait_of_Hormuz: CRITICAL    (state node)
```

News updates node state. News is not stored as nodes. The graph persists structural knowledge across runs; individual news articles do not.

### Graph Layers

| Layer | Type | Examples |
|---|---|---|
| 1 — Anchors | Static (never change) | USA, China, Strait_of_Hormuz, Panama_Canal |
| 2 — SystemicState | AI-updated daily | USD_Liquidity_State, Inflation_Expectations, Taiwan_Risk_State |
| 3 — Assets/Institutions | Connected to Layer 2 | BTC, Gold, Oil, Federal_Reserve, NVIDIA |

### Signal Weighting

Every SystemicState node carries `time_horizon` and `signal_weight`:

```
short_term  (0.3–0.5): Global_Risk_Appetite, Oil_Price_State, Strait_of_Hormuz
medium_term (0.5–0.7): Inflation_Expectations, US_Regulatory_Environment
long_term   (0.7–0.9): Crypto_Regulatory_Environment, USD_Sovereign_Trust
```

Short-term signals reverse quickly → lower weight. Long-term signals are structural → higher weight. Pressure is calculated in Python (not by the model) and injected into the prompt as pre-computed context.

### New Node Approval

When the scout proposes a new node, it's created as `:Pending` and surfaced in Discord for human review. It only becomes a `:SystemicState` node after explicit approval (`!approve`). Rejection deletes it. This prevents graph corruption from one-off events being misclassified as structural states.

---

## Tech Stack

| Component | Technology | Role |
|---|---|---|
| Language | Python 3.14 | All pipeline logic |
| Graph DB | Neo4j (Docker) | Knowledge graph storage and traversal |
| Web Search | SearXNG (Docker) | Private, local web search |
| Local LLM | Ollama / llama3.1:8b | Structural analysis + predictions (free) |
| Scout | Claude Haiku (API) | News → graph node JSON mapping |
| Reviewer | Gemini 2.5 Flash (API) | Daily prediction accuracy review |
| Discord | discord.py | Bot interface + manual commands |
| Email | smtplib + HTML templates | Formatted briefing delivery |
| Scheduler | macOS launchd | Runs pipeline jobs (not cron) |
| Finance | yfinance | Pulls actual price data for review |

### Model Role Separation

```python
SCOUT_MODEL    = "claude-haiku-4-5-20251001"  # JSON precision required — wrong output = graph corruption
ANALYZER_MODEL = "llama3.1:8b"                # Free-form analysis, imperfect okay, $0 cost
SUMMARY_MODEL  = "llama3.1:8b"                # Predictions, imperfect okay, $0 cost
REVIEWER_MODEL = "gemini-2.5-flash"           # Once daily, strong reasoning, cheap
```

**Total API cost: ~$1.80/month.**

The scout uses an API model because its JSON output goes directly into Neo4j — a malformed response corrupts the graph. The analyzer and summarizer produce free-form text where imperfection is acceptable, so they run locally for free. The reviewer runs once per day and needs strong reasoning, so Gemini Flash is the right cost/capability tradeoff.

---

## Pipeline Flow

```
launchd (7AM / 12PM / 6PM weekdays)
    ↓
rss_trigger.py      → RSS headlines → Haiku generates search queries
    ↓
economic_news.py    → SearXNG web search
    ↓
agents/scout.py     → Haiku maps news → graph node JSON
    ↓
core/neo4j.py       → Updates SystemicState nodes
    ↓
agents/analyzer.py  → llama3.1:8b structural analysis
    ↓
agents/summarizer.py → llama3.1:8b predictions (pre-calculated pressure injected)
    ↓
templates/          → HTML email + Discord Embed

launchd (10PM weekdays)
    ↓
nightly_summary.py  → Neo4j state snapshot → email + Discord

On demand (!review in Discord)
    ↓
agents/reviewer.py  → yfinance + SearXNG + Gemini → accuracy review
```

---

## Discord Bot Commands

| Command | Description |
|---|---|
| `!status` | Active signals from Neo4j |
| `!pending` | Nodes waiting for approval |
| `!approve 1 2` | Approve pending nodes by index |
| `!reject 1` | Reject and delete a pending node |
| `!run` | Manual pipeline trigger |
| `!review` | Trigger Gemini mentor review |
| `!confirm` | Apply Gemini's recommendations |
| `!help` | Command list |

---

## Current Status

### Working
- Full pipeline running end-to-end: RSS → Neo4j → predictions → email + Discord
- Discord bot with all commands (`!run`, `!review`, `!confirm`, `!status`, `!pending`, `!approve`, `!reject`)
- Pending node pattern with human approval gate
- `time_horizon` + `signal_weight` system for signal weighting
- Pre-calculated pressure propagation (Python, not model)
- Gemini mentor daily review
- HTML email template

### Known Issues
- 8b model occasionally copies chain format verbatim into prediction descriptions (prompt fix deferred)
- Gold prediction direction is occasionally wrong
- RSS deduplication missing — Investing.com sometimes sends duplicates

### Not Yet Built
- Codebase refactoring into SOLID module structure (currently monolithic files, planned: `config/`, `core/`, `agents/`)
- Rollback logic for incorrect node state updates
- Real-time data feeds: ETF inflows, SEC EDGAR RSS, Whale Alert
- GitHub repo
- Web dashboard / UI
- ML model integration (Phase 2)
- Self-correction loop: compare predictions vs actuals → auto-rollback wrong nodes

---

## Project Goals

This is an AI engineering portfolio project built during a career transition from Data Engineering (7 years) into AI Engineering.

**Success is not:** predict tomorrow's price exactly.

**Success is:** understand why something moved structurally, and catch signals before they become mainstream narrative.

> The system predicted BTC DOWN at 7AM. Coinbase's market briefing explained the same reasoning 21 minutes later. The graph had the signals (Inflation_Expectations RISING, bond yield pressure) from earlier news cycles and connected them structurally before the narrative caught up.

---

## Environment Setup

Requires local services running:

```bash
# Neo4j (Docker)
bolt://localhost:7687

# SearXNG (Docker)
http://localhost:8080

# Ollama
/opt/homebrew/opt/ollama/bin/ollama serve
```

Required environment variables (set in launchd plist, not `.zshrc`):

```bash
ANTHROPIC_API_KEY=
GEMINI_API_KEY=
DISCORD_BOT_TOKEN=
DISCORD_WEBHOOK_URL=
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=
```

See `.env.example` for the full template.

---

## Architecture Principles

- **SOLID throughout** — each file has a single responsibility; models are interchangeable via `config/models.py`
- **All prompts in one place** (`config/prompts.py`) — tuning doesn't require digging through code
- **Optimize before upgrading** — architectural fixes before model upgrades; a model upgrade costs money, an architectural fix costs nothing
- **Guide, don't force** — predictions use pressure signals, not hard rules; hard rules break when market psychology overrides signals
- **Human in the loop** — new nodes require explicit approval before entering the graph
