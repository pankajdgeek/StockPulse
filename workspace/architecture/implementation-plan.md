# StockPulse — Implementation Plan

> Author: Implementation Planner
> Date: 2026-02-25
> Target: Solo developer, 17-day build (7 pre-sprint + 10 accelerator days)
> Stack: Python + FastAPI + Telegram + Claude API + MongoDB + Redis + TinyFish

---

## 1. Project Directory Structure

```
stockpulse/
├── src/
│   ├── __init__.py
│   ├── main.py                      # FastAPI app, lifespan events, webhook endpoint
│   ├── bot/
│   │   ├── __init__.py
│   │   ├── app.py                   # Telegram Application builder, bot setup
│   │   ├── handlers.py              # Command handlers (/start, /data, /summary, /news, /watchlist)
│   │   ├── callbacks.py             # Inline keyboard callback handlers
│   │   ├── conversations.py         # Multi-step conversation flows (onboarding, watchlist setup)
│   │   ├── middleware.py            # Rate limiting, user tracking, error handling middleware
│   │   └── formatters.py           # Telegram markdown formatting utilities
│   ├── services/
│   │   ├── __init__.py
│   │   ├── analysis_service.py      # Orchestrates the full analysis pipeline (data → AI → compliance → format)
│   │   ├── market_brief_service.py  # Morning market brief generation and delivery
│   │   ├── news_service.py          # News aggregation and summarization
│   │   ├── alert_service.py         # Price alert management (create, check, trigger)
│   │   ├── watchlist_service.py     # Watchlist CRUD and digest generation
│   │   └── user_service.py          # User registration, preferences, explain mode toggle
│   ├── data/
│   │   ├── __init__.py
│   │   ├── mongodb.py               # Motor async client, connection pool, collection accessors
│   │   ├── redis_client.py          # Redis/Upstash client, caching helpers, pub/sub setup
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   ├── user_repo.py         # User CRUD operations
│   │   │   ├── watchlist_repo.py    # Watchlist CRUD operations
│   │   │   ├── analysis_repo.py     # Cached analysis storage/retrieval
│   │   │   └── audit_repo.py        # Compliance audit log writes
│   │   └── cache.py                 # Cache decorator, TTL management, cache invalidation
│   ├── ai/
│   │   ├── __init__.py
│   │   ├── claude_client.py         # Anthropic API wrapper, retry logic, token tracking
│   │   ├── prompts.py               # All prompt templates (system, analysis, summary, news, explain)
│   │   ├── structured_output.py     # Pydantic models for Claude's structured output parsing
│   │   └── fact_checker.py          # Cross-verification layer: validate AI output against source data
│   ├── integrations/
│   │   ├── __init__.py
│   │   ├── stock_data.py            # yfinance wrapper: prices, fundamentals, historical data
│   │   ├── tinyfish_client.py       # TinyFish Web Agent API client: news scraping, filing extraction
│   │   ├── fmp_client.py            # Financial Modeling Prep client (fundamentals backup)
│   │   └── nse_client.py            # NSE/BSE index data, FII/DII flows, market status
│   ├── compliance/
│   │   ├── __init__.py
│   │   ├── filter.py                # Output screening: regex + keyword + LLM check for advisory language
│   │   ├── disclaimers.py           # Disclaimer templates, injection logic
│   │   ├── audit.py                 # Audit logger: every AI input/output with sources and timestamps
│   │   └── banned_phrases.py        # Comprehensive list of banned advisory phrases
│   ├── models/
│   │   ├── __init__.py
│   │   ├── schemas.py               # Core Pydantic models (User, Stock, Analysis, WatchlistItem, etc.)
│   │   ├── enums.py                 # Enums (ExplainMode, AlertType, AnalysisType, ComplianceStatus)
│   │   └── api_models.py            # Request/response models for FastAPI endpoints
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py              # Pydantic Settings: all env vars, validation, defaults
│   │   └── feature_flags.py         # Simple feature flag system (dict-based, env-controlled)
│   └── utils/
│       ├── __init__.py
│       ├── logging.py               # structlog configuration, JSON logging for Cloud Logging
│       ├── rate_limiter.py          # Token bucket rate limiter for API calls
│       └── helpers.py               # Date formatting, ticker normalization, Indian number formatting
├── tests/
│   ├── __init__.py
│   ├── conftest.py                  # Shared fixtures: mock MongoDB, mock Redis, mock APIs
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── test_compliance_filter.py
│   │   ├── test_analysis_service.py
│   │   ├── test_stock_data.py
│   │   ├── test_prompts.py
│   │   └── test_formatters.py
│   ├── integration/
│   │   ├── __init__.py
│   │   ├── test_claude_integration.py
│   │   ├── test_tinyfish_integration.py
│   │   └── test_mongodb_integration.py
│   └── e2e/
│       ├── __init__.py
│       └── test_bot_commands.py     # End-to-end bot command tests with Telegram test client
├── scripts/
│   ├── seed_stocks.py               # Seed top 200 NSE/BSE stocks into MongoDB
│   ├── precompute_analysis.py       # Pre-compute analysis for top 30 demo stocks
│   ├── setup_gcp.sh                 # GCP project setup, enable APIs, create secrets
│   ├── deploy.sh                    # Build container, push to Artifact Registry, deploy Cloud Run
│   └── test_tinyfish.py             # Validate TinyFish scraping on 10 Indian financial sites
├── Dockerfile                       # Multi-stage build: python:3.12-slim
├── docker-compose.yml               # Local dev: app + MongoDB + Redis
├── pyproject.toml                   # Project metadata, black/ruff/mypy config
├── requirements.txt                 # Production dependencies (pinned)
├── requirements-dev.txt             # Dev/test dependencies
├── .env.example                     # Template for environment variables
├── .github/
│   └── workflows/
│       └── ci.yml                   # Lint + type check + test on push
└── README.md
```

### Directory Purposes (Detailed)

**`src/bot/`** — Telegram-specific layer. Handles incoming messages, dispatches to services, formats responses for Telegram's MarkdownV2. The `handlers.py` maps commands to service calls. `callbacks.py` handles inline keyboard presses (e.g., watchlist add/remove, explain mode toggle). `conversations.py` manages multi-step flows like onboarding. `middleware.py` wraps every handler with rate limiting, user activity tracking, and error capture.

**`src/services/`** — Business logic layer. Service classes orchestrate data fetching, AI analysis, compliance checking, and formatting. Services are framework-agnostic (no Telegram imports). `analysis_service.py` is the core — it fetches stock data, scrapes news via TinyFish, sends everything to Claude, runs compliance filter, and returns a structured result.

**`src/data/`** — Database access layer. `mongodb.py` manages the Motor async client and provides collection accessors. `redis_client.py` handles caching and pub/sub for alerts. `repositories/` contains data access objects with async methods. `cache.py` provides a decorator for transparent caching with configurable TTL.

**`src/ai/`** — LLM interaction layer. `claude_client.py` wraps the Anthropic SDK with retry logic, timeout handling, and token usage tracking. `prompts.py` stores all prompt templates as Python string constants with clear variable placeholders. `structured_output.py` defines Pydantic models that map to Claude's tool_use structured output. `fact_checker.py` validates that numbers in AI output match the source data fed into the prompt.

**`src/integrations/`** — External API clients. Each file wraps one data source with consistent interfaces. `stock_data.py` wraps yfinance with caching and error handling. `tinyfish_client.py` manages TinyFish Web Agent sessions for news scraping. `fmp_client.py` is a fallback for fundamental data. `nse_client.py` fetches index data and institutional flows.

**`src/compliance/`** — Regulatory safety layer. `filter.py` screens every AI output for banned advisory language (buy, sell, hold, target price, etc.) using regex + keyword matching + optional LLM review for edge cases. `disclaimers.py` injects appropriate disclaimers based on content type. `audit.py` logs every AI interaction with full input/output for legal defensibility. `banned_phrases.py` is a maintained list of phrases that trigger compliance flags.

**`src/models/`** — Pydantic models used across the application. `schemas.py` defines core domain models. `enums.py` defines type-safe enumerations. `api_models.py` defines FastAPI request/response shapes.

**`src/config/`** — Configuration management. `settings.py` uses Pydantic Settings to load and validate all environment variables. `feature_flags.py` provides a simple toggle system for enabling/disabling features during development.

**`src/utils/`** — Shared utilities. `logging.py` configures structlog for JSON output (compatible with Cloud Logging). `rate_limiter.py` implements a token bucket for external API rate limiting. `helpers.py` has common formatting functions (Indian lakh/crore notation, date formatting, ticker normalization).

---

## 2. Dependencies

### requirements.txt
```txt
# === Core Framework ===
fastapi==0.115.6              # Async web framework for webhook endpoint + health checks
uvicorn[standard]==0.34.0     # ASGI server with uvloop for performance
python-telegram-bot==21.10    # Telegram Bot API wrapper, async-native, v20+ architecture

# === Database ===
motor==3.6.0                  # Async MongoDB driver (wraps PyMongo for asyncio)
pymongo==4.10.1               # Required by Motor; provides BSON, collection types
redis[hiredis]==5.2.1         # Redis client with hiredis C parser for speed
upstash-redis==1.1.0          # Serverless Redis client (for Upstash free tier)

# === AI / LLM ===
anthropic==0.42.0             # Official Claude API client (messages, tool_use, streaming)
openai==1.58.1                # GPT-4o-mini fallback for simple formatting tasks

# === Stock Data ===
yfinance==0.2.51              # Yahoo Finance: prices, fundamentals, historical data (free)
pandas==2.2.3                 # DataFrames for stock data manipulation
pandas-ta==0.3.14b1           # Technical indicators: RSI, MACD, Bollinger Bands, SMA/EMA
mplfinance==0.12.10b0         # Candlestick chart generation (send as Telegram images)
numpy==2.2.1                  # Numerical computing (required by pandas, pandas-ta)

# === HTTP & Networking ===
httpx==0.28.1                 # Async HTTP client for TinyFish API, FMP, external calls

# === Data Validation & Config ===
pydantic==2.10.4              # Data validation, schema definitions, structured output parsing
pydantic-settings==2.7.1      # Environment variable loading with type validation

# === Observability ===
structlog==24.4.0             # Structured JSON logging (Cloud Logging compatible)
sentry-sdk[fastapi]==2.19.2   # Error tracking with FastAPI integration

# === Utilities ===
python-dotenv==1.0.1          # Load .env files in development
python-dateutil==2.9.0        # Timezone-aware date handling for market hours
pytz==2024.2                  # Timezone definitions (IST for market hours)
```

### requirements-dev.txt
```txt
-r requirements.txt

# === Testing ===
pytest==8.3.4                 # Test runner
pytest-asyncio==0.25.0        # Async test support for Motor, httpx, telegram
pytest-cov==6.0.0             # Coverage reporting
pytest-mock==3.14.0           # Mock fixtures
mongomock-motor==0.0.34       # In-memory MongoDB mock for unit tests
fakeredis[lua]==2.26.2        # In-memory Redis mock for unit tests
respx==0.22.0                 # Mock httpx requests (for API mocking)

# === Code Quality ===
black==24.10.0                # Code formatter
ruff==0.8.4                   # Fast linter (replaces flake8, isort, pylint)
mypy==1.14.1                  # Static type checker

# === Dev Tools ===
ipython==8.30.0               # Enhanced REPL for debugging
pre-commit==4.0.1             # Git hooks for lint/format on commit
```

### Why Each Dependency

| Dependency | Why Not Alternatives |
|---|---|
| **FastAPI** over Flask | Async-native (critical for concurrent API calls to yfinance + Claude + TinyFish). Built-in Pydantic validation. Auto-generated OpenAPI docs. Cloud Run FastAPI quickstart. |
| **Motor** over PyMongo | PyMongo is synchronous — blocks the event loop during DB queries. Motor wraps PyMongo for asyncio, essential when handling multiple Telegram messages concurrently. |
| **python-telegram-bot** over aiogram | Larger community, better docs, more examples. Both are async. PTB has a more Pythonic API and better ConversationHandler for multi-step flows. |
| **httpx** over requests/aiohttp | Async-first, requests-compatible API, built-in retry support, HTTP/2. Simpler than aiohttp for client-only usage. |
| **anthropic** over LangChain | Direct API = less abstraction, fewer bugs, smaller dependency tree. LangChain adds complexity without value for a single-LLM pipeline. Prompt templates are simple enough for string formatting. |
| **structlog** over stdlib logging | JSON output for Cloud Logging. Structured context (user_id, ticker, latency). Easy to add fields per-request. |
| **Pydantic Settings** over python-decouple | Type validation on config values at startup. Catches misconfiguration immediately. Consistent with Pydantic models used elsewhere. |
| **pandas-ta** over TA-Lib | Pure Python — no C compilation needed. Same indicators (RSI, MACD, Bollinger). Easier Docker builds and CI. |

---

## 3. Configuration Management

### `src/config/settings.py`
```python
"""Application configuration via Pydantic Settings.

Loads from environment variables with validation. Fails fast on missing required config.
"""
from functools import lru_cache
from pydantic import Field, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )

    # --- App ---
    app_name: str = "StockPulse"
    environment: str = Field(default="development", pattern="^(development|staging|production)$")
    debug: bool = False
    log_level: str = "INFO"

    # --- Telegram ---
    telegram_bot_token: str
    telegram_webhook_url: str = ""  # Empty = polling mode (dev), set for webhook (prod)
    telegram_webhook_secret: str = ""

    # --- MongoDB ---
    mongodb_uri: str = "mongodb://localhost:27017"
    mongodb_database: str = "stockpulse"

    # --- Redis ---
    redis_url: str = "redis://localhost:6379"
    cache_ttl_prices: int = 300        # 5 min for price data
    cache_ttl_fundamentals: int = 86400 # 24h for fundamentals
    cache_ttl_analysis: int = 3600      # 1h for AI analysis
    cache_ttl_news: int = 1800          # 30 min for news

    # --- Claude API ---
    anthropic_api_key: str
    claude_model: str = "claude-sonnet-4-5-20250929"
    claude_max_tokens: int = 4096
    claude_temperature: float = 0.3  # Low temp for factual analysis

    # --- OpenAI (fallback) ---
    openai_api_key: str = ""
    openai_model: str = "gpt-4o-mini"

    # --- TinyFish ---
    tinyfish_api_key: str = ""
    tinyfish_base_url: str = "https://api.tinyfish.ai/v1"
    tinyfish_timeout: int = 30  # seconds

    # --- Financial Modeling Prep ---
    fmp_api_key: str = ""

    # --- Sentry ---
    sentry_dsn: str = ""

    # --- Rate Limits ---
    user_requests_per_minute: int = 10
    user_analyses_per_day_free: int = 3
    user_analyses_per_day_premium: int = 50

    # --- Market Hours (IST) ---
    market_open_hour: int = 9
    market_open_minute: int = 15
    market_close_hour: int = 15
    market_close_minute: int = 30
    morning_brief_hour: int = 7
    morning_brief_minute: int = 0

    # --- Feature Flags ---
    ff_explain_mode: bool = True
    ff_news_digest: bool = True
    ff_price_alerts: bool = False  # Enable in Sprint 3
    ff_tinyfish_enabled: bool = True
    ff_compliance_strict: bool = True  # Never disable in production

    @field_validator("environment")
    @classmethod
    def validate_environment(cls, v: str) -> str:
        if v == "production":
            # Ensure critical config is set for production
            return v
        return v

    @property
    def is_production(self) -> bool:
        return self.environment == "production"

    @property
    def use_webhook(self) -> bool:
        return bool(self.telegram_webhook_url)


@lru_cache
def get_settings() -> Settings:
    """Cached settings singleton."""
    return Settings()
```

### `.env.example`
```bash
# === App ===
ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=DEBUG

# === Telegram ===
TELEGRAM_BOT_TOKEN=your-bot-token-from-botfather
TELEGRAM_WEBHOOK_URL=                # Leave empty for polling (dev)
TELEGRAM_WEBHOOK_SECRET=

# === MongoDB ===
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=stockpulse

# === Redis ===
REDIS_URL=redis://localhost:6379

# === AI ===
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...

# === TinyFish ===
TINYFISH_API_KEY=
TINYFISH_BASE_URL=https://api.tinyfish.ai/v1

# === Financial Modeling Prep ===
FMP_API_KEY=

# === Sentry ===
SENTRY_DSN=
```

### Feature Flags System (`src/config/feature_flags.py`)
```python
"""Simple feature flag system.

Flags are loaded from Settings (env vars). No external service needed for MVP.
Allows toggling features without redeploying — just update env vars and restart.
"""
from src.config.settings import get_settings


def is_enabled(flag_name: str) -> bool:
    """Check if a feature flag is enabled."""
    settings = get_settings()
    attr = f"ff_{flag_name}"
    return getattr(settings, attr, False)


# Convenience accessors
def explain_mode_enabled() -> bool:
    return is_enabled("explain_mode")

def news_digest_enabled() -> bool:
    return is_enabled("news_digest")

def price_alerts_enabled() -> bool:
    return is_enabled("price_alerts")

def tinyfish_enabled() -> bool:
    return is_enabled("tinyfish_enabled")

def compliance_strict() -> bool:
    return is_enabled("compliance_strict")
```

---

## 4. Sprint-by-Sprint Build Plan (17 Days)

### Pre-Sprint (Days -7 to -1) — Before Accelerator

> **Goal**: Walk into the accelerator with a working bot that responds to /start. All infrastructure ready. Zero setup on Day 1.

#### Day -7: GCP + Infrastructure Setup
- [ ] Create GCP project `stockpulse-mvp`, enable billing
- [ ] Enable APIs: Cloud Run, Artifact Registry, Cloud Scheduler, Secret Manager, Cloud Logging
- [ ] Create MongoDB Atlas cluster (M0 free tier), create `stockpulse` database
- [ ] Create Upstash Redis instance (free tier)
- [ ] Register Telegram bot via @BotFather, get token, set bot description/commands
- [ ] Set up GitHub repo, add `.gitignore`, CI workflow

#### Day -6: Project Scaffolding
- [ ] Initialize project structure (all directories, `__init__.py` files)
- [ ] Write `pyproject.toml` with black/ruff/mypy config
- [ ] Write `requirements.txt` and `requirements-dev.txt`
- [ ] Write `Dockerfile` (multi-stage, python:3.12-slim)
- [ ] Write `docker-compose.yml` for local dev (app + MongoDB + Redis)
- [ ] Write `.env.example`, create local `.env`
- [ ] Write `src/config/settings.py` with Pydantic Settings
- [ ] Write `src/utils/logging.py` with structlog config
- [ ] Verify: `docker-compose up` starts all services, app logs "ready"

#### Day -5: Telegram Bot Foundation
- [ ] Write `src/bot/app.py` — Telegram Application builder
- [ ] Write `src/main.py` — FastAPI app with webhook endpoint + polling fallback
- [ ] Write `src/bot/handlers.py` — `/start` command returns welcome message
- [ ] Write `src/bot/formatters.py` — Telegram MarkdownV2 escaping utilities
- [ ] Test locally: send `/start` to bot, receive welcome message
- [ ] Write `src/data/mongodb.py` — Motor client with connection pool
- [ ] Write `src/data/redis_client.py` — Redis client with health check
- [ ] Verify: bot connects to MongoDB and Redis on startup

#### Day -4: User Registration & Data Layer
- [ ] Write `src/models/schemas.py` — User, WatchlistItem models
- [ ] Write `src/data/repositories/user_repo.py` — create_user, get_user, update_preferences
- [ ] Write `src/data/repositories/watchlist_repo.py` — add/remove/list operations
- [ ] Write `src/services/user_service.py` — registration flow logic
- [ ] Update `/start` handler to register user in MongoDB
- [ ] Write `src/bot/conversations.py` — onboarding conversation (name, experience level, first stock)
- [ ] Test: new user sends /start → registered in DB → sees onboarding flow

#### Day -3: Stock Data Integration
- [ ] Write `src/integrations/stock_data.py` — yfinance wrapper
  - `get_price(ticker)` → current price, change, volume
  - `get_fundamentals(ticker)` → P/E, market cap, revenue, margins
  - `get_historical(ticker, period)` → DataFrame
  - `get_info(ticker)` → company name, sector, industry
- [ ] Write `src/data/cache.py` — Redis cache decorator with TTL
- [ ] Add `/data` command handler: `/data RELIANCE` → formatted price + fundamentals
- [ ] Write `src/integrations/nse_client.py` — index data (Nifty 50, Sensex)
- [ ] Run `scripts/seed_stocks.py` — seed top 200 NSE/BSE tickers into MongoDB
- [ ] Test: `/data RELIANCE` returns real price data, cached on second call

#### Day -2: Compliance Foundation
- [ ] Write `src/compliance/banned_phrases.py` — comprehensive phrase list
- [ ] Write `src/compliance/filter.py` — regex + keyword scanner
- [ ] Write `src/compliance/disclaimers.py` — disclaimer templates
- [ ] Write `src/compliance/audit.py` — audit logging to MongoDB
- [ ] Write `src/data/repositories/audit_repo.py` — audit record storage
- [ ] Write basic tests for compliance filter (10+ test cases)
- [ ] Verify: string with "buy RELIANCE" gets flagged, clean text passes

#### Day -1: CI/CD + Deploy Test
- [ ] Write `.github/workflows/ci.yml` — lint + type check + test
- [ ] Write `scripts/deploy.sh` — build, push, deploy to Cloud Run
- [ ] First deploy to Cloud Run (even if minimal)
- [ ] Set up webhook URL in Cloud Run, configure @BotFather webhook
- [ ] Test: send `/start` to bot on Cloud Run — works end to end
- [ ] Set up Sentry, verify error reporting
- [ ] **Checkpoint**: Bot is live on Cloud Run, responds to `/start` and `/data`

---

### Sprint 1 (Days 1-4) — AI Analysis Core

> **Goal**: `/summary RELIANCE` returns an AI-generated stock data summary with source citations and compliance footer. This is the core product.

#### Day 1: Claude API Integration
- **Morning (4h)**:
  - [ ] Write `src/ai/claude_client.py` — Anthropic SDK wrapper
    - `analyze(system_prompt, user_prompt, data)` → structured response
    - Retry logic (3 retries, exponential backoff)
    - Token usage tracking per request
    - Timeout handling (30s default)
  - [ ] Write `src/ai/prompts.py` — First prompt templates:
    - `SYSTEM_PROMPT` — role, constraints, compliance rules
    - `STOCK_ANALYSIS_PROMPT` — template for stock data summary
    - `NEWS_SUMMARY_PROMPT` — template for news digest
  - [ ] Test Claude API call with a sample stock data payload
- **Afternoon (4h)**:
  - [ ] Write `src/ai/structured_output.py` — Pydantic models for AI response:
    - `AnalysisResult`: sections (fundamentals, technicals, news, sentiment_score, confidence)
    - `ComplianceCheck`: flagged_phrases, overall_status
  - [ ] Write `src/ai/fact_checker.py` — compare AI output numbers against source data
  - [ ] Integration test: feed real RELIANCE data → get structured analysis back

#### Day 2: Stock Data + AI Pipeline
- **Morning (4h)**:
  - [ ] Write `src/services/analysis_service.py`:
    1. Fetch price data (yfinance, cached)
    2. Fetch fundamentals (yfinance, cached)
    3. Calculate technical indicators (pandas-ta: RSI, MACD, SMA)
    4. Format data into prompt context
    5. Call Claude for analysis
    6. Run compliance filter on output
    7. Inject disclaimers
    8. Log to audit trail
    9. Return formatted result
  - [ ] Wire up `/summary` command handler to analysis_service
- **Afternoon (4h)**:
  - [ ] Test `/summary RELIANCE` end-to-end
  - [ ] Tune the analysis prompt — iterate on quality:
    - Source citations for every data point
    - No advisory language
    - Clear section structure
    - Confidence indicator
  - [ ] Add explain mode branch in prompt (beginner vs. standard)
  - [ ] Test explain mode toggle via user preferences

#### Day 3: TinyFish News Integration
- **Morning (4h)**:
  - [ ] Write `src/integrations/tinyfish_client.py`:
    - `scrape_news(ticker, sources)` → list of articles
    - `scrape_filing(ticker, exchange)` → filing data
    - Sources: MoneyControl, Economic Times, LiveMint
    - SSE streaming response handling
    - Timeout + retry logic
    - Graceful degradation if TinyFish is down
  - [ ] Test TinyFish scraping on 5 tickers against 3 news sites
- **Afternoon (4h)**:
  - [ ] Integrate TinyFish news into analysis pipeline:
    - Analysis service calls `tinyfish_client.scrape_news()` in parallel with yfinance
    - News articles included in Claude prompt context
    - Source URLs preserved for citations
  - [ ] Write `src/services/news_service.py` — standalone news aggregation
  - [ ] Add `/news` command: `/news RELIANCE` → top 5 news items with summaries
  - [ ] Test: `/summary` now includes recent news in the analysis

#### Day 4: Polish & First Complete Flow
- **Morning (4h)**:
  - [ ] Improve Telegram formatting:
    - Inline keyboards for: "Explain this", "Add to watchlist", "More news"
    - Clean MarkdownV2 output with sections, bold, code blocks
    - Response chunking for long analyses (Telegram 4096 char limit)
  - [ ] Add loading indicator (ChatAction.TYPING while analysis runs)
  - [ ] Handle edge cases: invalid ticker, API timeout, empty data
- **Afternoon (4h)**:
  - [ ] Write `src/bot/callbacks.py` — handle inline keyboard callbacks
  - [ ] Add error handler middleware — user-friendly error messages
  - [ ] Run 20 test analyses across different stocks, review quality
  - [ ] Fix any compliance filter false positives/negatives
  - [ ] **Checkpoint**: `/start`, `/data`, `/summary`, `/news` all working. AI analysis is source-cited, compliant, and formatted.

---

### Sprint 2 (Days 5-8) — Automation & Features

> **Goal**: Morning brief works, watchlist management works, compliance is battle-tested.

#### Day 5: Refine AI Analysis
- **Morning (4h)**:
  - [ ] Prompt engineering iteration:
    - Test 10 stocks across sectors (IT, banking, pharma, small-cap)
    - Identify prompt weaknesses (wrong formatting, missing data, verbose output)
    - Create sector-specific prompt variants if needed
  - [ ] Improve fact-checker: validate P/E, market cap, price against yfinance data
  - [ ] Add confidence scoring logic (high/medium/low based on data completeness)
- **Afternoon (4h)**:
  - [ ] Structured output refinement — ensure Claude consistently returns parseable JSON
  - [ ] Add technical indicator context to prompts (RSI interpretation, MACD signals)
  - [ ] Write 5 unit tests for analysis_service
  - [ ] Performance profiling: measure analysis latency, optimize parallel fetches

#### Day 6: Compliance Battle-Testing
- **Morning (4h)**:
  - [ ] Comprehensive compliance filter testing:
    - Test 50+ advisory phrases ("strong buy", "accumulate", "target ₹2000")
    - Test edge cases ("the stock is a buy" vs "the volume was high at the buy side")
    - Test indirect advisory language ("this looks promising", "undervalued gem")
  - [ ] Add LLM-based compliance check (Claude reviews its own output for advisory tone)
  - [ ] Write compliance audit dashboard query (MongoDB aggregation for audit stats)
- **Afternoon (4h)**:
  - [ ] Set up audit logging pipeline:
    - Every AI input + output logged with timestamp, user_id, ticker, sources
    - Log compliance filter decisions (pass/flag/rewrite)
    - Store in `audit_logs` MongoDB collection with TTL index (90 days)
  - [ ] Test audit trail: run 10 analyses, verify complete audit records

#### Day 7: Morning Market Brief
- **Morning (4h)**:
  - [ ] Write `src/services/market_brief_service.py`:
    - Fetch global cues (US futures via yfinance, Nifty/Sensex)
    - Fetch FII/DII flow data (NSE client)
    - Identify stocks in focus from user watchlists
    - Generate brief via Claude (structured template)
    - Run compliance filter
  - [ ] Create brief template in `prompts.py`
- **Afternoon (4h)**:
  - [ ] Write Cloud Scheduler job config (trigger at 7:00 AM IST)
  - [ ] Write `/brief` endpoint in FastAPI that triggers brief generation
  - [ ] Implement brief delivery: iterate users with watchlists, send personalized brief
  - [ ] Rate-limit delivery (1 msg/sec per Telegram limits)
  - [ ] Test: manually trigger brief, verify delivery to test users

#### Day 8: Watchlist Management
- **Morning (4h)**:
  - [ ] Write `src/services/watchlist_service.py`:
    - `add_stock(user_id, ticker)` — validate ticker, add to watchlist
    - `remove_stock(user_id, ticker)` — remove from watchlist
    - `get_watchlist(user_id)` — return watchlist with current prices
    - Max 20 stocks per free user
  - [ ] Add commands: `/watchlist` (view), `/watch RELIANCE` (add), `/unwatch RELIANCE` (remove)
  - [ ] Add inline keyboard for watchlist management
- **Afternoon (4h)**:
  - [ ] Wire watchlist into morning brief (personalized stocks in focus)
  - [ ] Add "Add to watchlist" button to `/summary` and `/data` responses
  - [ ] Write `/help` command with all available commands
  - [ ] **Checkpoint**: Bot has daily brief, watchlists, refined AI analysis. Core product is complete.

---

### Sprint 3 (Days 9-12) — UX Polish & Advanced Features

> **Goal**: Explain mode, inline keyboards, alert system, smooth user experience.

#### Day 9: Explain Mode + User Preferences
- **Morning (4h)**:
  - [ ] Implement explain mode toggle:
    - `/settings` command with inline keyboard for preferences
    - Toggle: Standard Mode / Beginner Mode
    - Stored in user document in MongoDB
  - [ ] Modify analysis prompts to include/exclude jargon explanations based on mode
  - [ ] Test both modes for 5 stocks — verify explain mode adds clear definitions
- **Afternoon (4h)**:
  - [ ] Add user preference: notification frequency (realtime / daily digest / off)
  - [ ] Add user preference: preferred analysis depth (brief / standard / detailed)
  - [ ] Write `/settings` handler with multi-page inline keyboard
  - [ ] Store all preferences in MongoDB user document

#### Day 10: Watchlist Digest & Inline UX
- **Morning (4h)**:
  - [ ] Implement watchlist digest:
    - Daily summary of all watchlist stocks (price change, volume, key news)
    - Delivered at user-specified time or default 6 PM IST
    - Uses parallel yfinance fetches for speed
  - [ ] Cloud Scheduler job for evening digest (6:00 PM IST)
- **Afternoon (4h)**:
  - [ ] Improve inline keyboard UX across all commands:
    - `/data RELIANCE` → buttons: [Full Summary] [Add to Watchlist] [News] [Chart]
    - `/summary` → buttons: [Explain This] [Add to Watchlist] [Share]
    - `/watchlist` → each stock has [Summary] [Remove] buttons
  - [ ] Add conversation flow for first-time users (guided tour of features)

#### Day 11: Price Alert System
- **Morning (4h)**:
  - [ ] Write `src/services/alert_service.py`:
    - `create_alert(user_id, ticker, target_price, direction)` → save to Redis + MongoDB
    - `check_alerts()` → compare current prices against all active alerts
    - `trigger_alert(alert)` → send Telegram notification with context
  - [ ] Add `/alert RELIANCE 2800 above` command
  - [ ] Store alerts in Redis sorted set (price as score) for fast range checks
- **Afternoon (4h)**:
  - [ ] Write alert checker background task:
    - Runs every 5 minutes during market hours
    - Batch fetches prices for all alert tickers
    - Triggers notifications for matched alerts
    - Includes brief context: "RELIANCE hit ₹2,800 (+2.1%). RSI: 68."
  - [ ] Add `/alerts` command to list active alerts
  - [ ] Add inline keyboard to manage alerts (delete, modify)
  - [ ] Enable `ff_price_alerts` feature flag

#### Day 12: Error Handling & Edge Cases
- **Morning (4h)**:
  - [ ] Comprehensive error handling audit:
    - What happens when yfinance is down? → Graceful error message + fallback to cached data
    - What happens when Claude API times out? → Retry, then "Analysis temporarily unavailable"
    - What happens when TinyFish fails? → Skip news section, deliver analysis without news
    - What happens with invalid tickers? → "Ticker not found. Did you mean X?"
    - What happens when user hits rate limit? → "You've used 3/3 free analyses today"
  - [ ] Add retry decorators to all external API calls
- **Afternoon (4h)**:
  - [ ] Add ticker fuzzy matching (user types "RELIANCE" → resolve to "RELIANCE.NS")
  - [ ] Add command aliases (/s for /summary, /d for /data, /n for /news)
  - [ ] Write user-facing error messages (friendly, not stack traces)
  - [ ] **Checkpoint**: All features working, polished UX, error handling complete.

---

### Sprint 4 (Days 13-17) — Demo Prep & Hardening

> **Goal**: Demo-ready product. Reliable, fast, impressive.

#### Day 13: End-to-End Testing
- [ ] Write integration tests for all command handlers
- [ ] Write test for full analysis pipeline (mock APIs, verify output structure)
- [ ] Test compliance filter with 100 sample outputs — measure false positive rate
- [ ] Test with 5 real users (friends) — collect feedback
- [ ] Fix all bugs found in testing

#### Day 14: Performance Optimization
- [ ] Profile analysis pipeline — identify bottleneck (likely Claude API latency)
- [ ] Implement parallel data fetching:
  - yfinance + TinyFish + nse_client all fetched concurrently with `asyncio.gather`
  - Total analysis time target: <10 seconds
- [ ] Add Redis caching for analysis results (1h TTL)
- [ ] Pre-warm cache: run analysis for top 30 stocks during off-market hours
- [ ] Optimize MongoDB queries (add indexes: user_id, ticker, created_at)

#### Day 15: Pre-Compute & Demo Stocks
- [ ] Write `scripts/precompute_analysis.py`:
  - Run full analysis for top 30 Nifty 50 stocks
  - Store results in MongoDB with 24h TTL
  - These serve as instant responses for demo
- [ ] Create "demo mode" — pre-computed responses for demo stocks
- [ ] Prepare 5 demo scenarios:
  1. New user onboarding → /start → watchlist setup
  2. Stock analysis → /summary RELIANCE → source-cited analysis
  3. News digest → /news TCS → TinyFish-powered news
  4. Morning brief → show automated delivery
  5. Explain mode → toggle beginner mode, show difference
- [ ] Test each demo scenario 3 times — must work flawlessly

#### Day 16: Demo Video Recording
- [ ] Set up screen recording (OBS / macOS screen capture)
- [ ] Record 2-3 minute demo video following the script:
  - 0:00-0:20 — Hook: "210M Indians invest. Most rely on unreliable tips."
  - 0:20-0:50 — Live demo: `/summary RELIANCE` in Telegram
  - 0:50-1:20 — Behind the scenes: TinyFish scraping + Claude synthesis
  - 1:20-1:50 — Features montage: brief, news, explain, watchlist
  - 1:50-2:20 — Market opportunity: TAM, pricing, traction
  - 2:20-2:40 — TinyFish integration depth: "40%+ of our data pipeline"
  - 2:40-3:00 — CTA: "StockPulse. Market data intelligence, in your Telegram."
- [ ] Edit video, add captions, export
- [ ] Post on X/Twitter with #TinyFish

#### Day 17: Buffer & Final Polish
- [ ] Fix any remaining bugs from user testing
- [ ] Update bot description and commands list in @BotFather
- [ ] Write bot /help text with all commands and examples
- [ ] Final compliance audit — review 20 random outputs
- [ ] Update meta.md status
- [ ] **SHIP IT**: Bot is live, demo is recorded, ready for accelerator review

---

## 5. Code Scaffolding

### a. `src/main.py` — FastAPI App + Webhook
```python
"""FastAPI application entry point.

Handles Telegram webhook, health checks, and scheduled task endpoints.
"""
import structlog
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request, Response

from src.config.settings import get_settings
from src.bot.app import create_bot_app
from src.data.mongodb import connect_db, close_db
from src.data.redis_client import connect_redis, close_redis
from src.utils.logging import setup_logging

logger = structlog.get_logger()
settings = get_settings()


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Manage startup/shutdown lifecycle."""
    setup_logging(settings.log_level)
    logger.info("starting_stockpulse", environment=settings.environment)

    # Connect databases
    await connect_db()
    await connect_redis()

    # Initialize Telegram bot
    bot_app = create_bot_app()
    app.state.bot_app = bot_app

    if settings.use_webhook:
        await bot_app.initialize()
        await bot_app.start()
        logger.info("bot_webhook_mode", url=settings.telegram_webhook_url)
    else:
        await bot_app.initialize()
        await bot_app.start()
        await bot_app.updater.start_polling()
        logger.info("bot_polling_mode")

    yield

    # Shutdown
    if not settings.use_webhook:
        await bot_app.updater.stop()
    await bot_app.stop()
    await bot_app.shutdown()
    await close_redis()
    await close_db()
    logger.info("stockpulse_shutdown")


app = FastAPI(
    title="StockPulse",
    version="0.1.0",
    lifespan=lifespan,
)


@app.post("/webhook")
async def telegram_webhook(request: Request) -> Response:
    """Receive Telegram updates via webhook."""
    bot_app = request.app.state.bot_app
    update = await request.json()
    await bot_app.process_update(
        bot_app.update_queue,
        update,
    )
    return Response(status_code=200)


@app.get("/health")
async def health_check():
    """Health check for Cloud Run."""
    return {"status": "ok", "service": "stockpulse"}


@app.post("/trigger/morning-brief")
async def trigger_morning_brief(request: Request):
    """Triggered by Cloud Scheduler at 7 AM IST."""
    from src.services.market_brief_service import MarketBriefService
    service = MarketBriefService()
    count = await service.generate_and_deliver()
    return {"status": "ok", "users_notified": count}


@app.post("/trigger/check-alerts")
async def trigger_check_alerts(request: Request):
    """Triggered by Cloud Scheduler every 5 min during market hours."""
    from src.services.alert_service import AlertService
    service = AlertService()
    triggered = await service.check_and_trigger()
    return {"status": "ok", "alerts_triggered": triggered}
```

### b. `src/bot/handlers.py` — Telegram Command Handlers
```python
"""Telegram bot command handlers.

Each handler: validates input → calls service → formats response → sends.
"""
import structlog
from telegram import Update
from telegram.ext import ContextTypes
from telegram.constants import ChatAction

from src.services.analysis_service import AnalysisService
from src.services.news_service import NewsService
from src.services.user_service import UserService
from src.services.watchlist_service import WatchlistService
from src.bot.formatters import format_analysis, format_price, format_news, format_watchlist
from src.config.feature_flags import news_digest_enabled

logger = structlog.get_logger()

analysis_service = AnalysisService()
news_service = NewsService()
user_service = UserService()
watchlist_service = WatchlistService()


async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /start — register user and show welcome."""
    user = update.effective_user
    chat_id = update.effective_chat.id

    await user_service.register_user(
        telegram_id=user.id,
        chat_id=chat_id,
        username=user.username,
        first_name=user.first_name,
    )

    welcome = (
        f"Welcome to *StockPulse*, {user.first_name}\\! 📊\n\n"
        "I aggregate and summarize stock market data from multiple sources "
        "— fundamentals, technicals, news, and sentiment — delivered right here\\.\n\n"
        "*Commands:*\n"
        "/data TICKER — Price \\& fundamentals\n"
        "/summary TICKER — AI\\-powered data summary\n"
        "/news TICKER — Latest news digest\n"
        "/watchlist — Manage your watchlist\n"
        "/settings — Your preferences\n"
        "/help — All commands\n\n"
        "_Not investment advice\\. For informational purposes only\\._"
    )
    await update.message.reply_text(welcome, parse_mode="MarkdownV2")
    logger.info("user_registered", telegram_id=user.id, username=user.username)


async def data_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /data TICKER — return price and fundamentals."""
    if not context.args:
        await update.message.reply_text("Usage: /data TICKER\nExample: /data RELIANCE")
        return

    ticker = context.args[0].upper()
    await update.message.chat.send_action(ChatAction.TYPING)

    try:
        from src.integrations.stock_data import StockDataClient
        client = StockDataClient()
        price_data = await client.get_price(ticker)
        fundamentals = await client.get_fundamentals(ticker)

        response = format_price(ticker, price_data, fundamentals)
        await update.message.reply_text(response, parse_mode="MarkdownV2")
        logger.info("data_served", ticker=ticker, user_id=update.effective_user.id)
    except Exception as e:
        logger.error("data_command_error", ticker=ticker, error=str(e))
        await update.message.reply_text(f"Could not fetch data for {ticker}. Please check the ticker and try again.")


async def summary_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /summary TICKER — AI-powered stock data summary."""
    if not context.args:
        await update.message.reply_text("Usage: /summary TICKER\nExample: /summary RELIANCE")
        return

    ticker = context.args[0].upper()
    user_id = update.effective_user.id
    await update.message.chat.send_action(ChatAction.TYPING)

    try:
        user = await user_service.get_user(user_id)
        explain_mode = user.get("explain_mode", False) if user else False

        result = await analysis_service.analyze_stock(
            ticker=ticker,
            user_id=user_id,
            explain_mode=explain_mode,
        )

        response = format_analysis(result)
        # Telegram message limit is 4096 chars — split if needed
        if len(response) > 4000:
            chunks = [response[i:i+4000] for i in range(0, len(response), 4000)]
            for chunk in chunks:
                await update.message.reply_text(chunk, parse_mode="MarkdownV2")
        else:
            await update.message.reply_text(response, parse_mode="MarkdownV2")

        logger.info("analysis_served", ticker=ticker, user_id=user_id, explain=explain_mode)
    except Exception as e:
        logger.error("summary_command_error", ticker=ticker, error=str(e))
        await update.message.reply_text("Analysis temporarily unavailable. Please try again in a moment.")


async def news_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /news TICKER — latest news digest."""
    if not news_digest_enabled():
        await update.message.reply_text("News digest is coming soon!")
        return

    if not context.args:
        await update.message.reply_text("Usage: /news TICKER\nExample: /news TCS")
        return

    ticker = context.args[0].upper()
    await update.message.chat.send_action(ChatAction.TYPING)

    try:
        articles = await news_service.get_news_digest(ticker, limit=5)
        response = format_news(ticker, articles)
        await update.message.reply_text(response, parse_mode="MarkdownV2")
        logger.info("news_served", ticker=ticker, user_id=update.effective_user.id)
    except Exception as e:
        logger.error("news_command_error", ticker=ticker, error=str(e))
        await update.message.reply_text(f"Could not fetch news for {ticker}. Please try again.")


async def watchlist_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /watchlist — show user's watchlist."""
    user_id = update.effective_user.id
    items = await watchlist_service.get_watchlist(user_id)

    if not items:
        await update.message.reply_text(
            "Your watchlist is empty\\.\n\n"
            "Add stocks: /watch TICKER\n"
            "Example: /watch RELIANCE",
            parse_mode="MarkdownV2",
        )
        return

    response = await format_watchlist(items)
    await update.message.reply_text(response, parse_mode="MarkdownV2")


async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /help — list all commands."""
    help_text = (
        "*StockPulse Commands*\n\n"
        "📊 *Data & Analysis*\n"
        "/data TICKER — Price, volume, key ratios\n"
        "/summary TICKER — AI\\-powered data summary\n"
        "/news TICKER — Latest news digest\n\n"
        "📋 *Watchlist*\n"
        "/watchlist — View your watchlist\n"
        "/watch TICKER — Add to watchlist\n"
        "/unwatch TICKER — Remove from watchlist\n\n"
        "🔔 *Alerts*\n"
        "/alert TICKER PRICE above/below — Set price alert\n"
        "/alerts — View active alerts\n\n"
        "⚙️ *Settings*\n"
        "/settings — Preferences \\& explain mode\n"
        "/help — This message\n\n"
        "_StockPulse aggregates publicly available market data\\. "
        "Not investment advice\\._"
    )
    await update.message.reply_text(help_text, parse_mode="MarkdownV2")
```

### c. `src/services/analysis_service.py` — Analysis Pipeline
```python
"""Stock analysis pipeline orchestrator.

Pipeline: Fetch data → Scrape news → Calculate indicators → AI synthesis → Compliance check → Format
"""
import asyncio
import time
import structlog
from typing import Any

from src.integrations.stock_data import StockDataClient
from src.integrations.tinyfish_client import TinyFishClient
from src.ai.claude_client import ClaudeClient
from src.ai.prompts import STOCK_ANALYSIS_PROMPT, STOCK_ANALYSIS_EXPLAIN_PROMPT
from src.ai.fact_checker import FactChecker
from src.compliance.filter import ComplianceFilter
from src.compliance.disclaimers import get_disclaimer
from src.compliance.audit import AuditLogger
from src.data.cache import cached
from src.config.settings import get_settings
from src.config.feature_flags import tinyfish_enabled, compliance_strict

logger = structlog.get_logger()
settings = get_settings()


class AnalysisService:
    def __init__(self):
        self.stock_client = StockDataClient()
        self.tinyfish = TinyFishClient()
        self.claude = ClaudeClient()
        self.compliance = ComplianceFilter()
        self.fact_checker = FactChecker()
        self.audit = AuditLogger()

    async def analyze_stock(
        self,
        ticker: str,
        user_id: int,
        explain_mode: bool = False,
    ) -> dict[str, Any]:
        """Run the full analysis pipeline for a stock ticker."""
        start_time = time.time()
        log = logger.bind(ticker=ticker, user_id=user_id)

        # Phase 1: Parallel data fetching
        tasks = [
            self.stock_client.get_price(ticker),
            self.stock_client.get_fundamentals(ticker),
            self.stock_client.get_historical(ticker, period="3mo"),
        ]
        if tinyfish_enabled():
            tasks.append(self.tinyfish.scrape_news(ticker))

        results = await asyncio.gather(*tasks, return_exceptions=True)

        price_data = results[0] if not isinstance(results[0], Exception) else {}
        fundamentals = results[1] if not isinstance(results[1], Exception) else {}
        historical = results[2] if not isinstance(results[2], Exception) else None
        news_articles = results[3] if len(results) > 3 and not isinstance(results[3], Exception) else []

        if isinstance(results[0], Exception):
            log.error("price_fetch_failed", error=str(results[0]))
        if isinstance(results[1], Exception):
            log.error("fundamentals_fetch_failed", error=str(results[1]))

        # Phase 2: Calculate technical indicators
        technicals = {}
        if historical is not None:
            technicals = self._calculate_technicals(historical)

        # Phase 3: Build prompt context
        context = self._build_context(ticker, price_data, fundamentals, technicals, news_articles)

        # Phase 4: AI synthesis
        prompt_template = STOCK_ANALYSIS_EXPLAIN_PROMPT if explain_mode else STOCK_ANALYSIS_PROMPT
        prompt = prompt_template.format(**context)

        ai_response = await self.claude.analyze(
            system_prompt=self._system_prompt(),
            user_prompt=prompt,
        )

        # Phase 5: Fact checking
        fact_check = self.fact_checker.verify(ai_response, price_data, fundamentals)
        if not fact_check.passed:
            log.warning("fact_check_failed", issues=fact_check.issues)

        # Phase 6: Compliance filtering
        filtered = self.compliance.filter_output(ai_response)
        if filtered.was_modified:
            log.info("compliance_filtered", removed_phrases=filtered.removed_phrases)

        # Phase 7: Add disclaimer
        final_text = filtered.text + "\n\n" + get_disclaimer()

        # Phase 8: Audit logging
        elapsed = time.time() - start_time
        await self.audit.log_analysis(
            user_id=user_id,
            ticker=ticker,
            input_data=context,
            ai_output=ai_response,
            filtered_output=final_text,
            compliance_status=filtered.status,
            sources=self._extract_sources(price_data, news_articles),
            latency_ms=int(elapsed * 1000),
        )

        log.info("analysis_complete", latency_s=round(elapsed, 2))

        return {
            "ticker": ticker,
            "analysis": final_text,
            "confidence": fact_check.confidence,
            "sources": self._extract_sources(price_data, news_articles),
            "compliance_status": filtered.status,
            "latency_ms": int(elapsed * 1000),
        }

    def _calculate_technicals(self, df) -> dict:
        """Calculate technical indicators from historical price data."""
        import pandas_ta as ta

        technicals = {}
        if len(df) >= 14:
            rsi = ta.rsi(df["Close"], length=14)
            technicals["rsi"] = round(rsi.iloc[-1], 2) if rsi is not None and len(rsi) > 0 else None

        if len(df) >= 26:
            macd = ta.macd(df["Close"])
            if macd is not None:
                technicals["macd"] = round(macd.iloc[-1, 0], 4) if len(macd) > 0 else None
                technicals["macd_signal"] = round(macd.iloc[-1, 1], 4) if len(macd) > 0 else None

        if len(df) >= 20:
            sma_20 = ta.sma(df["Close"], length=20)
            technicals["sma_20"] = round(sma_20.iloc[-1], 2) if sma_20 is not None else None

        if len(df) >= 50:
            sma_50 = ta.sma(df["Close"], length=50)
            technicals["sma_50"] = round(sma_50.iloc[-1], 2) if sma_50 is not None else None

        return technicals

    def _build_context(self, ticker, price_data, fundamentals, technicals, news_articles) -> dict:
        """Build the prompt context dictionary."""
        return {
            "ticker": ticker,
            "company_name": fundamentals.get("name", ticker),
            "sector": fundamentals.get("sector", "N/A"),
            "current_price": price_data.get("current_price", "N/A"),
            "day_change": price_data.get("day_change", "N/A"),
            "day_change_pct": price_data.get("day_change_pct", "N/A"),
            "volume": price_data.get("volume", "N/A"),
            "market_cap": fundamentals.get("market_cap", "N/A"),
            "pe_ratio": fundamentals.get("pe_ratio", "N/A"),
            "pb_ratio": fundamentals.get("pb_ratio", "N/A"),
            "dividend_yield": fundamentals.get("dividend_yield", "N/A"),
            "fifty_two_week_high": fundamentals.get("fifty_two_week_high", "N/A"),
            "fifty_two_week_low": fundamentals.get("fifty_two_week_low", "N/A"),
            "rsi": technicals.get("rsi", "N/A"),
            "macd": technicals.get("macd", "N/A"),
            "sma_20": technicals.get("sma_20", "N/A"),
            "sma_50": technicals.get("sma_50", "N/A"),
            "news_items": "\n".join(
                f"- [{a['title']}]({a['url']}) — {a.get('summary', '')}"
                for a in news_articles[:5]
            ) if news_articles else "No recent news available.",
        }

    def _system_prompt(self) -> str:
        return (
            "You are StockPulse, a financial data aggregator and summarizer. "
            "You present factual market data with source citations. "
            "You NEVER provide investment advice, recommendations, or predictions. "
            "You NEVER use words like: buy, sell, hold, recommend, target price, top pick, undervalued, overvalued. "
            "You present data and let users draw their own conclusions. "
            "Always cite data sources. Include a confidence level (High/Medium/Low) based on data completeness. "
            "Format output in clear sections with markdown."
        )

    def _extract_sources(self, price_data, news_articles) -> list[str]:
        sources = ["Yahoo Finance (price data)"]
        if news_articles:
            sources.append("TinyFish Web Agent (news scraping)")
            sources.extend(a.get("source", "") for a in news_articles[:3] if a.get("source"))
        return sources
```

### d. `src/integrations/stock_data.py` — yfinance Wrapper
```python
"""Stock data client wrapping yfinance.

Handles Indian stock ticker resolution (RELIANCE → RELIANCE.NS),
caching, and error handling for unreliable unofficial API.
"""
import yfinance as yf
import structlog
from typing import Any

from src.data.cache import cached
from src.config.settings import get_settings

logger = structlog.get_logger()
settings = get_settings()

# Indian exchange suffixes
NSE_SUFFIX = ".NS"
BSE_SUFFIX = ".BO"


def resolve_ticker(ticker: str) -> str:
    """Resolve user-friendly ticker to yfinance format.

    RELIANCE → RELIANCE.NS
    RELIANCE.NS → RELIANCE.NS (already resolved)
    AAPL → AAPL (no suffix for US stocks)
    """
    ticker = ticker.upper().strip()
    if ticker.endswith((".NS", ".BO")):
        return ticker
    # Try NSE first for Indian stocks
    return f"{ticker}{NSE_SUFFIX}"


class StockDataClient:

    @cached(ttl=settings.cache_ttl_prices, prefix="price")
    async def get_price(self, ticker: str) -> dict[str, Any]:
        """Fetch current price data."""
        resolved = resolve_ticker(ticker)
        stock = yf.Ticker(resolved)
        info = stock.fast_info

        return {
            "current_price": round(info.last_price, 2) if hasattr(info, "last_price") else None,
            "previous_close": round(info.previous_close, 2) if hasattr(info, "previous_close") else None,
            "day_change": round(info.last_price - info.previous_close, 2) if hasattr(info, "last_price") else None,
            "day_change_pct": round(
                ((info.last_price - info.previous_close) / info.previous_close) * 100, 2
            ) if hasattr(info, "last_price") and info.previous_close else None,
            "volume": info.last_volume if hasattr(info, "last_volume") else None,
            "market_cap": info.market_cap if hasattr(info, "market_cap") else None,
            "currency": info.currency if hasattr(info, "currency") else "INR",
        }

    @cached(ttl=settings.cache_ttl_fundamentals, prefix="fundamentals")
    async def get_fundamentals(self, ticker: str) -> dict[str, Any]:
        """Fetch fundamental data."""
        resolved = resolve_ticker(ticker)
        stock = yf.Ticker(resolved)
        info = stock.info

        return {
            "name": info.get("longName", ticker),
            "sector": info.get("sector", "N/A"),
            "industry": info.get("industry", "N/A"),
            "pe_ratio": round(info.get("trailingPE", 0), 2) if info.get("trailingPE") else None,
            "forward_pe": round(info.get("forwardPE", 0), 2) if info.get("forwardPE") else None,
            "pb_ratio": round(info.get("priceToBook", 0), 2) if info.get("priceToBook") else None,
            "dividend_yield": round(info.get("dividendYield", 0) * 100, 2) if info.get("dividendYield") else None,
            "market_cap": info.get("marketCap"),
            "fifty_two_week_high": info.get("fiftyTwoWeekHigh"),
            "fifty_two_week_low": info.get("fiftyTwoWeekLow"),
            "revenue": info.get("totalRevenue"),
            "profit_margin": round(info.get("profitMargins", 0) * 100, 2) if info.get("profitMargins") else None,
            "debt_to_equity": info.get("debtToEquity"),
            "roe": round(info.get("returnOnEquity", 0) * 100, 2) if info.get("returnOnEquity") else None,
            "beta": round(info.get("beta", 0), 2) if info.get("beta") else None,
        }

    async def get_historical(self, ticker: str, period: str = "3mo") -> Any:
        """Fetch historical price data as DataFrame."""
        resolved = resolve_ticker(ticker)
        stock = yf.Ticker(resolved)
        df = stock.history(period=period)
        return df if not df.empty else None

    async def get_info(self, ticker: str) -> dict[str, Any]:
        """Fetch basic company info."""
        resolved = resolve_ticker(ticker)
        stock = yf.Ticker(resolved)
        info = stock.info
        return {
            "name": info.get("longName", ticker),
            "sector": info.get("sector"),
            "industry": info.get("industry"),
            "website": info.get("website"),
            "description": info.get("longBusinessSummary", "")[:500],
        }
```

### e. `src/integrations/tinyfish_client.py` — TinyFish Web Agent
```python
"""TinyFish Web Agent API client.

Scrapes financial news, filings, and sentiment from Indian financial sites
that lack proper APIs: MoneyControl, Economic Times, LiveMint, BSE filings.
"""
import httpx
import structlog
from typing import Any

from src.config.settings import get_settings
from src.config.feature_flags import tinyfish_enabled
from src.data.cache import cached

logger = structlog.get_logger()
settings = get_settings()

# Target sites for Indian financial news
NEWS_SOURCES = {
    "moneycontrol": "https://www.moneycontrol.com",
    "economic_times": "https://economictimes.indiatimes.com",
    "livemint": "https://www.livemint.com",
}

FILING_SOURCES = {
    "bse": "https://www.bseindia.com",
    "nse": "https://www.nseindia.com",
}


class TinyFishClient:

    def __init__(self):
        self.base_url = settings.tinyfish_base_url
        self.api_key = settings.tinyfish_api_key
        self.timeout = settings.tinyfish_timeout
        self.client = httpx.AsyncClient(
            base_url=self.base_url,
            headers={"Authorization": f"Bearer {self.api_key}"},
            timeout=self.timeout,
        )

    @cached(ttl=settings.cache_ttl_news, prefix="tinyfish_news")
    async def scrape_news(self, ticker: str, max_articles: int = 5) -> list[dict[str, Any]]:
        """Scrape latest news for a stock from Indian financial sites."""
        if not tinyfish_enabled() or not self.api_key:
            logger.debug("tinyfish_disabled_or_no_key")
            return []

        articles = []
        for source_name, base_url in NEWS_SOURCES.items():
            try:
                result = await self._scrape_site(
                    goal=f"Find the latest 3 news articles about {ticker} stock on {base_url}. "
                         f"Return the headline, URL, publication date, and a 1-sentence summary for each.",
                    start_url=base_url,
                )
                if result and "articles" in result:
                    for article in result["articles"][:3]:
                        articles.append({
                            "title": article.get("headline", ""),
                            "url": article.get("url", ""),
                            "source": source_name,
                            "date": article.get("date", ""),
                            "summary": article.get("summary", ""),
                        })
            except Exception as e:
                logger.warning("tinyfish_scrape_failed", source=source_name, ticker=ticker, error=str(e))
                continue

        # Sort by date, return top N
        articles.sort(key=lambda x: x.get("date", ""), reverse=True)
        return articles[:max_articles]

    async def scrape_filings(self, ticker: str, exchange: str = "bse") -> list[dict[str, Any]]:
        """Scrape recent corporate filings from BSE/NSE."""
        if not tinyfish_enabled() or not self.api_key:
            return []

        source_url = FILING_SOURCES.get(exchange, FILING_SOURCES["bse"])
        try:
            result = await self._scrape_site(
                goal=f"Find the latest 3 corporate filings or announcements for {ticker} on {source_url}. "
                     f"Return the filing type, date, subject, and download URL.",
                start_url=source_url,
            )
            return result.get("filings", []) if result else []
        except Exception as e:
            logger.error("tinyfish_filing_scrape_failed", ticker=ticker, error=str(e))
            return []

    async def scrape_sentiment(self, ticker: str) -> dict[str, Any]:
        """Scrape social sentiment from forums and social media."""
        if not tinyfish_enabled() or not self.api_key:
            return {}

        try:
            result = await self._scrape_site(
                goal=f"Search for recent discussions about {ticker} stock on social media and forums. "
                     f"Summarize the overall sentiment (bullish/bearish/neutral) and key themes.",
                start_url="https://x.com",
            )
            return result if result else {}
        except Exception as e:
            logger.warning("tinyfish_sentiment_failed", ticker=ticker, error=str(e))
            return {}

    async def _scrape_site(self, goal: str, start_url: str) -> dict[str, Any] | None:
        """Execute a TinyFish Web Agent task."""
        try:
            response = await self.client.post(
                "/agent/run",
                json={
                    "goal": goal,
                    "start_url": start_url,
                    "output_format": "json",
                    "max_steps": 10,
                    "stealth_mode": True,
                },
            )
            response.raise_for_status()
            return response.json().get("result")
        except httpx.TimeoutException:
            logger.warning("tinyfish_timeout", goal=goal[:100])
            return None
        except httpx.HTTPStatusError as e:
            logger.error("tinyfish_http_error", status=e.response.status_code, goal=goal[:100])
            return None

    async def close(self):
        await self.client.aclose()
```

### f. `src/ai/prompts.py` — Prompt Templates
```python
"""Prompt templates for Claude API calls.

All prompts enforce data-only framing. No advisory language.
Templates use Python string formatting with named placeholders.
"""

# === System Prompts ===

SYSTEM_PROMPT_ANALYSIS = """You are StockPulse, a financial data aggregation and summarization engine.

CRITICAL RULES:
1. You ONLY present factual data with source citations. You NEVER advise, recommend, or predict.
2. NEVER use these words/phrases: buy, sell, hold, recommend, target price, top pick, undervalued, overvalued, strong, accumulate, avoid, exit, entry point, upside, downside potential, should, must, consider buying/selling.
3. Every data point must cite its source (e.g., "P/E: 25.3 [Yahoo Finance]").
4. Include a data confidence level: HIGH (all sources available), MEDIUM (some data missing), LOW (limited data).
5. Present data neutrally. Let the reader interpret.
6. If data is unavailable, say "Data not available" — never guess or interpolate.
7. Format with clear markdown sections, bold key figures, and bullet points."""

# === Stock Analysis Templates ===

STOCK_ANALYSIS_PROMPT = """Summarize the following market data for {ticker} ({company_name}):

**PRICE DATA** [Source: Yahoo Finance]
- Current Price: ₹{current_price}
- Day Change: ₹{day_change} ({day_change_pct}%)
- Volume: {volume}

**FUNDAMENTALS** [Source: Yahoo Finance]
- Market Cap: {market_cap}
- P/E Ratio: {pe_ratio}
- P/B Ratio: {pb_ratio}
- Dividend Yield: {dividend_yield}%
- 52-Week Range: ₹{fifty_two_week_low} — ₹{fifty_two_week_high}
- Sector: {sector}

**TECHNICAL INDICATORS** [Source: Calculated from Yahoo Finance historical data]
- RSI (14): {rsi}
- MACD: {macd}
- 20-Day SMA: ₹{sma_20}
- 50-Day SMA: ₹{sma_50}

**RECENT NEWS** [Source: TinyFish Web Agent]
{news_items}

Generate a structured data summary with these sections:
1. **Overview** — Company name, sector, current price context (vs 52-week range)
2. **Fundamental Snapshot** — Key ratios with sector context where available
3. **Technical Position** — What the indicators show (factual description only)
4. **Recent Developments** — Summary of news with source links
5. **Data Confidence** — HIGH/MEDIUM/LOW based on data completeness

Keep the summary concise (under 300 words). Cite sources for every data point."""


STOCK_ANALYSIS_EXPLAIN_PROMPT = """Summarize the following market data for {ticker} ({company_name}).
This is for a beginner investor — explain financial terms in simple language.

**PRICE DATA** [Source: Yahoo Finance]
- Current Price: ₹{current_price}
- Day Change: ₹{day_change} ({day_change_pct}%)
- Volume: {volume}

**FUNDAMENTALS** [Source: Yahoo Finance]
- Market Cap: {market_cap}
- P/E Ratio: {pe_ratio}
- P/B Ratio: {pb_ratio}
- Dividend Yield: {dividend_yield}%
- 52-Week Range: ₹{fifty_two_week_low} — ₹{fifty_two_week_high}
- Sector: {sector}

**TECHNICAL INDICATORS** [Source: Calculated from Yahoo Finance historical data]
- RSI (14): {rsi}
- MACD: {macd}
- 20-Day SMA: ₹{sma_20}
- 50-Day SMA: ₹{sma_50}

**RECENT NEWS** [Source: TinyFish Web Agent]
{news_items}

Generate a beginner-friendly data summary with these sections:
1. **What is {company_name}?** — Brief company description and sector
2. **Price Check** — Current price in context. Explain what 52-week range means.
3. **Key Numbers Explained** — Each ratio with a plain-English explanation:
   - P/E: "You're paying ₹X for every ₹1 of earnings"
   - P/B: "The stock trades at X times the company's book value"
   - Dividend Yield: "The company pays X% of its stock price as annual dividends"
4. **Chart Signals** — What RSI and MACD mean in simple terms
5. **What's in the News** — Recent developments in plain language
6. **Data Confidence** — HIGH/MEDIUM/LOW

Keep it under 400 words. Cite sources. Never use jargon without explaining it."""


# === News Digest Template ===

NEWS_DIGEST_PROMPT = """Summarize these news articles about {ticker} ({company_name}) for a stock market investor:

{news_items}

Create a concise news digest:
1. Number each item (1-5)
2. One sentence summary per article
3. Include source name and link
4. End with a 1-sentence "Key Takeaway" that captures the overall news sentiment (without any advisory language)

Keep it under 200 words. Be factual. Never advise or recommend."""


# === Morning Brief Template ===

MORNING_BRIEF_PROMPT = """Generate a morning market brief based on this data:

**GLOBAL CUES**
{global_cues}

**INDIAN INDICES**
{indian_indices}

**FII/DII FLOWS**
{fii_dii_data}

**WATCHLIST STOCKS IN FOCUS**
{watchlist_highlights}

Create a concise morning brief:
1. **Global Overview** — Key overnight moves, what they signal for Indian markets (factual only)
2. **Market Open Setup** — Index levels, pre-market indicators
3. **Institutional Activity** — FII/DII flow summary
4. **Your Watchlist** — Notable moves or news for the user's stocks
5. **Key Events Today** — Earnings, events, macro data releases

Keep it under 250 words. Factual, source-cited, no advisory language."""
```

### g. `src/compliance/filter.py` — Compliance Filter Engine
```python
"""Compliance filter engine.

Screens all AI-generated output for advisory language before delivery to users.
Three-layer approach: regex patterns → keyword match → optional LLM review.
"""
import re
import structlog
from dataclasses import dataclass, field

from src.compliance.banned_phrases import BANNED_PATTERNS, BANNED_KEYWORDS, REPLACEMENT_MAP

logger = structlog.get_logger()


@dataclass
class FilterResult:
    text: str
    was_modified: bool = False
    removed_phrases: list[str] = field(default_factory=list)
    status: str = "PASS"  # PASS, MODIFIED, FLAGGED


class ComplianceFilter:
    """Multi-layer compliance filter for financial content."""

    def filter_output(self, text: str) -> FilterResult:
        """Run all compliance checks on AI output text."""
        result = FilterResult(text=text)

        # Layer 1: Regex pattern matching (catches phrases in context)
        result = self._regex_filter(result)

        # Layer 2: Keyword matching (catches individual banned words)
        result = self._keyword_filter(result)

        # Layer 3: Replacement map (swap advisory terms with neutral ones)
        result = self._replacement_filter(result)

        if result.removed_phrases:
            result.was_modified = True
            result.status = "MODIFIED"
            logger.info(
                "compliance_filter_triggered",
                removed_count=len(result.removed_phrases),
                phrases=result.removed_phrases[:5],
            )

        return result

    def _regex_filter(self, result: FilterResult) -> FilterResult:
        """Filter using regex patterns that catch advisory phrases in context."""
        text = result.text
        for pattern_name, pattern in BANNED_PATTERNS.items():
            matches = re.findall(pattern, text, re.IGNORECASE)
            if matches:
                for match in matches:
                    match_str = match if isinstance(match, str) else match[0]
                    result.removed_phrases.append(f"[regex:{pattern_name}] {match_str}")
                text = re.sub(pattern, "[data point removed for compliance]", text, flags=re.IGNORECASE)
        result.text = text
        return result

    def _keyword_filter(self, result: FilterResult) -> FilterResult:
        """Filter individual banned keywords when used in advisory context."""
        text = result.text
        words = text.lower().split()
        for keyword in BANNED_KEYWORDS:
            # Only flag if keyword appears in a sentence with stock/ticker context
            if keyword.lower() in " ".join(words):
                # Check surrounding context to avoid false positives
                for i, word in enumerate(words):
                    if word.strip(".,!?;:") == keyword.lower():
                        context_window = " ".join(words[max(0, i-3):min(len(words), i+4)])
                        if self._is_advisory_context(context_window):
                            result.removed_phrases.append(f"[keyword] {keyword}")
                            text = re.sub(
                                rf"\b{re.escape(keyword)}\b",
                                "[—]",
                                text,
                                flags=re.IGNORECASE,
                                count=1,
                            )
                            break
        result.text = text
        return result

    def _replacement_filter(self, result: FilterResult) -> FilterResult:
        """Replace advisory terms with neutral alternatives."""
        text = result.text
        for advisory_term, neutral_term in REPLACEMENT_MAP.items():
            if advisory_term.lower() in text.lower():
                text = re.sub(
                    rf"\b{re.escape(advisory_term)}\b",
                    neutral_term,
                    text,
                    flags=re.IGNORECASE,
                )
                result.removed_phrases.append(f"[replaced] {advisory_term} → {neutral_term}")
        result.text = text
        return result

    def _is_advisory_context(self, context: str) -> bool:
        """Check if a keyword appears in an advisory context vs. factual context."""
        advisory_signals = [
            "should", "must", "recommend", "consider", "opportunity",
            "time to", "good for", "ideal for", "strong", "weak",
            "investors should", "traders can", "we suggest",
        ]
        return any(signal in context.lower() for signal in advisory_signals)

    def check_only(self, text: str) -> bool:
        """Check if text passes compliance without modifying it. Returns True if clean."""
        result = self.filter_output(text)
        return not result.was_modified
```

### h. `src/config/settings.py`
*(Already provided in Section 3 above)*

### i. `src/models/schemas.py` — Core Pydantic Models
```python
"""Core domain models used across the application."""
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
from typing import Any


# === Enums ===

class ExplainMode(str, Enum):
    STANDARD = "standard"
    BEGINNER = "beginner"


class AlertDirection(str, Enum):
    ABOVE = "above"
    BELOW = "below"


class ComplianceStatus(str, Enum):
    PASS = "PASS"
    MODIFIED = "MODIFIED"
    FLAGGED = "FLAGGED"


class AnalysisConfidence(str, Enum):
    HIGH = "HIGH"
    MEDIUM = "MEDIUM"
    LOW = "LOW"


# === User Models ===

class UserPreferences(BaseModel):
    explain_mode: ExplainMode = ExplainMode.STANDARD
    notification_frequency: str = "realtime"  # realtime | daily | off
    analysis_depth: str = "standard"  # brief | standard | detailed
    morning_brief: bool = True
    evening_digest: bool = True


class User(BaseModel):
    telegram_id: int
    chat_id: int
    username: str | None = None
    first_name: str | None = None
    preferences: UserPreferences = Field(default_factory=UserPreferences)
    is_premium: bool = False
    analyses_today: int = 0
    analyses_today_reset: datetime = Field(default_factory=datetime.utcnow)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    last_active: datetime = Field(default_factory=datetime.utcnow)


# === Stock Models ===

class StockPrice(BaseModel):
    ticker: str
    current_price: float | None
    previous_close: float | None
    day_change: float | None
    day_change_pct: float | None
    volume: int | None
    market_cap: float | None
    currency: str = "INR"
    fetched_at: datetime = Field(default_factory=datetime.utcnow)


class StockFundamentals(BaseModel):
    ticker: str
    name: str
    sector: str | None
    industry: str | None
    pe_ratio: float | None
    forward_pe: float | None
    pb_ratio: float | None
    dividend_yield: float | None
    market_cap: float | None
    fifty_two_week_high: float | None
    fifty_two_week_low: float | None
    revenue: float | None
    profit_margin: float | None
    debt_to_equity: float | None
    roe: float | None
    beta: float | None


class TechnicalIndicators(BaseModel):
    rsi: float | None = None
    macd: float | None = None
    macd_signal: float | None = None
    sma_20: float | None = None
    sma_50: float | None = None


# === Watchlist ===

class WatchlistItem(BaseModel):
    ticker: str
    added_at: datetime = Field(default_factory=datetime.utcnow)
    notes: str | None = None


# === Alert ===

class PriceAlert(BaseModel):
    user_id: int
    ticker: str
    target_price: float
    direction: AlertDirection
    created_at: datetime = Field(default_factory=datetime.utcnow)
    triggered: bool = False
    triggered_at: datetime | None = None


# === Analysis ===

class NewsArticle(BaseModel):
    title: str
    url: str
    source: str
    date: str | None = None
    summary: str | None = None


class AnalysisResult(BaseModel):
    ticker: str
    analysis: str
    confidence: AnalysisConfidence = AnalysisConfidence.MEDIUM
    sources: list[str] = Field(default_factory=list)
    compliance_status: ComplianceStatus = ComplianceStatus.PASS
    latency_ms: int = 0
    created_at: datetime = Field(default_factory=datetime.utcnow)


# === Audit ===

class AuditRecord(BaseModel):
    user_id: int
    ticker: str
    input_data: dict[str, Any]
    ai_output: str
    filtered_output: str
    compliance_status: ComplianceStatus
    sources: list[str]
    latency_ms: int
    created_at: datetime = Field(default_factory=datetime.utcnow)
```

---

## 6. Testing Strategy

### Unit Test Structure

| Module | What to Test | Mock Strategy |
|---|---|---|
| `compliance/filter.py` | 50+ banned phrases caught, false positives avoided, replacements correct | No mocks needed — pure logic |
| `services/analysis_service.py` | Pipeline orchestration, parallel fetching, error handling, compliance integration | Mock yfinance, TinyFish, Claude, MongoDB |
| `integrations/stock_data.py` | Ticker resolution, data parsing, cache hits/misses, error cases | Mock yfinance Ticker, use fakeredis |
| `ai/prompts.py` | Template formatting with all fields populated, missing fields handled | No mocks — string formatting tests |
| `ai/fact_checker.py` | Number verification against source data, confidence scoring | No mocks — pure logic |
| `bot/formatters.py` | MarkdownV2 escaping, response chunking, formatting edge cases | No mocks — pure logic |
| `data/cache.py` | Cache decorator TTL, cache misses, Redis connection errors | fakeredis |

### Integration Test Approach
- Mock external APIs using `respx` (for httpx-based clients) and `unittest.mock`
- Use `mongomock-motor` for in-memory MongoDB
- Use `fakeredis` for in-memory Redis
- Test full request → response flow with mocked external dependencies

### End-to-End Test
```python
# Use python-telegram-bot's test utilities
# Send commands via test client, verify response format and content
```

### Compliance Filter Coverage
- Maintain a test corpus of 100+ sample AI outputs (50 clean, 50 with violations)
- Run compliance filter on all samples, measure:
  - True positive rate (caught violations) — target: >95%
  - False positive rate (flagged clean text) — target: <5%
- Add failing cases to test corpus as they're discovered

### Load Testing
- Use `locust` to simulate 100 concurrent users
- Test endpoints: /webhook, /trigger/morning-brief, /trigger/check-alerts
- Measure: response time p50/p95/p99, error rate, throughput

### Pytest Examples

```python
# tests/unit/test_compliance_filter.py
import pytest
from src.compliance.filter import ComplianceFilter


@pytest.fixture
def compliance_filter():
    return ComplianceFilter()


class TestComplianceFilter:
    def test_clean_text_passes(self, compliance_filter):
        """Factual text should pass without modification."""
        text = (
            "RELIANCE current price is ₹2,450. P/E ratio: 28.5 [Yahoo Finance]. "
            "RSI is at 65, above the 50-day SMA of ₹2,380. "
            "Recent news: Q3 results showed 12% revenue growth."
        )
        result = compliance_filter.filter_output(text)
        assert not result.was_modified
        assert result.status == "PASS"

    def test_buy_recommendation_caught(self, compliance_filter):
        """Advisory language like 'strong buy' must be caught."""
        text = "RELIANCE is a strong buy at current levels. Target price ₹3,000."
        result = compliance_filter.filter_output(text)
        assert result.was_modified
        assert len(result.removed_phrases) > 0

    def test_subtle_advisory_caught(self, compliance_filter):
        """Subtle advisory phrasing should also be caught."""
        text = "This stock looks undervalued. Investors should consider accumulating."
        result = compliance_filter.filter_output(text)
        assert result.was_modified

    def test_factual_buy_volume_not_flagged(self, compliance_filter):
        """'Buy' in a factual context (buy volume) should not be flagged."""
        text = "Buy volume was 2.3M shares, significantly above the 20-day average."
        result = compliance_filter.filter_output(text)
        # This tests that context-aware filtering avoids false positives
        assert result.status == "PASS"


# tests/unit/test_stock_data.py
import pytest
from src.integrations.stock_data import resolve_ticker


class TestTickerResolution:
    def test_plain_ticker_gets_nse_suffix(self):
        assert resolve_ticker("RELIANCE") == "RELIANCE.NS"

    def test_already_resolved_unchanged(self):
        assert resolve_ticker("RELIANCE.NS") == "RELIANCE.NS"
        assert resolve_ticker("RELIANCE.BO") == "RELIANCE.BO"

    def test_lowercase_normalized(self):
        assert resolve_ticker("reliance") == "RELIANCE.NS"

    def test_whitespace_stripped(self):
        assert resolve_ticker("  RELIANCE  ") == "RELIANCE.NS"


# tests/unit/test_analysis_service.py
import pytest
from unittest.mock import AsyncMock, patch, MagicMock
from src.services.analysis_service import AnalysisService


@pytest.fixture
def analysis_service():
    service = AnalysisService()
    service.stock_client = AsyncMock()
    service.tinyfish = AsyncMock()
    service.claude = AsyncMock()
    service.audit = AsyncMock()
    return service


class TestAnalysisService:
    @pytest.mark.asyncio
    async def test_analyze_stock_returns_result(self, analysis_service):
        """Full pipeline should return a structured result."""
        analysis_service.stock_client.get_price.return_value = {
            "current_price": 2450.0, "day_change": 25.0,
            "day_change_pct": 1.03, "volume": 5000000,
        }
        analysis_service.stock_client.get_fundamentals.return_value = {
            "name": "Reliance Industries", "sector": "Energy",
            "pe_ratio": 28.5, "market_cap": 1500000000000,
            "pb_ratio": 2.1, "dividend_yield": 0.5,
            "fifty_two_week_high": 2800, "fifty_two_week_low": 2100,
        }
        analysis_service.stock_client.get_historical.return_value = None
        analysis_service.tinyfish.scrape_news.return_value = []
        analysis_service.claude.analyze.return_value = (
            "RELIANCE data summary: Current price ₹2,450 [Yahoo Finance]. "
            "P/E ratio 28.5, below sector average of 32 [Yahoo Finance]."
        )

        result = await analysis_service.analyze_stock("RELIANCE", user_id=12345)

        assert result["ticker"] == "RELIANCE"
        assert "analysis" in result
        assert "sources" in result
        assert result["compliance_status"] in ("PASS", "MODIFIED")

    @pytest.mark.asyncio
    async def test_graceful_degradation_on_tinyfish_failure(self, analysis_service):
        """Analysis should still work if TinyFish fails."""
        analysis_service.stock_client.get_price.return_value = {"current_price": 2450.0}
        analysis_service.stock_client.get_fundamentals.return_value = {"name": "Reliance"}
        analysis_service.stock_client.get_historical.return_value = None
        analysis_service.tinyfish.scrape_news.side_effect = Exception("TinyFish down")
        analysis_service.claude.analyze.return_value = "Analysis without news."

        result = await analysis_service.analyze_stock("RELIANCE", user_id=12345)

        assert result["ticker"] == "RELIANCE"
        assert "analysis" in result
```

---

## 7. Development Workflow

### Git Branching Strategy
**Trunk-based development** (solo dev, speed is priority):
- `main` — always deployable, auto-deploys to Cloud Run
- Feature branches: `feat/analysis-pipeline`, `feat/tinyfish-integration`, `fix/compliance-false-positive`
- Branch lifetime: max 1 day. Merge via squash.
- No PR reviews needed (solo dev) — but use PR format for commit history clarity

### Commit Message Convention
```
type(scope): description

feat(analysis): add Claude-powered stock data summary pipeline
fix(compliance): reduce false positives for factual "buy volume" context
chore(deps): update anthropic SDK to 0.42.0
test(compliance): add 20 edge case tests for filter
docs(readme): add local development setup instructions
```

Types: `feat`, `fix`, `chore`, `test`, `docs`, `refactor`, `perf`

### PR Review Checklist (for when team grows)
- [ ] Compliance filter runs on all AI output paths
- [ ] No advisory language in prompt templates
- [ ] All external API calls have timeout + retry
- [ ] New features gated behind feature flags
- [ ] Audit logging covers new AI interactions
- [ ] Unit tests for new logic (>80% coverage target)
- [ ] No hardcoded API keys or secrets

### Code Quality Configuration

**pyproject.toml** (relevant sections):
```toml
[tool.black]
line-length = 120
target-version = ["py312"]

[tool.ruff]
line-length = 120
target-version = "py312"
select = ["E", "F", "W", "I", "N", "UP", "B", "A", "SIM", "TCH"]
ignore = ["E501"]  # Line length handled by black

[tool.mypy]
python_version = "3.12"
strict = false
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = false  # Relax for MVP speed
ignore_missing_imports = true

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

---

## 8. Key Technical Decisions Log

| Decision | Choice | Why | Alternatives Considered |
|---|---|---|---|
| **Web framework** | FastAPI | Async-native (critical for concurrent yfinance + Claude + TinyFish calls). Built-in Pydantic validation. Cloud Run official quickstart. Auto-generated OpenAPI docs useful for debugging. | Flask (no async, would block on API calls), Django (too heavy for a bot backend) |
| **MongoDB driver** | Motor (async) | PyMongo is synchronous — each DB query blocks the event loop. With 10+ concurrent users sending /summary, sync DB calls would serialize all requests. Motor wraps PyMongo for asyncio, letting requests proceed in parallel. | PyMongo (blocking), Beanie ODM (added abstraction not worth it for MVP) |
| **Telegram library** | python-telegram-bot v20+ | Largest community (15K+ GitHub stars), best docs, native async support. ConversationHandler simplifies multi-step flows (onboarding). Inline keyboard support. Well-maintained. | aiogram (good but smaller community, less examples), Telethon (MTProto, too low-level), raw Bot API (too manual) |
| **LLM orchestration** | Direct Claude API | LangChain adds a 10K+ line dependency for what we need: one API call with a prompt template. Our pipeline is linear (fetch → prompt → filter), not a complex agent graph. Direct API = fewer bugs, clearer debugging, smaller container. | LangChain (heavy, abstracts away control we need for compliance), LlamaIndex (overkill for single-LLM pipeline) |
| **Architecture** | Monolith | Solo developer. One deployable unit = one thing to monitor, deploy, and debug. A microservice architecture for MVP is premature optimization that wastes time on inter-service communication, separate deploys, and distributed debugging. Cloud Run handles scaling the single container fine. | Microservices (too complex for solo dev, slows iteration), serverless functions (cold start issues for Telegram webhook latency) |
| **Compute** | Cloud Run | GCP accelerator partner ($2K free credits). Scales to zero (pay nothing when idle). Handles webhook traffic spikes. Docker-based (portable). Managed TLS. 300ms cold start acceptable for bot responses. | Cloud Functions (per-function deploys tedious, 10-min timeout), EC2/GCE (always-on cost), Railway (simpler but no accelerator credits) |
| **Cache** | Redis (Upstash) | Stock prices change every 5 min, fundamentals every 24h, analysis every 1h — perfect for TTL-based caching. Redis sorted sets enable efficient price alert checking. Pub/Sub enables real-time alert delivery. Upstash free tier = 10K commands/day (sufficient for MVP). | In-memory dict (lost on restart), MongoDB TTL indexes (slower for high-frequency reads), Memcached (no pub/sub) |

---

## 9. Risk Mitigation During Build

### If yfinance breaks during the sprint
**Likelihood: Medium.** yfinance is unofficial and Yahoo can block or change the API.
- **Immediate fallback**: Switch to Financial Modeling Prep (FMP) — already in `requirements.txt`, has 250 req/day free tier
- **Emergency fallback**: Use TinyFish Web Agent to scrape Yahoo Finance website directly
- **Prep**: Write `fmp_client.py` skeleton on Day -6, keep it ready but dormant
- **Detection**: Add health check in startup that verifies yfinance returns data for RELIANCE.NS

### If TinyFish API has reliability issues
**Likelihood: Medium-High.** New API, web scraping is inherently fragile.
- **Design**: TinyFish is already optional in the pipeline (`tinyfish_enabled()` feature flag)
- **Graceful degradation**: Analysis works without news — just shows price + fundamentals + technicals
- **Fallback news sources**: Google News RSS feeds for Indian stock news (`https://news.google.com/rss/search?q={ticker}+stock`)
- **Escalation**: Report issues directly to TinyFish team (accelerator advantage — direct Slack/Discord access)
- **Demo protection**: Pre-cache TinyFish results for 30 demo stocks. Demo always uses cached data.

### If Claude API responses are too slow
**Likelihood: Low-Medium.** Claude Sonnet 4.5 typically responds in 3-8 seconds.
- **Target**: Total analysis response time <10 seconds
- **Optimization**: Parallel data fetching (`asyncio.gather`) while waiting for Claude
- **Fallback**: Switch to GPT-4o-mini for faster responses (lower quality, but <2s latency)
- **Caching**: Cache analysis results for 1 hour — repeat requests are instant
- **Pre-compute**: Run analysis for top 30 stocks every 2 hours via Cloud Scheduler

### Fallback strategies for each dependency

| Dependency | Primary | Fallback 1 | Fallback 2 (Emergency) |
|---|---|---|---|
| Stock prices | yfinance | FMP API | TinyFish scrape Yahoo |
| Fundamentals | yfinance .info | FMP API | Cached data (stale OK) |
| News | TinyFish Web Agent | Google News RSS | Hardcoded "no news" response |
| AI analysis | Claude Sonnet 4.5 | GPT-4o-mini | Template-based report (no AI, just formatted data) |
| Database | MongoDB Atlas | Local MongoDB (docker) | File-based JSON (absolute emergency) |
| Cache | Upstash Redis | Local Redis (docker) | In-memory dict (loses on restart) |
| Hosting | Cloud Run | Railway | Local ngrok tunnel |

### "Emergency MVP" Scope
**If behind schedule at Day 12, cut to this minimum for demo:**
1. `/start` — welcome + registration
2. `/data TICKER` — price + fundamentals from yfinance (no AI)
3. `/summary TICKER` — AI analysis (Claude + yfinance data only, skip TinyFish news)
4. Compliance disclaimer on every response
5. Pre-computed results for 10 demo stocks

**Cut**: Morning brief, news digest, watchlists, alerts, explain mode, inline keyboards. These are impressive but not essential for a working demo.

---

## 10. Post-MVP Evolution Path

### From MVP to Phase 2 (Month 2-3)

**Codebase changes needed:**
1. **Add `src/services/sentiment_service.py`** — Aggregate TinyFish social scraping + Claude sentiment scoring. New module, no existing code changes.
2. **Add `src/services/earnings_service.py`** — TinyFish scrapes BSE filing pages, Claude summarizes. New module.
3. **Add `src/integrations/chart_generator.py`** — mplfinance renders candlestick charts, sends as Telegram photos. New module.
4. **Expand `watchlist_service.py`** — Add smart digest logic (unusual volume detection, earnings proximity alerts).
5. **Add WhatsApp integration** — New `src/bot/whatsapp/` directory. Reuse all services. New delivery channel only.

**Refactoring needed:**
- Extract bot-agnostic response formatting from `bot/formatters.py` into `services/` layer (needed for WhatsApp compatibility)
- Add message queue (Google Cloud Pub/Sub) between webhook handler and analysis pipeline — needed once concurrent users exceed 50
- Split `analysis_service.py` into separate stages (data fetching, AI synthesis, compliance) for better testability

### When to Introduce Message Queues
**Trigger: >50 concurrent users OR analysis latency exceeding 15 seconds.**
- Replace synchronous webhook → analysis → response with:
  - Webhook → enqueue job (instant 200 OK)
  - Worker picks up job → runs analysis → sends Telegram message
- Use Google Cloud Pub/Sub (included in GCP credits) or Cloud Tasks
- Benefit: Webhook never times out, analysis can take longer, built-in retry

### When to Split into Microservices
**Trigger: >2 developers OR >5K daily active users.**
- Split 1: **Bot service** (Telegram/WhatsApp handlers) + **Analysis API** (data pipeline + AI)
- Split 2: **Alert worker** (background price monitoring) as separate Cloud Run service
- Split 3: **News ingestion worker** (TinyFish scraping pipeline) runs on schedule, stores in MongoDB
- Communication: Google Cloud Pub/Sub between services, shared MongoDB
- **Don't split before this** — monolith is correct for solo dev speed

### Database Migration Strategy
- **Month 1-3**: MongoDB Atlas M0 free tier (512MB). Sufficient for <5K users.
- **Month 3-6**: Upgrade to M10 ($57/mo) when approaching storage limits. Enable time-series collections for price history.
- **Month 6+**: Consider M30+ or sharded cluster. Add read replicas for analytics queries.
- **Schema evolution**: MongoDB's flexible schema means no formal migrations needed for most changes. Use a `schema_version` field on documents for backward compatibility.
- **Redis scaling**: Upstash free → Upstash Pro ($10/mo) → Managed Redis on GCP when alert volume requires it.

### Phase 2 Priority Order
1. **Watchlist digest** (Day 1-2) — Highest retention impact, uses existing infrastructure
2. **Price alerts** (Day 3-4) — Already scaffolded in Sprint 3, finish and polish
3. **Technical chart images** (Day 5-6) — Visual impact for demo, mplfinance is straightforward
4. **Earnings autopilot** (Day 7-8) — TinyFish showcase, calendar-driven
5. **Sentiment pulse** (Day 9-12) — Complex but differentiating
6. **Peer comparison** (Day 13-15) — Multi-stock aggregation, extends existing pipeline
7. **WhatsApp** (Day 16-20) — New channel, biggest reach multiplier for India

---

*Implementation plan generated: 2026-02-25*
*Based on: roadmap.md, feasibility.md, critical-analysis.md, idea-exploration.md*
