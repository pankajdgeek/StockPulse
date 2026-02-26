# Feasibility Analysis: Stock Market Analyst Telegram Bot

> Analyst: Feasibility Analyst
> Date: 2026-02-25
> Context: TinyFish AI Accelerator (9-week program, $2M seed fund)

---

## 1. Recommended Tech Stack

### Backend Framework
| Option | Recommendation | Rationale |
|--------|---------------|-----------|
| **Python (FastAPI)** | **RECOMMENDED** | Best AI/ML ecosystem (LangChain, pandas, numpy, yfinance). Async-native with FastAPI. Google Cloud Run has official FastAPI quickstart. 90%+ of financial AI tools are Python-first. |
| Node.js (Express/Fastify) | Not recommended | Weaker ML/data science ecosystem. Would require Python microservice anyway for analysis. |
| Flask | Fallback option | Simpler but lacks async — problematic for concurrent API calls to stock data + LLM + Telegram. |

**Verdict: Python + FastAPI** — non-negotiable given the AI/financial analysis requirements.

### Database Layer
| Option | Recommendation | Rationale |
|--------|---------------|-----------|
| **MongoDB Atlas** | **PRIMARY DB** | Accelerator partner (free credits likely). Native time-series collections ideal for stock data. Flexible schema for varied stock data structures. Free tier: 512MB (sufficient for MVP). |
| Redis | **CACHING LAYER** | Essential for: rate-limit management, session state, real-time price caching, message queuing (Pub/Sub for alerts). Use Upstash (serverless Redis) for free tier. |
| PostgreSQL | Not for MVP | Overkill for MVP. Consider post-MVP if relational queries needed for user subscriptions/billing. |

**Verdict: MongoDB Atlas (primary) + Redis/Upstash (cache + queue)**

### AI/LLM Layer
| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Primary LLM** | **Claude API (Sonnet 4.5)** | Best financial analysis performance per Vals AI benchmark. Structured output support for consistent stock reports. Tool use for multi-step analysis. $3/$15 per M tokens — cost-effective for analysis. |
| **Web Agent** | **TinyFish Web Agent API** | REQUIRED by accelerator. Use for: scraping financial news, monitoring stock forums, extracting earnings data from company pages, SEC filings. REST API with SSE streaming. Natural language goals. |
| **Fallback LLM** | OpenAI GPT-4o-mini | Cheaper fallback for simple tasks (formatting, summaries). $0.15/$0.60 per M tokens. |
| **Embeddings** | text-embedding-3-small (OpenAI) or Voyage Finance | For semantic search over stored analysis/news. Voyage has finance-specific embeddings. |

**Verdict: Claude Sonnet 4.5 (analysis) + TinyFish Web Agent (scraping) + GPT-4o-mini (simple tasks)**

### Stock Data APIs

#### For Indian Markets (NSE/BSE) — Primary Focus
| API | Free Tier | Rate Limits | Data Quality | Recommendation |
|-----|-----------|-------------|--------------|----------------|
| **yfinance (Yahoo Finance)** | Free, no key | Unofficial, can break | Good for prices, basic fundamentals | **MVP primary** — zero cost, good enough |
| **Indian Stock Market API** (GitHub: 0xramm) | Free, no key | Moderate | Real-time NSE/BSE via Yahoo | **MVP secondary** — backup data source |
| **NSE India unofficial** (hi-imcodeman) | Free | Rate-limited | Direct NSE endpoints | Good for index data, top gainers/losers |
| **Breeze API (ICICI Direct)** | Free (need demat account) | Generous | Official exchange data | Post-MVP — requires account setup |
| **TrueData** | Free trial | Premium | Official vendor, low latency | Post-MVP — costs money |

#### For Global Markets (US stocks)
| API | Free Tier | Rate Limits | Data Quality | Recommendation |
|-----|-----------|-------------|--------------|----------------|
| **Financial Modeling Prep (FMP)** | 250 req/day | Generous | Excellent fundamentals, SEC data, 30+ years history | **Best for fundamental analysis** |
| **Alpha Vantage** | 25 req/day (free), $8/mo premium | Very limited free | Good technical data | **Avoid for MVP** — too restrictive |
| **Polygon.io** | 5 calls/min free | Limited | Professional-grade | Post-MVP, paid tier |
| **Twelve Data** | 800 req/day | Good | International coverage including India | **Good backup** |

**Verdict: yfinance (MVP, free) + FMP (fundamentals) + TinyFish Web Agent (scrape what APIs miss)**

### Telegram Bot Framework
| Option | Recommendation | Rationale |
|--------|---------------|-----------|
| **python-telegram-bot v20+** | **RECOMMENDED** | Purpose-built for bots. Async (asyncio). Best documentation. Largest community. Handles Bot API fully. Inline keyboards for interactive stock queries. |
| Telethon | Not for MVP | MTProto-based, more powerful but complex. Useful only if you need user-bot features (channel monitoring). |
| aiogram | Alternative | Also good async framework, slightly smaller community. |
| Direct Bot API | Not recommended | Too low-level, would reinvent the wheel. |

**Verdict: python-telegram-bot v20+** — battle-tested, async, perfect for our use case.

### Hosting & Deployment
| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Compute** | **Google Cloud Run** | Accelerator partner ($2,000 free credits). Official FastAPI deployment support. Auto-scaling. Pay-per-request (cheap for MVP). Containerized. |
| **Scheduler** | **Google Cloud Scheduler** | Trigger periodic stock analysis, market open/close alerts. Free tier: 3 jobs. |
| **Container Registry** | Google Artifact Registry | Included with GCP credits. |
| **Secrets** | Google Secret Manager | Store API keys securely. |
| **Alternative** | Railway / Render | Simpler deployment, good free tiers. Backup if GCP complexity is too much for solo dev. |

**Verdict: Google Cloud Run** — aligns with accelerator, free credits cover 9-week program easily.

### Message Queue / Real-time Alerts
| Option | Recommendation | Rationale |
|--------|---------------|-----------|
| **Redis Pub/Sub (Upstash)** | **MVP** | Simple, free tier, sufficient for <1000 users. Handles alert distribution. |
| **Google Cloud Pub/Sub** | Post-MVP | Better for scale, included in GCP credits. |
| RabbitMQ / Kafka | Overkill | Way too complex for MVP. |

**Verdict: Upstash Redis Pub/Sub (MVP) → Google Cloud Pub/Sub (scale)**

### Monitoring & Observability
| Tool | Purpose | Cost |
|------|---------|------|
| **Google Cloud Logging** | Application logs | Included with GCP |
| **Google Cloud Monitoring** | Metrics, uptime | Included with GCP |
| **Sentry** | Error tracking | Free tier (5K events/mo) |
| **Langfuse** (if partner) | LLM observability — track token usage, latency, quality | Open-source option available |

---

## 2. MVP Scope (2-3 Week Build Phase)

### CRITICAL CONSTRAINT: Accelerator timeline is ~2 weeks for build phase!

### MVP Features (Must-Have for Demo)
| Feature | Description | Build Time |
|---------|-------------|------------|
| Telegram bot onboarding | /start command, user registration, stock watchlist setup | 1 day |
| Stock price lookup | `/price RELIANCE` — returns current price, day change, volume | 1 day |
| AI stock analysis | `/analyze RELIANCE` — LLM-generated analysis of a stock (fundamentals, technicals, news sentiment) | 3 days |
| Daily market summary | Automated morning brief of market indices + watchlist stocks | 2 days |
| Price alerts | Set alert for price threshold, get notified | 2 days |
| News digest | Top 3-5 news items for a stock via TinyFish web scraping | 2 days |

**Total MVP: ~11 dev days — tight but achievable for solo dev with AI coding assistants**

### Demo-Friendly Shortcuts
- **Pre-compute analysis** for 20-30 popular stocks rather than real-time for all
- **Cache aggressively** — stock data refreshes every 5 min, not real-time tick
- **Limit to NSE/BSE top 200 stocks** for MVP
- **Use markdown formatting** in Telegram (looks polished with minimal effort)
- **Pre-built analysis templates** — LLM fills in a structured template, not free-form

### Post-MVP Features (Phase 2-3)
| Feature | Phase |
|---------|-------|
| Portfolio tracking & P&L | Phase 2 |
| Technical chart images (matplotlib/plotly → image) | Phase 2 |
| Sentiment analysis from social media | Phase 2 |
| Earnings call summaries | Phase 2 |
| Peer comparison reports | Phase 2 |
| Options chain analysis | Phase 3 |
| Backtesting signals | Phase 3 |
| Multi-language support (Hindi, etc.) | Phase 3 |
| Premium subscription (Stripe/Razorpay) | Phase 3 |
| US/Global market coverage | Phase 3 |

---

## 3. Feature Complexity Matrix

| Feature | Complexity | Dependencies | Phase | Est. Hours |
|---------|------------|--------------|-------|------------|
| Telegram bot setup & /start | Simple | python-telegram-bot, GCP | MVP | 4h |
| User registration & watchlist (MongoDB) | Simple | MongoDB Atlas | MVP | 4h |
| Stock price lookup (/price) | Simple | yfinance API | MVP | 3h |
| AI stock analysis (/analyze) | **Complex** | Claude API, yfinance, TinyFish, prompt engineering | MVP | 16h |
| Daily market summary (automated) | Medium | Cloud Scheduler, Redis, Claude API | MVP | 8h |
| Price alert system | Medium | Redis Pub/Sub, background worker, Telegram push | MVP | 10h |
| News scraping & digest | Medium | TinyFish Web Agent API, Claude summarization | MVP | 8h |
| Technical chart generation | Medium | matplotlib/mplfinance, image sending | Phase 2 | 8h |
| Portfolio tracker | **Complex** | MongoDB schema design, P&L calculations, multi-stock tracking | Phase 2 | 20h |
| Sentiment analysis (social media) | **Complex** | TinyFish scraping, NLP pipeline, sentiment scoring | Phase 2 | 16h |
| Earnings call summarizer | Medium | TinyFish to scrape transcripts, Claude summarization | Phase 2 | 10h |
| Peer comparison engine | **Complex** | Multi-stock data aggregation, comparative prompts | Phase 2 | 12h |
| Premium subscriptions | **Complex** | Payment gateway (Razorpay for India), user tiers, feature gating | Phase 3 | 20h |
| Options chain analysis | **Very Complex** | Options data APIs (limited for Indian markets), Greeks calculations | Phase 3 | 24h |
| Backtesting engine | **Very Complex** | Historical data pipeline, strategy framework, performance metrics | Phase 3 | 40h |
| Multi-language support | Medium | i18n framework, translation of templates | Phase 3 | 12h |

---

## 4. Build vs Buy Decisions

| Component | Decision | Reasoning |
|-----------|----------|-----------|
| **Stock price data** | **Buy (API)** | Use yfinance (free) + FMP. Building a data pipeline from scratch is months of work. |
| **News aggregation** | **Build with TinyFish** | TinyFish Web Agent scrapes news sites on-demand. No need to maintain scrapers. This is the accelerator's differentiator — USE IT. |
| **NLP/Sentiment analysis** | **Buy (LLM API)** | Claude API handles sentiment analysis in-context. No need to train custom models. |
| **Stock charting** | **Open Source (mplfinance)** | mplfinance generates publication-quality candlestick charts. Free. Render as image, send via Telegram. |
| **Technical indicators** | **Open Source (TA-Lib / pandas-ta)** | Battle-tested libraries for RSI, MACD, Bollinger Bands, etc. |
| **Telegram bot framework** | **Open Source** | python-telegram-bot is mature, free, well-documented. |
| **User authentication** | **Build (Telegram native)** | Telegram provides user identity via chat_id. No need for separate auth system. |
| **Payment processing** | **Buy (Razorpay/Stripe)** | Post-MVP. Razorpay for Indian users (UPI support). Stripe for international. |
| **Hosting/Infra** | **Buy (Google Cloud)** | Free credits from accelerator. Cloud Run abstracts away server management. |
| **LLM orchestration** | **Build (lightweight)** | Simple prompt chains, not a full framework. LangChain is overkill for MVP — use direct Claude API calls. |
| **Monitoring** | **Buy (Sentry + GCP)** | Free tiers sufficient. Don't build custom monitoring. |

---

## 5. Technical Risks

| # | Risk | Severity | Likelihood | Mitigation |
|---|------|----------|------------|------------|
| 1 | **LLM hallucination on financial data** — Claude generates incorrect stock prices, wrong earnings figures, fabricated news | **Critical** | **High** | RAG pattern: always feed real API data into prompts. Never let LLM "remember" prices. Cross-verify LLM output with source data. Add disclaimers. Use structured output to constrain responses. |
| 2 | **yfinance API instability** — unofficial API, can break without warning, Yahoo may block | **High** | **Medium** | Multi-source fallback: yfinance → FMP → TinyFish scraping. Cache aggressively. Monitor API health. |
| 3 | **Telegram rate limits** — 30 msg/sec global, 1 msg/sec per chat, 20 msg/min per group | **Medium** | **Medium** | Queue-based delivery with rate limiter. Batch alerts into single messages. Prioritize by user activity. For scale: use Telegram's paid broadcast ($0.1/msg via Stars). |
| 4 | **Stock data API rate limits** — free tiers are restrictive (25/day Alpha Vantage, 250/day FMP) | **High** | **High** | Aggressive caching in Redis (5-min TTL for prices, 24h for fundamentals). Pre-compute popular stocks. Batch API calls during market hours. |
| 5 | **TinyFish Web Agent reliability** — web scraping can fail on site changes, CAPTCHA, blocks | **Medium** | **Medium** | Graceful degradation: if TinyFish fails, fall back to API data only. Cache successful scrapes. Use stealth/proxy mode. Report to TinyFish team (accelerator advantage). |
| 6 | **Real-time delivery latency** — delay between market event and Telegram notification | **Medium** | **Medium** | Set expectations: "near real-time" (5-min delay) not tick-level. Use webhooks where available. Cloud Scheduler for periodic checks. |
| 7 | **SEBI regulatory compliance** — Indian securities regulations on investment advice | **High** | **Medium** | Strong disclaimers: "For informational purposes only, not investment advice." Avoid explicit buy/sell recommendations. Present data and analysis, let user decide. Consult legal advisor. |
| 8 | **Cost overrun on LLM API calls** — per-analysis cost can scale quickly with users | **Medium** | **Medium** | Cache analysis results (same stock, same day = same analysis). Use cheaper models (GPT-4o-mini) for formatting. Set per-user daily limits. Estimate: ~$0.01-0.03 per analysis with Sonnet 4.5. |
| 9 | **Solo dev burnout / scope creep** — 2-week build window is extremely tight | **High** | **High** | Ruthless MVP scoping. Use AI coding assistants (Claude Code, Cursor). Pre-built templates. No custom UI — Telegram IS the UI. |
| 10 | **Indian market data quality** — NSE/BSE data via unofficial APIs may have gaps/delays | **Medium** | **Medium** | Cross-reference multiple sources. Focus on daily/swing analysis (not intraday). Validate data before feeding to LLM. |

---

## 6. Solo Dev Feasibility Assessment

### Can One Person Build the MVP in 2 Weeks?

**Answer: YES, but barely. Requires ruthless prioritization and AI coding assistance.**

### Time Budget (2-week sprint)
| Activity | Days | Notes |
|----------|------|-------|
| Project setup, GCP, MongoDB, bot scaffolding | 1.5 | Use cookiecutter/templates |
| Stock data integration (yfinance + caching) | 1.5 | Mostly library integration |
| TinyFish Web Agent integration (news scraping) | 1.5 | Follow their cookbook examples |
| AI analysis engine (Claude prompts + structured output) | 3 | Core differentiator — spend most time here |
| Telegram bot commands + user flows | 2 | python-telegram-bot handles heavy lifting |
| Daily summary automation (scheduler) | 1 | Cloud Scheduler + simple script |
| Price alerts system | 1.5 | Redis + background worker |
| Testing, bug fixes, demo prep | 2 | Buffer for surprises |
| **Total** | **14 days** | **Exactly 2 weeks — zero slack** |

### Force Multipliers
- **AI Coding Assistants**: Claude Code / Cursor can generate boilerplate, write API integrations, create prompt templates. Estimated 2-3x productivity boost.
- **TinyFish Cookbook**: Pre-built examples for web scraping — don't reinvent.
- **python-telegram-bot examples**: Extensive examples repo for common patterns.
- **Pre-built financial libraries**: yfinance, pandas-ta, mplfinance reduce build time significantly.

### Realistic Assessment
- **Week 1**: Core infrastructure + stock data + basic bot commands working
- **Week 2**: AI analysis engine + alerts + daily summary + polish for demo
- **Risk**: If any major blocker (API issues, GCP setup problems), MVP will be incomplete
- **Recommendation**: Start building DAY 1 of the accelerator. Have bot scaffolding ready before the program begins.

---

## 7. Accelerator Stack Alignment

### TinyFish Web Agent API Integration Points
| Use Case | How TinyFish Helps | Priority |
|----------|-------------------|----------|
| **Financial news scraping** | Scrape MoneyControl, Economic Times, LiveMint for stock-specific news | **HIGH** — core feature |
| **Earnings report extraction** | Navigate to BSE/NSE filing pages, extract quarterly results | **HIGH** — unique value |
| **Competitor analysis** | Scrape company comparison pages, industry reports | MEDIUM |
| **Forum sentiment** | Scrape TradingView, Stocktwits, Reddit for stock mentions | MEDIUM |
| **Regulatory filings** | Navigate SEBI/exchange websites for corporate actions | LOW (MVP) |

### Partner Stack Utilization
| Partner | How We Use It | Value |
|---------|--------------|-------|
| **MongoDB Atlas** | Primary database — user data, stock cache, analysis history, time-series data | Direct cost savings + time-series collections |
| **Google Cloud** | Cloud Run (compute), Scheduler (cron), Secret Manager (keys), Logging | $2,000 free credits covers entire accelerator + months after |
| **Vercel** | Optional: landing page / marketing site for the bot | Free tier for static site |
| **ElevenLabs** | Future: Voice-narrated market summaries via Telegram voice messages | Phase 3 feature — cool demo differentiator |

### Accelerator Demo Strategy
For the accelerator demo/pitch:
1. **Live demo**: Show a Telegram conversation analyzing a trending stock in real-time
2. **Highlight TinyFish integration**: Show how web agent scrapes live news and feeds into analysis
3. **Show the "magic"**: User asks "What's happening with Reliance?" → bot returns comprehensive analysis with price, news, sentiment, and actionable insights — all in Telegram
4. **Metric**: "X users, Y analyses served, Z% user retention" — even with 50-100 beta users during accelerator

---

## 8. Architecture Diagram (Text)

```
┌─────────────────────────────────────────────────────────────┐
│                      TELEGRAM USERS                          │
│                  (via Telegram Bot API)                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              TELEGRAM BOT (python-telegram-bot)              │
│  Commands: /start /price /analyze /alert /news /summary      │
│  Inline keyboards for interactive stock selection             │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│               FASTAPI BACKEND (Google Cloud Run)             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Analysis  │  │  Alerts  │  │  News    │  │  Scheduler │  │
│  │ Engine    │  │  Service │  │  Service │  │  Service   │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬──────┘  │
└───────┼──────────────┼────────────┼───────────────┼─────────┘
        │              │            │               │
        ▼              ▼            ▼               ▼
┌──────────────┐ ┌──────────┐ ┌──────────────┐ ┌──────────┐
│ Claude API   │ │ Redis    │ │ TinyFish     │ │ Stock    │
│ (Sonnet 4.5) │ │ (Upstash)│ │ Web Agent    │ │ Data APIs│
│ - Analysis   │ │ - Cache  │ │ - News scrape│ │ - yfinance│
│ - Summary    │ │ - Queue  │ │ - Filings    │ │ - FMP    │
│ - Sentiment  │ │ - Alerts │ │ - Sentiment  │ │ - NSE    │
└──────────────┘ └──────────┘ └──────────────┘ └──────────┘
                       │
                       ▼
              ┌──────────────┐
              │ MongoDB Atlas│
              │ - Users      │
              │ - Watchlists │
              │ - Analysis   │
              │ - Time-series│
              └──────────────┘
```

---

## 9. Cost Estimate (MVP Phase, Monthly)

| Service | Free Tier | Estimated Monthly Cost |
|---------|-----------|----------------------|
| Google Cloud Run | $2,000 credits | $0 (covered by credits) |
| MongoDB Atlas M0 | 512MB free forever | $0 |
| Redis (Upstash) | 10K commands/day free | $0 |
| Claude API (Sonnet 4.5) | Pay-per-use | ~$15-30 (500-1000 analyses/mo) |
| yfinance | Free | $0 |
| Financial Modeling Prep | 250 req/day free | $0 |
| TinyFish Web Agent | Accelerator access | $0 (likely free during program) |
| Sentry | 5K events free | $0 |
| Domain + misc | — | ~$12 |
| **Total MVP (infra)** | | **~$30-45/month** |

### One-Time / Non-Infra Costs (Critical — Often Overlooked)
| Cost | Estimate | Notes |
|------|----------|-------|
| Securities lawyer consultation | ₹50,000 - 1,00,000 (~$600-1,200) | **NON-NEGOTIABLE** — must happen before launch |
| SEBI RIA registration (if pursued) | ₹1-10,00,000 deposit + fees | Only if operating as registered advisor |
| Domain + branding | ~$50-100 | One-time |
| **Realistic Year 1 total** | **₹2-5 lakh ($2,500-6,000)** | Infra is cheap; legal/compliance is the real cost |

**Important**: Infra costs (~$30-45/mo) are misleadingly low. The real cost of this product is legal compliance, not servers. Per Critical Analyst's review: actual Year 1 costs are 10-20x higher than infra alone.

### TinyFish Integration Threshold
**Minimum viable integration: 20% of data flow must go through TinyFish Web Agent API.** Target: 40-50%. If during build the TinyFish integration drops below 20%, the accelerator fit claim is not credible and the product-accelerator narrative must be reworked. Track this metric during development.

---

## 10. Key Recommendations

1. **Start building before the accelerator officially kicks off** — have bot scaffolding, GCP setup, and MongoDB ready
2. **Make TinyFish Web Agent the hero of your demo** — it's the accelerator's product, showing deep integration wins points
3. **Focus 60% of dev time on the AI analysis engine** — this is the product's core value; everything else is plumbing
4. **Cache everything** — stock data, analysis results, news digests. This solves rate limits AND improves speed
5. **Structured LLM outputs only** — never let the LLM free-form generate financial data. Always inject real data via RAG pattern
6. **Add disclaimers everywhere** — "Not financial advice" is non-negotiable for regulatory safety
7. **Target 50-100 beta users during accelerator** — friends, trading communities, Reddit r/IndianStreetBets
8. **Keep the UX dead simple** — Telegram IS your UI. No web app needed for MVP. This is a feature, not a limitation

---

---

## 11. Cross-Validation Notes (Post-Review of Critical Analysis)

### Regulatory Impact on Tech Decisions
The Critical Analyst's SEBI/SEC regulatory risk is **the most important finding across all analyses**. This directly impacts feasibility:

1. **Product Reframing Required**: The tech stack remains valid, but the **prompt engineering layer** must be redesigned:
   - LLM prompts must NEVER generate buy/sell/hold recommendations
   - System prompts must constrain output to "data aggregation and summarization"
   - Must build a **compliance filter** that screens LLM output before delivery to users
   - Add ~2-3 days to MVP timeline for compliance layer

2. **Logging Infrastructure Becomes Critical**: Not optional — must log every analysis, every data source, every LLM input/output for legal defensibility. This means:
   - MongoDB schema must include audit trail collections from day 1
   - Cloud Logging becomes a legal requirement, not just ops convenience
   - Estimated additional effort: 1 day for audit logging setup

3. **Legal Consultation Cost**: Add ₹50K-1L to budget for securities lawyer review BEFORE launch. This is non-negotiable and was missing from my cost estimate.

### Accelerator Fit — Revised Assessment
Critical Analyst's concern about TinyFish fit is valid. My revised technical recommendation:

- **Make TinyFish Web Agent the PRIMARY data collection layer** (not just a supplementary scraper)
- Route at least 40-50% of data through TinyFish: financial news, earnings filings, corporate announcements, social sentiment, analyst report scraping
- This makes the product genuinely dependent on TinyFish's Web Agent API — strengthening the accelerator fit narrative
- The tradeoff: slightly slower/less reliable than direct APIs, but better accelerator alignment
- **Hybrid approach**: Use yfinance for real-time prices (speed-critical), TinyFish for everything else (news, filings, sentiment, qualitative data)

### Revised MVP Timeline (Post-Critical-Analysis)
| Original Estimate | Revised | Change |
|---|---|---|
| 14 dev days (zero slack) | 16-17 dev days | +2-3 days for compliance layer, audit logging, disclaimer system |

**This means the 2-week accelerator build window is NOT sufficient.** Mitigation:
- Start building 1-2 weeks BEFORE the accelerator begins
- Have bot scaffolding, GCP setup, MongoDB, and basic Telegram bot ready on Day 1
- Use the 2 accelerator weeks for: AI analysis engine + TinyFish integration + compliance layer + demo prep

### Agreement with Critical Analysis on Key Points
- **LLM hallucination risk**: My RAG + structured output approach mitigates but doesn't eliminate. Cross-verification layer is essential. I've added this to the architecture.
- **No-moat concern**: Valid. The tech stack is commodity. Differentiation must come from: (a) Indian market depth, (b) TinyFish-powered qualitative data scraping that APIs can't provide, (c) community/network effects post-MVP.
- **Platform dependency**: Agree Telegram-only is risky long-term. For MVP, Telegram is correct (fast to build). But Phase 2 should add WhatsApp Business API and web dashboard.

### Disagreement / Nuance
- **"Accelerator fit is POOR"** — I'd rate it MODERATE. TinyFish Web Agent legitimately adds value for scraping financial news, SEBI/BSE filing pages, earnings transcripts, and social sentiment. These sites often lack APIs. The fit isn't forced if we design around it.
- **"Someone could build this in a weekend"** — A basic price alert bot, yes. But an AI-synthesized analysis with RAG, multi-source data, TinyFish web scraping, and compliance safeguards? No. The complexity is in the analysis engine and data pipeline, not the Telegram bot.

---

*Research completed: 2026-02-25*
*Cross-validation completed: 2026-02-25*
*Sources: TinyFish docs, MongoDB Atlas, Google Cloud, Telegram Bot API, yfinance, FMP, Claude API pricing, various financial API comparisons*
