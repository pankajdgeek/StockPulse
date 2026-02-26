# Roadmap: StockPulse — AI-Powered Market Data Intelligence via Telegram

> Generated on: 2026-02-25
> Idea Clarity: MODERATE
> Accelerator Target: TinyFish AI Accelerator ($2M seed fund, 9-week program)

---

## 1. Idea Summary

### Problem Statement
India's 210M+ retail investors (demat accounts growing 27% YoY) are at a severe information disadvantage. Professional-grade stock analysis is locked behind $20K+/year Bloomberg terminals or fragmented across dozens of websites. Meanwhile, 57% of market turnover is algorithmic, and retail investors rely on unreliable WhatsApp tips, YouTube "finfluencers," and basic free screeners. No single tool delivers comprehensive, AI-synthesized market data — combining fundamentals, technicals, sentiment, and real-time news — proactively pushed to users via a messaging platform they already use.

### Value Proposition
**StockPulse** is a Telegram-based AI market data assistant that aggregates and summarizes stock fundamentals, technicals, sentiment, and breaking news from across the web — delivering clear, source-cited data summaries directly to retail investors' chat, saving hours of research and making complex market data accessible in seconds.

**Accelerator pitch:** "Your AI-powered market data assistant, in your Telegram chat — powered by agentic web intelligence."

> **CRITICAL LANGUAGE NOTE**: This product is a **financial data aggregator and summarizer**, NOT a stock analyst or investment advisor. It presents data and lets users draw their own conclusions. This framing is non-negotiable for regulatory compliance. Never use: "recommend," "buy," "sell," "target price," "top picks," "analyst," or "advisor."

### Target Users
| Persona | Description | Pain Point | Current Workaround |
|---------|-------------|------------|--------------------|
| "Rahul" — Busy Professional Investor | 28-40 yr, IT/finance, tier-1 city, ₹15-40 LPA, ₹5-25L portfolio | 15-20 min/day max for research; misses earnings, sector shifts | Moneycontrol, ET alerts, occasional TradingView |
| "Priya" — Active Swing Trader | 24-35 yr, uses Zerodha/Groww, trades 5-15x/week, ₹10-50L portfolio | Can't watch charts all day; fragmented across 3-4 paid tools | TradingView alerts, Chartink, multiple Telegram channels |
| "Vikram" — New Investor / Learner | 20-28 yr, tier 2/3 city, ₹50K-5L portfolio, mostly MFs | Overwhelmed by jargon; falls for hype stocks on social media | YouTube, Zerodha Varsity, Reddit r/IndianStreetBets |

### North Star Metric
**Daily Active Users who request 2+ stock data summaries per week** — measures both adoption and habitual engagement.

---

## 2. Market Validation

### Competitive Landscape
| Competitor | What They Do | Pricing | Strengths | Weaknesses | Our Differentiation |
|------------|-------------|---------|-----------|------------|---------------------|
| **TipRanks** | AI Smart Score, analyst tracking, global | $360-600/yr | Explainable scores, 100K+ analysts | Web-only, expensive, no messaging | Telegram-native, affordable, India-first |
| **Seeking Alpha** | Community analysis, Quant Ratings, Alpha Picks | $240-2,400/yr | Massive community, proven returns | Expensive, no messaging, content overload | Simple conversational interface, 10x cheaper |
| **Danelfin** | AI stock scoring (1-10) across 10K features/stock | Paid annual | +376% returns since 2017, explainable AI | Web-only, no mobile, no alerts | Proactive push delivery, India coverage |
| **Trade Ideas** | Holly AI backtests, real-time scanning | ~$118/mo | Institutional-grade AI | Expensive, complex, no messaging | Beginner-friendly, 10x cheaper |
| **Steven Signal** | AI Telegram bot, candlestick pattern alerts | Free to try | Telegram-native, 24/7 autonomous | Crypto-only, no fundamentals | Equities focus, deep multi-factor analysis |
| **Stonky** | Open-source Telegram price/portfolio tracker | Free | Free, simple | No AI, basic data only | AI-synthesized analysis, not just data |
| **Wegro** | WhatsApp portfolio tracking, Indian stocks | Varies | Messaging-native, India-focused | WhatsApp-only, limited AI depth | Deeper AI, Telegram (fewer bot restrictions) |
| **Zerodha Streak** | AI strategy builder, backtesting (Indian) | With Zerodha | Dominant in India, no-code | Platform-locked, no messaging | Platform-agnostic, push delivery |
| **Public.com Alpha** | GPT-4 investing co-pilot | Free (US only) | Conversational AI, real data sources | US-only, requires brokerage account | India + global, no brokerage lock-in |

### Market Gaps
1. **No Telegram-native AI market data product exists for equities** — crypto bots exist, but equity analysis on Telegram is an open niche
2. **Personalization is missing everywhere** — no tool learns your watchlist and proactively pushes relevant data summaries
3. **India-specific intelligent data is underserved** — Indian tools focus on execution, not analysis; most AI tools are US-centric
4. **Premium tools are too expensive** — $300-2,400/yr is out of reach for Indian retail investors
5. **Trust gap on Telegram** — existing channels are scam-ridden; no bot provides source-cited, explainable AI reasoning
6. **Real-time event + analysis is siloed** — scores update daily/weekly; no instant event-driven data synthesis pushed to messaging

### Demand Signals
- **210M+ demat accounts** in India, growing at 4.1 crore/year; Tier 2/3 cities are the fastest-growing segment
- **Telegram: 1B+ MAU**, 10M+ bots, finance channels up 22% in 2025; India is a top-3 Telegram market
- **44% of retail investors** already use AI-driven insights (2025)
- **Monthly SIP inflows: ₹29,500 crore** (~$3.5B) — capital is flowing in but guidance isn't keeping up
- **Developer demand**: Multiple GitHub repos for stock Telegram bots, n8n workflow templates, active communities
- **WhatsApp-based tools** (Wegro, SpeedyStox, ScoutQuest) confirm messaging-delivered finance demand — but all are shallow in AI depth

### Market Size
- **TAM**: ~$3-5B (AI stock analysis tools market by 2028, subset of broader $50B AI fintech)
- **SAM**: ~$500M-1B (messaging-delivered financial data tools, India + global retail)
- **SOM (Year 1-2)**: 10K-50K active users, ₹299-999/mo premium tier, 5-15% conversion → **$500K-$2M ARR**

### Positioning
"The AI market data assistant that lives in your Telegram" — affordable, personalized, India-deep, agentic AI-powered. Positioned between expensive web-based tools (TipRanks/Seeking Alpha) and shallow Telegram signal bots — delivering deep, source-cited data summaries at a fraction of the cost, in the chat app investors already use.

---

## 3. Technical Feasibility

### Recommended Tech Stack
| Layer | Choice | Rationale |
|-------|--------|-----------|
| Backend | **Python + FastAPI** | Best AI/ML ecosystem, async-native, Google Cloud Run quickstart |
| Database | **MongoDB Atlas** (primary) + **Redis/Upstash** (cache) | Accelerator partner, time-series collections, flexible schema; Redis for caching + alert queue |
| AI/LLM | **Claude Sonnet 4.5** (analysis) + **GPT-4o-mini** (formatting) | Best financial analysis performance, structured output, cost-effective |
| Web Agent | **TinyFish Web Agent API** | Accelerator requirement. Scrapes news, filings, sentiment from Indian financial sites lacking APIs |
| Stock Data | **yfinance** (prices, free) + **FMP** (fundamentals) + **TinyFish** (news/filings) | Multi-source for reliability, zero cost at MVP |
| Telegram | **python-telegram-bot v20+** | Battle-tested, async, largest community |
| Hosting | **Google Cloud Run** | Accelerator partner, $2,000 free credits, auto-scaling, pay-per-request |
| Scheduler | **Google Cloud Scheduler** | Market open/close triggers, daily summaries |
| Monitoring | **Sentry** + **Google Cloud Logging** | Free tiers, error tracking + LLM audit logging |
| Compliance | **Custom compliance filter** | Screens all LLM output for advisory language before delivery |

### Build vs Buy Decisions
| Component | Decision | Reasoning |
|-----------|----------|-----------|
| Stock price data | Buy (yfinance + FMP APIs) | Free, reliable, building from scratch = months |
| News aggregation | Build with TinyFish | Web Agent scrapes MoneyControl, ET, LiveMint — no APIs available. Accelerator differentiator |
| AI analysis/summarization | Buy (Claude API) | In-context analysis via RAG. No custom models needed |
| Technical indicators | Open Source (pandas-ta) | RSI, MACD, Bollinger Bands — battle-tested, free |
| Stock charting | Open Source (mplfinance) | Publication-quality candlestick charts, send as Telegram images |
| Telegram bot | Open Source (python-telegram-bot) | Mature, well-documented |
| Payments | Buy (Razorpay) | Post-MVP. UPI support for Indian users |
| Auth | Build (Telegram-native) | chat_id = user identity. No separate auth system needed |
| Compliance filter | Build (custom) | Critical for regulatory safety. No off-the-shelf solution exists |

### Feature Complexity Matrix
| Feature | Complexity | Dependencies | Phase |
|---------|------------|--------------|-------|
| Telegram bot setup & onboarding | Simple | python-telegram-bot, GCP | MVP |
| User registration & watchlist | Simple | MongoDB Atlas | MVP |
| Stock price/data lookup | Simple | yfinance API | MVP |
| AI stock data summary (RAG-based) | **Complex** | Claude API, yfinance, TinyFish, prompt engineering | MVP |
| Compliance filter (output screening) | Medium | Regex + LLM check, audit logging | MVP |
| Daily market brief (automated) | Medium | Cloud Scheduler, Redis, Claude API | MVP |
| News digest via TinyFish scraping | Medium | TinyFish Web Agent, Claude summarization | MVP |
| Price alert system | Medium | Redis Pub/Sub, background worker | Phase 2 |
| Technical chart generation | Medium | mplfinance, image rendering | Phase 2 |
| Earnings data summarizer | Medium | TinyFish filing scraper, Claude | Phase 2 |
| Sentiment pulse (social media) | **Complex** | TinyFish scraping, NLP pipeline | Phase 2 |
| Peer comparison engine | **Complex** | Multi-stock aggregation | Phase 2 |
| Portfolio composition breakdown | **Complex** | MongoDB schema, multi-stock tracking | Phase 2 |
| Premium subscriptions (Razorpay) | **Complex** | Payment gateway, feature gating | Phase 3 |
| Multi-language (Hindi) | Medium | i18n framework | Phase 3 |
| WhatsApp Business API integration | **Complex** | WhatsApp API approval, message templates | Phase 3 |

### Solo Dev Feasibility
**Yes, but requires pre-building before the accelerator and AI coding assistants (Claude Code/Cursor).**
- Revised MVP timeline: **16-17 dev days** (2-3 days added for compliance layer, audit logging)
- The 2-week accelerator build window alone is insufficient — must have bot scaffolding, GCP, MongoDB, and basic Telegram bot ready on Day 1
- Force multipliers: AI coding assistants (2-3x productivity), TinyFish cookbook examples, python-telegram-bot templates, pre-built financial libraries

---

## 4. Risk Assessment

### Top Risks
| # | Risk | Severity | Likelihood | Mitigation |
|---|------|----------|------------|------------|
| 1 | **Regulatory (SEBI/SEC)**: Providing stock analysis without RIA registration is illegal. SEBI actively raids unregistered Telegram advisors. | **Critical** | **High** | Reframe as "data aggregator." Never use buy/sell language. Mandatory disclaimers. Consult securities lawyer (₹50K-1L) BEFORE launch. Consider SEBI RIA registration long-term. |
| 2 | **AI hallucination on financial data**: LLMs can fabricate earnings, invent news, produce false numbers — causing real user losses. | **Critical** | **High** | RAG-only architecture (never let LLM generate numbers from memory). Cross-verification layer. Structured output templates. Confidence scores. No price predictions. |
| 3 | **Market saturation & no moat**: AI wrapper around stock APIs has zero defensibility. Open-source alternatives exist. Brokers may add native features. | **High** | **High** | Niche focus (India small-caps, IPO data). India-specific data pipeline via TinyFish (hard to replicate). Personalization flywheel. Community moat. Regulatory compliance as first-mover advantage. |
| 4 | **Platform dependency on Telegram**: API changes, potential bans, association with scam bots. | **High** | **Medium** | Collect user emails from Day 1. Add WhatsApp in Phase 2. Build web dashboard in Phase 3. Never be 100% Telegram-dependent. |
| 5 | **Liability when users lose money**: Users treat AI summaries as advice regardless of disclaimers. No insurance exists for AI financial advice at early stage. | **High** | **Medium** | Comprehensive ToS (lawyer-drafted). Audit trail logging every output + data source. User acknowledgment flow. Never output buy/sell/hold language. |

### Key Assumptions (Unvalidated)
| Assumption | Risk Level | Validation Experiment | Cost to Validate |
|------------|------------|----------------------|-----------------|
| Users want stock data via Telegram (not just web/app) | Medium | Landing page + waitlist; post in r/IndianStreetBets, trading Telegram groups | 1 week, $0 |
| AI can provide reliably accurate financial data summaries | High | Build prototype with 50 stocks, have 5 investors audit 20 outputs each for accuracy | 2 weeks, ~$50 API costs |
| Users will pay ₹299-999/month for this | High | Offer free tier → survey users after 2 weeks on willingness to pay | 1 month, $0 |
| One person can build MVP in 16-17 days | Medium | Start building pre-accelerator. If blocked at Day 10, descope aggressively | 2 weeks, sunk time |
| TinyFish Web Agent API works reliably for Indian financial sites | High | Test TinyFish scraping on 10 Indian financial sites (MoneyControl, BSE, Screener.in) before committing | 2-3 days, free API credits |
| TinyFish accelerator will accept this product type | High | Apply early, get pre-flight feedback. If rejected, pivot to another accelerator | 1 week, $0 |

### Pre-Mortem
> It's February 2027 and StockPulse failed. Here's what went wrong:

1. **"The SEBI Letter"**: At 2,000 users, SEBI issued a show-cause notice classifying the service as unregistered investment advisory. Despite "not financial advice" disclaimers, the AI-generated stock-specific analysis crossed the legal line. Legal costs consumed runway. Operations ceased.

2. **"The Hallucination Disaster"**: The bot confidently reported a fabricated dividend announcement. 200 users acted on it. Screenshots went viral. Media coverage destroyed the brand overnight. Users demanded refunds. Trust — the product's core value — was irrecoverably lost.

3. **"The Retention Cliff"**: 5,000 signups from launch buzz, but DAU dropped 80% in month 2. The analysis wasn't meaningfully better than free TradingView or Zerodha's built-in tools. "AI" attracted trial but not retention.

4. **"The Accelerator Misfit"**: TinyFish's Web Agent was peripheral to the product — mostly using standard APIs with TinyFish as a thin scraping layer. No funding at Demo Day. 9 weeks building for the wrong accelerator.

5. **"The Wrapper Collapse"**: Three competitors launched identical products within 6 months — one backed by a major broker. No proprietary data, no unique model, no network effects. Competition drove prices to zero.

### Kill Criteria
- Securities lawyer advises the product is illegal without registration → pivot framing or stop
- TinyFish accelerator rejects the application → find a better-fitting accelerator
- <100 DAU after 3 months of launch → product-market fit isn't there
- <2% conversion to paid after free trial → monetization isn't viable
- Hallucination rate >5% in financial data → product is dangerous, stop and fix
- Regulatory notice received → immediate pause
- TinyFish API contributes <20% of data flow → accelerator fit isn't genuine

---

## 5. The Roadmap

### Phase 0: Validate Before Building (Week 1-2)
**Goal**: Test the riskiest assumptions — regulatory viability, user demand, and TinyFish API fit — without building the full product.

| Validation | Method | Success Criteria | Status |
|------------|--------|-----------------|--------|
| Regulatory viability | Consult securities lawyer (₹50K-1L). Present product concept, get written opinion on legality. | Lawyer confirms "data aggregator" framing is legally defensible | Pending |
| User demand | Create landing page + Telegram waitlist. Post in r/IndianStreetBets, trading communities, stock Telegram channels. Target: 500 signups in 2 weeks. | 500+ waitlist signups, 50+ direct messages asking "when does this launch?" | Pending |
| TinyFish API fit | Request TinyFish free API credits. Test scraping 10 Indian financial sites (MoneyControl, BSE, NSE filings, Screener.in, Economic Times). Measure reliability + speed. | >80% scrape success rate, <10s per page, usable structured data | Pending |
| Accelerator application | Apply to TinyFish accelerator early (Friday reviews). Submit initial demo concept. Get pre-flight feedback. | Accepted into pre-flight program or positive initial feedback | Pending |
| Willingness to pay | Survey 50 traders (friends, communities): "Would you pay ₹299-999/month for AI stock data summaries delivered to your Telegram?" | >30% say "yes" or "probably" | Pending |

### Phase 1: MVP (Week 3-6)
**Goal**: Prove that an AI-powered Telegram bot can deliver reliably accurate, source-cited stock data summaries that users find useful enough to return daily.

**Scope**: Minimum viable product — 7 core features for NSE/BSE Top 200 stocks

| Feature | Description | Complexity | Notes |
|---------|-------------|------------|-------|
| Bot onboarding | /start → welcome, tutorial, watchlist setup via inline keyboards | Simple | First impression matters — make it polished |
| Stock data lookup | `/data RELIANCE` → price, volume, day change, 52-wk range, key ratios | Simple | yfinance, cached 5-min TTL |
| AI stock data summary | `/summary RELIANCE` → RAG-based report: fundamentals + technicals + recent news + sentiment score | **Complex** | Core product. Claude Sonnet 4.5 + structured templates. TinyFish for news. Every output source-cited. |
| Morning market brief | Automated 7 AM daily: global cues, index levels, FII/DII flows, stocks in focus from watchlist | Medium | Cloud Scheduler + Claude summarization |
| News digest | `/news RELIANCE` → top 3-5 news items scraped via TinyFish from MoneyControl, ET, LiveMint | Medium | TinyFish as hero feature for accelerator demo. **Fallback**: RSS feeds or Google News API if TinyFish scraping proves unreliable in Phase 0 testing |
| Explain mode | Toggle beginner-friendly jargon explanations in all outputs | Simple | Prompt engineering — add/remove explanation layer |
| Compliance layer | Every response includes: source citations, "Not investment advice" footer, confidence indicator, audit logging | Medium | Non-negotiable. Built into response pipeline from Day 1 |

**Success Criteria**: 50-100 beta users during accelerator. >30% return within 7 days. <5% hallucination rate in audited outputs. TinyFish handles >40% of data flow.

### Phase 2: Core Product (Month 2-3)
**Goal**: Add personalization, deeper analysis, and validate willingness to pay.

| Feature | Description | Complexity | Notes |
|---------|-------------|------------|-------|
| Smart watchlist alerts | Proactive daily/weekly digest of watchlist — movers, news, earnings, unusual volume | Medium | Personalization flywheel begins |
| Price alert system | Set price thresholds, get notified with context (why it moved) | Medium | Redis Pub/Sub, rate-limited delivery |
| Earnings data autopilot | Pre-earnings: key metrics to watch. Post-earnings: actual vs estimates comparison | Medium | TinyFish scrapes BSE filing pages |
| Sentiment pulse | Aggregated sentiment from news + social (Twitter/X, Reddit) per stock | **Complex** | TinyFish scrapes forums, Claude scores sentiment |
| Peer comparison | "Compare TCS vs INFY vs WIPRO" → side-by-side data table | **Complex** | Multi-stock aggregation |
| Technical chart images | Candlestick charts with key indicators (RSI, MACD) sent as Telegram images | Medium | mplfinance renders, bot sends as photo |
| FII/DII flow tracker | Daily institutional flow data with trend context | Simple | BSE/NSE data, auto-formatted |
| User email collection | Collect emails during onboarding for platform independence | Simple | Critical for reducing Telegram dependency |
| WhatsApp Business API | Expand to WhatsApp for broader India reach (500M+ Indian users) | **Complex** | WhatsApp API approval process, template messages. India's WhatsApp dominance makes this a Phase 2 priority |

**Success Criteria**: 1,000+ active users. 40%+ weekly retention. Validated WTP via survey (>20% say they'd pay). 5+ unsolicited "I'd pay for this" messages. WhatsApp channel live.

### Phase 3: Growth & Monetization (Month 4-6)
**Goal**: Launch premium tier, establish revenue, deepen analysis features.

| Feature | Description | Complexity | Notes |
|---------|-------------|------------|-------|
| Premium subscription (Razorpay) | Free tier (3 summaries/day) → Premium ₹499/mo (unlimited + advanced features) | **Complex** | Razorpay for UPI, feature gating in MongoDB |
| Custom screening | "Find stocks with P/E < 20, revenue growth > 15%" → ranked results | **Complex** | Natural language → query translation |
| Portfolio composition breakdown | Input holdings → sector concentration, risk profile, diversification data | **Complex** | No suggestions/recommendations — data only |
| IPO data sheet | Upcoming IPO data: financials, peer data, GMP, subscription data | Medium | TinyFish scrapes IPO-specific sites |
| Weekly market data digest | Auto-generated weekly report: sector trends, macro data, notable events | Medium | Replaces "research note" framing |
| Multi-language (Hindi) | Hindi translations for all outputs | Medium | Expands Tier 2/3 city reach |

**Success Criteria**: 100+ paying users. ₹50K+ MRR. <5% monthly churn on premium. WhatsApp adds 2x user growth.

### Phase 4: Expansion (Month 6-12)
**Goal**: Scale to profitability, build moat, explore B2B.

| Feature | Description | Complexity | Notes |
|---------|-------------|------------|-------|
| US stock market coverage | Expand data sources to cover NYSE/NASDAQ | **Complex** | FMP API + TinyFish for SEC filings |
| Brokerage API integration | Connect Zerodha/Groww for real portfolio data | **Very Complex** | Zerodha Kite Connect API, OAuth |
| Voice summaries (ElevenLabs) | Audio market briefs via Telegram voice messages | Medium | Accelerator partner — cool demo feature |
| Web dashboard | Own the primary interface, reduce platform dependency | **Complex** | Vercel deployment, user accounts |
| Community channel | StockPulse community Telegram channel with curated data insights | Medium | Network effect moat |
| B2B API for fintechs | Sell data aggregation pipeline as API to other fintech startups | **Very Complex** | Productize the TinyFish + Claude pipeline |
| SEBI RIA registration | Long-term: register as investment advisor to unlock advisory features | **Very Complex** | Requires qualifications, 2-6 month process, ₹1-10L deposit |

---

## 6. Go-To-Market Signals

### Distribution Channels
1. **Telegram stock communities** — 25+ major Indian stock market channels; share the bot with channel admins
2. **Reddit r/IndianStreetBets** (800K+ members) — post demo, offer early access
3. **Twitter/X FinTwit India** — demo video with #StockPulse #AITrading #NSE hashtags
4. **YouTube finfluencer partnerships** — offer free premium to 5-10 Indian finance YouTubers for reviews
5. **Accelerator cohort** — other TinyFish cohort members are potential users + amplifiers
6. **Product Hunt / Hacker News** — launch for global visibility
7. **WhatsApp forwarding** — Telegram bots can be shared via link; viral potential in Indian trading groups

### Pricing Strategy
| Tier | Price | Features | Target Persona |
|------|-------|----------|---------------|
| **Free** | ₹0 | 3 stock summaries/day, morning brief, basic news digest | Vikram (learner), trial users |
| **Pro** | ₹499/mo (~$6) | Unlimited summaries, alerts, earnings data, sentiment, charts, peer comparison | Rahul (professional investor) |
| **Trader** | ₹999/mo (~$12) | Everything in Pro + custom screening, portfolio breakdown, priority support | Priya (active trader) |

**Benchmarks**: TipRanks $30-50/mo, Seeking Alpha $20-200/mo, Zerodha Streak free with brokerage. Our pricing is 5-10x cheaper than global tools, justified by India-first focus and lower cost structure.

### Launch Strategy (First 100 Users)
1. **Week 1**: Personal network — share with 20-30 friends who invest; ask each to invite 2 friends
2. **Week 2**: Reddit r/IndianStreetBets post with live demo GIF; offer early access to first 50 signups
3. **Week 3**: Twitter/X demo video (2-3 min); tag TinyFish, stock influencers
4. **Week 4**: Submit to 3-5 Telegram bot directories; post in 10 Indian stock trading Telegram groups
5. **Ongoing**: Every satisfied user = ask for referral. Add "Shared via StockPulse" footer to forwarded summaries

---

## 7. TinyFish Accelerator Strategy

### Application Plan
| Step | Action | Timeline |
|------|--------|----------|
| 1 | Request free API credits via TinyFish form | Immediately |
| 2 | Build working Telegram bot MVP with TinyFish integration | Week 1-3 (pre-accelerator + during apply phase) |
| 3 | Record 2-3 minute demo video showing: send ticker → bot scrapes web via TinyFish → returns AI summary | Week 3 |
| 4 | Post demo on X/Twitter with #TinyFish and finance hashtags | Week 3 |
| 5 | Submit application to accelerator@tinyfish.ai | Week 3 (Friday review cycle) |
| 6 | Engage in Pre-Flight benefits: Discord, mentorship, partner previews | Ongoing |

### Demo Video Script (2-3 Minutes)
1. **0:00-0:20** — Hook: "210 million Indians invest in stocks. Most rely on unreliable WhatsApp tips. We built something better."
2. **0:20-0:50** — Live demo: Open Telegram → send `/summary RELIANCE` → show the bot working in real-time
3. **0:50-1:20** — Behind the scenes: "Here's what just happened — TinyFish Web Agent scraped MoneyControl, BSE filings, and Economic Times. Claude AI synthesized the data. Delivered in 8 seconds."
4. **1:20-1:50** — Features montage: morning brief, news digest, explain mode, watchlist alerts
5. **1:50-2:20** — Market opportunity: "India's retail investor base grew 5x since 2020. No Telegram-native AI data tool exists for equities. Our SOM: $500K-$2M ARR Year 1."
6. **2:20-2:40** — TinyFish integration: "TinyFish powers 40%+ of our data pipeline — scraping the sites that don't have APIs. It's not a bolt-on — it's our data backbone."
7. **2:40-3:00** — CTA: "StockPulse. Financial data intelligence, delivered to your Telegram."

### Partner Stack Utilization Plan
| Partner | How We Use It | Demo Day Highlight |
|---------|--------------|-------------------|
| **TinyFish Web Agent** | 40-50% of data flow: news, filings, sentiment scraping | "Our core data collection engine" |
| **MongoDB Atlas** | User data, watchlists, analysis cache, time-series, audit logs | "Stores all user data and analysis history" |
| **Google Cloud** | Cloud Run (compute), Scheduler (daily briefs), Secret Manager | "Runs our entire backend on $2K credits" |
| **Vercel** | Landing page / waitlist site | "Our marketing front door" |
| **ElevenLabs** | Phase 4: Voice-narrated market briefs | "Future: audio market intelligence" |

---

## 8. Budget & Unit Economics

### MVP Phase (Monthly)
| Item | Cost |
|------|------|
| Google Cloud Run | $0 (covered by $2K accelerator credits) |
| MongoDB Atlas M0 | $0 (free tier, 512MB) |
| Redis (Upstash) | $0 (free tier, 10K commands/day) |
| Claude API (Sonnet 4.5) | ~$15-30 (500-1000 analyses/month) |
| TinyFish Web Agent | $0 (accelerator free access) |
| yfinance + FMP | $0 (free tiers) |
| Sentry | $0 (free tier) |
| Domain | ~$12 |
| **Monthly infra total** | **~$30-45** |

### Critical Non-Infra Costs (Do NOT Overlook)
| Item | Cost | When |
|------|------|------|
| Securities lawyer consultation | ₹50,000-1,00,000 ($600-1,200) | **BEFORE launch — non-negotiable** |
| SEBI RIA registration (if pursued) | ₹1-10,00,000 deposit + fees | Phase 4 (6-12 months) |
| Domain + branding | ~$50-100 | One-time |
| **Realistic Year 1 total** | **₹2-5 lakh ($2,500-6,000)** | Infra is cheap; legal is the real cost |

### Unit Economics Target (at 1,000 Users)
| Metric | Value |
|--------|-------|
| Free users | 850-900 |
| Premium users (10-15% conversion) | 100-150 |
| ARPU (premium) | ₹499-999/mo |
| Monthly revenue | ₹50K-1.5L ($600-1,800) |
| Monthly cost (infra + API) | ~₹8K-15K ($100-180) |
| Gross margin | ~85-90% |

---

## 9. Decision Summary

### Should You Build This?
**YES — but with guardrails.** The market timing is excellent (210M+ demat accounts, Telegram growing, no Telegram-native AI equity data tool exists). The technical build is feasible for a solo dev with AI assistants. The TinyFish accelerator provides funding, credits, and mentorship that de-risk the early stages.

**However**, this is a **PROCEED WITH CAUTION** verdict, not a slam dunk:
- The #1 existential risk is **regulatory** — SEBI actively prosecutes exactly this type of Telegram service. The product MUST be framed as a data aggregator, never as an analyst or advisor. Legal review is mandatory before launch.
- The #2 risk is **AI hallucination** — financial data demands near-100% accuracy, and LLMs are probabilistic. RAG architecture + fact-checking + structured outputs are non-negotiable.
- The moat is thin early — differentiation must be earned through India-specific data depth, personalization, and community, not just "AI + Telegram."

### Biggest Open Question
**Will SEBI consider an AI-powered financial data aggregator that summarizes stock data (without buy/sell recommendations) to be legal without RIA registration?**

This single question determines whether the product can operate in India. A securities lawyer must answer this before significant development investment. If the answer is "no" even for the data-aggregator framing, the product must pivot to international markets, pure portfolio tracking, or a B2B data pipeline tool.

### Recommended Next Steps (In Order)
1. **TODAY**: Request TinyFish API credits and join their Discord for Pre-Flight benefits
2. **THIS WEEK**: Book a consultation with a securities/fintech lawyer (₹50K-1L budget). Present the "financial data aggregator" concept and get a written opinion on legality
3. **THIS WEEK**: Test TinyFish Web Agent API on 10 Indian financial sites — validate scraping reliability
4. **WEEK 2**: Create a landing page + Telegram waitlist. Post in r/IndianStreetBets and 5 trading Telegram groups. Target: 500 signups
5. **WEEK 2-3**: Start building bot scaffolding — GCP setup, MongoDB, basic Telegram bot, onboarding flow
6. **WEEK 3-5**: Build MVP core — AI summary engine (RAG), TinyFish news integration, compliance layer, daily brief
7. **WEEK 5**: Record 2-3 minute demo video. Post on X. Submit to TinyFish accelerator
8. **WEEK 6-9**: Accelerator build phase — polish, beta users, iterate, Demo Day prep

---

*Generated by Roadmap Planning Agent Team — 2026-02-25*
*Agents: Idea Explorer, Market Researcher, Feasibility Analyst, Critical Analyst, Lead Orchestrator*
