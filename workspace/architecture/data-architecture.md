# StockPulse Data Architecture

> Author: Data Architect
> Date: 2026-02-25
> Status: Complete
> Stack: MongoDB Atlas (primary) + Redis/Upstash (cache) + Python/Pydantic (models)

---

## Table of Contents
1. [MongoDB Collections Design](#1-mongodb-collections-design)
2. [MongoDB Time-Series Collections](#2-mongodb-time-series-collections)
3. [Redis Key Design](#3-redis-key-design)
4. [Data Flow & ETL](#4-data-flow--etl)
5. [Indexing Strategy](#5-indexing-strategy)
6. [Data Lifecycle Management](#6-data-lifecycle-management)
7. [Backup & Recovery](#7-backup--recovery)
8. [Pydantic Models (Python)](#8-pydantic-models-python)

---

## 1. MongoDB Collections Design

### Database: `stockpulse`

---

### 1a. `users` Collection

**Purpose**: Store Telegram user profiles, preferences, subscription state, and onboarding progress.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["telegram_id", "created_at", "subscription", "onboarding", "status"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "telegram_id": {
        "bsonType": "long",
        "description": "Telegram user ID (unique, immutable)"
      },
      "telegram_username": {
        "bsonType": ["string", "null"],
        "description": "Telegram @username, may be null"
      },
      "display_name": {
        "bsonType": "string",
        "description": "User's Telegram display name"
      },
      "email": {
        "bsonType": ["string", "null"],
        "description": "Collected during onboarding for platform independence"
      },
      "phone": {
        "bsonType": ["string", "null"],
        "description": "Optional, for WhatsApp migration"
      },
      "subscription": {
        "bsonType": "object",
        "required": ["tier", "started_at"],
        "properties": {
          "tier": {
            "enum": ["free", "pro", "trader"],
            "description": "free=3 summaries/day, pro=₹499/mo, trader=₹999/mo"
          },
          "started_at": { "bsonType": "date" },
          "expires_at": { "bsonType": ["date", "null"] },
          "razorpay_subscription_id": { "bsonType": ["string", "null"] },
          "razorpay_customer_id": { "bsonType": ["string", "null"] },
          "auto_renew": { "bsonType": "bool" }
        }
      },
      "preferences": {
        "bsonType": "object",
        "properties": {
          "language": { "enum": ["en", "hi"], "description": "en=English, hi=Hindi" },
          "explain_mode": { "bsonType": "bool", "description": "Beginner-friendly jargon explanations" },
          "morning_brief": { "bsonType": "bool", "description": "Receive daily 7AM brief" },
          "brief_time": { "bsonType": "string", "description": "HH:MM IST format, default 07:00" },
          "alert_quiet_hours": {
            "bsonType": "object",
            "properties": {
              "enabled": { "bsonType": "bool" },
              "start": { "bsonType": "string" },
              "end": { "bsonType": "string" }
            }
          }
        }
      },
      "onboarding": {
        "bsonType": "object",
        "required": ["step", "completed"],
        "properties": {
          "step": {
            "enum": ["welcome", "watchlist_setup", "preferences", "tutorial", "complete"],
            "description": "Current onboarding step"
          },
          "completed": { "bsonType": "bool" },
          "completed_at": { "bsonType": ["date", "null"] }
        }
      },
      "usage": {
        "bsonType": "object",
        "properties": {
          "summaries_today": { "bsonType": "int", "description": "Reset daily at midnight IST" },
          "summaries_total": { "bsonType": "int" },
          "last_active_at": { "bsonType": "date" },
          "commands_today": { "bsonType": "int" }
        }
      },
      "status": {
        "enum": ["active", "inactive", "banned", "deleted"],
        "description": "Account status"
      },
      "created_at": { "bsonType": "date" },
      "updated_at": { "bsonType": "date" },
      "deleted_at": { "bsonType": ["date", "null"] }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "telegram_id": 123456789,
  "telegram_username": "rahul_investor",
  "display_name": "Rahul Sharma",
  "email": "rahul@example.com",
  "phone": null,
  "subscription": {
    "tier": "pro",
    "started_at": "2026-03-01T00:00:00Z",
    "expires_at": "2026-04-01T00:00:00Z",
    "razorpay_subscription_id": "sub_abc123",
    "razorpay_customer_id": "cust_xyz789",
    "auto_renew": true
  },
  "preferences": {
    "language": "en",
    "explain_mode": false,
    "morning_brief": true,
    "brief_time": "07:00",
    "alert_quiet_hours": { "enabled": true, "start": "22:00", "end": "07:00" }
  },
  "onboarding": {
    "step": "complete",
    "completed": true,
    "completed_at": "2026-03-01T10:30:00Z"
  },
  "usage": {
    "summaries_today": 2,
    "summaries_total": 145,
    "last_active_at": "2026-03-15T14:30:00Z",
    "commands_today": 8
  },
  "status": "active",
  "created_at": "2026-03-01T10:00:00Z",
  "updated_at": "2026-03-15T14:30:00Z",
  "deleted_at": null
}
```

**Query Patterns**:
```javascript
// Lookup by Telegram ID (every incoming message)
db.users.findOne({ telegram_id: 123456789 })

// Find users for morning brief delivery
db.users.find({
  "preferences.morning_brief": true,
  "status": "active",
  "onboarding.completed": true
})

// Check usage limits (free tier enforcement)
db.users.findOne(
  { telegram_id: 123456789 },
  { "subscription.tier": 1, "usage.summaries_today": 1 }
)

// Reset daily usage counters (midnight IST cron)
db.users.updateMany(
  {},
  { $set: { "usage.summaries_today": 0, "usage.commands_today": 0 } }
)

// Find inactive users (no activity in 30 days)
db.users.find({
  "usage.last_active_at": { $lt: new Date(Date.now() - 30*24*60*60*1000) },
  "status": "active"
})
```

**Indexes**: See [Section 5](#5-indexing-strategy).

**Growth Projection**: ~500-2,000 docs by Month 3. ~10,000 by Month 6. Low volume, high read frequency.

---

### 1b. `watchlists` Collection

**Purpose**: Per-user stock watchlists with alert preferences per stock. Separated from users to allow efficient querying ("who watches RELIANCE?").

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["user_id", "telegram_id", "ticker", "exchange", "added_at"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "user_id": { "bsonType": "objectId", "description": "Reference to users._id" },
      "telegram_id": { "bsonType": "long", "description": "Denormalized for fast delivery queries" },
      "ticker": { "bsonType": "string", "description": "Stock symbol, e.g. RELIANCE, TCS, INFY" },
      "exchange": { "enum": ["NSE", "BSE", "NYSE", "NASDAQ"], "description": "Exchange code" },
      "yahoo_symbol": {
        "bsonType": "string",
        "description": "Yahoo Finance symbol, e.g. RELIANCE.NS, TCS.BO"
      },
      "company_name": { "bsonType": "string" },
      "alert_preferences": {
        "bsonType": "object",
        "properties": {
          "price_above": { "bsonType": ["double", "null"] },
          "price_below": { "bsonType": ["double", "null"] },
          "percent_change": { "bsonType": ["double", "null"], "description": "Alert if daily % change exceeds this" },
          "volume_spike": { "bsonType": "bool", "description": "Alert on unusual volume" },
          "news_alert": { "bsonType": "bool", "description": "Alert on breaking news" },
          "earnings_alert": { "bsonType": "bool", "description": "Alert before/after earnings" }
        }
      },
      "notes": { "bsonType": ["string", "null"], "description": "User's personal notes on this stock" },
      "added_at": { "bsonType": "date" },
      "last_alerted_at": { "bsonType": ["date", "null"] }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "user_id": "ObjectId('user_abc')",
  "telegram_id": 123456789,
  "ticker": "RELIANCE",
  "exchange": "NSE",
  "yahoo_symbol": "RELIANCE.NS",
  "company_name": "Reliance Industries Limited",
  "alert_preferences": {
    "price_above": 2800.00,
    "price_below": 2400.00,
    "percent_change": 5.0,
    "volume_spike": true,
    "news_alert": true,
    "earnings_alert": true
  },
  "notes": "Long-term hold, accumulate below 2500",
  "added_at": "2026-03-01T10:35:00Z",
  "last_alerted_at": "2026-03-14T09:20:00Z"
}
```

**Query Patterns**:
```javascript
// Get user's full watchlist
db.watchlists.find({ telegram_id: 123456789 }).sort({ added_at: -1 })

// Find all users watching a specific stock (for push alerts)
db.watchlists.find({ ticker: "RELIANCE", exchange: "NSE" })

// Find all stocks with price alerts set (for alert worker)
db.watchlists.find({
  $or: [
    { "alert_preferences.price_above": { $ne: null } },
    { "alert_preferences.price_below": { $ne: null } }
  ]
})

// Find users wanting earnings alerts for a specific stock
db.watchlists.find({
  ticker: "TCS",
  "alert_preferences.earnings_alert": true
})

// Count stocks per user (limit watchlist size for free tier)
db.watchlists.countDocuments({ telegram_id: 123456789 })
```

**Growth Projection**: ~5-10 stocks per user. 5,000-50,000 docs by Month 3. Moderate volume, high read frequency during market hours.

---

### 1c. `stock_cache` Collection

**Purpose**: Cached stock data (price, fundamentals, key ratios). Acts as the primary data layer between external APIs and the analysis engine. Prevents redundant API calls.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["ticker", "exchange", "data_type", "fetched_at", "expires_at"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "ticker": { "bsonType": "string" },
      "exchange": { "enum": ["NSE", "BSE", "NYSE", "NASDAQ"] },
      "yahoo_symbol": { "bsonType": "string" },
      "data_type": {
        "enum": ["price", "fundamentals", "technicals", "info"],
        "description": "Type of cached data"
      },
      "price_data": {
        "bsonType": "object",
        "description": "Present when data_type=price",
        "properties": {
          "current_price": { "bsonType": "double" },
          "previous_close": { "bsonType": "double" },
          "open": { "bsonType": "double" },
          "day_high": { "bsonType": "double" },
          "day_low": { "bsonType": "double" },
          "volume": { "bsonType": "long" },
          "avg_volume_10d": { "bsonType": "long" },
          "week_52_high": { "bsonType": "double" },
          "week_52_low": { "bsonType": "double" },
          "market_cap": { "bsonType": "long" },
          "currency": { "bsonType": "string" }
        }
      },
      "fundamental_data": {
        "bsonType": "object",
        "description": "Present when data_type=fundamentals",
        "properties": {
          "pe_ratio": { "bsonType": ["double", "null"] },
          "pb_ratio": { "bsonType": ["double", "null"] },
          "eps": { "bsonType": ["double", "null"] },
          "dividend_yield": { "bsonType": ["double", "null"] },
          "roe": { "bsonType": ["double", "null"] },
          "debt_to_equity": { "bsonType": ["double", "null"] },
          "revenue_ttm": { "bsonType": ["long", "null"] },
          "net_income_ttm": { "bsonType": ["long", "null"] },
          "free_cash_flow": { "bsonType": ["long", "null"] },
          "promoter_holding": { "bsonType": ["double", "null"] },
          "sector": { "bsonType": "string" },
          "industry": { "bsonType": "string" }
        }
      },
      "technical_data": {
        "bsonType": "object",
        "description": "Present when data_type=technicals",
        "properties": {
          "rsi_14": { "bsonType": ["double", "null"] },
          "macd": { "bsonType": "object" },
          "sma_20": { "bsonType": ["double", "null"] },
          "sma_50": { "bsonType": ["double", "null"] },
          "sma_200": { "bsonType": ["double", "null"] },
          "ema_12": { "bsonType": ["double", "null"] },
          "ema_26": { "bsonType": ["double", "null"] },
          "bollinger_bands": { "bsonType": "object" },
          "atr_14": { "bsonType": ["double", "null"] },
          "volume_trend": { "enum": ["increasing", "decreasing", "stable", null] }
        }
      },
      "source": {
        "enum": ["yfinance", "fmp", "tinyfish", "nse_direct"],
        "description": "Which API provided this data"
      },
      "fetched_at": { "bsonType": "date" },
      "expires_at": { "bsonType": "date", "description": "TTL index will auto-delete expired docs" }
    }
  }
}
```

**Example Document** (price type):
```json
{
  "_id": "ObjectId('...')",
  "ticker": "RELIANCE",
  "exchange": "NSE",
  "yahoo_symbol": "RELIANCE.NS",
  "data_type": "price",
  "price_data": {
    "current_price": 2650.45,
    "previous_close": 2635.20,
    "open": 2640.00,
    "day_high": 2665.00,
    "day_low": 2630.10,
    "volume": 8542310,
    "avg_volume_10d": 7200000,
    "week_52_high": 3024.90,
    "week_52_low": 2220.30,
    "market_cap": 17950000000000,
    "currency": "INR"
  },
  "fundamental_data": null,
  "technical_data": null,
  "source": "yfinance",
  "fetched_at": "2026-03-15T10:30:00Z",
  "expires_at": "2026-03-15T10:35:00Z"
}
```

**Query Patterns**:
```javascript
// Get latest cached price (check before hitting API)
db.stock_cache.findOne({
  ticker: "RELIANCE",
  exchange: "NSE",
  data_type: "price",
  expires_at: { $gt: new Date() }
})

// Get all data types for a stock (for full analysis)
db.stock_cache.find({
  ticker: "RELIANCE",
  exchange: "NSE",
  expires_at: { $gt: new Date() }
})

// Find expired entries for cleanup (backup to TTL index)
db.stock_cache.find({ expires_at: { $lt: new Date() } })
```

**Growth Projection**: ~200-500 stocks tracked × 3 data types × refreshed multiple times/day. ~2,000-5,000 active docs at any time (TTL auto-cleans). Very manageable.

---

### 1d. `analysis_cache` Collection

**Purpose**: Cached AI-generated analysis results. One analysis per stock per day. Prevents redundant LLM calls (the most expensive operation).

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["ticker", "exchange", "analysis_date", "analysis_type", "content", "created_at", "expires_at"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "ticker": { "bsonType": "string" },
      "exchange": { "enum": ["NSE", "BSE", "NYSE", "NASDAQ"] },
      "analysis_date": { "bsonType": "string", "description": "YYYY-MM-DD, partition key for daily analysis" },
      "analysis_type": {
        "enum": ["full_summary", "news_digest", "earnings_review", "peer_comparison", "sentiment"],
        "description": "Type of analysis cached"
      },
      "content": {
        "bsonType": "object",
        "properties": {
          "markdown_output": { "bsonType": "string", "description": "Final formatted output sent to users" },
          "structured_data": { "bsonType": "object", "description": "Parsed structured fields for programmatic use" },
          "confidence_score": { "bsonType": "double", "description": "0.0-1.0, how confident the LLM is" },
          "sentiment_score": { "bsonType": "double", "description": "-1.0 to 1.0 (bearish to bullish)" },
          "key_highlights": { "bsonType": "array", "description": "Top 3-5 bullet points" }
        }
      },
      "data_sources": {
        "bsonType": "array",
        "description": "Every source used — for citations and audit",
        "items": {
          "bsonType": "object",
          "properties": {
            "source": { "bsonType": "string" },
            "url": { "bsonType": ["string", "null"] },
            "fetched_at": { "bsonType": "date" },
            "data_type": { "bsonType": "string" }
          }
        }
      },
      "llm_metadata": {
        "bsonType": "object",
        "properties": {
          "model": { "bsonType": "string" },
          "input_tokens": { "bsonType": "int" },
          "output_tokens": { "bsonType": "int" },
          "latency_ms": { "bsonType": "int" },
          "cost_usd": { "bsonType": "double" }
        }
      },
      "explain_mode_output": {
        "bsonType": ["string", "null"],
        "description": "Beginner-friendly version if generated"
      },
      "version": { "bsonType": "int", "description": "Increments if re-analyzed same day" },
      "served_count": { "bsonType": "int", "description": "How many users were served this cached analysis" },
      "created_at": { "bsonType": "date" },
      "expires_at": { "bsonType": "date", "description": "TTL: end of trading day + 12h" }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "ticker": "TCS",
  "exchange": "NSE",
  "analysis_date": "2026-03-15",
  "analysis_type": "full_summary",
  "content": {
    "markdown_output": "## TCS Data Summary — Mar 15, 2026\n\n**Price**: ₹3,842.50 (+1.2%)\n...",
    "structured_data": {
      "price": 3842.50,
      "change_pct": 1.2,
      "pe_ratio": 28.5,
      "rsi_14": 62.3
    },
    "confidence_score": 0.87,
    "sentiment_score": 0.35,
    "key_highlights": [
      "Stock up 1.2% on strong IT sector momentum",
      "Q3 results beat estimates: revenue ₹64,259 Cr (+5.5% QoQ)",
      "RSI at 62 — neutral zone, not overbought"
    ]
  },
  "data_sources": [
    { "source": "yfinance", "url": null, "fetched_at": "2026-03-15T10:00:00Z", "data_type": "price" },
    { "source": "tinyfish", "url": "https://moneycontrol.com/...", "fetched_at": "2026-03-15T10:01:00Z", "data_type": "news" },
    { "source": "fmp", "url": null, "fetched_at": "2026-03-15T09:30:00Z", "data_type": "fundamentals" }
  ],
  "llm_metadata": {
    "model": "claude-sonnet-4-5-20250929",
    "input_tokens": 4200,
    "output_tokens": 850,
    "latency_ms": 3200,
    "cost_usd": 0.025
  },
  "explain_mode_output": null,
  "version": 1,
  "served_count": 12,
  "created_at": "2026-03-15T10:05:00Z",
  "expires_at": "2026-03-16T06:00:00Z"
}
```

**Query Patterns**:
```javascript
// Check for cached analysis before generating new one
db.analysis_cache.findOne({
  ticker: "TCS",
  exchange: "NSE",
  analysis_date: "2026-03-15",
  analysis_type: "full_summary",
  expires_at: { $gt: new Date() }
})

// Increment served count when delivering cached analysis
db.analysis_cache.updateOne(
  { _id: ObjectId("...") },
  { $inc: { served_count: 1 } }
)

// Get most expensive analyses (cost optimization)
db.analysis_cache.find().sort({ "llm_metadata.cost_usd": -1 }).limit(20)
```

**Growth Projection**: ~200 stocks × 1-2 analysis types/day = ~200-400 new docs/day. ~6,000-12,000/month. TTL auto-cleans after expiry. Active set stays small.

---

### 1e. `news_cache` Collection

**Purpose**: Cached news articles scraped via TinyFish Web Agent. Stored with extracted metadata for search and citation.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["url", "title", "source_site", "published_at", "fetched_at", "expires_at"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "url": { "bsonType": "string", "description": "Original article URL (unique)" },
      "url_hash": { "bsonType": "string", "description": "SHA256 hash of URL for deduplication" },
      "title": { "bsonType": "string" },
      "summary": { "bsonType": "string", "description": "AI-generated 2-3 sentence summary" },
      "full_text": { "bsonType": "string", "description": "Full scraped article text" },
      "source_site": {
        "enum": ["moneycontrol", "economic_times", "livemint", "business_standard",
                 "ndtv_profit", "reuters", "bloomberg", "bse_filings", "nse_filings", "other"],
        "description": "Source website"
      },
      "tickers": {
        "bsonType": "array",
        "items": { "bsonType": "string" },
        "description": "Stock tickers mentioned in this article"
      },
      "sectors": {
        "bsonType": "array",
        "items": { "bsonType": "string" },
        "description": "Sectors: IT, Banking, Pharma, etc."
      },
      "categories": {
        "bsonType": "array",
        "items": {
          "enum": ["earnings", "corporate_action", "regulatory", "market_update",
                   "sector_news", "ipo", "macro", "global", "opinion"]
        }
      },
      "sentiment": {
        "bsonType": "object",
        "properties": {
          "score": { "bsonType": "double", "description": "-1.0 to 1.0" },
          "label": { "enum": ["very_negative", "negative", "neutral", "positive", "very_positive"] }
        }
      },
      "importance": {
        "enum": ["low", "medium", "high", "breaking"],
        "description": "Editorial importance score"
      },
      "published_at": { "bsonType": "date" },
      "fetched_at": { "bsonType": "date" },
      "scraped_via": { "enum": ["tinyfish", "rss", "google_news_api"] },
      "expires_at": { "bsonType": "date", "description": "TTL: 7 days for news" }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "url": "https://www.moneycontrol.com/news/business/reliance-q3-results-2026.html",
  "url_hash": "a1b2c3d4e5...",
  "title": "Reliance Q3 Results: Net profit rises 12% to ₹19,878 crore",
  "summary": "Reliance Industries reported a 12% YoY rise in Q3 net profit at ₹19,878 crore, beating analyst estimates of ₹18,500 crore. Revenue grew 8% driven by Jio and retail segments.",
  "full_text": "Reliance Industries Limited reported its third quarter results...",
  "source_site": "moneycontrol",
  "tickers": ["RELIANCE"],
  "sectors": ["Conglomerate", "Telecom", "Retail"],
  "categories": ["earnings"],
  "sentiment": { "score": 0.65, "label": "positive" },
  "importance": "high",
  "published_at": "2026-03-15T16:30:00Z",
  "fetched_at": "2026-03-15T16:45:00Z",
  "scraped_via": "tinyfish",
  "expires_at": "2026-03-22T16:45:00Z"
}
```

**Query Patterns**:
```javascript
// Get latest news for a stock
db.news_cache.find({
  tickers: "RELIANCE",
  expires_at: { $gt: new Date() }
}).sort({ published_at: -1 }).limit(5)

// Check if article already scraped (deduplication)
db.news_cache.findOne({ url_hash: "a1b2c3d4e5..." })

// Get breaking news across all stocks
db.news_cache.find({
  importance: "breaking",
  published_at: { $gt: new Date(Date.now() - 4*60*60*1000) }
}).sort({ published_at: -1 })

// Get news for morning brief (last 24h, high importance)
db.news_cache.find({
  importance: { $in: ["high", "breaking"] },
  published_at: { $gt: new Date(Date.now() - 24*60*60*1000) }
}).sort({ published_at: -1 }).limit(10)

// Full-text search (Atlas Search — see Section 5)
// "Find all news about Adani and renewable energy"
```

**Growth Projection**: ~50-200 articles/day scraped. ~1,500-6,000/month. TTL auto-cleans after 7 days. Active set: ~1,000-1,400 docs.

---

### 1f. `alerts` Collection

**Purpose**: User-defined price alerts with full status tracking and delivery confirmation.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["user_id", "telegram_id", "ticker", "exchange", "condition", "status", "created_at"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "user_id": { "bsonType": "objectId" },
      "telegram_id": { "bsonType": "long" },
      "ticker": { "bsonType": "string" },
      "exchange": { "enum": ["NSE", "BSE", "NYSE", "NASDAQ"] },
      "condition": {
        "bsonType": "object",
        "required": ["type"],
        "properties": {
          "type": {
            "enum": ["price_above", "price_below", "percent_change_up", "percent_change_down",
                     "volume_spike", "news_breaking", "earnings_release"]
          },
          "threshold": { "bsonType": ["double", "null"], "description": "Price or percentage threshold" },
          "reference_price": { "bsonType": ["double", "null"], "description": "Price when alert was set" }
        }
      },
      "status": {
        "enum": ["active", "triggered", "delivered", "expired", "cancelled"],
        "description": "Alert lifecycle state"
      },
      "triggered_at": { "bsonType": ["date", "null"] },
      "triggered_price": { "bsonType": ["double", "null"] },
      "delivered_at": { "bsonType": ["date", "null"] },
      "delivery_message_id": { "bsonType": ["long", "null"], "description": "Telegram message ID for tracking" },
      "repeat": { "bsonType": "bool", "description": "Re-arm after trigger or one-shot" },
      "expires_at": { "bsonType": ["date", "null"], "description": "Optional expiry for the alert" },
      "created_at": { "bsonType": "date" }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "user_id": "ObjectId('user_abc')",
  "telegram_id": 123456789,
  "ticker": "INFY",
  "exchange": "NSE",
  "condition": {
    "type": "price_above",
    "threshold": 1800.00,
    "reference_price": 1745.30
  },
  "status": "active",
  "triggered_at": null,
  "triggered_price": null,
  "delivered_at": null,
  "delivery_message_id": null,
  "repeat": false,
  "expires_at": "2026-04-15T00:00:00Z",
  "created_at": "2026-03-15T11:00:00Z"
}
```

**Query Patterns**:
```javascript
// Get all active alerts for a stock (alert worker checks every price update)
db.alerts.find({ ticker: "INFY", exchange: "NSE", status: "active" })

// Get user's alerts
db.alerts.find({ telegram_id: 123456789, status: { $in: ["active", "triggered"] } })

// Mark alert as triggered
db.alerts.updateOne(
  { _id: ObjectId("...") },
  {
    $set: {
      status: "triggered",
      triggered_at: new Date(),
      triggered_price: 1805.50
    }
  }
)

// Find expired alerts for cleanup
db.alerts.updateMany(
  { status: "active", expires_at: { $lt: new Date() } },
  { $set: { status: "expired" } }
)
```

**Growth Projection**: ~2-5 alerts per active user. ~1,000-10,000 docs by Month 3. Moderate volume. Hot reads during market hours.

---

### 1g. `audit_log` Collection

**Purpose**: Every AI output logged for compliance. This is a **legal requirement** — every analysis, every source, every LLM input/output must be stored for regulatory defensibility.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["event_type", "telegram_id", "timestamp", "request", "response"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "event_type": {
        "enum": ["stock_summary", "news_digest", "morning_brief", "price_alert",
                 "earnings_review", "peer_comparison", "sentiment_analysis",
                 "compliance_flag", "user_command"],
        "description": "Type of event being logged"
      },
      "telegram_id": { "bsonType": "long" },
      "ticker": { "bsonType": ["string", "null"] },
      "timestamp": { "bsonType": "date" },
      "request": {
        "bsonType": "object",
        "properties": {
          "command": { "bsonType": "string", "description": "Original user command" },
          "raw_input": { "bsonType": "string" },
          "chat_id": { "bsonType": "long" }
        }
      },
      "data_sources_used": {
        "bsonType": "array",
        "items": {
          "bsonType": "object",
          "properties": {
            "source": { "bsonType": "string" },
            "url": { "bsonType": ["string", "null"] },
            "data_snapshot": { "bsonType": "object", "description": "Snapshot of data at time of request" }
          }
        }
      },
      "llm_interaction": {
        "bsonType": "object",
        "properties": {
          "model": { "bsonType": "string" },
          "system_prompt_hash": { "bsonType": "string", "description": "SHA256 of system prompt version" },
          "input_messages": { "bsonType": "array", "description": "Full prompt chain sent to LLM" },
          "raw_output": { "bsonType": "string", "description": "Raw LLM response before compliance filter" },
          "input_tokens": { "bsonType": "int" },
          "output_tokens": { "bsonType": "int" },
          "latency_ms": { "bsonType": "int" }
        }
      },
      "compliance_check": {
        "bsonType": "object",
        "properties": {
          "passed": { "bsonType": "bool" },
          "flags": { "bsonType": "array", "items": { "bsonType": "string" } },
          "filtered_phrases": { "bsonType": "array", "items": { "bsonType": "string" } },
          "modified": { "bsonType": "bool", "description": "Was the output modified by compliance filter?" }
        }
      },
      "response": {
        "bsonType": "object",
        "properties": {
          "final_output": { "bsonType": "string", "description": "What was actually sent to user" },
          "telegram_message_id": { "bsonType": ["long", "null"] },
          "delivered": { "bsonType": "bool" }
        }
      }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "event_type": "stock_summary",
  "telegram_id": 123456789,
  "ticker": "HDFCBANK",
  "timestamp": "2026-03-15T14:30:00Z",
  "request": {
    "command": "/summary HDFCBANK",
    "raw_input": "/summary HDFCBANK",
    "chat_id": 123456789
  },
  "data_sources_used": [
    { "source": "yfinance", "url": null, "data_snapshot": { "price": 1645.30, "pe": 19.2 } },
    { "source": "tinyfish", "url": "https://economictimes.com/...", "data_snapshot": { "headline": "HDFC Bank Q3..." } }
  ],
  "llm_interaction": {
    "model": "claude-sonnet-4-5-20250929",
    "system_prompt_hash": "abc123def456...",
    "input_messages": ["[system prompt]", "[data context]", "[user query]"],
    "raw_output": "## HDFC Bank Data Summary...\nThis stock looks like a strong buy...",
    "input_tokens": 3800,
    "output_tokens": 720,
    "latency_ms": 2800
  },
  "compliance_check": {
    "passed": false,
    "flags": ["advisory_language_detected"],
    "filtered_phrases": ["strong buy"],
    "modified": true
  },
  "response": {
    "final_output": "## HDFC Bank Data Summary...\n[compliance-filtered version]...\n\n_This is aggregated market data, not investment advice._",
    "telegram_message_id": 98765,
    "delivered": true
  }
}
```

**Query Patterns**:
```javascript
// Get audit trail for a specific user (regulatory request)
db.audit_log.find({ telegram_id: 123456789 }).sort({ timestamp: -1 })

// Find all compliance flags in a date range
db.audit_log.find({
  "compliance_check.passed": false,
  timestamp: { $gte: ISODate("2026-03-01"), $lt: ISODate("2026-04-01") }
})

// Count LLM usage and cost for billing/monitoring
db.audit_log.aggregate([
  { $match: { timestamp: { $gte: ISODate("2026-03-01") } } },
  { $group: {
    _id: "$llm_interaction.model",
    total_input_tokens: { $sum: "$llm_interaction.input_tokens" },
    total_output_tokens: { $sum: "$llm_interaction.output_tokens" },
    count: { $sum: 1 }
  }}
])

// Get all outputs for a specific stock on a date (legal review)
db.audit_log.find({
  ticker: "HDFCBANK",
  timestamp: { $gte: ISODate("2026-03-15"), $lt: ISODate("2026-03-16") }
})
```

**Growth Projection**: Every AI interaction = 1 doc. ~500-5,000 docs/day at scale. ~15,000-150,000/month. **This is the fastest-growing collection.** Requires archival strategy (see Section 6).

---

### 1h. `market_briefs` Collection

**Purpose**: Daily automated market summary documents. One per trading day, delivered to all subscribed users at 7 AM IST.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["date", "brief_type", "content", "created_at"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "date": { "bsonType": "string", "description": "YYYY-MM-DD" },
      "brief_type": {
        "enum": ["morning", "closing", "weekly"],
        "description": "morning=7AM pre-market, closing=4PM post-market, weekly=Saturday"
      },
      "content": {
        "bsonType": "object",
        "properties": {
          "markdown_output": { "bsonType": "string" },
          "global_cues": {
            "bsonType": "object",
            "properties": {
              "us_markets": { "bsonType": "object" },
              "asian_markets": { "bsonType": "object" },
              "sgx_nifty": { "bsonType": ["double", "null"] },
              "crude_oil": { "bsonType": "double" },
              "gold": { "bsonType": "double" },
              "usd_inr": { "bsonType": "double" }
            }
          },
          "india_indices": {
            "bsonType": "object",
            "properties": {
              "nifty_50": { "bsonType": "object" },
              "sensex": { "bsonType": "object" },
              "nifty_bank": { "bsonType": "object" },
              "nifty_it": { "bsonType": "object" }
            }
          },
          "fii_dii_flows": {
            "bsonType": "object",
            "properties": {
              "fii_net": { "bsonType": "double", "description": "In crores" },
              "dii_net": { "bsonType": "double" },
              "trend": { "bsonType": "string" }
            }
          },
          "stocks_in_focus": {
            "bsonType": "array",
            "items": {
              "bsonType": "object",
              "properties": {
                "ticker": { "bsonType": "string" },
                "reason": { "bsonType": "string" },
                "price_change_pct": { "bsonType": "double" }
              }
            }
          },
          "key_events_today": {
            "bsonType": "array",
            "items": { "bsonType": "string" }
          }
        }
      },
      "data_sources": { "bsonType": "array" },
      "llm_metadata": { "bsonType": "object" },
      "delivered_to_count": { "bsonType": "int", "description": "Number of users who received this" },
      "created_at": { "bsonType": "date" }
    }
  }
}
```

**Query Patterns**:
```javascript
// Get today's morning brief
db.market_briefs.findOne({ date: "2026-03-15", brief_type: "morning" })

// Get briefs for a date range (analytics)
db.market_briefs.find({
  date: { $gte: "2026-03-01", $lte: "2026-03-15" },
  brief_type: "morning"
}).sort({ date: -1 })
```

**Growth Projection**: 1-2 docs/trading day. ~20-40/month. Tiny collection. Keep indefinitely for historical reference.

---

### 1i. `user_interactions` Collection

**Purpose**: Analytics tracking — which commands, which stocks, how frequently. Drives product decisions and personalization.

**JSON Schema**:
```json
{
  "$jsonSchema": {
    "bsonType": "object",
    "required": ["telegram_id", "event", "timestamp"],
    "properties": {
      "_id": { "bsonType": "objectId" },
      "telegram_id": { "bsonType": "long" },
      "event": {
        "enum": ["command", "button_click", "watchlist_add", "watchlist_remove",
                 "alert_create", "alert_cancel", "brief_opened", "subscription_change",
                 "onboarding_step", "error"],
        "description": "Event type"
      },
      "command": { "bsonType": ["string", "null"], "description": "e.g. /summary, /news, /price" },
      "ticker": { "bsonType": ["string", "null"] },
      "metadata": {
        "bsonType": "object",
        "description": "Flexible metadata per event type",
        "properties": {
          "response_time_ms": { "bsonType": ["int", "null"] },
          "cache_hit": { "bsonType": ["bool", "null"] },
          "subscription_tier": { "bsonType": ["string", "null"] },
          "error_type": { "bsonType": ["string", "null"] }
        }
      },
      "timestamp": { "bsonType": "date" }
    }
  }
}
```

**Example Document**:
```json
{
  "_id": "ObjectId('...')",
  "telegram_id": 123456789,
  "event": "command",
  "command": "/summary",
  "ticker": "TCS",
  "metadata": {
    "response_time_ms": 3400,
    "cache_hit": true,
    "subscription_tier": "pro"
  },
  "timestamp": "2026-03-15T14:30:00Z"
}
```

**Query Patterns**:
```javascript
// Most queried stocks (product insights)
db.user_interactions.aggregate([
  { $match: { event: "command", ticker: { $ne: null } } },
  { $group: { _id: "$ticker", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
  { $limit: 20 }
])

// User engagement frequency (retention metric)
db.user_interactions.aggregate([
  { $match: { telegram_id: 123456789 } },
  { $group: {
    _id: { $dateToString: { format: "%Y-%m-%d", date: "$timestamp" } },
    events: { $sum: 1 }
  }},
  { $sort: { _id: -1 } }
])

// Command popularity (feature prioritization)
db.user_interactions.aggregate([
  { $match: { event: "command" } },
  { $group: { _id: "$command", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])

// Average response time per command (performance monitoring)
db.user_interactions.aggregate([
  { $match: { event: "command", "metadata.response_time_ms": { $ne: null } } },
  { $group: {
    _id: "$command",
    avg_response_ms: { $avg: "$metadata.response_time_ms" },
    p95_response_ms: { $percentile: { input: "$metadata.response_time_ms", p: [0.95], method: "approximate" } }
  }}
])
```

**Growth Projection**: ~5-20 events per user per day. ~5,000-100,000 docs/month at scale. High volume. Requires TTL or archival after 90 days.

---

## 2. MongoDB Time-Series Collections

### `stock_price_history` (Time-Series Collection)

**Purpose**: Historical stock price data for trend analysis, moving average calculations, and chart generation. Uses MongoDB's native time-series collection type for optimized storage and queries.

**Collection Creation**:
```javascript
db.createCollection("stock_price_history", {
  timeseries: {
    timeField: "timestamp",
    metaField: "meta",
    granularity: "minutes"
  },
  expireAfterSeconds: 15552000  // 180 days retention
})
```

**Granularity Choice**: `"minutes"` — We cache 5-minute interval data during market hours. Daily OHLCV data is stored with the same schema but queried differently. We don't need second-level granularity (we're not a real-time trading platform).

**Document Structure**:
```json
{
  "timestamp": "2026-03-15T10:30:00Z",
  "meta": {
    "ticker": "RELIANCE",
    "exchange": "NSE",
    "interval": "5m"
  },
  "open": 2640.00,
  "high": 2648.50,
  "low": 2638.20,
  "close": 2645.30,
  "volume": 342150,
  "vwap": 2643.80
}
```

**Daily OHLCV Document**:
```json
{
  "timestamp": "2026-03-15T00:00:00Z",
  "meta": {
    "ticker": "RELIANCE",
    "exchange": "NSE",
    "interval": "1d"
  },
  "open": 2635.00,
  "high": 2665.00,
  "low": 2630.10,
  "close": 2650.45,
  "volume": 8542310,
  "vwap": 2648.20
}
```

**Retention Policy**:
- 5-minute data: **30 days** (auto-archived to daily aggregates)
- Daily data: **180 days** in time-series collection
- Older daily data: archived to `stock_price_archive` (standard collection, compressed)

**Aggregation Pipeline Examples**:

```javascript
// 20-day Simple Moving Average (SMA)
db.stock_price_history.aggregate([
  { $match: {
    "meta.ticker": "RELIANCE",
    "meta.exchange": "NSE",
    "meta.interval": "1d",
    timestamp: { $gte: ISODate("2026-02-15") }
  }},
  { $sort: { timestamp: 1 } },
  { $setWindowFields: {
    sortBy: { timestamp: 1 },
    output: {
      sma_20: {
        $avg: "$close",
        window: { documents: [-19, 0] }
      }
    }
  }},
  { $sort: { timestamp: -1 } },
  { $limit: 1 }
])

// Daily price change percentage over last 30 days
db.stock_price_history.aggregate([
  { $match: {
    "meta.ticker": "RELIANCE",
    "meta.interval": "1d",
    timestamp: { $gte: ISODate("2026-02-13") }
  }},
  { $sort: { timestamp: 1 } },
  { $setWindowFields: {
    sortBy: { timestamp: 1 },
    output: {
      prev_close: {
        $shift: { output: "$close", by: -1 }
      }
    }
  }},
  { $addFields: {
    change_pct: {
      $cond: [
        { $ne: ["$prev_close", null] },
        { $multiply: [
          { $divide: [{ $subtract: ["$close", "$prev_close"] }, "$prev_close"] },
          100
        ]},
        null
      ]
    }
  }},
  { $match: { change_pct: { $ne: null } } }
])

// Volume spike detection (volume > 2x 10-day average)
db.stock_price_history.aggregate([
  { $match: {
    "meta.ticker": "RELIANCE",
    "meta.interval": "1d",
    timestamp: { $gte: ISODate("2026-02-28") }
  }},
  { $sort: { timestamp: 1 } },
  { $setWindowFields: {
    sortBy: { timestamp: 1 },
    output: {
      avg_volume_10d: {
        $avg: "$volume",
        window: { documents: [-10, -1] }
      }
    }
  }},
  { $addFields: {
    volume_ratio: { $divide: ["$volume", { $ifNull: ["$avg_volume_10d", "$volume"] }] }
  }},
  { $match: { volume_ratio: { $gt: 2.0 } } }
])

// Weekly OHLCV aggregation from daily data
db.stock_price_history.aggregate([
  { $match: {
    "meta.ticker": "RELIANCE",
    "meta.interval": "1d",
    timestamp: { $gte: ISODate("2026-01-01") }
  }},
  { $group: {
    _id: { $isoWeek: "$timestamp" },
    week_start: { $first: "$timestamp" },
    open: { $first: "$open" },
    high: { $max: "$high" },
    low: { $min: "$low" },
    close: { $last: "$close" },
    volume: { $sum: "$volume" }
  }},
  { $sort: { week_start: -1 } }
])
```

**Growth Projection**:
- 200 stocks × 75 5-min candles/day (6.25 hours market) = ~15,000 docs/day for intraday
- 200 stocks × 1 daily candle = ~200 docs/day for daily
- Monthly: ~450,000 intraday + ~6,000 daily = ~456,000 docs/month
- Time-series collections use columnar compression — actual storage is ~10-20% of standard collections

---

## 3. Redis Key Design

### Redis Instance: Upstash Serverless Redis

All keys use a consistent namespace pattern: `sp:{domain}:{identifier}` (sp = StockPulse).

---

### 3a. Stock Price Caching (5-min TTL)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:price:{exchange}:{ticker}` |
| **Example** | `sp:price:NSE:RELIANCE` |
| **Value Type** | Hash |
| **TTL** | 300 seconds (5 minutes) |
| **Size Estimate** | ~200 bytes per key × 500 stocks = ~100KB |

```redis
HSET sp:price:NSE:RELIANCE
  current_price "2650.45"
  previous_close "2635.20"
  open "2640.00"
  day_high "2665.00"
  day_low "2630.10"
  volume "8542310"
  change_pct "0.58"
  updated_at "2026-03-15T10:30:00Z"

EXPIRE sp:price:NSE:RELIANCE 300
```

**Read pattern**:
```python
# Check cache before API call
cached = redis.hgetall("sp:price:NSE:RELIANCE")
if not cached:
    data = fetch_from_yfinance("RELIANCE.NS")
    redis.hset("sp:price:NSE:RELIANCE", mapping=data)
    redis.expire("sp:price:NSE:RELIANCE", 300)
```

---

### 3b. Rate Limiting — Per User (Requests/Minute)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:ratelimit:user:{telegram_id}` |
| **Example** | `sp:ratelimit:user:123456789` |
| **Value Type** | String (counter) |
| **TTL** | 60 seconds (sliding window) |
| **Size Estimate** | ~50 bytes per key × 1,000 concurrent users = ~50KB |

```python
# Sliding window rate limiter
key = f"sp:ratelimit:user:{telegram_id}"
current = redis.incr(key)
if current == 1:
    redis.expire(key, 60)
if current > RATE_LIMITS[subscription_tier]:  # free=10/min, pro=30/min, trader=60/min
    raise RateLimitExceeded()
```

**Daily summary limit (free tier)**:
| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:dailylimit:summary:{telegram_id}` |
| **Example** | `sp:dailylimit:summary:123456789` |
| **Value Type** | String (counter) |
| **TTL** | Expires at midnight IST |

```python
key = f"sp:dailylimit:summary:{telegram_id}"
count = redis.incr(key)
if count == 1:
    # Set expiry to next midnight IST
    now = datetime.now(IST)
    midnight = (now + timedelta(days=1)).replace(hour=0, minute=0, second=0)
    redis.expireat(key, int(midnight.timestamp()))
if count > 3 and subscription_tier == "free":
    raise DailyLimitExceeded()
```

---

### 3c. Rate Limiting — Per External API (Daily Quotas)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:apilimit:{api_name}:{date}` |
| **Example** | `sp:apilimit:fmp:2026-03-15` |
| **Value Type** | String (counter) |
| **TTL** | 86400 seconds (24 hours) |
| **Size Estimate** | ~50 bytes × 5 APIs = ~250 bytes |

```python
# Track FMP API usage (250/day free tier)
key = f"sp:apilimit:fmp:{date_str}"
count = redis.incr(key)
if count == 1:
    redis.expire(key, 86400)
if count > 240:  # 96% threshold — switch to fallback
    logger.warning("FMP API near limit, switching to yfinance fallback")
    use_fallback = True
```

**Tracked APIs**:
- `sp:apilimit:fmp:{date}` — Financial Modeling Prep (250/day)
- `sp:apilimit:tinyfish:{date}` — TinyFish Web Agent (track usage)
- `sp:apilimit:claude:{date}` — Claude API (cost tracking, not hard limit)
- `sp:apilimit:telegram:{date}` — Telegram Bot API sends

---

### 3d. Alert Queue (Pending Alerts to Deliver)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:alertqueue` |
| **Value Type** | Sorted Set (score = priority timestamp) |
| **TTL** | No TTL (consumed by worker) |
| **Size Estimate** | ~100 bytes per alert × 100 pending = ~10KB |

```python
# Producer: alert checker finds triggered alert
redis.zadd("sp:alertqueue", {
    json.dumps({
        "alert_id": str(alert_id),
        "telegram_id": telegram_id,
        "ticker": "INFY",
        "message": "INFY crossed ₹1,800! Current: ₹1,805.50 (+3.4%)"
    }): time.time()  # score = timestamp for FIFO ordering
})

# Consumer: alert delivery worker
while True:
    # Pop oldest alert (lowest score)
    result = redis.zpopmin("sp:alertqueue", count=1)
    if result:
        alert_data = json.loads(result[0][0])
        await deliver_telegram_alert(alert_data)
    else:
        await asyncio.sleep(1)
```

---

### 3e. User Session State (Conversation Context)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:session:{telegram_id}` |
| **Example** | `sp:session:123456789` |
| **Value Type** | Hash |
| **TTL** | 1800 seconds (30 minutes of inactivity) |
| **Size Estimate** | ~500 bytes per session × 200 concurrent = ~100KB |

```redis
HSET sp:session:123456789
  state "awaiting_watchlist_input"
  last_command "/add"
  last_ticker "RELIANCE"
  onboarding_step "watchlist_setup"
  context '{"awaiting": "ticker_input", "prompt": "Enter stock name or ticker"}'
  updated_at "2026-03-15T14:30:00Z"

EXPIRE sp:session:123456789 1800
```

**Usage**: Tracks multi-step interactions (e.g., adding stocks to watchlist, setting alerts with parameters).

---

### 3f. Analysis Lock (Prevent Duplicate Analysis)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:lock:analysis:{exchange}:{ticker}:{date}` |
| **Example** | `sp:lock:analysis:NSE:TCS:2026-03-15` |
| **Value Type** | String (lock holder ID) |
| **TTL** | 120 seconds (analysis timeout) |
| **Size Estimate** | ~80 bytes per lock × 10 concurrent = ~800 bytes |

```python
# Distributed lock to prevent duplicate LLM calls for same stock
lock_key = f"sp:lock:analysis:NSE:TCS:2026-03-15"
acquired = redis.set(lock_key, worker_id, nx=True, ex=120)

if acquired:
    try:
        analysis = await generate_analysis("TCS", "NSE")
        await save_to_analysis_cache(analysis)
    finally:
        redis.delete(lock_key)
else:
    # Another worker is already analyzing — wait for cache
    await wait_for_analysis_cache("TCS", "NSE", timeout=60)
```

---

### 3g. Market Status (Is Market Open/Closed?)

| Property | Value |
|----------|-------|
| **Key Pattern** | `sp:market:status:{exchange}` |
| **Example** | `sp:market:status:NSE` |
| **Value Type** | Hash |
| **TTL** | 60 seconds (refresh every minute) |
| **Size Estimate** | ~100 bytes × 4 exchanges = ~400 bytes |

```redis
HSET sp:market:status:NSE
  is_open "true"
  session "regular"
  next_event "close"
  next_event_at "2026-03-15T15:30:00+05:30"
  last_checked "2026-03-15T14:30:00+05:30"

EXPIRE sp:market:status:NSE 60
```

**Usage**: Controls whether to fetch real-time prices or use last-known. Prevents unnecessary API calls when market is closed.

### Redis Memory Summary

| Use Case | Est. Keys | Est. Memory |
|----------|-----------|-------------|
| Stock prices | 500 | ~100KB |
| User rate limits | 1,000 | ~50KB |
| Daily summary limits | 1,000 | ~50KB |
| API rate limits | 5 | ~250B |
| Alert queue | 1 (sorted set) | ~10KB |
| User sessions | 200 | ~100KB |
| Analysis locks | 10 | ~800B |
| Market status | 4 | ~400B |
| **Total** | **~2,720** | **~312KB** |

Well within Upstash free tier (256MB, 10K commands/day). Even at 10x scale, comfortably under limits.

---

## 4. Data Flow & ETL

### 4.1 Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         DATA SOURCE LAYER                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │ yfinance │  │   FMP    │  │ TinyFish │  │ NSE/BSE  │  │  pandas  │ │
│  │ (prices) │  │(fundmntl)│  │(news/web)│  │ (direct) │  │-ta(tech) │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘ │
└───────┼──────────────┼────────────┼──────────────┼──────────────┼───────┘
        │              │            │              │              │
        ▼              ▼            ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      DATA VALIDATION LAYER                              │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  StockDataValidator                                            │     │
│  │  - Type checking (price > 0, volume >= 0)                      │     │
│  │  - Range validation (price within 52wk range ± circuit limit)  │     │
│  │  - Cross-source verification (yfinance vs FMP price < 2% diff) │     │
│  │  - Staleness check (data not older than TTL)                   │     │
│  │  - Currency normalization (USD → INR where needed)             │     │
│  └────────────────────────────────────────────────────────────────┘     │
└───────┬─────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         CACHING LAYER                                   │
│  ┌─────────────────┐         ┌──────────────────────┐                  │
│  │   Redis Cache    │         │   MongoDB Cache       │                  │
│  │ (hot, <5 min)    │         │ (warm, hours-days)    │                  │
│  │ - Live prices    │         │ - stock_cache (5m-24h)│                  │
│  │ - Market status  │         │ - analysis_cache (day)│                  │
│  │ - Session state  │         │ - news_cache (7d)     │                  │
│  └─────────────────┘         └──────────────────────┘                  │
└───────┬─────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      ANALYSIS ENGINE                                    │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  RAG Pipeline                                                  │     │
│  │  1. Collect: price + fundamentals + technicals + news          │     │
│  │  2. Structure: build context document with all data            │     │
│  │  3. Prompt: structured template + data context → Claude API    │     │
│  │  4. Parse: extract structured output from LLM response         │     │
│  │  5. Validate: verify LLM didn't hallucinate numbers            │     │
│  │  6. Compliance: screen for advisory language                   │     │
│  │  7. Cache: store in analysis_cache + audit_log                 │     │
│  └────────────────────────────────────────────────────────────────┘     │
└───────┬─────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      DELIVERY LAYER                                     │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │  Telegram Bot (python-telegram-bot)                            │     │
│  │  - Format markdown response                                    │     │
│  │  - Add disclaimers + source citations                          │     │
│  │  - Rate-limit outgoing messages                                │     │
│  │  - Log to audit_log + user_interactions                        │     │
│  └────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Freshness Strategy

| Data Type | Cache Location | TTL | Refresh Trigger |
|-----------|---------------|-----|-----------------|
| Live price | Redis | 5 min | User request or alert check |
| Price OHLCV (intraday) | MongoDB time-series | 30 days | Every 5 min during market hours |
| Price OHLCV (daily) | MongoDB time-series | 180 days | Once daily after market close |
| Fundamentals (P/E, EPS) | MongoDB stock_cache | 24 hours | Daily refresh batch job |
| Technicals (RSI, MACD) | MongoDB stock_cache | 1 hour | On-demand + hourly batch |
| News articles | MongoDB news_cache | 7 days | TinyFish scrape every 2 hours |
| AI analysis | MongoDB analysis_cache | End of day + 12h | On first request per stock per day |
| Market brief | MongoDB market_briefs | Permanent | Generated at 7 AM IST |
| Market status | Redis | 60 sec | Checked every minute |

### 4.3 Batch vs On-Demand Data Loading

**Batch (Scheduled)**:
```
┌──────────────────────────────────────────────────────────────────┐
│  Cloud Scheduler Cron Jobs                                       │
│                                                                  │
│  06:30 IST — Pre-market batch:                                   │
│    • Fetch global market data (US close, SGX Nifty, Asia open)   │
│    • Scrape top headlines via TinyFish                            │
│    • Compute overnight FII/DII flows                             │
│    • Generate morning brief → store in market_briefs              │
│                                                                  │
│  07:00 IST — Deliver morning brief to all subscribed users       │
│                                                                  │
│  09:15 IST — Market open:                                        │
│    • Start 5-min price polling for watchlisted stocks             │
│    • Begin alert checking loop                                   │
│                                                                  │
│  Every 2h (09:00-17:00 IST) — News refresh:                     │
│    • TinyFish scrapes top financial news sites                   │
│    • Deduplicate, extract tickers, score sentiment               │
│    • Store in news_cache                                         │
│                                                                  │
│  15:45 IST — Post-market:                                        │
│    • Final daily OHLCV snapshot for all tracked stocks            │
│    • Compute daily technicals (RSI, MACD, Bollinger)             │
│    • Pre-generate analysis for top 20 most-watched stocks        │
│                                                                  │
│  00:00 IST — Midnight:                                           │
│    • Reset daily usage counters in users collection               │
│    • Expire old analysis locks in Redis                          │
│    • Archive audit logs older than 90 days                       │
└──────────────────────────────────────────────────────────────────┘
```

**On-Demand (User-Triggered)**:
```
User sends /summary RELIANCE
  │
  ├─ Check Redis: sp:price:NSE:RELIANCE → hit? use cached
  │  └─ miss? → fetch from yfinance → cache in Redis (5m) + MongoDB stock_cache
  │
  ├─ Check MongoDB: analysis_cache (ticker=RELIANCE, date=today) → hit? return cached
  │  └─ miss? → acquire Redis lock → proceed to generate
  │
  ├─ Gather all data:
  │  ├─ Price data (from Redis/yfinance)
  │  ├─ Fundamentals (from MongoDB stock_cache or FMP API)
  │  ├─ Technicals (from MongoDB stock_cache or compute via pandas-ta)
  │  └─ News (from MongoDB news_cache or TinyFish on-demand scrape)
  │
  ├─ Validate all data (StockDataValidator)
  │
  ├─ Send to Claude API with structured prompt template
  │
  ├─ Post-process:
  │  ├─ Verify LLM numbers match source data
  │  ├─ Run compliance filter
  │  └─ Cache result in analysis_cache
  │
  ├─ Log to audit_log
  │
  └─ Deliver to user via Telegram
```

### 4.4 Data Validation Pipeline

```python
# Pseudocode for the validation pipeline
class StockDataValidator:
    """Validates data BEFORE it reaches the LLM — prevents hallucination at source."""

    def validate_price(self, data: dict) -> dict:
        """Ensure price data is sane."""
        assert data["current_price"] > 0, "Price must be positive"
        assert data["volume"] >= 0, "Volume cannot be negative"
        assert data["day_low"] <= data["current_price"] <= data["day_high"] or \
               data["current_price"] == data["day_high"] or \
               data["current_price"] == data["day_low"], \
               "Current price should be within day range"

        # Circuit limit check (NSE: 5/10/20% bands)
        if data.get("previous_close"):
            change_pct = abs(data["current_price"] - data["previous_close"]) / data["previous_close"] * 100
            if change_pct > 20:
                data["_warning"] = f"Price change {change_pct:.1f}% exceeds normal circuit limits"

        return data

    def cross_verify(self, source_a: dict, source_b: dict) -> dict:
        """Cross-check between two data sources."""
        price_diff_pct = abs(source_a["price"] - source_b["price"]) / source_a["price"] * 100
        if price_diff_pct > 2.0:
            raise DataMismatchError(
                f"Price mismatch: {source_a['source']}={source_a['price']} vs "
                f"{source_b['source']}={source_b['price']} (diff: {price_diff_pct:.1f}%)"
            )
        return source_a  # Use primary source

    def validate_fundamentals(self, data: dict) -> dict:
        """Sanity check fundamental data."""
        if data.get("pe_ratio") and data["pe_ratio"] < 0:
            data["pe_note"] = "Negative P/E indicates losses"
        if data.get("debt_to_equity") and data["debt_to_equity"] > 10:
            data["_warning"] = "Extremely high D/E ratio — verify data"
        return data
```

---

## 5. Indexing Strategy

### MongoDB Indexes — All Collections

#### `users` Collection
```javascript
// Primary lookup — every incoming Telegram message
db.users.createIndex({ "telegram_id": 1 }, { unique: true })

// Morning brief delivery query
db.users.createIndex({
  "preferences.morning_brief": 1,
  "status": 1,
  "onboarding.completed": 1
})

// Subscription management
db.users.createIndex({ "subscription.tier": 1 })

// Inactive user detection
db.users.createIndex({ "usage.last_active_at": 1 })

// Email lookup (for cross-platform migration)
db.users.createIndex(
  { "email": 1 },
  { sparse: true, unique: true }
)
```

#### `watchlists` Collection
```javascript
// User's watchlist
db.watchlists.createIndex({ "telegram_id": 1, "ticker": 1 }, { unique: true })

// Find all watchers of a stock (for push alerts)
db.watchlists.createIndex({ "ticker": 1, "exchange": 1 })

// Alert-eligible watchlist items
db.watchlists.createIndex({
  "alert_preferences.price_above": 1,
  "alert_preferences.price_below": 1
}, { sparse: true })

// User ID reference
db.watchlists.createIndex({ "user_id": 1 })
```

#### `stock_cache` Collection
```javascript
// Primary lookup — check cache before API call
db.stock_cache.createIndex(
  { "ticker": 1, "exchange": 1, "data_type": 1 },
  { unique: true }
)

// TTL index — auto-delete expired cache entries
db.stock_cache.createIndex(
  { "expires_at": 1 },
  { expireAfterSeconds: 0 }
)
```

#### `analysis_cache` Collection
```javascript
// Primary lookup — check for cached analysis
db.analysis_cache.createIndex(
  { "ticker": 1, "exchange": 1, "analysis_date": 1, "analysis_type": 1 },
  { unique: true }
)

// TTL index
db.analysis_cache.createIndex(
  { "expires_at": 1 },
  { expireAfterSeconds: 0 }
)

// Cost monitoring queries
db.analysis_cache.createIndex({ "llm_metadata.cost_usd": -1 })
```

#### `news_cache` Collection
```javascript
// News for a specific stock
db.news_cache.createIndex({ "tickers": 1, "published_at": -1 })

// Deduplication
db.news_cache.createIndex({ "url_hash": 1 }, { unique: true })

// Breaking news query
db.news_cache.createIndex({ "importance": 1, "published_at": -1 })

// TTL index (7-day expiry)
db.news_cache.createIndex(
  { "expires_at": 1 },
  { expireAfterSeconds: 0 }
)

// Source site + recency
db.news_cache.createIndex({ "source_site": 1, "fetched_at": -1 })
```

#### `alerts` Collection
```javascript
// Alert worker: find active alerts for a stock
db.alerts.createIndex({ "ticker": 1, "exchange": 1, "status": 1 })

// User's alerts
db.alerts.createIndex({ "telegram_id": 1, "status": 1 })

// Expired alert cleanup
db.alerts.createIndex({ "status": 1, "expires_at": 1 })
```

#### `audit_log` Collection
```javascript
// Regulatory lookup by user
db.audit_log.createIndex({ "telegram_id": 1, "timestamp": -1 })

// Compliance flag monitoring
db.audit_log.createIndex({ "compliance_check.passed": 1, "timestamp": -1 })

// Per-stock audit trail
db.audit_log.createIndex({ "ticker": 1, "timestamp": -1 })

// Event type filtering
db.audit_log.createIndex({ "event_type": 1, "timestamp": -1 })

// TTL index for archival (90 days in hot storage)
db.audit_log.createIndex(
  { "timestamp": 1 },
  { expireAfterSeconds: 7776000 }  // 90 days
)
```

#### `user_interactions` Collection
```javascript
// User activity timeline
db.user_interactions.createIndex({ "telegram_id": 1, "timestamp": -1 })

// Command popularity analytics
db.user_interactions.createIndex({ "event": 1, "command": 1, "timestamp": -1 })

// Stock popularity
db.user_interactions.createIndex({ "ticker": 1, "timestamp": -1 })

// TTL index (90 days)
db.user_interactions.createIndex(
  { "timestamp": 1 },
  { expireAfterSeconds: 7776000 }
)
```

#### `market_briefs` Collection
```javascript
// Date + type lookup
db.market_briefs.createIndex(
  { "date": 1, "brief_type": 1 },
  { unique: true }
)
```

### Atlas Search Index (for news_cache)

```json
{
  "name": "news_search_index",
  "definition": {
    "mappings": {
      "dynamic": false,
      "fields": {
        "title": {
          "type": "string",
          "analyzer": "lucene.english"
        },
        "summary": {
          "type": "string",
          "analyzer": "lucene.english"
        },
        "full_text": {
          "type": "string",
          "analyzer": "lucene.english"
        },
        "tickers": {
          "type": "string",
          "analyzer": "lucene.keyword"
        },
        "categories": {
          "type": "string",
          "analyzer": "lucene.keyword"
        },
        "published_at": {
          "type": "date"
        }
      }
    }
  }
}
```

**Atlas Search Query Example**:
```javascript
// Full-text search: "Adani renewable energy deal"
db.news_cache.aggregate([
  { $search: {
    index: "news_search_index",
    compound: {
      must: [
        { text: { query: "Adani renewable energy", path: ["title", "summary", "full_text"] } }
      ],
      filter: [
        { range: { path: "published_at", gte: ISODate("2026-03-01") } }
      ]
    },
    scoreDetails: true
  }},
  { $limit: 10 },
  { $project: { title: 1, summary: 1, tickers: 1, published_at: 1, score: { $meta: "searchScore" } } }
])
```

---

## 6. Data Lifecycle Management

### 6.1 Archival Strategy

| Collection | Hot Storage | Archive Trigger | Archive Destination | Action |
|------------|------------|----------------|--------------------|----|
| `audit_log` | 90 days | TTL index | `audit_log_archive` (compressed) | Move to archive collection with zstd compression. Regulatory: keep 7 years. |
| `analysis_cache` | Until expiry (end of day + 12h) | TTL index | Not archived (recreatable) | Auto-deleted. Can regenerate from audit_log if needed. |
| `news_cache` | 7 days | TTL index | Not archived | Auto-deleted. News is ephemeral. |
| `stock_cache` | 5 min - 24h | TTL index | Not archived (recreatable) | Auto-deleted. Fresh data always available from APIs. |
| `user_interactions` | 90 days | TTL index | `interactions_archive` | Monthly aggregation → keep summaries, delete raw events. |
| `stock_price_history` (5m) | 30 days | Expiry on collection | Aggregated to daily candles | Intraday data rolls into daily OHLCV. |
| `stock_price_history` (daily) | 180 days | Expiry on collection | `stock_price_archive` | Move to standard compressed collection for historical access. |
| `market_briefs` | Indefinite | Never | — | Small volume (~40/month). Keep forever for historical reference. |
| `users` | Indefinite | Account deletion | Soft delete | Set `status: "deleted"`, null PII after 30 days. |
| `watchlists` | Indefinite | User deletion | Cascade delete | Delete when user account is deleted. |
| `alerts` | Indefinite (active) | Triggered/expired | Auto-status-change | Triggered/cancelled alerts kept 30 days for reference, then deleted. |

### 6.2 Audit Log Retention (Regulatory)

```
Active (MongoDB Atlas)     Archive (MongoDB Atlas, compressed)     Cold (Cloud Storage)
    90 days            →       2 years                         →      7 years
    Full documents          Full documents, zstd compression       Exported as JSON/BSON
    Fast queries            Slower queries (acceptable)            Query via BigQuery/Athena
```

**Archival Script** (runs monthly):
```python
async def archive_audit_logs():
    """Move audit logs older than 90 days to archive collection."""
    cutoff = datetime.utcnow() - timedelta(days=90)

    # Batch move in chunks of 1000
    cursor = db.audit_log.find({"timestamp": {"$lt": cutoff}}).batch_size(1000)
    batch = []
    async for doc in cursor:
        batch.append(doc)
        if len(batch) >= 1000:
            await db.audit_log_archive.insert_many(batch)
            ids = [d["_id"] for d in batch]
            await db.audit_log.delete_many({"_id": {"$in": ids}})
            batch = []
    if batch:
        await db.audit_log_archive.insert_many(batch)
        ids = [d["_id"] for d in batch]
        await db.audit_log.delete_many({"_id": {"$in": ids}})
```

### 6.3 User Data Deletion (Privacy Compliance)

```python
async def delete_user_data(telegram_id: int):
    """GDPR/privacy-compliant user data deletion."""
    # 1. Soft delete user
    await db.users.update_one(
        {"telegram_id": telegram_id},
        {"$set": {
            "status": "deleted",
            "deleted_at": datetime.utcnow(),
            "email": None,
            "phone": None,
            "display_name": "[deleted]",
            "telegram_username": None
        }}
    )
    # 2. Delete watchlists
    await db.watchlists.delete_many({"telegram_id": telegram_id})

    # 3. Cancel active alerts
    await db.alerts.update_many(
        {"telegram_id": telegram_id, "status": "active"},
        {"$set": {"status": "cancelled"}}
    )

    # 4. Anonymize audit logs (keep for compliance, remove PII)
    await db.audit_log.update_many(
        {"telegram_id": telegram_id},
        {"$set": {"telegram_id": 0, "request.chat_id": 0}}
    )

    # 5. Delete interaction analytics
    await db.user_interactions.delete_many({"telegram_id": telegram_id})

    # 6. Clear Redis session
    redis.delete(f"sp:session:{telegram_id}")
    redis.delete(f"sp:ratelimit:user:{telegram_id}")
    redis.delete(f"sp:dailylimit:summary:{telegram_id}")
```

---

## 7. Backup & Recovery

### 7.1 MongoDB Atlas Automated Backups

| Feature | Configuration |
|---------|--------------|
| **Continuous Backup** | Enabled (Atlas M10+ tier). Point-in-time recovery with 1-second granularity. |
| **Snapshot Frequency** | Every 6 hours (Atlas default for M10+). For M0 free tier (MVP): daily snapshots only. |
| **Retention** | Snapshots: 7 days. Point-in-time: 7 days. Monthly snapshots: 12 months. |
| **Cross-Region** | Not needed for MVP. Enable when user base exceeds 5,000 (Asia-Pacific secondary). |

### 7.2 Point-in-Time Recovery Strategy

**Scenario**: Accidental data corruption or bad deployment.

```
1. Identify the corruption timestamp
2. Atlas Console → Backup → Restore → Point-in-Time
3. Restore to a new cluster (don't overwrite production)
4. Validate restored data
5. Swap connection strings (or selective collection restore)
```

### 7.3 Data Criticality Classification

| Classification | Collections | Recovery Priority | Recreatable? |
|---------------|-------------|-------------------|-------------|
| **CRITICAL** (must not lose) | `users`, `watchlists`, `alerts`, `audit_log` | Immediate (< 1 hour) | No — user data, legal records |
| **IMPORTANT** (prefer not to lose) | `market_briefs`, `user_interactions`, `stock_price_history` | Within 4 hours | Partially — historical data is gone |
| **RECREATABLE** (no backup needed) | `stock_cache`, `analysis_cache`, `news_cache` | Not needed | Yes — re-fetch from APIs, re-generate with LLM |

### 7.4 Redis Backup

Upstash serverless Redis provides:
- Automatic persistence (AOF + RDB snapshots)
- Data survives restarts

**However**, all Redis data in StockPulse is ephemeral by design (TTL on everything). If Redis data is lost:
- Price cache: refetched in <5 min
- Sessions: users restart their conversation (minor UX hiccup)
- Rate limits: reset (acceptable)
- Alert queue: re-check all active alerts from MongoDB (self-healing)

**No manual Redis backup needed.**

---

## 8. Pydantic Models (Python)

### Complete Model Definitions

```python
"""
StockPulse Data Models
MongoDB document models using Pydantic v2 with motor (async MongoDB driver).
"""

from __future__ import annotations

from datetime import datetime, date
from enum import Enum
from typing import Optional

from pydantic import (
    BaseModel,
    Field,
    field_validator,
    model_validator,
    ConfigDict,
)
from bson import ObjectId


# ─── Enums ─────────────────────────────────────────────────────────────

class SubscriptionTier(str, Enum):
    FREE = "free"
    PRO = "pro"
    TRADER = "trader"


class Exchange(str, Enum):
    NSE = "NSE"
    BSE = "BSE"
    NYSE = "NYSE"
    NASDAQ = "NASDAQ"


class UserStatus(str, Enum):
    ACTIVE = "active"
    INACTIVE = "inactive"
    BANNED = "banned"
    DELETED = "deleted"


class OnboardingStep(str, Enum):
    WELCOME = "welcome"
    WATCHLIST_SETUP = "watchlist_setup"
    PREFERENCES = "preferences"
    TUTORIAL = "tutorial"
    COMPLETE = "complete"


class Language(str, Enum):
    EN = "en"
    HI = "hi"


class AlertConditionType(str, Enum):
    PRICE_ABOVE = "price_above"
    PRICE_BELOW = "price_below"
    PERCENT_CHANGE_UP = "percent_change_up"
    PERCENT_CHANGE_DOWN = "percent_change_down"
    VOLUME_SPIKE = "volume_spike"
    NEWS_BREAKING = "news_breaking"
    EARNINGS_RELEASE = "earnings_release"


class AlertStatus(str, Enum):
    ACTIVE = "active"
    TRIGGERED = "triggered"
    DELIVERED = "delivered"
    EXPIRED = "expired"
    CANCELLED = "cancelled"


class AnalysisType(str, Enum):
    FULL_SUMMARY = "full_summary"
    NEWS_DIGEST = "news_digest"
    EARNINGS_REVIEW = "earnings_review"
    PEER_COMPARISON = "peer_comparison"
    SENTIMENT = "sentiment"


class DataSource(str, Enum):
    YFINANCE = "yfinance"
    FMP = "fmp"
    TINYFISH = "tinyfish"
    NSE_DIRECT = "nse_direct"


class NewsSite(str, Enum):
    MONEYCONTROL = "moneycontrol"
    ECONOMIC_TIMES = "economic_times"
    LIVEMINT = "livemint"
    BUSINESS_STANDARD = "business_standard"
    NDTV_PROFIT = "ndtv_profit"
    REUTERS = "reuters"
    BLOOMBERG = "bloomberg"
    BSE_FILINGS = "bse_filings"
    NSE_FILINGS = "nse_filings"
    OTHER = "other"


class NewsCategory(str, Enum):
    EARNINGS = "earnings"
    CORPORATE_ACTION = "corporate_action"
    REGULATORY = "regulatory"
    MARKET_UPDATE = "market_update"
    SECTOR_NEWS = "sector_news"
    IPO = "ipo"
    MACRO = "macro"
    GLOBAL = "global"
    OPINION = "opinion"


class SentimentLabel(str, Enum):
    VERY_NEGATIVE = "very_negative"
    NEGATIVE = "negative"
    NEUTRAL = "neutral"
    POSITIVE = "positive"
    VERY_POSITIVE = "very_positive"


class NewsImportance(str, Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    BREAKING = "breaking"


class BriefType(str, Enum):
    MORNING = "morning"
    CLOSING = "closing"
    WEEKLY = "weekly"


class InteractionEvent(str, Enum):
    COMMAND = "command"
    BUTTON_CLICK = "button_click"
    WATCHLIST_ADD = "watchlist_add"
    WATCHLIST_REMOVE = "watchlist_remove"
    ALERT_CREATE = "alert_create"
    ALERT_CANCEL = "alert_cancel"
    BRIEF_OPENED = "brief_opened"
    SUBSCRIPTION_CHANGE = "subscription_change"
    ONBOARDING_STEP = "onboarding_step"
    ERROR = "error"


class AuditEventType(str, Enum):
    STOCK_SUMMARY = "stock_summary"
    NEWS_DIGEST = "news_digest"
    MORNING_BRIEF = "morning_brief"
    PRICE_ALERT = "price_alert"
    EARNINGS_REVIEW = "earnings_review"
    PEER_COMPARISON = "peer_comparison"
    SENTIMENT_ANALYSIS = "sentiment_analysis"
    COMPLIANCE_FLAG = "compliance_flag"
    USER_COMMAND = "user_command"


# ─── PyObjectId helper ─────────────────────────────────────────────────

class PyObjectId(str):
    """Custom type for MongoDB ObjectId serialization."""

    @classmethod
    def __get_validators__(cls):
        yield cls.validate

    @classmethod
    def validate(cls, v, _info=None):
        if isinstance(v, ObjectId):
            return str(v)
        if isinstance(v, str) and ObjectId.is_valid(v):
            return v
        raise ValueError("Invalid ObjectId")


# ─── Sub-models ────────────────────────────────────────────────────────

class Subscription(BaseModel):
    tier: SubscriptionTier = SubscriptionTier.FREE
    started_at: datetime = Field(default_factory=datetime.utcnow)
    expires_at: Optional[datetime] = None
    razorpay_subscription_id: Optional[str] = None
    razorpay_customer_id: Optional[str] = None
    auto_renew: bool = False


class QuietHours(BaseModel):
    enabled: bool = False
    start: str = "22:00"
    end: str = "07:00"

    @field_validator("start", "end")
    @classmethod
    def validate_time_format(cls, v: str) -> str:
        parts = v.split(":")
        if len(parts) != 2:
            raise ValueError("Time must be HH:MM format")
        h, m = int(parts[0]), int(parts[1])
        if not (0 <= h <= 23 and 0 <= m <= 59):
            raise ValueError("Invalid time")
        return v


class UserPreferences(BaseModel):
    language: Language = Language.EN
    explain_mode: bool = False
    morning_brief: bool = True
    brief_time: str = "07:00"
    alert_quiet_hours: QuietHours = Field(default_factory=QuietHours)


class OnboardingState(BaseModel):
    step: OnboardingStep = OnboardingStep.WELCOME
    completed: bool = False
    completed_at: Optional[datetime] = None


class UsageStats(BaseModel):
    summaries_today: int = 0
    summaries_total: int = 0
    last_active_at: Optional[datetime] = None
    commands_today: int = 0


# ─── Core Models ───────────────────────────────────────────────────────

class UserModel(BaseModel):
    """MongoDB `users` collection document."""

    model_config = ConfigDict(
        populate_by_name=True,
        json_encoders={ObjectId: str},
    )

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    telegram_id: int = Field(..., description="Telegram user ID, unique", gt=0)
    telegram_username: Optional[str] = None
    display_name: str = Field(..., min_length=1, max_length=200)
    email: Optional[str] = None
    phone: Optional[str] = None
    subscription: Subscription = Field(default_factory=Subscription)
    preferences: UserPreferences = Field(default_factory=UserPreferences)
    onboarding: OnboardingState = Field(default_factory=OnboardingState)
    usage: UsageStats = Field(default_factory=UsageStats)
    status: UserStatus = UserStatus.ACTIVE
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
    deleted_at: Optional[datetime] = None

    @field_validator("email")
    @classmethod
    def validate_email(cls, v: Optional[str]) -> Optional[str]:
        if v is not None and "@" not in v:
            raise ValueError("Invalid email format")
        return v

    def can_request_summary(self) -> bool:
        """Check if user can request another summary based on tier limits."""
        limits = {"free": 3, "pro": 50, "trader": 200}
        return self.usage.summaries_today < limits.get(self.subscription.tier.value, 3)

    def to_mongo(self) -> dict:
        """Serialize for MongoDB insert, excluding None _id."""
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data


class WatchlistModel(BaseModel):
    """MongoDB `watchlists` collection document."""

    model_config = ConfigDict(populate_by_name=True)

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    user_id: PyObjectId = Field(..., description="Reference to users._id")
    telegram_id: int = Field(..., gt=0)
    ticker: str = Field(..., min_length=1, max_length=20, pattern=r"^[A-Z0-9&]+$")
    exchange: Exchange
    yahoo_symbol: str = Field(..., description="e.g. RELIANCE.NS, TCS.BO")
    company_name: str
    alert_preferences: AlertPreferences = Field(default_factory=lambda: AlertPreferences())
    notes: Optional[str] = Field(default=None, max_length=500)
    added_at: datetime = Field(default_factory=datetime.utcnow)
    last_alerted_at: Optional[datetime] = None

    @field_validator("ticker")
    @classmethod
    def uppercase_ticker(cls, v: str) -> str:
        return v.upper()

    def to_mongo(self) -> dict:
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data


class AlertPreferences(BaseModel):
    price_above: Optional[float] = Field(default=None, gt=0)
    price_below: Optional[float] = Field(default=None, gt=0)
    percent_change: Optional[float] = Field(default=None, gt=0, le=100)
    volume_spike: bool = False
    news_alert: bool = False
    earnings_alert: bool = False


class PriceData(BaseModel):
    current_price: float = Field(..., gt=0)
    previous_close: float = Field(..., gt=0)
    open: float = Field(..., gt=0)
    day_high: float = Field(..., gt=0)
    day_low: float = Field(..., gt=0)
    volume: int = Field(..., ge=0)
    avg_volume_10d: Optional[int] = Field(default=None, ge=0)
    week_52_high: Optional[float] = Field(default=None, gt=0)
    week_52_low: Optional[float] = Field(default=None, gt=0)
    market_cap: Optional[int] = Field(default=None, ge=0)
    currency: str = "INR"

    @model_validator(mode="after")
    def validate_price_ranges(self):
        if self.day_low > self.day_high:
            raise ValueError("day_low cannot exceed day_high")
        return self


class FundamentalData(BaseModel):
    pe_ratio: Optional[float] = None
    pb_ratio: Optional[float] = None
    eps: Optional[float] = None
    dividend_yield: Optional[float] = Field(default=None, ge=0)
    roe: Optional[float] = None
    debt_to_equity: Optional[float] = None
    revenue_ttm: Optional[int] = None
    net_income_ttm: Optional[int] = None
    free_cash_flow: Optional[int] = None
    promoter_holding: Optional[float] = Field(default=None, ge=0, le=100)
    sector: Optional[str] = None
    industry: Optional[str] = None


class MACDData(BaseModel):
    macd_line: Optional[float] = None
    signal_line: Optional[float] = None
    histogram: Optional[float] = None


class BollingerBands(BaseModel):
    upper: Optional[float] = None
    middle: Optional[float] = None
    lower: Optional[float] = None


class TechnicalData(BaseModel):
    rsi_14: Optional[float] = Field(default=None, ge=0, le=100)
    macd: Optional[MACDData] = None
    sma_20: Optional[float] = None
    sma_50: Optional[float] = None
    sma_200: Optional[float] = None
    ema_12: Optional[float] = None
    ema_26: Optional[float] = None
    bollinger_bands: Optional[BollingerBands] = None
    atr_14: Optional[float] = Field(default=None, ge=0)
    volume_trend: Optional[str] = Field(default=None, pattern=r"^(increasing|decreasing|stable)$")


class StockDataModel(BaseModel):
    """MongoDB `stock_cache` collection document."""

    model_config = ConfigDict(populate_by_name=True)

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    ticker: str = Field(..., min_length=1, max_length=20)
    exchange: Exchange
    yahoo_symbol: str
    data_type: str = Field(..., pattern=r"^(price|fundamentals|technicals|info)$")
    price_data: Optional[PriceData] = None
    fundamental_data: Optional[FundamentalData] = None
    technical_data: Optional[TechnicalData] = None
    source: DataSource
    fetched_at: datetime = Field(default_factory=datetime.utcnow)
    expires_at: datetime

    @model_validator(mode="after")
    def validate_data_matches_type(self):
        if self.data_type == "price" and self.price_data is None:
            raise ValueError("price_data required when data_type is 'price'")
        if self.data_type == "fundamentals" and self.fundamental_data is None:
            raise ValueError("fundamental_data required when data_type is 'fundamentals'")
        if self.data_type == "technicals" and self.technical_data is None:
            raise ValueError("technical_data required when data_type is 'technicals'")
        return self

    def to_mongo(self) -> dict:
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data


class DataSourceReference(BaseModel):
    source: str
    url: Optional[str] = None
    fetched_at: datetime
    data_type: str


class LLMMetadata(BaseModel):
    model: str = Field(..., description="e.g. claude-sonnet-4-5-20250929")
    input_tokens: int = Field(..., ge=0)
    output_tokens: int = Field(..., ge=0)
    latency_ms: int = Field(..., ge=0)
    cost_usd: float = Field(..., ge=0)


class AnalysisContent(BaseModel):
    markdown_output: str = Field(..., min_length=1)
    structured_data: dict = Field(default_factory=dict)
    confidence_score: float = Field(..., ge=0, le=1)
    sentiment_score: float = Field(..., ge=-1, le=1)
    key_highlights: list[str] = Field(default_factory=list, max_length=10)


class AnalysisResultModel(BaseModel):
    """MongoDB `analysis_cache` collection document."""

    model_config = ConfigDict(populate_by_name=True)

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    ticker: str
    exchange: Exchange
    analysis_date: str = Field(..., pattern=r"^\d{4}-\d{2}-\d{2}$")
    analysis_type: AnalysisType
    content: AnalysisContent
    data_sources: list[DataSourceReference] = Field(default_factory=list)
    llm_metadata: LLMMetadata
    explain_mode_output: Optional[str] = None
    version: int = Field(default=1, ge=1)
    served_count: int = Field(default=0, ge=0)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    expires_at: datetime

    def to_mongo(self) -> dict:
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data


class AlertCondition(BaseModel):
    type: AlertConditionType
    threshold: Optional[float] = Field(default=None, gt=0)
    reference_price: Optional[float] = Field(default=None, gt=0)


class AlertModel(BaseModel):
    """MongoDB `alerts` collection document."""

    model_config = ConfigDict(populate_by_name=True)

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    user_id: PyObjectId
    telegram_id: int = Field(..., gt=0)
    ticker: str
    exchange: Exchange
    condition: AlertCondition
    status: AlertStatus = AlertStatus.ACTIVE
    triggered_at: Optional[datetime] = None
    triggered_price: Optional[float] = None
    delivered_at: Optional[datetime] = None
    delivery_message_id: Optional[int] = None
    repeat: bool = False
    expires_at: Optional[datetime] = None
    created_at: datetime = Field(default_factory=datetime.utcnow)

    @model_validator(mode="after")
    def validate_trigger_state(self):
        if self.status == AlertStatus.TRIGGERED and self.triggered_at is None:
            raise ValueError("triggered_at required when status is 'triggered'")
        return self

    def to_mongo(self) -> dict:
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data


class ComplianceCheck(BaseModel):
    passed: bool
    flags: list[str] = Field(default_factory=list)
    filtered_phrases: list[str] = Field(default_factory=list)
    modified: bool = False


class AuditRequest(BaseModel):
    command: str
    raw_input: str
    chat_id: int


class AuditLLMInteraction(BaseModel):
    model: str
    system_prompt_hash: str
    input_messages: list[str] = Field(default_factory=list)
    raw_output: str
    input_tokens: int = Field(..., ge=0)
    output_tokens: int = Field(..., ge=0)
    latency_ms: int = Field(..., ge=0)


class AuditResponse(BaseModel):
    final_output: str
    telegram_message_id: Optional[int] = None
    delivered: bool


class AuditDataSource(BaseModel):
    source: str
    url: Optional[str] = None
    data_snapshot: dict = Field(default_factory=dict)


class AuditLogEntry(BaseModel):
    """MongoDB `audit_log` collection document.
    Every AI output is logged here for regulatory compliance.
    """

    model_config = ConfigDict(populate_by_name=True)

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    event_type: AuditEventType
    telegram_id: int = Field(..., ge=0)
    ticker: Optional[str] = None
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    request: AuditRequest
    data_sources_used: list[AuditDataSource] = Field(default_factory=list)
    llm_interaction: AuditLLMInteraction
    compliance_check: ComplianceCheck
    response: AuditResponse

    def to_mongo(self) -> dict:
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data


class GlobalCues(BaseModel):
    us_markets: dict = Field(default_factory=dict)
    asian_markets: dict = Field(default_factory=dict)
    sgx_nifty: Optional[float] = None
    crude_oil: Optional[float] = None
    gold: Optional[float] = None
    usd_inr: Optional[float] = None


class IndexData(BaseModel):
    value: float
    change: float
    change_pct: float


class IndiaIndices(BaseModel):
    nifty_50: Optional[IndexData] = None
    sensex: Optional[IndexData] = None
    nifty_bank: Optional[IndexData] = None
    nifty_it: Optional[IndexData] = None


class FIIDIIFlows(BaseModel):
    fii_net: float = Field(..., description="Net FII flow in crores")
    dii_net: float = Field(..., description="Net DII flow in crores")
    trend: str


class StockInFocus(BaseModel):
    ticker: str
    reason: str
    price_change_pct: Optional[float] = None


class MarketBriefContent(BaseModel):
    markdown_output: str
    global_cues: GlobalCues = Field(default_factory=GlobalCues)
    india_indices: IndiaIndices = Field(default_factory=IndiaIndices)
    fii_dii_flows: Optional[FIIDIIFlows] = None
    stocks_in_focus: list[StockInFocus] = Field(default_factory=list)
    key_events_today: list[str] = Field(default_factory=list)


class MarketBriefModel(BaseModel):
    """MongoDB `market_briefs` collection document."""

    model_config = ConfigDict(populate_by_name=True)

    id: Optional[PyObjectId] = Field(default=None, alias="_id")
    date: str = Field(..., pattern=r"^\d{4}-\d{2}-\d{2}$")
    brief_type: BriefType
    content: MarketBriefContent
    data_sources: list[DataSourceReference] = Field(default_factory=list)
    llm_metadata: Optional[LLMMetadata] = None
    delivered_to_count: int = Field(default=0, ge=0)
    created_at: datetime = Field(default_factory=datetime.utcnow)

    def to_mongo(self) -> dict:
        data = self.model_dump(by_alias=True, exclude_none=True)
        data.pop("_id", None)
        return data
```

---

## Appendix A: Collection Size Projections (6 Months)

| Collection | Month 1 | Month 3 | Month 6 | Storage (Month 6) |
|------------|---------|---------|---------|-------------------|
| `users` | 500 | 2,000 | 10,000 | ~10 MB |
| `watchlists` | 2,500 | 10,000 | 50,000 | ~25 MB |
| `stock_cache` | ~2,000 (active) | ~3,000 | ~5,000 | ~5 MB (TTL cleans) |
| `analysis_cache` | ~6,000 | ~18,000 | ~36,000 | ~50 MB (TTL cleans) |
| `news_cache` | ~3,000 | ~9,000 | ~18,000 | ~20 MB (TTL cleans) |
| `alerts` | 1,000 | 5,000 | 20,000 | ~10 MB |
| `audit_log` | 15,000 | 90,000 | 450,000 | ~500 MB (archived at 90d) |
| `market_briefs` | 20 | 60 | 120 | ~1 MB |
| `user_interactions` | 30,000 | 150,000 | 600,000 | ~300 MB (archived at 90d) |
| `stock_price_history` | 456,000 | 1,368,000 | 2,736,000 | ~200 MB (time-series compressed) |
| **Total Active** | | | | **~400 MB** |

**Verdict**: Well within MongoDB Atlas M0 free tier (512 MB) for MVP. Upgrade to M10 ($57/month) by Month 3-4 when audit logs + interactions grow. The TTL indexes and archival strategy keep active storage lean.

---

*Data Architecture Document — StockPulse*
*Author: Data Architect | Date: 2026-02-25*
