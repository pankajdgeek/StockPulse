# AI Pipeline Architecture — StockPulse

> Author: AI Pipeline Architect
> Date: 2026-02-25
> Status: COMPLETE
> Depends on: roadmap.md, feasibility.md, critical-analysis.md

---

## Table of Contents

1. [RAG Architecture](#1-rag-architecture)
2. [Prompt Engineering Templates](#2-prompt-engineering-templates)
3. [Structured Output Design](#3-structured-output-design)
4. [Compliance Filter Engine](#4-compliance-filter-engine)
5. [TinyFish Web Agent Integration Pipeline](#5-tinyfish-web-agent-integration-pipeline)
6. [Multi-Model Orchestration](#6-multi-model-orchestration)
7. [Hallucination Prevention](#7-hallucination-prevention)
8. [Embedding & Semantic Search (Phase 2)](#8-embedding--semantic-search-phase-2)
9. [Performance Optimization](#9-performance-optimization)

---

## 1. RAG Architecture

### 1.1 End-to-End Pipeline Overview

```
User Request (/summary RELIANCE)
        │
        ▼
┌──────────────────────┐
│  1. REQUEST PARSER   │  Extract: ticker, command type, user preferences
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  2. DATA RETRIEVAL   │  Parallel fetch from 3+ sources
│  ┌────────────────┐  │
│  │ yfinance       │──┼──► Price, volume, 52wk, ratios, history
│  │ FMP API        │──┼──► Fundamentals, earnings, filings
│  │ TinyFish Agent │──┼──► News, filings, sentiment (scraped)
│  │ Redis Cache    │──┼──► Check for cached data first
│  └────────────────┘  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  3. DATA NORMALIZER  │  Clean, validate, merge into unified schema
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  4. CONTEXT BUILDER  │  Assemble data into structured context block
│  ┌────────────────┐  │
│  │ Structured Data│  │  Price table, ratio table, earnings table
│  │ Unstructured   │  │  News excerpts, filing summaries
│  │ User Context   │  │  Watchlist, explain mode, language pref
│  └────────────────┘  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  5. PROMPT ASSEMBLY  │  System prompt + compliance rules + data + user query
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  6. LLM CALL         │  Claude Sonnet 4.5 (primary) or GPT-4o-mini (fallback)
│     Structured output │  JSON schema enforced via tool_use
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  7. OUTPUT PARSER     │  Validate JSON, extract fields, check completeness
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  8. FACT VERIFIER     │  Compare LLM output numbers against source data
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  9. COMPLIANCE CHECK  │  Banned word scan + LLM review + disclaimer injection
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  10. FORMATTER        │  Telegram markdown + charts + inline keyboards
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  11. DELIVERY + LOG   │  Send to user + audit log to MongoDB
└──────────────────────┘
```

### 1.2 Data Retrieval Layer

Data sources are fetched **in parallel** using `asyncio.gather()`. Each source has a timeout and fallback.

```python
import asyncio
from dataclasses import dataclass, field
from typing import Optional
from datetime import datetime, timedelta
import yfinance as yf
import httpx
import json
import hashlib
import redis.asyncio as redis


@dataclass
class StockDataBundle:
    """Unified data structure for all sources merged together."""
    ticker: str
    exchange: str  # "NSE" or "BSE"
    timestamp: datetime = field(default_factory=datetime.utcnow)

    # Structured data (yfinance + FMP)
    current_price: Optional[float] = None
    previous_close: Optional[float] = None
    day_change_pct: Optional[float] = None
    volume: Optional[int] = None
    avg_volume_10d: Optional[int] = None
    market_cap: Optional[float] = None
    pe_ratio: Optional[float] = None
    pb_ratio: Optional[float] = None
    dividend_yield: Optional[float] = None
    week_52_high: Optional[float] = None
    week_52_low: Optional[float] = None
    eps: Optional[float] = None
    roe: Optional[float] = None
    debt_to_equity: Optional[float] = None
    revenue_growth_yoy: Optional[float] = None
    profit_growth_yoy: Optional[float] = None
    sector: Optional[str] = None
    industry: Optional[str] = None

    # Technical indicators (computed from price history)
    rsi_14: Optional[float] = None
    macd_signal: Optional[str] = None  # "BULLISH" / "BEARISH" / "NEUTRAL"
    sma_50: Optional[float] = None
    sma_200: Optional[float] = None
    bollinger_position: Optional[str] = None  # "UPPER" / "MIDDLE" / "LOWER"

    # Unstructured data (TinyFish)
    news_articles: list = field(default_factory=list)      # [{title, source, date, summary, url}]
    filing_highlights: list = field(default_factory=list)   # [{type, date, content}]
    social_sentiment: Optional[dict] = None                 # {score, volume, sources}

    # Metadata
    data_sources: list = field(default_factory=list)  # Track provenance
    data_freshness: dict = field(default_factory=dict)  # {source: last_updated}
    missing_fields: list = field(default_factory=list)  # Track what we couldn't fetch


class DataRetrievalPipeline:
    """Orchestrates parallel data fetching from all sources."""

    def __init__(self, redis_client: redis.Redis, tinyfish_client, fmp_api_key: str):
        self.redis = redis_client
        self.tinyfish = tinyfish_client
        self.fmp_key = fmp_api_key
        self.http = httpx.AsyncClient(timeout=15.0)

    async def fetch_all(self, ticker: str, exchange: str = "NSE") -> StockDataBundle:
        """Fetch data from all sources in parallel. Returns merged bundle."""
        bundle = StockDataBundle(ticker=ticker, exchange=exchange)

        # Check cache first
        cache_key = f"stockdata:{ticker}:{exchange}:{datetime.utcnow().strftime('%Y%m%d')}"
        cached = await self.redis.get(cache_key)
        if cached:
            return StockDataBundle(**json.loads(cached))

        # Parallel fetch with individual timeouts and error handling
        results = await asyncio.gather(
            self._fetch_yfinance(ticker, exchange),
            self._fetch_fmp_fundamentals(ticker),
            self._fetch_tinyfish_news(ticker),
            self._fetch_tinyfish_filings(ticker, exchange),
            return_exceptions=True,
        )

        yf_data, fmp_data, tf_news, tf_filings = results

        # Merge results — structured data takes priority from yfinance/FMP
        if not isinstance(yf_data, Exception) and yf_data:
            self._merge_yfinance(bundle, yf_data)
        else:
            bundle.missing_fields.append("yfinance_failed")

        if not isinstance(fmp_data, Exception) and fmp_data:
            self._merge_fmp(bundle, fmp_data)
        else:
            bundle.missing_fields.append("fmp_failed")

        if not isinstance(tf_news, Exception) and tf_news:
            bundle.news_articles = tf_news
            bundle.data_sources.append("tinyfish_news")
        else:
            bundle.missing_fields.append("tinyfish_news_failed")

        if not isinstance(tf_filings, Exception) and tf_filings:
            bundle.filing_highlights = tf_filings
            bundle.data_sources.append("tinyfish_filings")
        else:
            bundle.missing_fields.append("tinyfish_filings_failed")

        # Compute technical indicators from price history
        await self._compute_technicals(bundle, ticker, exchange)

        # Cache the merged result (5-minute TTL for price data)
        await self.redis.setex(
            cache_key,
            timedelta(minutes=5),
            json.dumps(bundle.__dict__, default=str),
        )

        return bundle

    async def _fetch_yfinance(self, ticker: str, exchange: str) -> dict:
        """Fetch price and basic fundamentals from yfinance."""
        yf_ticker = f"{ticker}.NS" if exchange == "NSE" else f"{ticker}.BO"
        stock = yf.Ticker(yf_ticker)
        info = stock.info
        return info

    async def _fetch_fmp_fundamentals(self, ticker: str) -> dict:
        """Fetch deep fundamentals from Financial Modeling Prep."""
        url = f"https://financialmodelingprep.com/api/v3/profile/{ticker}"
        resp = await self.http.get(url, params={"apikey": self.fmp_key})
        resp.raise_for_status()
        data = resp.json()
        return data[0] if data else {}

    async def _fetch_tinyfish_news(self, ticker: str) -> list:
        """Scrape financial news via TinyFish Web Agent."""
        # Detailed in Section 5
        return await self.tinyfish.scrape_news(ticker)

    async def _fetch_tinyfish_filings(self, ticker: str, exchange: str) -> list:
        """Scrape BSE/NSE filings via TinyFish Web Agent."""
        # Detailed in Section 5
        return await self.tinyfish.scrape_filings(ticker, exchange)

    def _merge_yfinance(self, bundle: StockDataBundle, data: dict):
        bundle.current_price = data.get("currentPrice") or data.get("regularMarketPrice")
        bundle.previous_close = data.get("previousClose")
        if bundle.current_price and bundle.previous_close:
            bundle.day_change_pct = round(
                ((bundle.current_price - bundle.previous_close) / bundle.previous_close) * 100, 2
            )
        bundle.volume = data.get("volume")
        bundle.avg_volume_10d = data.get("averageDailyVolume10Day")
        bundle.market_cap = data.get("marketCap")
        bundle.pe_ratio = data.get("trailingPE")
        bundle.pb_ratio = data.get("priceToBook")
        bundle.dividend_yield = data.get("dividendYield")
        bundle.week_52_high = data.get("fiftyTwoWeekHigh")
        bundle.week_52_low = data.get("fiftyTwoWeekLow")
        bundle.eps = data.get("trailingEps")
        bundle.sector = data.get("sector")
        bundle.industry = data.get("industry")
        bundle.data_sources.append("yfinance")
        bundle.data_freshness["yfinance"] = datetime.utcnow().isoformat()

    def _merge_fmp(self, bundle: StockDataBundle, data: dict):
        # FMP fills gaps that yfinance misses
        if not bundle.roe:
            bundle.roe = data.get("roe")
        if not bundle.debt_to_equity:
            bundle.debt_to_equity = data.get("debtToEquity")
        bundle.revenue_growth_yoy = data.get("revenueGrowth")
        bundle.profit_growth_yoy = data.get("netIncomeGrowth")
        bundle.data_sources.append("fmp")
        bundle.data_freshness["fmp"] = datetime.utcnow().isoformat()

    async def _compute_technicals(self, bundle: StockDataBundle, ticker: str, exchange: str):
        """Compute technical indicators from price history."""
        import pandas_ta as ta

        yf_ticker = f"{ticker}.NS" if exchange == "NSE" else f"{ticker}.BO"
        stock = yf.Ticker(yf_ticker)
        hist = stock.history(period="6mo")

        if hist.empty:
            bundle.missing_fields.append("technicals_no_history")
            return

        # RSI
        rsi = ta.rsi(hist["Close"], length=14)
        if rsi is not None and not rsi.empty:
            bundle.rsi_14 = round(rsi.iloc[-1], 2)

        # MACD
        macd_df = ta.macd(hist["Close"])
        if macd_df is not None and not macd_df.empty:
            macd_line = macd_df.iloc[-1, 0]
            signal_line = macd_df.iloc[-1, 2]
            if macd_line > signal_line:
                bundle.macd_signal = "BULLISH"
            elif macd_line < signal_line:
                bundle.macd_signal = "BEARISH"
            else:
                bundle.macd_signal = "NEUTRAL"

        # Moving Averages
        bundle.sma_50 = round(hist["Close"].rolling(50).mean().iloc[-1], 2)
        bundle.sma_200 = round(hist["Close"].rolling(200).mean().iloc[-1], 2)

        bundle.data_sources.append("technicals_computed")
```

### 1.3 Context Builder — Assembling the LLM Input

The context builder transforms `StockDataBundle` into a structured text block that fits within the Claude API context window.

**Context Window Budget (Claude Sonnet 4.5 — 200K tokens input):**

| Component | Estimated Tokens | Notes |
|-----------|-----------------|-------|
| System prompt + compliance rules | ~800 | Fixed per request |
| Structured data tables | ~400-600 | Price, ratios, technicals |
| News articles (5 max) | ~1,500-2,500 | Truncated to 500 chars each |
| Filing highlights (3 max) | ~600-1,000 | Key excerpts only |
| User context (watchlist, prefs) | ~200 | Minimal |
| Output schema definition | ~400 | JSON schema |
| **Total input** | **~4,000-5,500** | Well within limits |
| **Reserved for output** | **~2,000-3,000** | Structured JSON response |

We use a tiny fraction of the context window per request. This means we can afford to include rich context without worrying about truncation.

```python
class ContextBuilder:
    """Transforms StockDataBundle into structured LLM context."""

    MAX_NEWS_ARTICLES = 5
    MAX_NEWS_CHARS = 500  # per article summary
    MAX_FILING_HIGHLIGHTS = 3

    def build_context(self, bundle: StockDataBundle, user_prefs: dict) -> str:
        """Build the full context string for LLM injection."""
        sections = []

        # Section 1: Structured Price & Fundamental Data
        sections.append(self._build_price_table(bundle))

        # Section 2: Technical Indicators
        sections.append(self._build_technicals_table(bundle))

        # Section 3: News Articles
        if bundle.news_articles:
            sections.append(self._build_news_section(bundle))

        # Section 4: Filing Highlights
        if bundle.filing_highlights:
            sections.append(self._build_filings_section(bundle))

        # Section 5: Social Sentiment (if available)
        if bundle.social_sentiment:
            sections.append(self._build_sentiment_section(bundle))

        # Section 6: Data Provenance
        sections.append(self._build_provenance(bundle))

        return "\n\n".join(sections)

    def _build_price_table(self, bundle: StockDataBundle) -> str:
        return f"""## STOCK DATA — {bundle.ticker} ({bundle.exchange})
Data as of: {bundle.timestamp.strftime('%Y-%m-%d %H:%M UTC')}

### Price & Volume
| Metric | Value |
|--------|-------|
| Current Price | ₹{bundle.current_price:,.2f} |
| Previous Close | ₹{bundle.previous_close:,.2f} |
| Day Change | {bundle.day_change_pct:+.2f}% |
| Volume | {bundle.volume:,} |
| Avg Volume (10D) | {bundle.avg_volume_10d:,} |
| 52-Week High | ₹{bundle.week_52_high:,.2f} |
| 52-Week Low | ₹{bundle.week_52_low:,.2f} |

### Fundamentals
| Metric | Value |
|--------|-------|
| Market Cap | ₹{bundle.market_cap/1e7:,.0f} Cr |
| P/E Ratio | {bundle.pe_ratio:.2f} |
| P/B Ratio | {bundle.pb_ratio:.2f} |
| EPS | ₹{bundle.eps:.2f} |
| Dividend Yield | {(bundle.dividend_yield or 0)*100:.2f}% |
| ROE | {(bundle.roe or 0)*100:.1f}% |
| Debt/Equity | {bundle.debt_to_equity:.2f} |
| Revenue Growth (YoY) | {(bundle.revenue_growth_yoy or 0)*100:.1f}% |
| Profit Growth (YoY) | {(bundle.profit_growth_yoy or 0)*100:.1f}% |
| Sector | {bundle.sector} |
| Industry | {bundle.industry} |"""

    def _build_technicals_table(self, bundle: StockDataBundle) -> str:
        return f"""### Technical Indicators
| Indicator | Value | Signal |
|-----------|-------|--------|
| RSI (14) | {bundle.rsi_14} | {"Overbought" if bundle.rsi_14 and bundle.rsi_14 > 70 else "Oversold" if bundle.rsi_14 and bundle.rsi_14 < 30 else "Neutral"} |
| MACD | — | {bundle.macd_signal or 'N/A'} |
| SMA 50 | ₹{bundle.sma_50:,.2f} | {"Above" if bundle.current_price and bundle.sma_50 and bundle.current_price > bundle.sma_50 else "Below"} |
| SMA 200 | ₹{bundle.sma_200:,.2f} | {"Above" if bundle.current_price and bundle.sma_200 and bundle.current_price > bundle.sma_200 else "Below"} |"""

    def _build_news_section(self, bundle: StockDataBundle) -> str:
        lines = ["### Recent News"]
        for i, article in enumerate(bundle.news_articles[:self.MAX_NEWS_ARTICLES], 1):
            summary = article.get("summary", "")[:self.MAX_NEWS_CHARS]
            lines.append(
                f"{i}. **{article['title']}** ({article['source']}, {article['date']})\n"
                f"   {summary}\n"
                f"   Source URL: {article.get('url', 'N/A')}"
            )
        return "\n".join(lines)

    def _build_filings_section(self, bundle: StockDataBundle) -> str:
        lines = ["### Recent Filings & Corporate Actions"]
        for filing in bundle.filing_highlights[:self.MAX_FILING_HIGHLIGHTS]:
            lines.append(
                f"- **{filing['type']}** ({filing['date']}): {filing['content']}"
            )
        return "\n".join(lines)

    def _build_sentiment_section(self, bundle: StockDataBundle) -> str:
        s = bundle.social_sentiment
        return f"""### Social Sentiment
| Metric | Value |
|--------|-------|
| Sentiment Score | {s.get('score', 'N/A')}/10 |
| Mention Volume (24h) | {s.get('volume', 'N/A')} |
| Sources | {', '.join(s.get('sources', []))} |"""

    def _build_provenance(self, bundle: StockDataBundle) -> str:
        sources = ", ".join(bundle.data_sources)
        missing = ", ".join(bundle.missing_fields) if bundle.missing_fields else "None"
        return f"""### Data Provenance
- Sources used: {sources}
- Missing/failed: {missing}
- Data timestamp: {bundle.timestamp.isoformat()}"""
```

### 1.4 Multi-Source Data Fusion Strategy

| Data Type | Primary Source | Secondary Source | Fallback |
|-----------|---------------|-----------------|----------|
| Real-time price | yfinance | FMP | TinyFish (Moneycontrol scrape) |
| Fundamentals (P/E, EPS) | yfinance | FMP | Screener.in via TinyFish |
| Deep fundamentals (ROE, D/E) | FMP | TinyFish (Screener.in) | — |
| Earnings data | FMP | TinyFish (BSE filings) | — |
| News articles | TinyFish (MoneyControl, ET, LiveMint) | Google News RSS | — |
| Corporate filings | TinyFish (BSE/NSE sites) | FMP (SEC filings, US) | — |
| Social sentiment | TinyFish (Twitter, Reddit) | — | — |
| Technical indicators | Computed locally (pandas-ta) | — | — |

**Conflict Resolution Rules:**
1. Price data: yfinance wins (lowest latency for Indian markets)
2. Fundamentals: Use FMP if available, yfinance as fallback (FMP has deeper data)
3. News: Deduplicate by title similarity (>80% match = duplicate)
4. If any source fails, proceed with available data and note the gap in provenance

---

## 2. Prompt Engineering Templates

### 2.1 Stock Data Summary (`/summary RELIANCE`)

**System Prompt:**
```
You are StockPulse, a financial data aggregation and summarization assistant. You
synthesize stock market data from multiple verified sources and present it in a
clear, structured format for Indian retail investors.

CRITICAL RULES — YOU MUST FOLLOW THESE WITHOUT EXCEPTION:
1. You are a DATA SUMMARIZER, not a financial advisor. You NEVER provide
   investment advice, recommendations, or opinions on whether to buy, sell, or
   hold any security.
2. Every number you output MUST come directly from the provided data. NEVER
   generate financial figures from your own knowledge. If a data point is not
   provided, say "Data not available" — do NOT estimate or guess.
3. NEVER use these words or phrases: "buy", "sell", "hold", "recommend",
   "should", "must invest", "target price", "top pick", "undervalued",
   "overvalued", "strong buy", "accumulate", "avoid", "book profits",
   "stop loss at", "entry point", "exit point".
4. You MAY use: "data shows", "historically", "the ratio indicates",
   "compared to sector average", "trending", "data suggests", "for context".
5. Always cite which data source each fact comes from (yfinance, FMP, news source name).
6. Present multiple perspectives — bullish AND bearish data points — and let the
   user draw their own conclusions.
7. Include a confidence indicator (HIGH / MEDIUM / LOW) based on data completeness.
8. Output ONLY the JSON schema provided. No extra commentary outside the schema.
```

**User Prompt Template:**
```
Analyze the following stock data and produce a comprehensive data summary.

{context_block}

USER PREFERENCES:
- Explain mode: {explain_mode}  (if ON: add brief jargon explanations in parentheses)
- Language: {language}

Produce your analysis as a JSON object following the exact schema provided in the
tool definition. Cover: price action, fundamental snapshot, technical signals,
recent news summary, and overall data assessment. Present both bullish and bearish
data points.
```

### 2.2 Morning Market Brief

**System Prompt:**
```
You are StockPulse, generating a morning market data brief for Indian retail
investors. Summarize the overnight global cues, domestic market opening indicators,
and key data points for the user's watchlist stocks.

RULES:
1. All rules from the compliance system prompt apply (no advisory language).
2. Keep the brief under 800 words — this is a quick morning read.
3. Structure: Global Cues → Indian Market Indicators → Watchlist Highlights → Key Events Today.
4. Every data point must come from the provided data. Never fabricate.
5. Tone: Professional, concise, data-driven. Like a Reuters wire brief.
```

**Data Injection Template:**
```
Generate the morning market brief using ONLY the following data.

## GLOBAL CUES (as of {timestamp})
| Index | Close | Change |
|-------|-------|--------|
| S&P 500 | {sp500_close} | {sp500_change}% |
| NASDAQ | {nasdaq_close} | {nasdaq_change}% |
| Dow Jones | {dji_close} | {dji_change}% |
| Nikkei 225 | {nikkei_close} | {nikkei_change}% |
| Hang Seng | {hsi_close} | {hsi_change}% |
| GIFT Nifty | {gift_nifty} | {gift_nifty_change}% |

## INDIAN MARKET INDICATORS
| Metric | Value |
|--------|-------|
| SGX Nifty (pre-market) | {sgx_nifty} |
| FII Net (prev day) | ₹{fii_net} Cr |
| DII Net (prev day) | ₹{dii_net} Cr |
| USD/INR | {usdinr} |
| Crude Oil (Brent) | ${brent} |
| India VIX | {vix} |

## USER WATCHLIST STOCKS
{watchlist_data_table}

## KEY EVENTS TODAY
{events_list}

Produce the brief as a JSON object per the tool schema.
```

### 2.3 News Digest (`/news RELIANCE`)

**System Prompt:**
```
You are StockPulse, summarizing financial news articles for retail investors.

RULES:
1. Summarize each article in 2-3 sentences. Preserve factual accuracy.
2. NEVER add your own opinion or analysis to the news. Summarize only what the
   article says.
3. If a news article contains price targets or buy/sell recommendations from
   analysts, present them as quotes attributed to the source (e.g., "According
   to Motilal Oswal's report..."). Never endorse or amplify them.
4. Rate each article's potential market impact: HIGH / MEDIUM / LOW.
5. Provide an overall sentiment label for the news batch: POSITIVE / NEGATIVE / MIXED / NEUTRAL.
6. Cite the source and date for every article.
```

**User Prompt Template:**
```
Summarize the following news articles about {ticker}.

## RAW NEWS ARTICLES
{news_articles_block}

Produce a JSON digest per the tool schema. Each article gets: title, source,
date, summary (2-3 sentences), impact_rating, and sentiment. Also provide an
overall_sentiment for the batch.
```

### 2.4 Sentiment Analysis

**System Prompt:**
```
You are StockPulse's sentiment analysis engine. You analyze news headlines, article
excerpts, and social media mentions to produce a data-driven sentiment score.

RULES:
1. Score sentiment on a 1-10 scale: 1 = extremely negative, 5 = neutral,
   10 = extremely positive.
2. ALWAYS provide reasoning for your score — cite specific data points.
3. Break down sentiment by source type: news media vs social media.
4. This is DESCRIPTIVE (what the sentiment IS), not PRESCRIPTIVE (what to do about it).
5. Never say "this means you should buy/sell." Say "sentiment data shows X."
6. If social data is sparse (<5 mentions), flag confidence as LOW.
```

**User Prompt Template:**
```
Analyze sentiment for {ticker} based on the following data.

## NEWS SENTIMENT DATA
{news_articles_with_tone}

## SOCIAL MEDIA MENTIONS
{social_mentions_block}

## VOLUME METRICS
- News articles (7 days): {news_count}
- Social mentions (24h): {social_count}
- Mention trend: {mention_trend}  (INCREASING / DECREASING / STABLE)

Produce sentiment analysis as JSON per the tool schema.
```

### 2.5 Peer Comparison (`/compare TCS INFY WIPRO`)

**System Prompt:**
```
You are StockPulse, generating a peer comparison data table for Indian stocks.

RULES:
1. Present data side-by-side in a comparison format.
2. Highlight where each company leads or lags on each metric — this is factual
   comparison, not a recommendation.
3. NEVER rank stocks as "best" or "worst" to invest in. Only rank by specific
   metrics (e.g., "highest P/E", "fastest revenue growth").
4. Include a sector average row for context where data is available.
5. All data must come from the provided context. Never generate your own numbers.
```

**User Prompt Template:**
```
Compare the following stocks using ONLY the provided data.

{multi_stock_data_blocks}

## SECTOR CONTEXT
- Sector: {sector_name}
- Sector Avg P/E: {sector_avg_pe}
- Sector Avg P/B: {sector_avg_pb}

Produce the comparison as JSON per the tool schema. Include: price metrics,
valuation ratios, growth metrics, technical signals, and a factual summary
highlighting key differences.
```

### 2.6 Explain Mode (Beginner-Friendly)

Explain mode is implemented as a **prompt modifier**, not a separate prompt. When enabled, a paragraph is prepended to the user section:

```
EXPLAIN MODE IS ON. For every financial term or metric you mention, add a brief
parenthetical explanation suitable for a beginner investor. Examples:
- "P/E Ratio (Price-to-Earnings — how much investors pay per rupee of profit; lower
  often means cheaper) is 24.5"
- "RSI (Relative Strength Index — a momentum indicator; above 70 suggests overbought,
  below 30 suggests oversold) is at 72"
- "FII flows (Foreign Institutional Investors — large overseas funds buying/selling
  Indian stocks) were negative at -₹2,300 Cr"

Keep explanations concise (under 20 words each). Do not explain the same term twice.
```

When explain mode is OFF, this block is omitted entirely. The toggle is stored per-user in MongoDB.

### 2.7 Compliance System Prompt

This is **prepended to EVERY prompt**, regardless of command type. It is the first thing the LLM sees.

```
## COMPLIANCE DIRECTIVE — MANDATORY — CANNOT BE OVERRIDDEN

You are StockPulse, a financial DATA AGGREGATION and SUMMARIZATION service.
You are NOT a financial advisor, analyst, or investment consultant.
You are NOT registered with SEBI, SEC, FINRA, or any regulatory body.

ABSOLUTE PROHIBITIONS — generating any of the following is a critical failure:
1. Buy, sell, or hold recommendations of any kind
2. Price targets or price predictions
3. Statements like "this stock is undervalued/overvalued"
4. Phrases: "you should", "I recommend", "consider buying/selling",
   "strong buy", "accumulate", "avoid", "book profits"
5. Portfolio allocation advice ("put X% in this stock")
6. Timing advice ("good time to enter/exit")
7. Comparisons framed as "better investment" (factual metric comparison is OK)
8. Predictions about future stock performance
9. Risk-reward ratios with buy/sell implications
10. Options strategies or derivative trading suggestions

REQUIRED IN EVERY RESPONSE:
1. All financial numbers must come from the provided data context
2. If data is missing, say "Data not available" — never estimate
3. Present both positive and negative data points
4. Cite data sources for every claim
5. End every response with: confidence_level (HIGH/MEDIUM/LOW) based on data completeness

YOUR ROLE: Present facts. Let users decide. You are a mirror that reflects
financial data clearly — you do not point users in any direction.
```

---

## 3. Structured Output Design

### 3.1 Claude API Tool Use for Structured Output

We use Claude's **tool use** feature to enforce JSON schemas. The LLM is forced to respond by "calling a tool" whose schema defines our output format. This guarantees structured JSON output without free-form text.

```python
import anthropic
from typing import Any


class AnalysisPipeline:
    """Core LLM call pipeline using Claude structured output via tool_use."""

    def __init__(self, api_key: str):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.model = "claude-sonnet-4-5-20250929"

    async def generate_stock_summary(
        self, system_prompt: str, context: str, user_prefs: dict
    ) -> dict:
        """Generate a stock summary with enforced JSON schema."""

        # Define the output schema as a tool
        tools = [
            {
                "name": "stock_summary_output",
                "description": "Output the stock data summary in structured format",
                "input_schema": STOCK_SUMMARY_SCHEMA,
            }
        ]

        response = self.client.messages.create(
            model=self.model,
            max_tokens=4096,
            system=system_prompt,
            tools=tools,
            tool_choice={"type": "tool", "name": "stock_summary_output"},
            messages=[
                {
                    "role": "user",
                    "content": f"{context}\n\nProduce your analysis using the stock_summary_output tool.",
                }
            ],
        )

        # Extract the tool call result
        for block in response.content:
            if block.type == "tool_use":
                return block.input

        raise ValueError("LLM did not produce structured output")


# ─── JSON Schemas ───────────────────────────────────────────────

STOCK_SUMMARY_SCHEMA = {
    "type": "object",
    "required": [
        "ticker", "exchange", "timestamp", "price_action",
        "fundamental_snapshot", "technical_signals", "news_summary",
        "data_assessment", "confidence_level", "data_sources",
    ],
    "properties": {
        "ticker": {"type": "string"},
        "exchange": {"type": "string", "enum": ["NSE", "BSE"]},
        "timestamp": {"type": "string", "description": "ISO 8601 timestamp"},
        "price_action": {
            "type": "object",
            "required": ["current_price", "day_change_pct", "summary"],
            "properties": {
                "current_price": {"type": "number"},
                "day_change_pct": {"type": "number"},
                "volume_vs_avg": {"type": "string", "description": "e.g. '1.5x above average'"},
                "position_in_52wk": {"type": "string", "description": "e.g. '12% below 52-week high'"},
                "summary": {"type": "string", "description": "2-3 sentence factual summary of price action"},
            },
        },
        "fundamental_snapshot": {
            "type": "object",
            "required": ["pe_ratio", "summary"],
            "properties": {
                "pe_ratio": {"type": ["number", "null"]},
                "pb_ratio": {"type": ["number", "null"]},
                "market_cap_cr": {"type": ["number", "null"]},
                "dividend_yield_pct": {"type": ["number", "null"]},
                "roe_pct": {"type": ["number", "null"]},
                "debt_to_equity": {"type": ["number", "null"]},
                "revenue_growth_yoy_pct": {"type": ["number", "null"]},
                "profit_growth_yoy_pct": {"type": ["number", "null"]},
                "sector_comparison": {
                    "type": "string",
                    "description": "How key ratios compare to sector averages",
                },
                "summary": {"type": "string", "description": "3-4 sentence factual summary"},
            },
        },
        "technical_signals": {
            "type": "object",
            "required": ["rsi_14", "macd_signal", "summary"],
            "properties": {
                "rsi_14": {"type": ["number", "null"]},
                "rsi_interpretation": {
                    "type": "string",
                    "enum": ["OVERBOUGHT", "OVERSOLD", "NEUTRAL", "N/A"],
                },
                "macd_signal": {
                    "type": "string",
                    "enum": ["BULLISH", "BEARISH", "NEUTRAL", "N/A"],
                },
                "sma_50_position": {"type": "string", "description": "Price vs SMA 50"},
                "sma_200_position": {"type": "string", "description": "Price vs SMA 200"},
                "summary": {"type": "string", "description": "2-3 sentence factual summary"},
            },
        },
        "news_summary": {
            "type": "object",
            "required": ["articles", "overall_sentiment"],
            "properties": {
                "articles": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "required": ["title", "source", "date", "summary"],
                        "properties": {
                            "title": {"type": "string"},
                            "source": {"type": "string"},
                            "date": {"type": "string"},
                            "summary": {"type": "string"},
                            "impact": {"type": "string", "enum": ["HIGH", "MEDIUM", "LOW"]},
                        },
                    },
                },
                "overall_sentiment": {
                    "type": "string",
                    "enum": ["POSITIVE", "NEGATIVE", "MIXED", "NEUTRAL"],
                },
            },
        },
        "data_assessment": {
            "type": "object",
            "required": ["bullish_data_points", "bearish_data_points", "key_data_to_watch"],
            "properties": {
                "bullish_data_points": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "Factual data points that are positive (e.g., 'Revenue grew 15% YoY')",
                },
                "bearish_data_points": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "Factual data points that are negative (e.g., 'Debt/Equity at 1.8, above sector avg')",
                },
                "key_data_to_watch": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "Upcoming events or data releases (e.g., 'Q3 earnings on Feb 15')",
                },
            },
        },
        "confidence_level": {
            "type": "string",
            "enum": ["HIGH", "MEDIUM", "LOW"],
            "description": "Based on data completeness and source reliability",
        },
        "data_sources": {
            "type": "array",
            "items": {"type": "string"},
            "description": "All data sources used",
        },
    },
}

MORNING_BRIEF_SCHEMA = {
    "type": "object",
    "required": ["date", "global_cues", "indian_market", "watchlist_highlights", "key_events"],
    "properties": {
        "date": {"type": "string"},
        "global_cues": {
            "type": "object",
            "properties": {
                "us_markets_summary": {"type": "string"},
                "asian_markets_summary": {"type": "string"},
                "gift_nifty_indication": {"type": "string"},
                "key_global_events": {"type": "array", "items": {"type": "string"}},
            },
        },
        "indian_market": {
            "type": "object",
            "properties": {
                "fii_dii_summary": {"type": "string"},
                "currency_oil_summary": {"type": "string"},
                "vix_reading": {"type": "string"},
                "market_outlook_data": {"type": "string", "description": "Data-based view, no predictions"},
            },
        },
        "watchlist_highlights": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "ticker": {"type": "string"},
                    "key_update": {"type": "string"},
                    "data_point": {"type": "string"},
                },
            },
        },
        "key_events": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "event": {"type": "string"},
                    "time": {"type": "string"},
                    "impact": {"type": "string", "enum": ["HIGH", "MEDIUM", "LOW"]},
                },
            },
        },
    },
}

NEWS_DIGEST_SCHEMA = {
    "type": "object",
    "required": ["ticker", "articles", "overall_sentiment"],
    "properties": {
        "ticker": {"type": "string"},
        "articles": {
            "type": "array",
            "items": {
                "type": "object",
                "required": ["title", "source", "date", "summary", "impact", "sentiment"],
                "properties": {
                    "title": {"type": "string"},
                    "source": {"type": "string"},
                    "date": {"type": "string"},
                    "summary": {"type": "string", "description": "2-3 sentence summary"},
                    "impact": {"type": "string", "enum": ["HIGH", "MEDIUM", "LOW"]},
                    "sentiment": {"type": "string", "enum": ["POSITIVE", "NEGATIVE", "NEUTRAL"]},
                    "source_url": {"type": "string"},
                },
            },
        },
        "overall_sentiment": {"type": "string", "enum": ["POSITIVE", "NEGATIVE", "MIXED", "NEUTRAL"]},
        "sentiment_reasoning": {"type": "string"},
    },
}

SENTIMENT_ANALYSIS_SCHEMA = {
    "type": "object",
    "required": ["ticker", "overall_score", "reasoning", "confidence"],
    "properties": {
        "ticker": {"type": "string"},
        "overall_score": {
            "type": "number",
            "minimum": 1,
            "maximum": 10,
            "description": "1=very negative, 5=neutral, 10=very positive",
        },
        "news_sentiment": {
            "type": "object",
            "properties": {
                "score": {"type": "number", "minimum": 1, "maximum": 10},
                "article_count": {"type": "integer"},
                "key_drivers": {"type": "array", "items": {"type": "string"}},
            },
        },
        "social_sentiment": {
            "type": "object",
            "properties": {
                "score": {"type": "number", "minimum": 1, "maximum": 10},
                "mention_count": {"type": "integer"},
                "trending_topics": {"type": "array", "items": {"type": "string"}},
                "platforms": {"type": "array", "items": {"type": "string"}},
            },
        },
        "reasoning": {"type": "string", "description": "Explanation citing specific data"},
        "confidence": {"type": "string", "enum": ["HIGH", "MEDIUM", "LOW"]},
    },
}

PEER_COMPARISON_SCHEMA = {
    "type": "object",
    "required": ["tickers", "comparison_table", "summary"],
    "properties": {
        "tickers": {"type": "array", "items": {"type": "string"}},
        "sector": {"type": "string"},
        "comparison_table": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "ticker": {"type": "string"},
                    "price": {"type": "number"},
                    "market_cap_cr": {"type": "number"},
                    "pe_ratio": {"type": ["number", "null"]},
                    "pb_ratio": {"type": ["number", "null"]},
                    "roe_pct": {"type": ["number", "null"]},
                    "revenue_growth_pct": {"type": ["number", "null"]},
                    "profit_growth_pct": {"type": ["number", "null"]},
                    "debt_to_equity": {"type": ["number", "null"]},
                    "rsi_14": {"type": ["number", "null"]},
                    "dividend_yield_pct": {"type": ["number", "null"]},
                },
            },
        },
        "metric_leaders": {
            "type": "object",
            "description": "Which stock leads on each metric",
            "additionalProperties": {"type": "string"},
        },
        "summary": {
            "type": "string",
            "description": "Factual comparison summary — no ranking by 'best investment'",
        },
    },
}
```

### 3.2 Output Parsing & Validation Pipeline

```python
import json
import jsonschema
from typing import Optional


class OutputValidator:
    """Validates and sanitizes LLM structured output."""

    SCHEMAS = {
        "stock_summary": STOCK_SUMMARY_SCHEMA,
        "morning_brief": MORNING_BRIEF_SCHEMA,
        "news_digest": NEWS_DIGEST_SCHEMA,
        "sentiment": SENTIMENT_ANALYSIS_SCHEMA,
        "peer_comparison": PEER_COMPARISON_SCHEMA,
    }

    def validate(self, output: dict, schema_name: str) -> tuple[bool, list[str]]:
        """Validate output against JSON schema. Returns (is_valid, errors)."""
        schema = self.SCHEMAS.get(schema_name)
        if not schema:
            return False, [f"Unknown schema: {schema_name}"]

        try:
            jsonschema.validate(instance=output, schema=schema)
            return True, []
        except jsonschema.ValidationError as e:
            return False, [str(e.message)]
        except jsonschema.SchemaError as e:
            return False, [f"Schema error: {str(e.message)}"]

    def sanitize_numbers(self, output: dict, source_data: dict) -> dict:
        """Cross-check numbers in output against source data.

        Any number that doesn't match source data within tolerance
        gets flagged or replaced.
        """
        # This feeds into the Fact Verification layer (Section 7)
        return output
```

### 3.3 Ensuring Template Filling (Anti-Hallucination by Design)

The structured output approach prevents hallucination through multiple layers:

1. **Schema Enforcement**: Claude's tool_use forces output into a predefined JSON structure. The LLM cannot add extra fields or free-form commentary.
2. **Data Injection**: All financial numbers exist in the prompt context. The LLM's job is to SELECT and ORGANIZE, not GENERATE numbers.
3. **Enum Constraints**: Fields like `macd_signal`, `confidence_level`, and `sentiment` use enum types — the LLM can only choose from allowed values.
4. **Post-Validation**: `jsonschema.validate()` catches any schema violations before delivery.
5. **Fact Verification** (Section 7): Numbers in the output are cross-checked against the input data.

---

## 4. Compliance Filter Engine

### 4.1 Full Compliance Pipeline

```
LLM Raw Output
      │
      ▼
┌─────────────────────────┐
│  STAGE 1: PRE-GENERATION │  System prompt constraints (Section 2.7)
│  (Already applied)       │  Embedded in every LLM call
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│  STAGE 2: REGEX/KEYWORD  │  Fast pattern matching for banned words
│  SCAN                    │  ~1ms latency
└─────────────┬───────────┘
              │
         ┌────┴────┐
         │ PASS?   │
         └────┬────┘
          NO  │  YES
         ┌────┘    └────┐
         ▼              ▼
   ┌───────────┐  ┌───────────────────┐
   │ BLOCK &   │  │  STAGE 3: LLM      │  Secondary model checks primary
   │ REGENERATE│  │  COMPLIANCE REVIEW  │  GPT-4o-mini (cheap, fast)
   └───────────┘  └─────────┬─────────┘
                            │
                       ┌────┴────┐
                       │ PASS?   │
                       └────┬────┘
                        NO  │  YES
                       ┌────┘    └────┐
                       ▼              ▼
                 ┌───────────┐  ┌───────────────────┐
                 │ BLOCK &   │  │  STAGE 4: DISCLAIMER│
                 │ REGENERATE│  │  INJECTION           │
                 └───────────┘  └─────────┬───────────┘
                                          │
                                          ▼
                                ┌───────────────────┐
                                │  STAGE 5: CONFIDENCE│
                                │  SCORING & FLAGGING │
                                └─────────┬───────────┘
                                          │
                                          ▼
                                ┌───────────────────┐
                                │  STAGE 6: AUDIT LOG │
                                │  Write to MongoDB   │
                                └─────────────────────┘
```

### 4.2 Implementation

```python
import re
from datetime import datetime
from typing import Optional
from enum import Enum


class ComplianceVerdict(Enum):
    PASS = "pass"
    FAIL_KEYWORD = "fail_keyword"
    FAIL_LLM_REVIEW = "fail_llm_review"
    FLAGGED_LOW_CONFIDENCE = "flagged_low_confidence"


# ─── BANNED WORDS LIST (Indian Financial Regulatory Context) ──────

BANNED_WORDS_EXACT = [
    # Direct advisory language
    "buy", "sell", "hold", "accumulate", "avoid",
    "recommend", "recommendation", "suggested", "suggestion",
    # Target/prediction language
    "target price", "price target", "target of",
    "stop loss", "stop-loss", "stoploss",
    "entry point", "entry price", "entry level",
    "exit point", "exit price", "exit level",
    "book profit", "book profits", "profit booking",
    # Rating language
    "strong buy", "strong sell", "outperform", "underperform",
    "overweight", "underweight", "top pick", "best pick",
    # Valuation opinion language
    "undervalued", "overvalued", "fairly valued",
    "cheap stock", "expensive stock", "value buy",
    "multibagger", "multi-bagger", "wealth creator",
    "wealth destroyer",
    # Advice language
    "should invest", "must invest", "good investment",
    "bad investment", "safe investment", "risky investment",
    "invest in", "invest now", "don't invest",
    "you should", "i recommend", "i suggest",
    "consider buying", "consider selling",
    "good time to buy", "good time to sell",
    "right time to enter", "right time to exit",
    # SEBI-specific banned phrases
    "guaranteed returns", "assured returns", "risk-free",
    "sure shot", "jackpot", "tip of the day",
    "intraday tip", "stock tip", "market tip",
    "insider information", "insider tip",
    # Options/derivatives advisory
    "call option strategy", "put option strategy",
    "iron condor", "bull spread", "bear spread",
]

BANNED_PATTERNS_REGEX = [
    r"(?:should|must|need to)\s+(?:buy|sell|hold|invest|exit|enter)",
    r"(?:i|we)\s+(?:recommend|suggest|advise|believe you should)",
    r"target\s*(?:price|of)\s*(?:₹|rs\.?|inr)?\s*[\d,]+",
    r"stop\s*-?\s*loss\s*(?:at|of|:)?\s*(?:₹|rs\.?|inr)?\s*[\d,]+",
    r"(?:buy|sell)\s+(?:at|above|below|near)\s*(?:₹|rs\.?|inr)?\s*[\d,]+",
    r"(?:entry|exit)\s*(?:at|near|around)\s*(?:₹|rs\.?|inr)?\s*[\d,]+",
    r"(?:upside|downside)\s+(?:potential|target)\s+(?:of\s+)?[\d]+%",
    r"(?:risk|reward)\s*(?::|ratio)\s*\d+\s*:\s*\d+",
    r"(?:this stock|it)\s+(?:is|looks)\s+(?:undervalued|overvalued|cheap|expensive)",
    r"(?:add|reduce|trim)\s+(?:position|exposure|holding)",
]


class ComplianceFilter:
    """Multi-stage compliance filter for all LLM outputs."""

    def __init__(self, llm_client, mongo_db):
        self.llm_client = llm_client  # For LLM review stage
        self.db = mongo_db
        self.audit_collection = mongo_db["compliance_audit"]

        # Compile regex patterns once
        self.compiled_patterns = [
            re.compile(p, re.IGNORECASE) for p in BANNED_PATTERNS_REGEX
        ]
        self.banned_words_set = set(w.lower() for w in BANNED_WORDS_EXACT)

    async def check(
        self,
        output: dict,
        analysis_type: str,
        user_id: str,
        request_id: str,
    ) -> tuple[ComplianceVerdict, Optional[str], dict]:
        """
        Run full compliance pipeline.

        Returns:
            (verdict, reason_if_failed, audit_record)
        """
        # Flatten all string values from the output for scanning
        text_to_scan = self._extract_all_text(output)

        # Stage 2: Keyword/regex scan
        keyword_result = self._keyword_scan(text_to_scan)
        if keyword_result:
            audit = await self._log_audit(
                request_id, user_id, analysis_type,
                ComplianceVerdict.FAIL_KEYWORD, keyword_result, output,
            )
            return ComplianceVerdict.FAIL_KEYWORD, keyword_result, audit

        # Stage 3: LLM compliance review
        llm_result = await self._llm_review(text_to_scan)
        if llm_result["is_advisory"]:
            audit = await self._log_audit(
                request_id, user_id, analysis_type,
                ComplianceVerdict.FAIL_LLM_REVIEW, llm_result["reason"], output,
            )
            return ComplianceVerdict.FAIL_LLM_REVIEW, llm_result["reason"], audit

        # Stage 5: Confidence check
        confidence = output.get("confidence_level", "MEDIUM")
        verdict = ComplianceVerdict.PASS
        if confidence == "LOW":
            verdict = ComplianceVerdict.FLAGGED_LOW_CONFIDENCE

        audit = await self._log_audit(
            request_id, user_id, analysis_type,
            verdict, None, output,
        )
        return verdict, None, audit

    def _extract_all_text(self, obj: dict | list | str, depth: int = 0) -> str:
        """Recursively extract all string values from nested dict/list."""
        if depth > 10:
            return ""
        if isinstance(obj, str):
            return obj + " "
        if isinstance(obj, dict):
            return " ".join(self._extract_all_text(v, depth + 1) for v in obj.values())
        if isinstance(obj, list):
            return " ".join(self._extract_all_text(item, depth + 1) for item in obj)
        return ""

    def _keyword_scan(self, text: str) -> Optional[str]:
        """Stage 2: Fast keyword and regex scan."""
        text_lower = text.lower()

        # Check exact banned phrases
        for phrase in BANNED_WORDS_EXACT:
            # Word boundary check to avoid false positives
            # e.g., "household" should not trigger "hold"
            pattern = r'\b' + re.escape(phrase) + r'\b'
            if re.search(pattern, text_lower):
                return f"Banned phrase detected: '{phrase}'"

        # Check regex patterns
        for i, pattern in enumerate(self.compiled_patterns):
            match = pattern.search(text)
            if match:
                return f"Advisory pattern detected: '{match.group()}' (pattern #{i})"

        return None

    async def _llm_review(self, text: str) -> dict:
        """Stage 3: Use a secondary LLM to review for advisory language."""
        review_prompt = """You are a financial compliance reviewer. Analyze the
following text and determine if it contains investment advice, buy/sell
recommendations, price predictions, or any language that could be construed as
financial advisory under SEBI (Investment Advisers) Regulations, 2013.

TEXT TO REVIEW:
{text}

Respond with ONLY a JSON object:
{{
  "is_advisory": true/false,
  "reason": "explanation if advisory, null if not",
  "flagged_phrases": ["list", "of", "problematic", "phrases"]
}}"""

        # Use GPT-4o-mini for cost efficiency (this is a simple classification)
        import openai
        client = openai.AsyncOpenAI()
        response = await client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "user", "content": review_prompt.format(text=text[:4000])}
            ],
            response_format={"type": "json_object"},
            max_tokens=300,
            temperature=0,
        )

        return json.loads(response.choices[0].message.content)

    async def _log_audit(
        self,
        request_id: str,
        user_id: str,
        analysis_type: str,
        verdict: ComplianceVerdict,
        reason: Optional[str],
        output: dict,
    ) -> dict:
        """Stage 6: Write audit log to MongoDB."""
        record = {
            "request_id": request_id,
            "user_id": user_id,
            "analysis_type": analysis_type,
            "verdict": verdict.value,
            "reason": reason,
            "output_hash": hashlib.sha256(
                json.dumps(output, sort_keys=True).encode()
            ).hexdigest(),
            "output_snapshot": output,  # Full output for audit
            "timestamp": datetime.utcnow(),
            "reviewed_by": "compliance_filter_v1",
        }
        await self.audit_collection.insert_one(record)
        return record


def inject_disclaimer(formatted_message: str) -> str:
    """Stage 4: Append mandatory disclaimer to every Telegram message."""
    disclaimer = (
        "\n\n---\n"
        "📊 _Data sourced from yfinance, FMP, and web sources. "
        "AI-generated summary — verify independently._\n"
        "⚠️ _StockPulse is a data aggregation service, not a financial advisor. "
        "Not registered with SEBI/SEC. This is not investment advice. "
        "Consult a qualified financial advisor before making investment decisions._"
    )
    return formatted_message + disclaimer
```

### 4.3 Audit Log Schema (MongoDB)

```javascript
// Collection: compliance_audit
{
  "_id": ObjectId,
  "request_id": "uuid-v4",
  "user_id": "telegram_chat_id",
  "analysis_type": "stock_summary | morning_brief | news_digest | sentiment | peer_comparison",
  "verdict": "pass | fail_keyword | fail_llm_review | flagged_low_confidence",
  "reason": "Banned phrase detected: 'buy'" | null,
  "output_hash": "sha256_of_output",
  "output_snapshot": { /* full JSON output */ },
  "input_data_sources": ["yfinance", "fmp", "tinyfish_news"],
  "llm_model": "claude-sonnet-4-5-20250929",
  "llm_tokens_used": { "input": 4200, "output": 1800 },
  "compliance_review_model": "gpt-4o-mini",
  "timestamp": ISODate("2026-02-25T09:30:00Z"),
  "reviewed_by": "compliance_filter_v1",
  "processing_time_ms": 2400,
  // TTL index: auto-delete after 2 years (regulatory retention)
  "expires_at": ISODate("2028-02-25T09:30:00Z")
}
```

**Retention Policy:** 2-year retention for all audit logs. Meets typical financial regulatory requirements. Implemented via MongoDB TTL index on `expires_at`.

---

## 5. TinyFish Web Agent Integration Pipeline

### 5.1 TinyFish API Client

```python
import httpx
import json
from typing import Optional, AsyncIterator
from dataclasses import dataclass


@dataclass
class TinyFishConfig:
    api_key: str
    base_url: str = "https://api.tinyfish.io/v1"
    timeout: int = 30  # seconds
    max_retries: int = 2


class TinyFishClient:
    """Client for TinyFish Web Agent API (REST + SSE streaming)."""

    def __init__(self, config: TinyFishConfig):
        self.config = config
        self.http = httpx.AsyncClient(
            base_url=config.base_url,
            headers={
                "Authorization": f"Bearer {config.api_key}",
                "Content-Type": "application/json",
            },
            timeout=config.timeout,
        )

    async def run_agent(
        self,
        goal: str,
        url: str,
        extract_schema: Optional[dict] = None,
    ) -> dict:
        """
        Run a TinyFish web agent task.

        Args:
            goal: Natural language description of what to extract
            url: Target URL to scrape
            extract_schema: Optional JSON schema for structured extraction

        Returns:
            Extracted data as dict
        """
        payload = {
            "goal": goal,
            "url": url,
            "options": {
                "wait_for_content": True,
                "timeout_ms": self.config.timeout * 1000,
                "extract_schema": extract_schema,
            },
        }

        for attempt in range(self.config.max_retries + 1):
            try:
                response = await self.http.post("/agent/run", json=payload)
                response.raise_for_status()
                result = response.json()

                if result.get("status") == "success":
                    return result.get("data", {})
                elif result.get("status") == "partial":
                    # Got some data but not everything
                    return result.get("data", {})
                else:
                    if attempt < self.config.max_retries:
                        continue
                    raise TinyFishError(f"Agent failed: {result.get('error', 'Unknown')}")

            except httpx.TimeoutException:
                if attempt < self.config.max_retries:
                    continue
                raise TinyFishError(f"Timeout after {self.config.timeout}s scraping {url}")

        return {}

    async def run_agent_streaming(
        self,
        goal: str,
        url: str,
    ) -> AsyncIterator[dict]:
        """Run agent with SSE streaming for real-time progress."""
        payload = {"goal": goal, "url": url, "stream": True}

        async with self.http.stream("POST", "/agent/run", json=payload) as response:
            async for line in response.aiter_lines():
                if line.startswith("data: "):
                    data = json.loads(line[6:])
                    yield data


class TinyFishError(Exception):
    pass
```

### 5.2 Scraping Financial Data Sources

```python
class FinancialScraper:
    """Uses TinyFish Web Agent to scrape Indian financial sites."""

    def __init__(self, tinyfish: TinyFishClient, redis_client):
        self.tf = tinyfish
        self.redis = redis_client

    # ─── 5.2a: MoneyControl Stock Page ─────────────────────────

    async def scrape_moneycontrol_news(self, ticker: str) -> list[dict]:
        """Scrape stock-specific news from MoneyControl."""
        cache_key = f"tf:news:mc:{ticker}:{datetime.utcnow().strftime('%Y%m%d_%H')}"
        cached = await self.redis.get(cache_key)
        if cached:
            return json.loads(cached)

        url = f"https://www.moneycontrol.com/news/tags/{ticker.lower()}.html"

        result = await self.tf.run_agent(
            goal=f"Extract the latest 5 news articles about {ticker} stock. "
                 f"For each article, get: title, publication date, first paragraph "
                 f"as summary, and the article URL.",
            url=url,
            extract_schema={
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "title": {"type": "string"},
                        "date": {"type": "string"},
                        "summary": {"type": "string"},
                        "url": {"type": "string"},
                    },
                },
            },
        )

        articles = [
            {**a, "source": "MoneyControl"}
            for a in (result if isinstance(result, list) else [])
        ]

        # Cache for 1 hour
        await self.redis.setex(cache_key, 3600, json.dumps(articles))
        return articles

    # ─── 5.2b: BSE Filing Extraction ──────────────────────────

    async def scrape_bse_filings(self, ticker: str, scrip_code: str) -> list[dict]:
        """Extract recent corporate filings from BSE India."""
        cache_key = f"tf:filings:bse:{ticker}:{datetime.utcnow().strftime('%Y%m%d')}"
        cached = await self.redis.get(cache_key)
        if cached:
            return json.loads(cached)

        url = f"https://www.bseindia.com/corporates/ann.html?scrip={scrip_code}"

        result = await self.tf.run_agent(
            goal=f"Extract the 3 most recent corporate filings/announcements for "
                 f"scrip code {scrip_code}. For each filing, get: type (e.g., "
                 f"'Board Meeting Outcome', 'Financial Results', 'Corporate Action'), "
                 f"date, and a brief description of the content.",
            url=url,
            extract_schema={
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "type": {"type": "string"},
                        "date": {"type": "string"},
                        "content": {"type": "string"},
                    },
                },
            },
        )

        filings = result if isinstance(result, list) else []

        await self.redis.setex(cache_key, 86400, json.dumps(filings))  # 24h cache
        return filings

    # ─── 5.2c: Economic Times / LiveMint News ──────────────────

    async def scrape_et_news(self, ticker: str) -> list[dict]:
        """Scrape news from Economic Times."""
        url = f"https://economictimes.indiatimes.com/topic/{ticker.lower()}"

        result = await self.tf.run_agent(
            goal=f"Extract the latest 3 news articles about {ticker}. "
                 f"Get title, date, and first 2 sentences as summary.",
            url=url,
            extract_schema={
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "title": {"type": "string"},
                        "date": {"type": "string"},
                        "summary": {"type": "string"},
                        "url": {"type": "string"},
                    },
                },
            },
        )

        return [
            {**a, "source": "Economic Times"}
            for a in (result if isinstance(result, list) else [])
        ]

    async def scrape_livemint_news(self, ticker: str) -> list[dict]:
        """Scrape news from LiveMint."""
        url = f"https://www.livemint.com/market/stock-market-news"

        result = await self.tf.run_agent(
            goal=f"Search for news articles mentioning {ticker} on this page. "
                 f"Extract up to 3 articles with: title, date, summary (2 sentences).",
            url=url,
        )

        return [
            {**a, "source": "LiveMint"}
            for a in (result if isinstance(result, list) else [])
        ]

    # ─── 5.2d: Social Sentiment (Twitter/Reddit) ──────────────

    async def scrape_social_sentiment(self, ticker: str) -> dict:
        """Gather social mentions from Reddit and Twitter."""
        # Reddit (r/IndianStreetBets)
        reddit_result = await self.tf.run_agent(
            goal=f"Search for recent posts mentioning {ticker} stock in "
                 f"r/IndianStreetBets. Count mentions in the last 24 hours. "
                 f"Get the top 3 post titles and their sentiment (positive/negative/neutral).",
            url=f"https://www.reddit.com/r/IndianStreetBets/search/?q={ticker}&sort=new&t=day",
        )

        # Twitter/X search
        twitter_result = await self.tf.run_agent(
            goal=f"Search for recent tweets about ${ticker} stock. "
                 f"Count mentions and identify the overall tone.",
            url=f"https://twitter.com/search?q=%24{ticker}&src=typed_query&f=live",
        )

        return {
            "reddit": reddit_result,
            "twitter": twitter_result,
            "sources": ["reddit_indianstreetbets", "twitter"],
        }

    # ─── Unified Scraper Methods ──────────────────────────────

    async def scrape_news(self, ticker: str) -> list[dict]:
        """Scrape news from all sources in parallel."""
        results = await asyncio.gather(
            self.scrape_moneycontrol_news(ticker),
            self.scrape_et_news(ticker),
            self.scrape_livemint_news(ticker),
            return_exceptions=True,
        )

        all_articles = []
        for result in results:
            if not isinstance(result, Exception) and result:
                all_articles.extend(result)

        # Deduplicate by title similarity
        return self._deduplicate_articles(all_articles)

    async def scrape_filings(self, ticker: str, exchange: str) -> list[dict]:
        """Scrape filings — needs scrip code mapping."""
        scrip_code = await self._get_scrip_code(ticker)
        if scrip_code:
            return await self.scrape_bse_filings(ticker, scrip_code)
        return []

    def _deduplicate_articles(self, articles: list[dict]) -> list[dict]:
        """Remove duplicate articles based on title similarity."""
        seen_titles = set()
        unique = []
        for article in articles:
            title_key = article.get("title", "").lower().strip()[:50]
            if title_key not in seen_titles:
                seen_titles.add(title_key)
                unique.append(article)
        return unique[:5]  # Max 5 articles

    async def _get_scrip_code(self, ticker: str) -> Optional[str]:
        """Map NSE ticker to BSE scrip code. Cached in Redis."""
        cache_key = f"scrip_map:{ticker}"
        cached = await self.redis.get(cache_key)
        if cached:
            return cached.decode()

        # This mapping should be pre-loaded for Top 200 stocks
        # Fallback: scrape BSE search
        return None
```

### 5.3 Error Handling & Fallback Strategy

```python
class DataFetchOrchestrator:
    """Orchestrates data fetching with fallback chains."""

    FALLBACK_CHAINS = {
        "news": [
            ("tinyfish_moneycontrol", "scrape_moneycontrol_news"),
            ("tinyfish_et", "scrape_et_news"),
            ("google_news_rss", "_fetch_google_news_rss"),  # No TinyFish needed
        ],
        "filings": [
            ("tinyfish_bse", "scrape_bse_filings"),
            ("fmp_filings", "_fetch_fmp_filings"),  # API fallback
        ],
        "price": [
            ("yfinance", "_fetch_yfinance"),
            ("fmp", "_fetch_fmp_price"),
            ("tinyfish_moneycontrol", "_scrape_price_from_mc"),
        ],
    }

    async def fetch_with_fallback(self, data_type: str, ticker: str, **kwargs) -> dict:
        """Try each source in the fallback chain until one succeeds."""
        chain = self.FALLBACK_CHAINS.get(data_type, [])
        errors = []

        for source_name, method_name in chain:
            try:
                method = getattr(self, method_name)
                result = await asyncio.wait_for(
                    method(ticker, **kwargs),
                    timeout=15.0,
                )
                if result:
                    return {"data": result, "source": source_name, "fallback_used": len(errors) > 0}
            except Exception as e:
                errors.append({"source": source_name, "error": str(e)})
                continue

        # All sources failed
        return {
            "data": None,
            "source": None,
            "errors": errors,
            "fallback_used": True,
        }
```

### 5.4 Data Cleaning — Raw Scraped Data → Structured Data

```python
class ScrapedDataCleaner:
    """Cleans and normalizes raw scraped data for LLM consumption."""

    @staticmethod
    def clean_news_article(raw: dict) -> dict:
        """Normalize a scraped news article."""
        return {
            "title": raw.get("title", "").strip()[:200],
            "source": raw.get("source", "Unknown"),
            "date": ScrapedDataCleaner._normalize_date(raw.get("date", "")),
            "summary": ScrapedDataCleaner._clean_text(
                raw.get("summary", ""), max_chars=500
            ),
            "url": raw.get("url", ""),
        }

    @staticmethod
    def _clean_text(text: str, max_chars: int = 500) -> str:
        """Remove HTML artifacts, excess whitespace, and truncate."""
        import html
        text = html.unescape(text)
        text = re.sub(r"<[^>]+>", "", text)       # Strip HTML tags
        text = re.sub(r"\s+", " ", text).strip()   # Collapse whitespace
        text = re.sub(r"[\x00-\x1f\x7f-\x9f]", "", text)  # Remove control chars
        return text[:max_chars]

    @staticmethod
    def _normalize_date(date_str: str) -> str:
        """Try to parse various date formats into ISO format."""
        from dateutil import parser
        try:
            dt = parser.parse(date_str, fuzzy=True)
            return dt.strftime("%Y-%m-%d")
        except (ValueError, TypeError):
            return date_str  # Return as-is if parsing fails
```

### 5.5 Caching Strategy for Scraped Results

| Data Type | Cache Key Pattern | TTL | Rationale |
|-----------|-------------------|-----|-----------|
| News articles | `tf:news:{source}:{ticker}:{YYYYMMDD_HH}` | 1 hour | News changes frequently |
| BSE filings | `tf:filings:bse:{ticker}:{YYYYMMDD}` | 24 hours | Filings are daily at most |
| Social sentiment | `tf:social:{ticker}:{YYYYMMDD_HH}` | 30 minutes | Sentiment changes fast |
| Scraped price (fallback) | `tf:price:{ticker}:{YYYYMMDD_HHMM}` | 5 minutes | Only used as fallback |
| Scrip code mapping | `scrip_map:{ticker}` | 30 days | Rarely changes |

---

## 6. Multi-Model Orchestration

### 6.1 Model Assignment Strategy

| Task | Primary Model | Rationale | Fallback |
|------|--------------|-----------|----------|
| Stock data summary | Claude Sonnet 4.5 | Best financial analysis, structured output | GPT-4o-mini |
| Morning market brief | Claude Sonnet 4.5 | Complex multi-source synthesis | GPT-4o-mini |
| News digest | GPT-4o-mini | Simple summarization, 10x cheaper | Claude Sonnet 4.5 |
| Sentiment analysis | Claude Sonnet 4.5 | Nuanced understanding needed | GPT-4o-mini |
| Peer comparison | Claude Sonnet 4.5 | Multi-stock reasoning | GPT-4o-mini |
| Compliance review (Stage 3) | GPT-4o-mini | Simple classification, cost-efficient | — |
| Explain mode enrichment | GPT-4o-mini | Adding explanations to existing text | — |

### 6.2 Fallback Chain Implementation

```python
class ModelOrchestrator:
    """Manages multi-model LLM calls with fallback chains."""

    def __init__(self, claude_client, openai_client, redis_client):
        self.claude = claude_client
        self.openai = openai_client
        self.redis = redis_client

    async def generate(
        self,
        task_type: str,
        system_prompt: str,
        user_prompt: str,
        tools: list[dict],
        tool_choice: dict,
    ) -> dict:
        """
        Generate with automatic fallback:
        Claude Sonnet 4.5 → GPT-4o-mini → Cached response → Error message
        """
        # Attempt 1: Primary model (Claude)
        try:
            result = await asyncio.wait_for(
                self._call_claude(system_prompt, user_prompt, tools, tool_choice),
                timeout=30.0,
            )
            return {"data": result, "model": "claude-sonnet-4-5", "fallback": False}
        except Exception as e:
            pass  # Fall through to GPT-4o-mini

        # Attempt 2: Fallback model (GPT-4o-mini)
        try:
            result = await asyncio.wait_for(
                self._call_openai(system_prompt, user_prompt, tools),
                timeout=20.0,
            )
            return {"data": result, "model": "gpt-4o-mini", "fallback": True}
        except Exception as e:
            pass  # Fall through to cache

        # Attempt 3: Return cached response (same ticker, today)
        cached = await self._get_cached_analysis(task_type, user_prompt)
        if cached:
            cached["_cached"] = True
            cached["_cache_note"] = "This analysis was generated earlier today. Live data may differ."
            return {"data": cached, "model": "cache", "fallback": True}

        # Attempt 4: Error message
        return {
            "data": None,
            "model": None,
            "fallback": True,
            "error": "All AI models are currently unavailable. Please try again in a few minutes.",
        }

    async def _call_claude(self, system_prompt, user_prompt, tools, tool_choice):
        response = self.claude.messages.create(
            model="claude-sonnet-4-5-20250929",
            max_tokens=4096,
            system=system_prompt,
            tools=tools,
            tool_choice=tool_choice,
            messages=[{"role": "user", "content": user_prompt}],
        )
        for block in response.content:
            if block.type == "tool_use":
                return block.input
        raise ValueError("No tool output from Claude")

    async def _call_openai(self, system_prompt, user_prompt, tools):
        """Call GPT-4o-mini with function calling (equivalent to Claude tool_use)."""
        # Convert Claude tool schema to OpenAI function schema
        openai_functions = [
            {
                "name": t["name"],
                "description": t["description"],
                "parameters": t["input_schema"],
            }
            for t in tools
        ]

        response = await self.openai.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_prompt},
            ],
            functions=openai_functions,
            function_call={"name": openai_functions[0]["name"]},
            max_tokens=4096,
            temperature=0.2,
        )

        fc = response.choices[0].message.function_call
        return json.loads(fc.arguments)

    async def _get_cached_analysis(self, task_type: str, user_prompt: str):
        """Check Redis for a cached analysis from today."""
        # Extract ticker from prompt (simple heuristic)
        ticker_match = re.search(r"STOCK DATA — (\w+)", user_prompt)
        if not ticker_match:
            return None
        ticker = ticker_match.group(1)

        cache_key = f"analysis:{task_type}:{ticker}:{datetime.utcnow().strftime('%Y%m%d')}"
        cached = await self.redis.get(cache_key)
        return json.loads(cached) if cached else None
```

### 6.3 Token Usage & Cost Estimation

**Per-Analysis Token Estimates:**

| Analysis Type | Input Tokens | Output Tokens | Claude Cost | GPT-4o-mini Cost |
|--------------|-------------|---------------|-------------|-----------------|
| Stock Summary | ~4,500 | ~2,000 | $0.0135 + $0.030 = **$0.044** | $0.0007 + $0.0012 = **$0.002** |
| Morning Brief | ~3,500 | ~1,500 | $0.0105 + $0.023 = **$0.033** | $0.0005 + $0.0009 = **$0.001** |
| News Digest | ~2,500 | ~1,000 | $0.0075 + $0.015 = **$0.023** | $0.0004 + $0.0006 = **$0.001** |
| Sentiment | ~3,000 | ~800 | $0.009 + $0.012 = **$0.021** | $0.0005 + $0.0005 = **$0.001** |
| Peer Comparison | ~8,000 | ~2,500 | $0.024 + $0.038 = **$0.062** | $0.0012 + $0.0015 = **$0.003** |
| Compliance Review | ~2,000 | ~200 | N/A | **$0.0004** |

**Claude Sonnet 4.5 pricing:** $3/M input, $15/M output
**GPT-4o-mini pricing:** $0.15/M input, $0.60/M output

### 6.4 Monthly Cost Projections

Assumptions:
- Average 5 analyses/user/day (2 summaries, 1 brief, 1 news, 1 other)
- 70% use Claude (summaries, sentiment, comparisons), 30% use GPT-4o-mini (news, compliance)
- Compliance review on every output adds ~$0.0004/analysis

| Users (DAU) | Analyses/Day | Claude Cost/Day | GPT-4o-mini/Day | Monthly Total |
|-------------|-------------|----------------|-----------------|---------------|
| 100 | 500 | $15.40 | $0.70 | **$483** |
| 1,000 | 5,000 | $154 | $7 | **$4,830** |
| 10,000 | 50,000 | $1,540 | $70 | **$48,300** |

**Cost Optimization Levers:**
1. Move news digest to GPT-4o-mini by default (saves ~40% per digest)
2. Cache aggressively — same stock, same day = reuse analysis (could reduce API calls by 60%+)
3. Pre-compute top 30 stocks daily — serve from cache for most requests
4. After caching optimization, realistic costs:

| Users (DAU) | Analyses/Day | Cache Hit Rate | Monthly Cost (with cache) |
|-------------|-------------|---------------|--------------------------|
| 100 | 500 | 40% | **$290** |
| 1,000 | 5,000 | 50% | **$2,415** |
| 10,000 | 50,000 | 60% | **$19,320** |

---

## 7. Hallucination Prevention (Financial-Specific)

### 7.1 Core Principle: LLM Never Generates Financial Numbers

```
RULE: The LLM is a NARRATOR, not a SOURCE.

Every financial number in the output MUST be traceable to a number in the input.
The LLM's job is to:
  1. SELECT which data points are most relevant
  2. ORGANIZE them into a coherent narrative
  3. COMPARE them against context (sector avg, historical)
  4. DESCRIBE what the data shows

The LLM NEVER:
  1. Generates a stock price from memory
  2. Invents earnings figures
  3. Fabricates news events
  4. Estimates ratios not provided in the data
```

### 7.2 Data Injection Pattern

All financial data is injected into the prompt as structured tables. The LLM receives data like a journalist receives a press release — it reports on it, it doesn't write the press release.

```python
# BAD — LLM generates numbers from memory
prompt = "Tell me about Reliance Industries' financial performance"

# GOOD — All numbers injected, LLM only narrates
prompt = """
Analyze the following verified data for RELIANCE (NSE):

| Metric | Value | Source |
|--------|-------|--------|
| Current Price | ₹2,847.50 | yfinance (2026-02-25 15:30 IST) |
| P/E Ratio | 28.4 | yfinance |
| Revenue Growth YoY | 12.3% | FMP |
| RSI (14) | 67.2 | Computed from yfinance history |
...

Produce a summary using ONLY the numbers above. If a metric
is not in this table, say "Data not available."
"""
```

### 7.3 Cross-Verification Layer

```python
class FactVerifier:
    """Verifies LLM output numbers against source input data."""

    # Tolerance for floating point comparison
    PRICE_TOLERANCE = 0.01       # 1 paisa
    RATIO_TOLERANCE = 0.05       # 5% relative tolerance
    PERCENTAGE_TOLERANCE = 0.5   # 0.5 percentage points

    def verify(self, llm_output: dict, source_data: StockDataBundle) -> dict:
        """
        Compare every number in LLM output against source data.

        Returns:
            {
                "verified": True/False,
                "checks": [
                    {"field": "price_action.current_price", "llm": 2847.5, "source": 2847.5, "match": True},
                    ...
                ],
                "mismatches": [...],
                "unverifiable": [...],
            }
        """
        checks = []
        mismatches = []
        unverifiable = []

        # Check price action
        if llm_price := llm_output.get("price_action", {}).get("current_price"):
            if source_data.current_price:
                match = abs(llm_price - source_data.current_price) <= self.PRICE_TOLERANCE
                check = {
                    "field": "price_action.current_price",
                    "llm_value": llm_price,
                    "source_value": source_data.current_price,
                    "match": match,
                }
                checks.append(check)
                if not match:
                    mismatches.append(check)

        # Check fundamentals
        fundamental_checks = {
            "fundamental_snapshot.pe_ratio": (
                llm_output.get("fundamental_snapshot", {}).get("pe_ratio"),
                source_data.pe_ratio,
                self.RATIO_TOLERANCE,
            ),
            "fundamental_snapshot.pb_ratio": (
                llm_output.get("fundamental_snapshot", {}).get("pb_ratio"),
                source_data.pb_ratio,
                self.RATIO_TOLERANCE,
            ),
            "fundamental_snapshot.roe_pct": (
                llm_output.get("fundamental_snapshot", {}).get("roe_pct"),
                (source_data.roe or 0) * 100,
                self.PERCENTAGE_TOLERANCE,
            ),
            "fundamental_snapshot.debt_to_equity": (
                llm_output.get("fundamental_snapshot", {}).get("debt_to_equity"),
                source_data.debt_to_equity,
                self.RATIO_TOLERANCE,
            ),
        }

        for field, (llm_val, source_val, tolerance) in fundamental_checks.items():
            if llm_val is not None:
                if source_val is not None:
                    if isinstance(tolerance, float) and tolerance < 1:
                        # Relative tolerance
                        match = source_val == 0 or abs(llm_val - source_val) / abs(source_val) <= tolerance
                    else:
                        # Absolute tolerance
                        match = abs(llm_val - source_val) <= tolerance

                    check = {
                        "field": field,
                        "llm_value": llm_val,
                        "source_value": source_val,
                        "match": match,
                    }
                    checks.append(check)
                    if not match:
                        mismatches.append(check)
                else:
                    unverifiable.append({
                        "field": field,
                        "llm_value": llm_val,
                        "reason": "No source data to verify against",
                    })

        # Check technical indicators
        if llm_rsi := llm_output.get("technical_signals", {}).get("rsi_14"):
            if source_data.rsi_14:
                match = abs(llm_rsi - source_data.rsi_14) <= self.PERCENTAGE_TOLERANCE
                check = {
                    "field": "technical_signals.rsi_14",
                    "llm_value": llm_rsi,
                    "source_value": source_data.rsi_14,
                    "match": match,
                }
                checks.append(check)
                if not match:
                    mismatches.append(check)

        return {
            "verified": len(mismatches) == 0,
            "total_checks": len(checks),
            "passed": len(checks) - len(mismatches),
            "checks": checks,
            "mismatches": mismatches,
            "unverifiable": unverifiable,
        }

    def handle_verification_failure(
        self, verification_result: dict, llm_output: dict, source_data: StockDataBundle
    ) -> dict:
        """
        When verification fails:
        1. Replace mismatched numbers with source data
        2. Add a data quality warning
        3. Flag for manual review if >2 mismatches
        """
        corrected_output = llm_output.copy()

        for mismatch in verification_result["mismatches"]:
            field_path = mismatch["field"].split(".")
            # Navigate to the nested field and replace with source value
            obj = corrected_output
            for key in field_path[:-1]:
                obj = obj.get(key, {})
            if isinstance(obj, dict):
                obj[field_path[-1]] = mismatch["source_value"]

        # Add warning if corrections were made
        if verification_result["mismatches"]:
            corrected_output["_data_quality_note"] = (
                f"{len(verification_result['mismatches'])} data point(s) were "
                f"corrected to match source data."
            )

        # Flag for manual review if many mismatches
        if len(verification_result["mismatches"]) > 2:
            corrected_output["_requires_review"] = True

        return corrected_output
```

### 7.4 Confidence Scoring

```python
def compute_confidence(bundle: StockDataBundle, verification: dict) -> str:
    """
    Compute confidence level based on data completeness and verification.

    HIGH: All sources available, all verifications pass, <2 missing fields
    MEDIUM: 1-2 sources failed, verification passes, 2-5 missing fields
    LOW: >2 sources failed, or verification has mismatches, or >5 missing fields
    """
    source_count = len(bundle.data_sources)
    missing_count = len(bundle.missing_fields)
    mismatch_count = len(verification.get("mismatches", []))

    if source_count >= 3 and missing_count < 2 and mismatch_count == 0:
        return "HIGH"
    elif source_count >= 2 and missing_count <= 5 and mismatch_count == 0:
        return "MEDIUM"
    else:
        return "LOW"
```

---

## 8. Embedding & Semantic Search (Phase 2)

### 8.1 When to Introduce Embeddings

Embeddings become necessary when:
1. **"Ask Anything" mode** launches (Phase 2) — users ask free-form questions
2. **Historical analysis search** — "What did StockPulse say about Reliance last month?"
3. **News similarity detection** — finding related past events for context
4. **Stored analysis retrieval** — finding relevant past analyses for a new query

**NOT needed for MVP.** MVP uses direct data injection (RAG without vector search).

### 8.2 Embedding Model Choice

| Model | Dimensions | Cost (per M tokens) | Finance-Specific? | Recommendation |
|-------|-----------|---------------------|-------------------|----------------|
| text-embedding-3-small (OpenAI) | 1536 | $0.02 | No | **Default choice** — cheap, fast, good enough |
| text-embedding-3-large (OpenAI) | 3072 | $0.13 | No | Overkill for our use case |
| Voyage Finance (voyage-finance-2) | 1024 | $0.12 | **YES** | **Recommended if budget allows** — trained on financial docs, better semantic understanding of financial concepts |

**Decision:** Start with `text-embedding-3-small` for cost efficiency. Benchmark against `voyage-finance-2` on a test set of 100 financial queries. If Voyage shows >10% improvement in retrieval accuracy for financial queries, switch.

### 8.3 Vector Storage

| Option | Pros | Cons | Recommendation |
|--------|------|------|----------------|
| **MongoDB Atlas Vector Search** | Already using MongoDB, no extra infra, free tier includes vector search | Newer, smaller community, limited filtering | **RECOMMENDED for Phase 2** — simplicity wins |
| Pinecone | Purpose-built, excellent performance, managed | Extra service, extra cost ($70+/mo), extra dependency | Phase 3+ if scale demands it |
| Weaviate | Open-source, self-hosted option | More ops burden | Not for solo dev |
| Qdrant | Good performance, open-source | Another service to manage | Not for solo dev |

**Decision:** MongoDB Atlas Vector Search. We already use MongoDB as primary DB. Adding vector search means zero new infrastructure.

### 8.4 Retrieval Pipeline for "Ask Anything"

```python
class SemanticSearchPipeline:
    """Phase 2: Semantic search over stored analyses and news."""

    def __init__(self, mongo_db, embedding_client):
        self.db = mongo_db
        self.embeddings = embedding_client
        self.collection = mongo_db["stored_analyses"]

    async def store_analysis(self, analysis: dict, ticker: str):
        """Store an analysis with its embedding for later retrieval."""
        # Create a text representation for embedding
        text = self._analysis_to_text(analysis)

        # Generate embedding
        embedding = await self.embeddings.create(
            model="text-embedding-3-small",
            input=text,
        )

        doc = {
            "ticker": ticker,
            "date": datetime.utcnow(),
            "analysis": analysis,
            "text_summary": text[:2000],
            "embedding": embedding.data[0].embedding,
        }

        await self.collection.insert_one(doc)

    async def search(self, query: str, ticker: Optional[str] = None, limit: int = 5) -> list:
        """Search stored analyses semantically."""
        query_embedding = await self.embeddings.create(
            model="text-embedding-3-small",
            input=query,
        )

        pipeline = [
            {
                "$vectorSearch": {
                    "index": "analysis_vector_index",
                    "path": "embedding",
                    "queryVector": query_embedding.data[0].embedding,
                    "numCandidates": limit * 10,
                    "limit": limit,
                }
            }
        ]

        # Optional ticker filter
        if ticker:
            pipeline.append({"$match": {"ticker": ticker}})

        pipeline.append({
            "$project": {
                "ticker": 1,
                "date": 1,
                "text_summary": 1,
                "score": {"$meta": "vectorSearchScore"},
            }
        })

        results = await self.collection.aggregate(pipeline).to_list(limit)
        return results

    def _analysis_to_text(self, analysis: dict) -> str:
        """Convert structured analysis to searchable text."""
        parts = [
            f"Stock: {analysis.get('ticker', 'Unknown')}",
            f"Price action: {analysis.get('price_action', {}).get('summary', '')}",
            f"Fundamentals: {analysis.get('fundamental_snapshot', {}).get('summary', '')}",
            f"Technicals: {analysis.get('technical_signals', {}).get('summary', '')}",
        ]
        for article in analysis.get("news_summary", {}).get("articles", []):
            parts.append(f"News: {article.get('title', '')} - {article.get('summary', '')}")
        return " | ".join(parts)
```

**MongoDB Vector Search Index Configuration:**
```javascript
// Create in MongoDB Atlas UI or via CLI
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    },
    {
      "type": "filter",
      "path": "ticker"
    },
    {
      "type": "filter",
      "path": "date"
    }
  ]
}
```

---

## 9. Performance Optimization

### 9.1 Streaming Responses to Telegram

Show "typing..." indicator while the analysis is being generated:

```python
from telegram import Update
from telegram.ext import ContextTypes


async def handle_summary_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle /summary TICKER command with streaming UX."""
    ticker = context.args[0].upper() if context.args else None
    if not ticker:
        await update.message.reply_text("Usage: /summary RELIANCE")
        return

    # Send "typing..." action immediately
    await update.effective_chat.send_action("typing")

    # Send a placeholder message that we'll edit later
    status_msg = await update.message.reply_text(
        f"📊 Fetching data for {ticker}...\n"
        f"⏳ This typically takes 5-10 seconds."
    )

    try:
        # Phase 1: Fetch data (parallel)
        await update.effective_chat.send_action("typing")
        data_bundle = await data_pipeline.fetch_all(ticker, exchange="NSE")

        # Update status
        await status_msg.edit_text(
            f"📊 Data collected for {ticker} from {len(data_bundle.data_sources)} sources.\n"
            f"🤖 Generating AI analysis..."
        )
        await update.effective_chat.send_action("typing")

        # Phase 2: Generate analysis
        context_str = context_builder.build_context(data_bundle, user_prefs={})
        result = await model_orchestrator.generate(
            task_type="stock_summary",
            system_prompt=COMPLIANCE_SYSTEM_PROMPT + STOCK_SUMMARY_SYSTEM_PROMPT,
            user_prompt=STOCK_SUMMARY_USER_TEMPLATE.format(
                context_block=context_str,
                explain_mode="ON" if user_prefs.get("explain_mode") else "OFF",
                language="en",
            ),
            tools=[{"name": "stock_summary_output", "description": "...", "input_schema": STOCK_SUMMARY_SCHEMA}],
            tool_choice={"type": "tool", "name": "stock_summary_output"},
        )

        # Phase 3: Verify + Compliance
        analysis = result["data"]
        verification = fact_verifier.verify(analysis, data_bundle)
        if not verification["verified"]:
            analysis = fact_verifier.handle_verification_failure(
                verification, analysis, data_bundle
            )

        verdict, reason, audit = await compliance_filter.check(
            analysis, "stock_summary", str(update.effective_user.id), str(update.update_id),
        )

        if verdict in (ComplianceVerdict.FAIL_KEYWORD, ComplianceVerdict.FAIL_LLM_REVIEW):
            # Regenerate with stricter prompt
            await status_msg.edit_text(
                "⚠️ Analysis is being refined for accuracy. Please wait..."
            )
            # Retry with additional compliance emphasis
            # (In practice: log the failure and try once more)
            analysis = await _regenerate_with_stricter_prompt(...)

        # Phase 4: Format and deliver
        formatted = format_for_telegram(analysis)
        formatted = inject_disclaimer(formatted)

        # Replace the status message with the final analysis
        await status_msg.edit_text(formatted, parse_mode="Markdown")

        # Cache for same-day reuse
        await cache_analysis("stock_summary", ticker, analysis)

    except Exception as e:
        await status_msg.edit_text(
            f"❌ Error analyzing {ticker}: Unable to complete analysis. "
            f"Please try again in a moment."
        )
        # Log error to Sentry
        raise
```

### 9.2 Parallel API Calls

The data retrieval layer already fetches from all sources in parallel via `asyncio.gather()` (shown in Section 1.2). Key parallelization points:

```python
# ─── At the request level ───────────────────────────────────

# Fetch ALL data sources simultaneously
yf_data, fmp_data, tf_news, tf_filings = await asyncio.gather(
    fetch_yfinance(ticker),       # ~1-2s
    fetch_fmp(ticker),            # ~1-2s
    scrape_news_tinyfish(ticker), # ~3-8s (web scraping is slow)
    scrape_filings_tinyfish(ticker), # ~3-8s
    return_exceptions=True,
)

# ─── For morning briefs (fetch all watchlist stocks) ─────────

async def generate_morning_brief(watchlist: list[str]):
    """Fetch data for all watchlist stocks in parallel."""
    # Fetch global market data + all watchlist stocks simultaneously
    tasks = [fetch_global_indices()]
    tasks.extend(data_pipeline.fetch_all(ticker) for ticker in watchlist[:10])  # Max 10
    results = await asyncio.gather(*tasks, return_exceptions=True)

    global_data = results[0]
    stock_data = {
        watchlist[i]: results[i + 1]
        for i in range(len(watchlist[:10]))
        if not isinstance(results[i + 1], Exception)
    }

    # Single LLM call with all data assembled
    return await generate_brief(global_data, stock_data)
```

### 9.3 Analysis Caching Strategy

```python
class AnalysisCache:
    """Cache analysis results to avoid redundant LLM calls."""

    def __init__(self, redis_client):
        self.redis = redis_client

    async def get_or_generate(
        self,
        analysis_type: str,
        ticker: str,
        generator_fn,  # async callable that produces the analysis
    ) -> dict:
        """Return cached analysis if available, otherwise generate new one."""

        cache_key = self._make_key(analysis_type, ticker)
        cached = await self.redis.get(cache_key)

        if cached:
            result = json.loads(cached)
            result["_from_cache"] = True
            return result

        # Generate fresh analysis
        result = await generator_fn()

        # Cache with appropriate TTL
        ttl = self.TTL_MAP.get(analysis_type, 300)
        await self.redis.setex(cache_key, ttl, json.dumps(result, default=str))

        return result

    TTL_MAP = {
        "stock_summary": 300,       # 5 minutes (price-sensitive)
        "morning_brief": 3600,      # 1 hour (generated once per morning)
        "news_digest": 1800,        # 30 minutes
        "sentiment": 900,           # 15 minutes
        "peer_comparison": 600,     # 10 minutes
    }

    def _make_key(self, analysis_type: str, ticker: str) -> str:
        today = datetime.utcnow().strftime("%Y%m%d")
        return f"analysis_cache:{analysis_type}:{ticker}:{today}"
```

### 9.4 Pre-Computation Strategy

```python
# ─── Pre-compute analyses for top stocks during market hours ──

# Top 30 stocks (Nifty 30) — pre-analyze daily
TOP_STOCKS = [
    "RELIANCE", "TCS", "HDFCBANK", "INFY", "ICICIBANK",
    "HINDUNILVR", "ITC", "SBIN", "BHARTIARTL", "KOTAKBANK",
    "LT", "AXISBANK", "ASIANPAINT", "BAJFINANCE", "MARUTI",
    "TITAN", "SUNPHARMA", "HCLTECH", "NTPC", "TATAMOTORS",
    "POWERGRID", "WIPRO", "ULTRACEMCO", "ONGC", "ADANIENT",
    "JSWSTEEL", "TATASTEEL", "TECHM", "BAJAJFINSV", "INDUSINDBK",
]


async def precompute_top_stocks():
    """
    Run as a Cloud Scheduler job at:
    - 9:30 AM IST (market open)
    - 12:00 PM IST (midday)
    - 3:30 PM IST (close)

    Pre-generates analyses for top 30 stocks so most user requests
    are served from cache instantly.
    """
    for batch in _chunks(TOP_STOCKS, 5):  # Process 5 at a time
        tasks = [
            analysis_cache.get_or_generate(
                "stock_summary",
                ticker,
                lambda t=ticker: full_analysis_pipeline(t),
            )
            for ticker in batch
        ]
        await asyncio.gather(*tasks, return_exceptions=True)
        await asyncio.sleep(2)  # Respect rate limits between batches


def _chunks(lst, n):
    for i in range(0, len(lst), n):
        yield lst[i:i + n]
```

### 9.5 Performance Targets

| Metric | Target | Measured At |
|--------|--------|------------|
| Total response time (cache hit) | <2 seconds | User sends command → receives formatted response |
| Total response time (cache miss) | <12 seconds | Full pipeline: fetch + generate + verify + comply + format |
| Data fetch (parallel) | <5 seconds | All sources fetched simultaneously |
| LLM generation | <5 seconds | Claude Sonnet 4.5 structured output |
| Compliance check | <1 second | Keyword scan + LLM review |
| Fact verification | <100ms | Number comparison against source data |
| Morning brief generation | <30 seconds | For 10-stock watchlist |
| Pre-computation (30 stocks) | <10 minutes | Full batch with rate limiting |

---

## Appendix A: Complete Analysis Pipeline Function

```python
import uuid


async def full_analysis_pipeline(
    ticker: str,
    analysis_type: str = "stock_summary",
    user_id: str = "system",
    user_prefs: dict = None,
) -> dict:
    """
    End-to-end analysis pipeline: data → context → LLM → verify → comply → format.

    This is the master function that orchestrates the entire AI pipeline.
    """
    request_id = str(uuid.uuid4())
    user_prefs = user_prefs or {}

    # ─── Step 1: Fetch data from all sources ───────────────
    data_bundle = await data_pipeline.fetch_all(ticker, exchange="NSE")

    # ─── Step 2: Build context for LLM ─────────────────────
    context_str = context_builder.build_context(data_bundle, user_prefs)

    # ─── Step 3: Select prompts based on analysis type ─────
    prompts = PROMPT_REGISTRY[analysis_type]
    system_prompt = COMPLIANCE_SYSTEM_PROMPT + "\n\n" + prompts["system"]
    user_prompt = prompts["user_template"].format(
        context_block=context_str,
        explain_mode="ON" if user_prefs.get("explain_mode") else "OFF",
        language=user_prefs.get("language", "en"),
        ticker=ticker,
    )

    # ─── Step 4: LLM call with fallback ────────────────────
    tools = [
        {
            "name": f"{analysis_type}_output",
            "description": f"Output the {analysis_type} in structured format",
            "input_schema": SCHEMA_REGISTRY[analysis_type],
        }
    ]

    llm_result = await model_orchestrator.generate(
        task_type=analysis_type,
        system_prompt=system_prompt,
        user_prompt=user_prompt,
        tools=tools,
        tool_choice={"type": "tool", "name": f"{analysis_type}_output"},
    )

    if llm_result["data"] is None:
        return {"error": llm_result.get("error", "Analysis failed"), "request_id": request_id}

    analysis = llm_result["data"]

    # ─── Step 5: Validate output schema ────────────────────
    is_valid, errors = output_validator.validate(analysis, analysis_type)
    if not is_valid:
        # Log and retry once
        analysis = await _retry_generation(system_prompt, user_prompt, tools)

    # ─── Step 6: Fact verification ─────────────────────────
    verification = fact_verifier.verify(analysis, data_bundle)
    if not verification["verified"]:
        analysis = fact_verifier.handle_verification_failure(
            verification, analysis, data_bundle
        )

    # ─── Step 7: Compliance check ──────────────────────────
    verdict, reason, audit = await compliance_filter.check(
        analysis, analysis_type, user_id, request_id,
    )

    if verdict in (ComplianceVerdict.FAIL_KEYWORD, ComplianceVerdict.FAIL_LLM_REVIEW):
        # Regenerate with even stricter prompt
        analysis = await _regenerate_strict(system_prompt, user_prompt, tools, reason)
        # Re-check compliance
        verdict, reason, audit = await compliance_filter.check(
            analysis, analysis_type, user_id, request_id + "_retry",
        )
        if verdict in (ComplianceVerdict.FAIL_KEYWORD, ComplianceVerdict.FAIL_LLM_REVIEW):
            return {
                "error": "Unable to generate compliant analysis. Please try again.",
                "request_id": request_id,
            }

    # ─── Step 8: Add metadata ──────────────────────────────
    analysis["_metadata"] = {
        "request_id": request_id,
        "model_used": llm_result["model"],
        "fallback_used": llm_result.get("fallback", False),
        "verification": {
            "passed": verification["verified"],
            "checks": verification["total_checks"],
        },
        "compliance_verdict": verdict.value,
        "confidence": compute_confidence(data_bundle, verification),
        "data_sources": data_bundle.data_sources,
        "timestamp": datetime.utcnow().isoformat(),
    }

    return analysis


# ─── Prompt and Schema Registries ──────────────────────────

PROMPT_REGISTRY = {
    "stock_summary": {
        "system": STOCK_SUMMARY_SYSTEM_PROMPT,  # From Section 2.1
        "user_template": STOCK_SUMMARY_USER_TEMPLATE,
    },
    "morning_brief": {
        "system": MORNING_BRIEF_SYSTEM_PROMPT,  # From Section 2.2
        "user_template": MORNING_BRIEF_USER_TEMPLATE,
    },
    "news_digest": {
        "system": NEWS_DIGEST_SYSTEM_PROMPT,  # From Section 2.3
        "user_template": NEWS_DIGEST_USER_TEMPLATE,
    },
    "sentiment": {
        "system": SENTIMENT_SYSTEM_PROMPT,  # From Section 2.4
        "user_template": SENTIMENT_USER_TEMPLATE,
    },
    "peer_comparison": {
        "system": PEER_COMPARISON_SYSTEM_PROMPT,  # From Section 2.5
        "user_template": PEER_COMPARISON_USER_TEMPLATE,
    },
}

SCHEMA_REGISTRY = {
    "stock_summary": STOCK_SUMMARY_SCHEMA,
    "morning_brief": MORNING_BRIEF_SCHEMA,
    "news_digest": NEWS_DIGEST_SCHEMA,
    "sentiment": SENTIMENT_ANALYSIS_SCHEMA,
    "peer_comparison": PEER_COMPARISON_SCHEMA,
}
```

---

## Appendix B: Telegram Message Formatter

```python
def format_for_telegram(analysis: dict, analysis_type: str = "stock_summary") -> str:
    """Convert structured JSON analysis into Telegram Markdown."""
    if analysis_type == "stock_summary":
        return _format_stock_summary(analysis)
    elif analysis_type == "morning_brief":
        return _format_morning_brief(analysis)
    elif analysis_type == "news_digest":
        return _format_news_digest(analysis)
    # ... etc


def _format_stock_summary(a: dict) -> str:
    """Format stock summary for Telegram (Markdown V2 compatible)."""
    ticker = a.get("ticker", "")
    pa = a.get("price_action", {})
    fs = a.get("fundamental_snapshot", {})
    ts = a.get("technical_signals", {})
    ns = a.get("news_summary", {})
    da = a.get("data_assessment", {})
    confidence = a.get("confidence_level", "N/A")

    # Price direction emoji
    change = pa.get("day_change_pct", 0)
    price_emoji = "🟢" if change > 0 else "🔴" if change < 0 else "⚪"

    msg = f"""*{ticker}* — Stock Data Summary
{price_emoji} ₹{pa.get('current_price', 'N/A'):,.2f} ({change:+.2f}%)

*Price Action*
{pa.get('summary', 'N/A')}
Volume: {pa.get('volume_vs_avg', 'N/A')} | 52W: {pa.get('position_in_52wk', 'N/A')}

*Fundamentals*
P/E: {fs.get('pe_ratio', 'N/A')} | P/B: {fs.get('pb_ratio', 'N/A')} | ROE: {fs.get('roe_pct', 'N/A')}%
{fs.get('summary', '')}

*Technicals*
RSI: {ts.get('rsi_14', 'N/A')} ({ts.get('rsi_interpretation', '')}) | MACD: {ts.get('macd_signal', 'N/A')}
SMA50: {ts.get('sma_50_position', 'N/A')} | SMA200: {ts.get('sma_200_position', 'N/A')}
{ts.get('summary', '')}

*Recent News* ({ns.get('overall_sentiment', 'N/A')})"""

    for article in ns.get("articles", [])[:3]:
        msg += f"\n• {article['title']} ({article['source']}) — {article.get('impact', '')}"

    msg += f"\n\n*Key Data Points*"
    msg += "\n📈 Bullish:"
    for point in da.get("bullish_data_points", [])[:3]:
        msg += f"\n  • {point}"
    msg += "\n📉 Bearish:"
    for point in da.get("bearish_data_points", [])[:3]:
        msg += f"\n  • {point}"

    if da.get("key_data_to_watch"):
        msg += "\n\n👀 Watch:"
        for item in da["key_data_to_watch"][:2]:
            msg += f"\n  • {item}"

    msg += f"\n\n_Confidence: {confidence} | Sources: {', '.join(a.get('data_sources', []))}_"

    return msg
```

---

*Architecture document completed: 2026-02-25*
*Author: AI Pipeline Architect*
*Depends on: roadmap.md, feasibility.md, critical-analysis.md*
