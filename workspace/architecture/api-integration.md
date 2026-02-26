# API & Integration Architecture: StockPulse Telegram Bot

> Architect: API/Integration Architect
> Date: 2026-02-25
> Stack: Python 3.12 + FastAPI + python-telegram-bot v20+ + Claude API

---

## Table of Contents
1. [Telegram Bot Architecture](#1-telegram-bot-architecture)
2. [Internal API Design (FastAPI)](#2-internal-api-design-fastapi)
3. [External API Integration Specs](#3-external-api-integration-specs)
4. [Error Handling & Resilience](#4-error-handling--resilience)
5. [Rate Limiting Architecture](#5-rate-limiting-architecture)
6. [Webhook & Callback Design](#6-webhook--callback-design)
7. [API Versioning & Evolution](#7-api-versioning--evolution)

---

## 1. Telegram Bot Architecture

### 1.1 Webhook vs Long Polling

**Decision: Webhook (mandatory for Cloud Run)**

Cloud Run is a serverless platform that scales to zero — containers shut down when idle. Long polling requires a persistent connection, which means:
- Container must stay alive 24/7 (defeats Cloud Run's cost model)
- Cloud Run has a max request timeout (60 min) — long poll would break
- No way to receive updates when container is scaled to zero

Webhook mode: Telegram sends HTTP POST to our endpoint → Cloud Run spins up → processes → responds → scales down. Perfect match.

```
Telegram Servers ──POST /webhook──▶ Cloud Run (FastAPI) ──▶ Process ──▶ Reply
                                    (scales 0→N automatically)
```

### 1.2 Bot Initialization & Webhook Setup

```python
# bot/main.py
"""
StockPulse Telegram Bot — Entry point
Webhook-based architecture for Google Cloud Run
"""
import os
import logging
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request, Response
from telegram import Update, Bot
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
    ConversationHandler,
    MessageHandler,
    filters,
)

from bot.handlers import (
    start,
    data_cmd,
    summary_cmd,
    news_cmd,
    alert_cmd,
    watchlist_cmd,
    error_handler,
    onboarding_conversation,
)
from bot.callbacks import callback_router
from config import settings

logger = logging.getLogger(__name__)

# ── Telegram Application (singleton) ──────────────────────────
def create_telegram_app() -> Application:
    """Build the telegram Application with all handlers."""
    app = (
        Application.builder()
        .token(settings.TELEGRAM_BOT_TOKEN)
        .updater(None)  # No updater — we handle webhooks manually
        .build()
    )

    # Conversation handler for onboarding (multi-step)
    onboarding_handler = ConversationHandler(
        entry_points=[CommandHandler("start", start.start_command)],
        states={
            start.CHOOSING_EXPERIENCE: [
                CallbackQueryHandler(start.experience_chosen, pattern="^exp_")
            ],
            start.ADDING_WATCHLIST: [
                MessageHandler(filters.TEXT & ~filters.COMMAND, start.add_watchlist_stock),
                CallbackQueryHandler(start.skip_watchlist, pattern="^skip_watchlist$"),
            ],
            start.CONFIRM_SETUP: [
                CallbackQueryHandler(start.confirm_setup, pattern="^confirm_"),
            ],
        },
        fallbacks=[CommandHandler("cancel", start.cancel)],
        per_chat=True,
    )

    # Register handlers (order matters — first match wins)
    app.add_handler(onboarding_handler)
    app.add_handler(CommandHandler("data", data_cmd.handle))
    app.add_handler(CommandHandler("summary", summary_cmd.handle))
    app.add_handler(CommandHandler("news", news_cmd.handle))
    app.add_handler(CommandHandler("alert", alert_cmd.handle))
    app.add_handler(CommandHandler("watchlist", watchlist_cmd.handle))
    app.add_handler(CommandHandler("help", start.help_command))
    app.add_handler(CommandHandler("settings", start.settings_command))

    # Global callback query router (for inline keyboards)
    app.add_handler(CallbackQueryHandler(callback_router))

    # Error handler
    app.add_error_handler(error_handler.handle)

    return app


# ── FastAPI Lifespan (startup/shutdown) ───────────────────────
telegram_app: Application | None = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    """Initialize telegram app and set webhook on startup."""
    global telegram_app
    telegram_app = create_telegram_app()
    await telegram_app.initialize()
    await telegram_app.start()

    # Set webhook
    webhook_url = f"{settings.BASE_URL}/api/v1/webhook"
    await telegram_app.bot.set_webhook(
        url=webhook_url,
        secret_token=settings.WEBHOOK_SECRET,
        allowed_updates=["message", "callback_query"],
        drop_pending_updates=True,
    )
    logger.info(f"Webhook set: {webhook_url}")

    yield  # App is running

    # Cleanup
    await telegram_app.bot.delete_webhook()
    await telegram_app.stop()
    await telegram_app.shutdown()


# ── FastAPI App ───────────────────────────────────────────────
api = FastAPI(
    title="StockPulse Bot API",
    version="1.0.0",
    lifespan=lifespan,
)
```

### 1.3 Command Handlers

#### /start — Onboarding Flow

```python
# bot/handlers/start.py
"""
Onboarding conversation flow.
States: START → CHOOSING_EXPERIENCE → ADDING_WATCHLIST → CONFIRM_SETUP → END
"""
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ContextTypes, ConversationHandler

from services.user_service import UserService
from bot.templates import Messages

# Conversation states
CHOOSING_EXPERIENCE = 0
ADDING_WATCHLIST = 1
CONFIRM_SETUP = 2

user_service = UserService()

async def start_command(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    """Entry point — welcome message + experience level selection."""
    user = update.effective_user
    chat_id = update.effective_chat.id

    # Check if user already exists (returning user)
    existing = await user_service.get_user(chat_id)
    if existing:
        await update.message.reply_text(
            Messages.WELCOME_BACK.format(name=user.first_name),
            parse_mode="MarkdownV2",
        )
        return ConversationHandler.END

    # New user — start onboarding
    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton("🌱 Beginner", callback_data="exp_beginner")],
        [InlineKeyboardButton("📊 Intermediate", callback_data="exp_intermediate")],
        [InlineKeyboardButton("🚀 Advanced", callback_data="exp_advanced")],
    ])

    await update.message.reply_text(
        Messages.WELCOME_NEW.format(name=user.first_name),
        reply_markup=keyboard,
        parse_mode="MarkdownV2",
    )
    return CHOOSING_EXPERIENCE


async def experience_chosen(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    """User selected experience level — ask for watchlist stocks."""
    query = update.callback_query
    await query.answer()

    level = query.data.replace("exp_", "")  # beginner/intermediate/advanced
    context.user_data["experience_level"] = level
    context.user_data["watchlist"] = []

    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton("Skip for now ▶️", callback_data="skip_watchlist")],
    ])

    await query.edit_message_text(
        Messages.ASK_WATCHLIST.format(level=level),
        reply_markup=keyboard,
        parse_mode="MarkdownV2",
    )
    return ADDING_WATCHLIST


async def add_watchlist_stock(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    """User typed a stock ticker — validate and add to watchlist."""
    ticker = update.message.text.strip().upper()

    # Validate ticker exists (quick yfinance check)
    from services.stock_service import StockService
    stock_svc = StockService()
    is_valid = await stock_svc.validate_ticker(ticker)

    if not is_valid:
        await update.message.reply_text(
            f"❌ `{ticker}` not found\\. Try again or tap *Skip*\\.",
            parse_mode="MarkdownV2",
        )
        return ADDING_WATCHLIST

    watchlist = context.user_data.setdefault("watchlist", [])
    if ticker not in watchlist:
        watchlist.append(ticker)

    if len(watchlist) >= 10:
        return await _show_confirmation(update, context)

    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton(
            f"Done ({len(watchlist)} stocks) ✅",
            callback_data="skip_watchlist",
        )],
    ])
    await update.message.reply_text(
        f"✅ Added *{ticker}*\\. Send another or tap Done\\.\n"
        f"Watchlist: {', '.join(watchlist)}",
        reply_markup=keyboard,
        parse_mode="MarkdownV2",
    )
    return ADDING_WATCHLIST


async def skip_watchlist(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    """Skip watchlist or finalize — show confirmation."""
    query = update.callback_query
    await query.answer()
    return await _show_confirmation(query, context)


async def _show_confirmation(source, context: ContextTypes.DEFAULT_TYPE) -> int:
    """Show setup summary and confirm."""
    level = context.user_data.get("experience_level", "beginner")
    watchlist = context.user_data.get("watchlist", [])
    wl_text = ", ".join(watchlist) if watchlist else "None yet"

    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton("✅ Looks good!", callback_data="confirm_yes")],
        [InlineKeyboardButton("🔄 Start over", callback_data="confirm_restart")],
    ])

    text = Messages.CONFIRM_SETUP.format(level=level, watchlist=wl_text)

    if hasattr(source, "edit_message_text"):
        await source.edit_message_text(text, reply_markup=keyboard, parse_mode="MarkdownV2")
    else:
        await source.reply_text(text, reply_markup=keyboard, parse_mode="MarkdownV2")

    return CONFIRM_SETUP


async def confirm_setup(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    """Save user profile to DB and complete onboarding."""
    query = update.callback_query
    await query.answer()

    if query.data == "confirm_restart":
        return await start_command(update, context)

    chat_id = update.effective_chat.id
    user = update.effective_user

    await user_service.create_user(
        chat_id=chat_id,
        username=user.username,
        first_name=user.first_name,
        experience_level=context.user_data.get("experience_level", "beginner"),
        watchlist=context.user_data.get("watchlist", []),
    )

    await query.edit_message_text(
        Messages.ONBOARDING_COMPLETE,
        parse_mode="MarkdownV2",
    )
    return ConversationHandler.END


async def cancel(update: Update, context: ContextTypes.DEFAULT_TYPE) -> int:
    """Cancel onboarding."""
    await update.message.reply_text("Setup cancelled\\. Send /start anytime\\!")
    return ConversationHandler.END
```

#### /data {ticker} — Stock Data Lookup

```python
# bot/handlers/data_cmd.py
"""
/data RELIANCE — Quick stock data lookup
Returns: price, volume, day change, 52-week range, key ratios
"""
from telegram import Update
from telegram.ext import ContextTypes

from services.stock_service import StockService
from services.user_service import UserService
from bot.templates import format_stock_data
from bot.middleware import rate_limit, track_usage

stock_service = StockService()
user_service = UserService()


@rate_limit(max_calls=30, period=60)  # 30 lookups/min per user
@track_usage(command="data")
async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /data TICKER command."""
    chat_id = update.effective_chat.id

    # Parse ticker from command args
    if not context.args:
        await update.message.reply_text(
            "Usage: `/data RELIANCE`\nOr `/data TCS\\.NS`",
            parse_mode="MarkdownV2",
        )
        return

    ticker = context.args[0].upper()

    # Send "typing" action while fetching
    await update.effective_chat.send_action("typing")

    try:
        data = await stock_service.get_stock_data(ticker)
    except Exception:
        await update.message.reply_text(
            f"❌ Could not fetch data for `{ticker}`\\. Check the ticker and try again\\.",
            parse_mode="MarkdownV2",
        )
        return

    # Check if user has explain mode on
    user = await user_service.get_user(chat_id)
    explain_mode = user.get("explain_mode", False) if user else False

    message = format_stock_data(data, explain_mode=explain_mode)
    await update.message.reply_text(message, parse_mode="MarkdownV2")

    # Update recent stocks for this user
    await user_service.add_recent_stock(chat_id, ticker)
```

#### /summary {ticker} — AI Stock Summary

```python
# bot/handlers/summary_cmd.py
"""
/summary RELIANCE — AI-powered stock data summary (core product feature)
RAG pipeline: fetch data → build context → Claude analysis → compliance filter → deliver
"""
import asyncio
from telegram import Update
from telegram.ext import ContextTypes

from services.stock_service import StockService
from services.analysis_service import AnalysisService
from services.compliance_service import ComplianceFilter
from services.user_service import UserService
from services.cache_service import CacheService
from bot.templates import format_ai_summary
from bot.middleware import rate_limit, track_usage

stock_service = StockService()
analysis_service = AnalysisService()
compliance_filter = ComplianceFilter()
user_service = UserService()
cache_service = CacheService()


@rate_limit(max_calls=10, period=3600)  # 10 summaries/hour (free), configurable
@track_usage(command="summary")
async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /summary TICKER — full AI analysis."""
    chat_id = update.effective_chat.id

    if not context.args:
        await update.message.reply_text(
            "Usage: `/summary RELIANCE`",
            parse_mode="MarkdownV2",
        )
        return

    ticker = context.args[0].upper()

    # Check cache first (same stock + same day = cached)
    cached = await cache_service.get_summary(ticker)
    if cached:
        await update.message.reply_text(
            format_ai_summary(cached, from_cache=True),
            parse_mode="MarkdownV2",
        )
        return

    # Send placeholder — analysis takes 5-15 seconds
    placeholder = await update.message.reply_text(
        f"🔍 Analyzing *{ticker}*\\.\\.\\. gathering data from multiple sources\\.",
        parse_mode="MarkdownV2",
    )

    try:
        # Phase 1: Gather data in parallel
        stock_data, news_data, fundamentals = await asyncio.gather(
            stock_service.get_stock_data(ticker),
            stock_service.get_news(ticker),
            stock_service.get_fundamentals(ticker),
            return_exceptions=True,
        )

        # Build context for LLM (RAG pattern — never let LLM hallucinate data)
        rag_context = analysis_service.build_rag_context(
            ticker=ticker,
            stock_data=stock_data if not isinstance(stock_data, Exception) else None,
            news_data=news_data if not isinstance(news_data, Exception) else None,
            fundamentals=fundamentals if not isinstance(fundamentals, Exception) else None,
        )

        # Phase 2: Claude analysis
        user = await user_service.get_user(chat_id)
        explain_mode = user.get("explain_mode", False) if user else False

        analysis = await analysis_service.generate_summary(
            ticker=ticker,
            context=rag_context,
            explain_mode=explain_mode,
        )

        # Phase 3: Compliance filter (MANDATORY — screens for advisory language)
        filtered = await compliance_filter.filter_output(analysis)

        # Cache the result
        await cache_service.set_summary(ticker, filtered, ttl=300)  # 5 min TTL

        # Edit placeholder with final result
        await placeholder.edit_text(
            format_ai_summary(filtered),
            parse_mode="MarkdownV2",
        )

    except Exception as e:
        await placeholder.edit_text(
            f"❌ Analysis failed for `{ticker}`\\. Please try again\\.",
            parse_mode="MarkdownV2",
        )
        raise  # Let error handler log it
```

#### /news {ticker} — News Digest

```python
# bot/handlers/news_cmd.py
"""
/news RELIANCE — Top news items scraped via TinyFish
"""
from telegram import Update
from telegram.ext import ContextTypes

from services.news_service import NewsService
from bot.templates import format_news_digest
from bot.middleware import rate_limit, track_usage

news_service = NewsService()


@rate_limit(max_calls=20, period=3600)
@track_usage(command="news")
async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /news TICKER."""
    if not context.args:
        await update.message.reply_text(
            "Usage: `/news RELIANCE`",
            parse_mode="MarkdownV2",
        )
        return

    ticker = context.args[0].upper()
    await update.effective_chat.send_action("typing")

    try:
        articles = await news_service.get_news_digest(ticker, limit=5)
        message = format_news_digest(ticker, articles)
        await update.message.reply_text(message, parse_mode="MarkdownV2")
    except Exception:
        await update.message.reply_text(
            f"❌ Could not fetch news for `{ticker}`\\.",
            parse_mode="MarkdownV2",
        )
        raise
```

#### /alert {ticker} {price} — Price Alerts

```python
# bot/handlers/alert_cmd.py
"""
/alert RELIANCE 2500 — Set price alert
/alert list — View active alerts
/alert clear — Remove all alerts
"""
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ContextTypes

from services.alert_service import AlertService
from bot.templates import format_alert_confirmation, format_alert_list
from bot.middleware import rate_limit, track_usage

alert_service = AlertService()

MAX_ALERTS_FREE = 5
MAX_ALERTS_PREMIUM = 50


@rate_limit(max_calls=20, period=3600)
@track_usage(command="alert")
async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /alert commands."""
    chat_id = update.effective_chat.id
    args = context.args or []

    # /alert list
    if len(args) == 1 and args[0].lower() == "list":
        alerts = await alert_service.get_user_alerts(chat_id)
        await update.message.reply_text(
            format_alert_list(alerts),
            parse_mode="MarkdownV2",
        )
        return

    # /alert clear
    if len(args) == 1 and args[0].lower() == "clear":
        count = await alert_service.clear_user_alerts(chat_id)
        await update.message.reply_text(f"🗑 Cleared {count} alert(s)\\.")
        return

    # /alert TICKER PRICE — show direction picker
    if len(args) >= 2:
        ticker = args[0].upper()
        try:
            price = float(args[1])
        except ValueError:
            await update.message.reply_text(
                "Usage: `/alert RELIANCE 2500`",
                parse_mode="MarkdownV2",
            )
            return

        keyboard = InlineKeyboardMarkup([
            [
                InlineKeyboardButton(
                    "📈 Above", callback_data=f"alert_above_{ticker}_{price}"
                ),
                InlineKeyboardButton(
                    "📉 Below", callback_data=f"alert_below_{ticker}_{price}"
                ),
            ],
            [
                InlineKeyboardButton(
                    "📊 % Change (±5%)", callback_data=f"alert_pct_{ticker}_{price}_5"
                ),
            ],
        ])

        await update.message.reply_text(
            f"Set alert for *{ticker}* at ₹{price:,.2f}\\.\nChoose alert type:",
            reply_markup=keyboard,
            parse_mode="MarkdownV2",
        )
        return

    # No args — show usage
    await update.message.reply_text(
        "📢 *Price Alerts*\n\n"
        "`/alert RELIANCE 2500` — Set alert\n"
        "`/alert list` — View alerts\n"
        "`/alert clear` — Remove all",
        parse_mode="MarkdownV2",
    )
```

#### /watchlist — Watchlist Management

```python
# bot/handlers/watchlist_cmd.py
"""
/watchlist — View watchlist
/watchlist add TCS — Add stock
/watchlist remove TCS — Remove stock
"""
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ContextTypes

from services.user_service import UserService
from services.stock_service import StockService
from bot.templates import format_watchlist
from bot.middleware import rate_limit, track_usage

user_service = UserService()
stock_service = StockService()


@rate_limit(max_calls=30, period=60)
@track_usage(command="watchlist")
async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Handle /watchlist commands."""
    chat_id = update.effective_chat.id
    args = context.args or []

    # /watchlist add TICKER
    if len(args) >= 2 and args[0].lower() == "add":
        ticker = args[1].upper()
        is_valid = await stock_service.validate_ticker(ticker)
        if not is_valid:
            await update.message.reply_text(f"❌ `{ticker}` not found\\.")
            return
        await user_service.add_to_watchlist(chat_id, ticker)
        await update.message.reply_text(f"✅ Added *{ticker}* to watchlist\\.", parse_mode="MarkdownV2")
        return

    # /watchlist remove TICKER
    if len(args) >= 2 and args[0].lower() == "remove":
        ticker = args[1].upper()
        await user_service.remove_from_watchlist(chat_id, ticker)
        await update.message.reply_text(f"🗑 Removed *{ticker}* from watchlist\\.", parse_mode="MarkdownV2")
        return

    # /watchlist — show current watchlist with inline buttons
    user = await user_service.get_user(chat_id)
    watchlist = user.get("watchlist", []) if user else []

    if not watchlist:
        await update.message.reply_text(
            "Your watchlist is empty\\.\nUse `/watchlist add RELIANCE` to add stocks\\.",
            parse_mode="MarkdownV2",
        )
        return

    # Fetch quick prices for all watchlist stocks
    await update.effective_chat.send_action("typing")
    prices = await stock_service.get_batch_prices(watchlist)
    message = format_watchlist(watchlist, prices)

    # Add management buttons
    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton(f"📊 {t}", callback_data=f"quick_data_{t}") for t in watchlist[:3]],
        [InlineKeyboardButton(f"📊 {t}", callback_data=f"quick_data_{t}") for t in watchlist[3:6]],
    ])

    await update.message.reply_text(message, reply_markup=keyboard, parse_mode="MarkdownV2")
```

#### Global Error Handler

```python
# bot/handlers/error_handler.py
"""
Global error handler — catches all unhandled exceptions.
Logs to Sentry + Cloud Logging. Sends user-friendly message.
"""
import logging
import traceback

from telegram import Update
from telegram.ext import ContextTypes
from telegram.error import (
    BadRequest,
    Forbidden,
    NetworkError,
    RetryAfter,
    TimedOut,
)

logger = logging.getLogger(__name__)


async def handle(update: Update | None, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Global error handler for the telegram bot."""
    error = context.error

    # Rate limited by Telegram — respect RetryAfter
    if isinstance(error, RetryAfter):
        logger.warning(f"Rate limited by Telegram. Retry after {error.retry_after}s")
        if update and update.effective_chat:
            await update.effective_chat.send_message(
                "⏳ Too many requests\\. Please wait a moment\\.",
                parse_mode="MarkdownV2",
            )
        return

    # User blocked the bot
    if isinstance(error, Forbidden):
        logger.info(f"User blocked bot: {update.effective_chat.id if update else 'unknown'}")
        return

    # Network issues — transient
    if isinstance(error, (NetworkError, TimedOut)):
        logger.warning(f"Network error: {error}")
        return

    # Bad request — likely malformed message
    if isinstance(error, BadRequest):
        logger.error(f"BadRequest: {error.message}")
        if update and update.effective_chat:
            await update.effective_chat.send_message(
                "❌ Something went wrong with that request\\.",
                parse_mode="MarkdownV2",
            )
        return

    # Unknown error — log full traceback
    tb = traceback.format_exception(type(error), error, error.__traceback__)
    logger.error(f"Unhandled exception:\n{''.join(tb)}")

    # Notify user
    if update and update.effective_chat:
        await update.effective_chat.send_message(
            "❌ An unexpected error occurred\\. Our team has been notified\\.\n"
            "Please try again in a moment\\.",
            parse_mode="MarkdownV2",
        )
```

### 1.4 Inline Keyboard Designs

```python
# bot/keyboards.py
"""
Reusable inline keyboard builders for StockPulse.
"""
from telegram import InlineKeyboardButton, InlineKeyboardMarkup


def stock_search_keyboard(results: list[dict], recent: list[str]) -> InlineKeyboardMarkup:
    """Stock selection keyboard with search results + recent stocks."""
    buttons = []

    # Search results
    for stock in results[:5]:
        buttons.append([InlineKeyboardButton(
            f"{stock['ticker']} — {stock['name']}",
            callback_data=f"select_stock_{stock['ticker']}",
        )])

    # Recent stocks (if any)
    if recent:
        buttons.append([InlineKeyboardButton("── Recent ──", callback_data="noop")])
        row = []
        for ticker in recent[:4]:
            row.append(InlineKeyboardButton(ticker, callback_data=f"select_stock_{ticker}"))
        buttons.append(row)

    return InlineKeyboardMarkup(buttons)


def alert_config_keyboard(ticker: str) -> InlineKeyboardMarkup:
    """Alert type selection keyboard."""
    return InlineKeyboardMarkup([
        [
            InlineKeyboardButton("📈 Price Above", callback_data=f"atype_above_{ticker}"),
            InlineKeyboardButton("📉 Price Below", callback_data=f"atype_below_{ticker}"),
        ],
        [
            InlineKeyboardButton("📊 % Change ±3%", callback_data=f"atype_pct_{ticker}_3"),
            InlineKeyboardButton("📊 % Change ±5%", callback_data=f"atype_pct_{ticker}_5"),
        ],
        [InlineKeyboardButton("❌ Cancel", callback_data="alert_cancel")],
    ])


def watchlist_management_keyboard(watchlist: list[str]) -> InlineKeyboardMarkup:
    """Watchlist management with remove buttons."""
    buttons = []
    for ticker in watchlist:
        buttons.append([
            InlineKeyboardButton(f"📊 {ticker}", callback_data=f"quick_data_{ticker}"),
            InlineKeyboardButton(f"🗑 Remove", callback_data=f"wl_remove_{ticker}"),
        ])
    buttons.append([InlineKeyboardButton("➕ Add Stock", callback_data="wl_add_prompt")])
    return InlineKeyboardMarkup(buttons)


def settings_keyboard(user_settings: dict) -> InlineKeyboardMarkup:
    """User settings keyboard."""
    explain = "✅" if user_settings.get("explain_mode") else "❌"
    morning = "✅" if user_settings.get("morning_brief") else "❌"
    alerts = "✅" if user_settings.get("alerts_enabled") else "❌"

    return InlineKeyboardMarkup([
        [InlineKeyboardButton(
            f"🎓 Explain Mode: {explain}",
            callback_data="toggle_explain",
        )],
        [InlineKeyboardButton(
            f"🌅 Morning Brief: {morning}",
            callback_data="toggle_morning",
        )],
        [InlineKeyboardButton(
            f"🔔 Alerts: {alerts}",
            callback_data="toggle_alerts",
        )],
    ])
```

### 1.5 Callback Query Router

```python
# bot/callbacks.py
"""
Central callback query router — dispatches inline keyboard presses.
"""
from telegram import Update
from telegram.ext import ContextTypes

from services.stock_service import StockService
from services.alert_service import AlertService
from services.user_service import UserService
from bot.templates import format_stock_data


async def callback_router(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Route callback queries by prefix."""
    query = update.callback_query
    data = query.data

    if data == "noop":
        await query.answer()
        return

    # Stock selection
    if data.startswith("select_stock_"):
        ticker = data.replace("select_stock_", "")
        await query.answer(f"Loading {ticker}...")
        svc = StockService()
        stock = await svc.get_stock_data(ticker)
        await query.edit_message_text(
            format_stock_data(stock),
            parse_mode="MarkdownV2",
        )

    # Quick data from watchlist
    elif data.startswith("quick_data_"):
        ticker = data.replace("quick_data_", "")
        await query.answer(f"Fetching {ticker}...")
        svc = StockService()
        stock = await svc.get_stock_data(ticker)
        await query.message.reply_text(
            format_stock_data(stock),
            parse_mode="MarkdownV2",
        )

    # Alert type chosen
    elif data.startswith("alert_above_") or data.startswith("alert_below_"):
        parts = data.split("_")  # alert_above_TICKER_PRICE
        direction = parts[1]
        ticker = parts[2]
        price = float(parts[3])
        chat_id = update.effective_chat.id

        svc = AlertService()
        await svc.create_alert(chat_id, ticker, price, direction)
        await query.answer("Alert set!")
        await query.edit_message_text(
            f"✅ Alert set: *{ticker}* {direction} ₹{price:,.2f}",
            parse_mode="MarkdownV2",
        )

    # Settings toggles
    elif data.startswith("toggle_"):
        setting = data.replace("toggle_", "")
        chat_id = update.effective_chat.id
        svc = UserService()
        new_val = await svc.toggle_setting(chat_id, setting)
        status = "enabled" if new_val else "disabled"
        await query.answer(f"{setting} {status}")
        # Refresh settings keyboard
        user = await svc.get_user(chat_id)
        from bot.keyboards import settings_keyboard
        await query.edit_message_reply_markup(
            reply_markup=settings_keyboard(user.get("settings", {}))
        )

    # Watchlist remove
    elif data.startswith("wl_remove_"):
        ticker = data.replace("wl_remove_", "")
        chat_id = update.effective_chat.id
        svc = UserService()
        await svc.remove_from_watchlist(chat_id, ticker)
        await query.answer(f"Removed {ticker}")

    else:
        await query.answer("Unknown action")
```

### 1.6 Message Templates (Markdown V2)

```python
# bot/templates.py
"""
Telegram MarkdownV2 message templates.
All user-facing messages are defined here for consistency.
"""
import re
from datetime import datetime


def _escape_md(text: str) -> str:
    """Escape special MarkdownV2 characters."""
    special = r"_*[]()~`>#+-=|{}.!"
    return re.sub(f"([{re.escape(special)}])", r"\\\1", str(text))


def _fmt_number(n: float, prefix: str = "") -> str:
    """Format number with commas and sign."""
    sign = "\\+" if n > 0 else ""
    return f"{prefix}{sign}{n:,.2f}"


def _fmt_change(change: float, change_pct: float) -> str:
    """Format price change with emoji."""
    emoji = "🟢" if change >= 0 else "🔴"
    sign = "\\+" if change >= 0 else ""
    return f"{emoji} {sign}{_escape_md(f'{change:,.2f}')} \\({sign}{_escape_md(f'{change_pct:.2f}')}%\\)"


class Messages:
    WELCOME_NEW = (
        "👋 Welcome to *StockPulse*, {name}\\!\n\n"
        "I deliver AI\\-powered stock data summaries right to your chat\\.\n\n"
        "First, tell me about your investing experience:"
    )

    WELCOME_BACK = (
        "Welcome back, {name}\\! 👋\n\n"
        "Use /data, /summary, /news, or /watchlist to get started\\."
    )

    ASK_WATCHLIST = (
        "Great\\! You're set as *{level}*\\. 👍\n\n"
        "Now let's build your watchlist\\.\n"
        "Send me stock tickers one at a time \\(e\\.g\\. `RELIANCE`, `TCS`\\)\\.\n"
        "You can add up to 10 stocks\\."
    )

    CONFIRM_SETUP = (
        "📋 *Your Setup*\n\n"
        "Experience: *{level}*\n"
        "Watchlist: {watchlist}\n\n"
        "Look good?"
    )

    ONBOARDING_COMPLETE = (
        "🎉 *You're all set\\!*\n\n"
        "Here's what I can do:\n\n"
        "📊 `/data TICKER` — Quick price & ratios\n"
        "🤖 `/summary TICKER` — AI data summary\n"
        "📰 `/news TICKER` — Latest news digest\n"
        "🔔 `/alert TICKER PRICE` — Price alerts\n"
        "⭐ `/watchlist` — Manage watchlist\n"
        "⚙️ `/settings` — Preferences\n\n"
        "_All data is for informational purposes only\\. Not investment advice\\._"
    )


def format_stock_data(data: dict, explain_mode: bool = False) -> str:
    """Format stock data response."""
    t = data
    ticker = _escape_md(t.get("ticker", ""))
    name = _escape_md(t.get("name", ""))
    price = t.get("price", 0)
    change = t.get("change", 0)
    change_pct = t.get("change_pct", 0)
    volume = t.get("volume", 0)
    high_52 = t.get("week_52_high", 0)
    low_52 = t.get("week_52_low", 0)
    pe = t.get("pe_ratio", "N/A")
    market_cap = t.get("market_cap", 0)

    # Format market cap
    if isinstance(market_cap, (int, float)) and market_cap > 0:
        if market_cap >= 1e12:
            mc_str = f"₹{market_cap/1e12:.2f}T"
        elif market_cap >= 1e9:
            mc_str = f"₹{market_cap/1e9:.2f}B"
        else:
            mc_str = f"₹{market_cap/1e7:.0f}Cr"
    else:
        mc_str = "N/A"

    msg = (
        f"📊 *{ticker}* — {name}\n"
        f"{'─' * 25}\n\n"
        f"💰 Price: *₹{_escape_md(f'{price:,.2f}')}*\n"
        f"📈 Change: {_fmt_change(change, change_pct)}\n"
        f"📦 Volume: {_escape_md(f'{volume:,.0f}')}\n"
        f"📅 52W Range: ₹{_escape_md(f'{low_52:,.2f}')} — ₹{_escape_md(f'{high_52:,.2f}')}\n"
        f"📐 P/E: {_escape_md(str(pe))}\n"
        f"🏢 Market Cap: {_escape_md(mc_str)}\n"
    )

    if explain_mode:
        msg += (
            f"\n💡 _P/E \\(Price\\-to\\-Earnings\\): How much investors pay per ₹1 of earnings\\. "
            f"Lower P/E may mean undervalued, higher may mean growth expected\\._"
        )

    msg += f"\n\n_Updated: {_escape_md(datetime.now().strftime('%H:%M IST'))} • Not investment advice_"
    return msg


def format_ai_summary(analysis: dict, from_cache: bool = False) -> str:
    """Format AI-generated stock summary."""
    ticker = _escape_md(analysis.get("ticker", ""))
    summary = _escape_md(analysis.get("summary", ""))
    sources = analysis.get("sources", [])
    confidence = analysis.get("confidence", "medium")

    conf_emoji = {"high": "🟢", "medium": "🟡", "low": "🔴"}.get(confidence, "🟡")
    cache_tag = " \\(cached\\)" if from_cache else ""

    source_lines = "\n".join(
        f"  • {_escape_md(s)}" for s in sources[:5]
    )

    return (
        f"🤖 *AI Data Summary — {ticker}*{cache_tag}\n"
        f"{'─' * 25}\n\n"
        f"{summary}\n\n"
        f"{conf_emoji} Data confidence: *{_escape_md(confidence)}*\n\n"
        f"📎 *Sources:*\n{source_lines}\n\n"
        f"_This is an automated data summary, not investment advice\\. "
        f"Always verify with official sources\\._"
    )


def format_news_digest(ticker: str, articles: list[dict]) -> str:
    """Format news digest response."""
    ticker_esc = _escape_md(ticker)

    if not articles:
        return f"📰 No recent news found for *{ticker_esc}*\\."

    lines = [f"📰 *News Digest — {ticker_esc}*\n{'─' * 25}\n"]
    for i, article in enumerate(articles, 1):
        title = _escape_md(article.get("title", ""))
        source = _escape_md(article.get("source", ""))
        time_ago = _escape_md(article.get("time_ago", ""))
        url = article.get("url", "")
        lines.append(
            f"*{i}\\.* {title}\n"
            f"   _{source} • {time_ago}_\n"
            f"   [Read more]({url})\n"
        )

    lines.append(f"\n_Sources scraped via web agent • Not investment advice_")
    return "\n".join(lines)


def format_alert_list(alerts: list[dict]) -> str:
    """Format user's active alerts."""
    if not alerts:
        return "🔔 No active alerts\\.\nUse `/alert TICKER PRICE` to set one\\."

    lines = ["🔔 *Your Active Alerts*\n"]
    for a in alerts:
        ticker = _escape_md(a["ticker"])
        price = _escape_md(f'{a["target_price"]:,.2f}')
        direction = a["direction"]
        emoji = "📈" if direction == "above" else "📉"
        lines.append(f"  {emoji} *{ticker}* {direction} ₹{price}")

    return "\n".join(lines)


def format_watchlist(watchlist: list[str], prices: dict) -> str:
    """Format watchlist with current prices."""
    lines = ["⭐ *Your Watchlist*\n"]
    for ticker in watchlist:
        p = prices.get(ticker, {})
        price = p.get("price", 0)
        change_pct = p.get("change_pct", 0)
        emoji = "🟢" if change_pct >= 0 else "🔴"
        sign = "\\+" if change_pct >= 0 else ""
        lines.append(
            f"  {emoji} *{_escape_md(ticker)}*: "
            f"₹{_escape_md(f'{price:,.2f}')} "
            f"\\({sign}{_escape_md(f'{change_pct:.2f}')}%\\)"
        )
    lines.append(f"\n_Tap a ticker for details_")
    return "\n".join(lines)
```

### 1.7 Telegram Rate Limit Handling

```python
# bot/rate_limiter.py
"""
Telegram-specific rate limit handler.
Telegram limits: 1 msg/sec per chat, 30 msg/sec global.
"""
import asyncio
import time
from collections import defaultdict


class TelegramRateLimiter:
    """Token bucket rate limiter for Telegram message sending."""

    def __init__(self):
        # Per-chat: 1 message per second
        self._chat_last_send: dict[int, float] = defaultdict(float)
        # Global: 30 messages per second
        self._global_tokens = 30.0
        self._global_last_refill = time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self, chat_id: int) -> None:
        """Wait until we can send a message to this chat."""
        async with self._lock:
            now = time.monotonic()

            # Refill global tokens
            elapsed = now - self._global_last_refill
            self._global_tokens = min(30.0, self._global_tokens + elapsed * 30.0)
            self._global_last_refill = now

            # Check global limit
            if self._global_tokens < 1:
                wait = (1 - self._global_tokens) / 30.0
                await asyncio.sleep(wait)
                self._global_tokens = 1.0

            # Check per-chat limit (1 msg/sec)
            chat_elapsed = now - self._chat_last_send[chat_id]
            if chat_elapsed < 1.0:
                await asyncio.sleep(1.0 - chat_elapsed)

            # Consume tokens
            self._global_tokens -= 1
            self._chat_last_send[chat_id] = time.monotonic()

    async def send_message(self, bot, chat_id: int, **kwargs):
        """Rate-limited message send."""
        await self.acquire(chat_id)
        return await bot.send_message(chat_id=chat_id, **kwargs)

    async def broadcast(self, bot, chat_ids: list[int], text: str, **kwargs):
        """Send message to multiple chats with rate limiting."""
        results = []
        for chat_id in chat_ids:
            try:
                await self.acquire(chat_id)
                result = await bot.send_message(chat_id=chat_id, text=text, **kwargs)
                results.append(("ok", chat_id, result))
            except Exception as e:
                results.append(("error", chat_id, e))
        return results


# Singleton
telegram_limiter = TelegramRateLimiter()
```

---

## 2. Internal API Design (FastAPI)

### 2.1 FastAPI App Setup

```python
# api/app.py
"""
FastAPI application — internal API + Telegram webhook endpoint.
"""
import time
import logging
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request, Response
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse

from api.routes import webhook, stocks, analysis, alerts, admin
from api.middleware import LoggingMiddleware, RateLimitMiddleware
from bot.main import create_telegram_app, telegram_app
from config import settings

logger = logging.getLogger(__name__)


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Startup: init telegram bot, DB connections, caches."""
    # Initialize services
    from services.database import init_db, close_db
    from services.cache_service import init_redis, close_redis

    await init_db()
    await init_redis()

    # Initialize telegram bot
    global telegram_app
    tg_app = create_telegram_app()
    await tg_app.initialize()
    await tg_app.start()

    webhook_url = f"{settings.BASE_URL}/api/v1/webhook"
    await tg_app.bot.set_webhook(
        url=webhook_url,
        secret_token=settings.WEBHOOK_SECRET,
        allowed_updates=["message", "callback_query"],
    )
    app.state.telegram_app = tg_app
    logger.info("StockPulse API started")

    yield

    await tg_app.bot.delete_webhook()
    await tg_app.stop()
    await tg_app.shutdown()
    await close_redis()
    await close_db()


def create_app() -> FastAPI:
    app = FastAPI(
        title="StockPulse API",
        version="1.0.0",
        docs_url="/docs" if settings.DEBUG else None,
        lifespan=lifespan,
    )

    # ── Middleware Stack ──
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["https://stockpulse.in"] if not settings.DEBUG else ["*"],
        allow_methods=["POST", "GET"],
        allow_headers=["*"],
    )
    app.add_middleware(LoggingMiddleware)
    app.add_middleware(RateLimitMiddleware)

    # ── Routes ──
    app.include_router(webhook.router, prefix="/api/v1", tags=["webhook"])
    app.include_router(stocks.router, prefix="/api/v1/stocks", tags=["stocks"])
    app.include_router(analysis.router, prefix="/api/v1/analysis", tags=["analysis"])
    app.include_router(alerts.router, prefix="/api/v1/alerts", tags=["alerts"])
    app.include_router(admin.router, prefix="/api/v1/admin", tags=["admin"])

    # ── Global exception handler ──
    @app.exception_handler(Exception)
    async def global_exception_handler(request: Request, exc: Exception):
        logger.error(f"Unhandled: {exc}", exc_info=True)
        return JSONResponse(
            status_code=500,
            content={"error": "Internal server error", "detail": str(exc) if settings.DEBUG else None},
        )

    return app


app = create_app()
```

### 2.2 Route Definitions

#### Health Check & Webhook

```python
# api/routes/webhook.py
"""
Telegram webhook endpoint + health check.
"""
import logging
from fastapi import APIRouter, Request, Response, HTTPException

from telegram import Update
from config import settings

router = APIRouter()
logger = logging.getLogger(__name__)


@router.get("/health")
async def health_check():
    """Health check for Cloud Run / load balancer."""
    return {
        "status": "healthy",
        "service": "stockpulse-bot",
        "version": "1.0.0",
    }


@router.post("/webhook")
async def telegram_webhook(request: Request) -> Response:
    """Receive Telegram webhook updates."""
    # Verify webhook secret
    secret = request.headers.get("X-Telegram-Bot-Api-Secret-Token")
    if secret != settings.WEBHOOK_SECRET:
        raise HTTPException(status_code=403, detail="Invalid secret")

    # Parse update
    data = await request.json()
    telegram_app = request.app.state.telegram_app

    update = Update.de_json(data, telegram_app.bot)
    await telegram_app.process_update(update)

    return Response(status_code=200)
```

#### Stock Data Endpoint (Internal)

```python
# api/routes/stocks.py
"""
Internal stock data endpoints — used by bot handlers and future web dashboard.
"""
from fastapi import APIRouter, Query, HTTPException
from pydantic import BaseModel, Field

from services.stock_service import StockService

router = APIRouter()
stock_service = StockService()


class StockDataResponse(BaseModel):
    ticker: str
    name: str
    price: float
    change: float
    change_pct: float
    volume: int
    week_52_high: float
    week_52_low: float
    pe_ratio: float | None = None
    market_cap: float | None = None
    day_high: float | None = None
    day_low: float | None = None
    source: str = "yfinance"
    cached: bool = False


class BatchPriceItem(BaseModel):
    ticker: str
    price: float
    change_pct: float


class BatchPriceResponse(BaseModel):
    stocks: list[BatchPriceItem]


@router.get("/{ticker}", response_model=StockDataResponse)
async def get_stock_data(ticker: str):
    """Get stock data for a single ticker."""
    ticker = ticker.upper()
    try:
        data = await stock_service.get_stock_data(ticker)
        return StockDataResponse(**data)
    except ValueError as e:
        raise HTTPException(status_code=404, detail=str(e))


@router.get("/batch/prices", response_model=BatchPriceResponse)
async def get_batch_prices(tickers: str = Query(..., description="Comma-separated tickers")):
    """Get prices for multiple tickers."""
    ticker_list = [t.strip().upper() for t in tickers.split(",")][:20]
    prices = await stock_service.get_batch_prices(ticker_list)
    items = [
        BatchPriceItem(ticker=t, price=p.get("price", 0), change_pct=p.get("change_pct", 0))
        for t, p in prices.items()
    ]
    return BatchPriceResponse(stocks=items)
```

#### Analysis Endpoint (Internal)

```python
# api/routes/analysis.py
"""
Internal analysis endpoints — trigger AI summaries.
"""
from fastapi import APIRouter, HTTPException, BackgroundTasks
from pydantic import BaseModel

from services.analysis_service import AnalysisService
from services.compliance_service import ComplianceFilter

router = APIRouter()
analysis_service = AnalysisService()
compliance_filter = ComplianceFilter()


class AnalysisRequest(BaseModel):
    ticker: str
    explain_mode: bool = False
    force_refresh: bool = False


class AnalysisResponse(BaseModel):
    ticker: str
    summary: str
    confidence: str
    sources: list[str]
    data_points: dict
    compliance_passed: bool
    cached: bool = False


@router.post("/summary", response_model=AnalysisResponse)
async def generate_summary(req: AnalysisRequest):
    """Generate AI stock summary. Used internally by bot and future web app."""
    try:
        result = await analysis_service.full_pipeline(
            ticker=req.ticker.upper(),
            explain_mode=req.explain_mode,
            force_refresh=req.force_refresh,
        )
        filtered = await compliance_filter.filter_output(result)
        return AnalysisResponse(**filtered, compliance_passed=True)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

#### Alert Management Endpoints

```python
# api/routes/alerts.py
"""
Alert CRUD endpoints.
"""
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel

from services.alert_service import AlertService

router = APIRouter()
alert_service = AlertService()


class CreateAlertRequest(BaseModel):
    chat_id: int
    ticker: str
    target_price: float
    direction: str  # "above" | "below" | "pct"
    pct_threshold: float | None = None


class AlertResponse(BaseModel):
    id: str
    chat_id: int
    ticker: str
    target_price: float
    direction: str
    active: bool
    created_at: str


@router.post("/", response_model=AlertResponse)
async def create_alert(req: CreateAlertRequest):
    """Create a new price alert."""
    alert = await alert_service.create_alert(
        chat_id=req.chat_id,
        ticker=req.ticker.upper(),
        target_price=req.target_price,
        direction=req.direction,
        pct_threshold=req.pct_threshold,
    )
    return AlertResponse(**alert)


@router.get("/{chat_id}", response_model=list[AlertResponse])
async def list_alerts(chat_id: int):
    """List all alerts for a user."""
    alerts = await alert_service.get_user_alerts(chat_id)
    return [AlertResponse(**a) for a in alerts]


@router.delete("/{chat_id}/{alert_id}")
async def delete_alert(chat_id: int, alert_id: str):
    """Delete a specific alert."""
    deleted = await alert_service.delete_alert(chat_id, alert_id)
    if not deleted:
        raise HTTPException(status_code=404, detail="Alert not found")
    return {"status": "deleted"}
```

#### Admin / Monitoring Endpoints

```python
# api/routes/admin.py
"""
Admin and monitoring endpoints — protected by API key.
"""
from fastapi import APIRouter, Depends, HTTPException, Header

from services.database import get_db
from services.cache_service import get_redis
from config import settings

router = APIRouter()


async def verify_admin_key(x_admin_key: str = Header(...)):
    """Simple API key auth for admin endpoints."""
    if x_admin_key != settings.ADMIN_API_KEY:
        raise HTTPException(status_code=403, detail="Invalid admin key")


@router.get("/stats", dependencies=[Depends(verify_admin_key)])
async def get_stats():
    """System statistics dashboard."""
    db = get_db()
    redis = get_redis()

    user_count = await db.users.count_documents({})
    alert_count = await db.alerts.count_documents({"active": True})
    analyses_today = await db.audit_log.count_documents({
        "type": "analysis",
        "date": {"$gte": "today"},  # simplified
    })

    # Redis cache stats
    cache_info = await redis.info("stats")

    return {
        "users": user_count,
        "active_alerts": alert_count,
        "analyses_today": analyses_today,
        "cache_hit_rate": cache_info.get("keyspace_hits", 0),
        "cache_misses": cache_info.get("keyspace_misses", 0),
    }


@router.get("/health/deep", dependencies=[Depends(verify_admin_key)])
async def deep_health_check():
    """Deep health check — tests all external dependencies."""
    checks = {}

    # MongoDB
    try:
        db = get_db()
        await db.command("ping")
        checks["mongodb"] = "healthy"
    except Exception as e:
        checks["mongodb"] = f"unhealthy: {e}"

    # Redis
    try:
        redis = get_redis()
        await redis.ping()
        checks["redis"] = "healthy"
    except Exception as e:
        checks["redis"] = f"unhealthy: {e}"

    # yfinance (quick test)
    try:
        import yfinance as yf
        t = yf.Ticker("RELIANCE.NS")
        _ = t.info.get("regularMarketPrice")
        checks["yfinance"] = "healthy"
    except Exception as e:
        checks["yfinance"] = f"unhealthy: {e}"

    all_healthy = all(v == "healthy" for v in checks.values())
    return {"status": "healthy" if all_healthy else "degraded", "checks": checks}
```

### 2.3 Middleware Stack

```python
# api/middleware.py
"""
FastAPI middleware: logging, rate limiting, request tracking.
"""
import time
import logging
import uuid

from fastapi import Request, Response
from starlette.middleware.base import BaseHTTPMiddleware

logger = logging.getLogger(__name__)


class LoggingMiddleware(BaseHTTPMiddleware):
    """Log every request with timing and request ID."""

    async def dispatch(self, request: Request, call_next):
        request_id = str(uuid.uuid4())[:8]
        request.state.request_id = request_id
        start = time.monotonic()

        response = await call_next(request)

        duration_ms = (time.monotonic() - start) * 1000
        logger.info(
            f"[{request_id}] {request.method} {request.url.path} "
            f"→ {response.status_code} ({duration_ms:.1f}ms)"
        )
        response.headers["X-Request-ID"] = request_id
        return response


class RateLimitMiddleware(BaseHTTPMiddleware):
    """
    Global API rate limiting via Redis token bucket.
    Applied to non-webhook routes. Webhook has its own Telegram-native limits.
    """

    async def dispatch(self, request: Request, call_next):
        # Skip rate limiting for webhook (Telegram handles its own)
        if request.url.path.endswith("/webhook"):
            return await call_next(request)

        # Skip health checks
        if "health" in request.url.path:
            return await call_next(request)

        # Rate limit by IP for internal API
        from services.cache_service import get_redis
        redis = get_redis()
        if redis:
            client_ip = request.client.host
            key = f"ratelimit:api:{client_ip}"
            count = await redis.incr(key)
            if count == 1:
                await redis.expire(key, 60)  # 60-second window
            if count > 100:  # 100 req/min per IP
                return Response(
                    content='{"error": "Rate limit exceeded"}',
                    status_code=429,
                    media_type="application/json",
                )

        return await call_next(request)
```

### 2.4 Dependency Injection Pattern

```python
# api/dependencies.py
"""
FastAPI dependency injection for services.
"""
from functools import lru_cache

from services.stock_service import StockService
from services.analysis_service import AnalysisService
from services.alert_service import AlertService
from services.user_service import UserService
from services.news_service import NewsService
from services.compliance_service import ComplianceFilter


@lru_cache()
def get_stock_service() -> StockService:
    return StockService()

@lru_cache()
def get_analysis_service() -> AnalysisService:
    return AnalysisService()

@lru_cache()
def get_alert_service() -> AlertService:
    return AlertService()

@lru_cache()
def get_user_service() -> UserService:
    return UserService()

@lru_cache()
def get_news_service() -> NewsService:
    return NewsService()

@lru_cache()
def get_compliance_filter() -> ComplianceFilter:
    return ComplianceFilter()


---

## 3. External API Integration Specs

### 3.1 yfinance Integration

```python
# services/stock_service.py
"""
Stock data service — yfinance wrapper with caching and fallback.
Handles Indian stocks (NSE/BSE) and global equities.
"""
import asyncio
import logging
from datetime import datetime, timedelta
from functools import partial

import yfinance as yf

from services.cache_service import CacheService

logger = logging.getLogger(__name__)
cache = CacheService()

# NSE/BSE suffix mapping
INDIAN_SUFFIXES = {
    "NSE": ".NS",
    "BSE": ".BO",
}


class StockService:
    """Wrapper around yfinance with caching, validation, and error handling."""

    # Popular Indian tickers that don't need suffix
    KNOWN_TICKERS = {
        "RELIANCE", "TCS", "INFY", "HDFCBANK", "ICICIBANK", "BHARTIARTL",
        "SBIN", "ITC", "KOTAKBANK", "LT", "AXISBANK", "WIPRO", "BAJFINANCE",
        "MARUTI", "TITAN", "SUNPHARMA", "NESTLEIND", "ULTRACEMCO",
        "HCLTECH", "TATAMOTORS", "TATASTEEL", "ONGC", "NTPC", "POWERGRID",
        "ADANIENT", "ADANIPORTS", "COALINDIA", "HINDALCO", "JSWSTEEL",
    }

    def _normalize_ticker(self, ticker: str) -> str:
        """Add .NS suffix for Indian stocks if missing."""
        ticker = ticker.upper().strip()
        if "." in ticker:
            return ticker  # Already has suffix (e.g., TCS.NS, AAPL)
        if ticker in self.KNOWN_TICKERS:
            return f"{ticker}.NS"
        return ticker  # Let yfinance figure it out

    async def validate_ticker(self, ticker: str) -> bool:
        """Check if a ticker exists and returns data."""
        try:
            data = await self.get_stock_data(ticker)
            return data.get("price", 0) > 0
        except Exception:
            return False

    async def get_stock_data(self, ticker: str) -> dict:
        """
        Get current stock data. Returns price, change, volume, ratios.
        Uses cache (5-min TTL during market hours, 60-min outside).
        """
        normalized = self._normalize_ticker(ticker)
        cache_key = f"stock:{normalized}"

        # Check cache
        cached = await cache.get(cache_key)
        if cached:
            cached["cached"] = True
            return cached

        # Fetch from yfinance (run in thread — yfinance is synchronous)
        loop = asyncio.get_event_loop()
        try:
            info = await loop.run_in_executor(
                None, partial(self._fetch_yfinance_info, normalized)
            )
        except Exception as e:
            logger.error(f"yfinance failed for {normalized}: {e}")
            # Fallback: try with .BO suffix for BSE
            if normalized.endswith(".NS"):
                bse_ticker = normalized.replace(".NS", ".BO")
                try:
                    info = await loop.run_in_executor(
                        None, partial(self._fetch_yfinance_info, bse_ticker)
                    )
                except Exception:
                    raise ValueError(f"Could not fetch data for {ticker}")
            else:
                raise ValueError(f"Could not fetch data for {ticker}")

        result = {
            "ticker": ticker.upper(),
            "name": info.get("longName") or info.get("shortName", ticker),
            "price": info.get("regularMarketPrice", 0) or info.get("currentPrice", 0),
            "change": info.get("regularMarketChange", 0),
            "change_pct": info.get("regularMarketChangePercent", 0),
            "volume": info.get("regularMarketVolume", 0),
            "week_52_high": info.get("fiftyTwoWeekHigh", 0),
            "week_52_low": info.get("fiftyTwoWeekLow", 0),
            "pe_ratio": info.get("trailingPE"),
            "market_cap": info.get("marketCap", 0),
            "day_high": info.get("dayHigh", 0),
            "day_low": info.get("dayLow", 0),
            "open": info.get("regularMarketOpen", 0),
            "prev_close": info.get("regularMarketPreviousClose", 0),
            "dividend_yield": info.get("dividendYield"),
            "pb_ratio": info.get("priceToBook"),
            "source": "yfinance",
            "cached": False,
            "fetched_at": datetime.utcnow().isoformat(),
        }

        # Cache: 5 min during market hours (9:15-15:30 IST), 60 min outside
        ttl = 300 if self._is_market_hours() else 3600
        await cache.set(cache_key, result, ttl=ttl)

        return result

    def _fetch_yfinance_info(self, ticker: str) -> dict:
        """Synchronous yfinance fetch (runs in thread pool)."""
        t = yf.Ticker(ticker)
        info = t.info
        if not info or info.get("regularMarketPrice") is None:
            # Try fast_info as fallback
            fi = t.fast_info
            return {
                "regularMarketPrice": getattr(fi, "last_price", 0),
                "regularMarketVolume": getattr(fi, "last_volume", 0),
                "marketCap": getattr(fi, "market_cap", 0),
                "fiftyTwoWeekHigh": getattr(fi, "year_high", 0),
                "fiftyTwoWeekLow": getattr(fi, "year_low", 0),
                "longName": ticker,
            }
        return info

    async def get_fundamentals(self, ticker: str) -> dict:
        """Get detailed fundamentals — P/E, P/B, revenue, margins, etc."""
        normalized = self._normalize_ticker(ticker)
        cache_key = f"fundamentals:{normalized}"

        cached = await cache.get(cache_key)
        if cached:
            return cached

        loop = asyncio.get_event_loop()
        info = await loop.run_in_executor(
            None, partial(self._fetch_yfinance_info, normalized)
        )

        result = {
            "ticker": ticker.upper(),
            "pe_ratio": info.get("trailingPE"),
            "forward_pe": info.get("forwardPE"),
            "pb_ratio": info.get("priceToBook"),
            "ps_ratio": info.get("priceToSalesTrailing12Months"),
            "dividend_yield": info.get("dividendYield"),
            "roe": info.get("returnOnEquity"),
            "roa": info.get("returnOnAssets"),
            "profit_margin": info.get("profitMargins"),
            "operating_margin": info.get("operatingMargins"),
            "revenue": info.get("totalRevenue"),
            "revenue_growth": info.get("revenueGrowth"),
            "earnings_growth": info.get("earningsGrowth"),
            "debt_to_equity": info.get("debtToEquity"),
            "current_ratio": info.get("currentRatio"),
            "free_cash_flow": info.get("freeCashflow"),
            "sector": info.get("sector"),
            "industry": info.get("industry"),
            "source": "yfinance",
        }

        await cache.set(cache_key, result, ttl=86400)  # 24h for fundamentals
        return result

    async def get_history(self, ticker: str, period: str = "1mo") -> list[dict]:
        """Get price history for charting."""
        normalized = self._normalize_ticker(ticker)
        loop = asyncio.get_event_loop()

        def _fetch():
            t = yf.Ticker(normalized)
            df = t.history(period=period)
            return df.reset_index().to_dict("records")

        return await loop.run_in_executor(None, _fetch)

    async def get_news(self, ticker: str) -> list[dict]:
        """Get news from yfinance (basic — TinyFish is primary news source)."""
        normalized = self._normalize_ticker(ticker)
        loop = asyncio.get_event_loop()

        def _fetch():
            t = yf.Ticker(normalized)
            return t.news or []

        raw = await loop.run_in_executor(None, _fetch)
        return [
            {
                "title": item.get("title", ""),
                "source": item.get("publisher", ""),
                "url": item.get("link", ""),
                "time_ago": "recent",
            }
            for item in raw[:5]
        ]

    async def get_batch_prices(self, tickers: list[str]) -> dict:
        """Fetch prices for multiple tickers efficiently."""
        results = {}
        tasks = [self.get_stock_data(t) for t in tickers]
        outcomes = await asyncio.gather(*tasks, return_exceptions=True)
        for ticker, outcome in zip(tickers, outcomes):
            if isinstance(outcome, Exception):
                results[ticker] = {"price": 0, "change_pct": 0, "error": str(outcome)}
            else:
                results[ticker] = outcome
        return results

    def _is_market_hours(self) -> bool:
        """Check if Indian market is open (9:15 AM - 3:30 PM IST, weekdays)."""
        from zoneinfo import ZoneInfo
        now = datetime.now(ZoneInfo("Asia/Kolkata"))
        if now.weekday() >= 5:  # Saturday/Sunday
            return False
        market_open = now.replace(hour=9, minute=15, second=0)
        market_close = now.replace(hour=15, minute=30, second=0)
        return market_open <= now <= market_close
```

### 3.2 Financial Modeling Prep (FMP) Integration

```python
# services/fmp_service.py
"""
Financial Modeling Prep API wrapper.
Free tier: 250 requests/day. Used for deep fundamentals when yfinance lacks data.
"""
import logging
from datetime import datetime

import httpx

from services.cache_service import CacheService
from config import settings

logger = logging.getLogger(__name__)
cache = CacheService()

FMP_BASE = "https://financialmodelingprep.com/api/v3"


class FMPService:
    """FMP API client with quota management and retry logic."""

    def __init__(self):
        self._daily_count = 0
        self._count_date = datetime.utcnow().date()
        self._client = httpx.AsyncClient(timeout=15.0)

    async def _request(self, endpoint: str, params: dict = None) -> dict | list:
        """Make authenticated FMP request with quota tracking."""
        # Reset daily counter
        today = datetime.utcnow().date()
        if today != self._count_date:
            self._daily_count = 0
            self._count_date = today

        # Quota check (250/day free tier)
        if self._daily_count >= 240:  # Leave 10 buffer
            logger.warning("FMP daily quota nearly exhausted")
            raise QuotaExhaustedError("FMP daily limit reached")

        params = params or {}
        params["apikey"] = settings.FMP_API_KEY

        url = f"{FMP_BASE}/{endpoint}"

        # Retry with backoff
        for attempt in range(3):
            try:
                resp = await self._client.get(url, params=params)
                self._daily_count += 1

                if resp.status_code == 429:
                    wait = 2 ** attempt
                    logger.warning(f"FMP rate limited, waiting {wait}s")
                    import asyncio
                    await asyncio.sleep(wait)
                    continue

                resp.raise_for_status()
                return resp.json()

            except httpx.TimeoutException:
                logger.warning(f"FMP timeout (attempt {attempt + 1}/3)")
                if attempt == 2:
                    raise
            except httpx.HTTPStatusError as e:
                logger.error(f"FMP HTTP error: {e.response.status_code}")
                raise

    async def get_company_profile(self, ticker: str) -> dict:
        """Company profile: description, sector, CEO, employees, etc."""
        cache_key = f"fmp:profile:{ticker}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        data = await self._request(f"profile/{ticker}")
        result = data[0] if data else {}
        await cache.set(cache_key, result, ttl=86400)  # 24h cache
        return result

    async def get_income_statement(self, ticker: str, limit: int = 4) -> list[dict]:
        """Quarterly income statements."""
        cache_key = f"fmp:income:{ticker}:{limit}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        data = await self._request(
            f"income-statement/{ticker}",
            params={"period": "quarter", "limit": limit},
        )
        await cache.set(cache_key, data, ttl=86400)
        return data

    async def get_balance_sheet(self, ticker: str, limit: int = 4) -> list[dict]:
        """Quarterly balance sheets."""
        data = await self._request(
            f"balance-sheet-statement/{ticker}",
            params={"period": "quarter", "limit": limit},
        )
        return data

    async def get_key_ratios(self, ticker: str) -> list[dict]:
        """Key financial ratios: ROE, ROA, D/E, current ratio, etc."""
        cache_key = f"fmp:ratios:{ticker}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        data = await self._request(f"ratios/{ticker}", params={"limit": 4})
        await cache.set(cache_key, data, ttl=86400)
        return data

    async def get_quote(self, ticker: str) -> dict:
        """Real-time quote (backup for yfinance)."""
        data = await self._request(f"quote/{ticker}")
        return data[0] if data else {}

    @property
    def remaining_quota(self) -> int:
        return max(0, 250 - self._daily_count)


class QuotaExhaustedError(Exception):
    pass
```

### 3.3 TinyFish Web Agent API Integration

```python
# services/tinyfish_service.py
"""
TinyFish Web Agent API client.
REST API with SSE streaming for real-time scraping results.
Used for: news, BSE filings, social sentiment, MoneyControl data.
"""
import json
import logging
import asyncio
from datetime import datetime

import httpx

from services.cache_service import CacheService
from config import settings

logger = logging.getLogger(__name__)
cache = CacheService()

TINYFISH_BASE = settings.TINYFISH_API_URL  # e.g., "https://api.tinyfish.ai/v1"


class TinyFishClient:
    """
    TinyFish Web Agent API client.
    Sends natural language scraping goals, receives structured results via SSE.
    """

    def __init__(self):
        self._client = httpx.AsyncClient(
            timeout=httpx.Timeout(connect=10.0, read=60.0, write=10.0, pool=10.0),
            headers={
                "Authorization": f"Bearer {settings.TINYFISH_API_KEY}",
                "Content-Type": "application/json",
            },
        )

    async def _execute_task(self, goal: str, url: str = None, timeout: int = 45) -> dict:
        """
        Execute a TinyFish web agent task.
        Returns structured result or raises on failure.
        """
        payload = {
            "goal": goal,
            "timeout": timeout,
        }
        if url:
            payload["start_url"] = url

        try:
            # Start the task
            resp = await self._client.post(
                f"{TINYFISH_BASE}/agent/task",
                json=payload,
            )
            resp.raise_for_status()
            task_data = resp.json()
            task_id = task_data["task_id"]

            # Stream results via SSE
            result = await self._stream_result(task_id, timeout=timeout + 15)
            return result

        except httpx.TimeoutException:
            logger.error(f"TinyFish timeout for goal: {goal[:80]}")
            raise TinyFishError(f"Scraping timed out: {goal[:50]}")
        except httpx.HTTPStatusError as e:
            logger.error(f"TinyFish HTTP {e.response.status_code}: {e.response.text[:200]}")
            raise TinyFishError(f"TinyFish API error: {e.response.status_code}")

    async def _stream_result(self, task_id: str, timeout: int = 60) -> dict:
        """Stream SSE events from TinyFish until task completes."""
        url = f"{TINYFISH_BASE}/agent/task/{task_id}/stream"
        final_result = {}

        async with self._client.stream("GET", url, timeout=timeout) as stream:
            async for line in stream.aiter_lines():
                if not line.startswith("data: "):
                    continue
                data = json.loads(line[6:])

                if data.get("status") == "completed":
                    final_result = data.get("result", {})
                    break
                elif data.get("status") == "failed":
                    raise TinyFishError(f"Task failed: {data.get('error', 'unknown')}")
                # status == "running" — continue streaming

        return final_result

    async def scrape_moneycontrol(self, ticker: str) -> dict:
        """
        Scrape MoneyControl for stock data: price, financials, news.
        Returns structured stock page data.
        """
        cache_key = f"tinyfish:mc:{ticker}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        goal = (
            f"Go to MoneyControl.com and search for the stock '{ticker}'. "
            f"Extract: current price, day change, key financial ratios (P/E, P/B, ROE), "
            f"latest 3 news headlines with dates, and analyst consensus if available. "
            f"Return as structured JSON."
        )

        result = await self._execute_task(
            goal=goal,
            url="https://www.moneycontrol.com",
            timeout=30,
        )
        await cache.set(cache_key, result, ttl=600)  # 10-min cache
        return result

    async def scrape_bse_filings(self, ticker: str) -> list[dict]:
        """
        Scrape BSE for recent corporate filings (quarterly results, announcements).
        """
        cache_key = f"tinyfish:bse:{ticker}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        goal = (
            f"Go to BSE India (bseindia.com) and search for '{ticker}'. "
            f"Find the latest 5 corporate filings/announcements. "
            f"For each, extract: date, type (quarterly results, board meeting, etc.), "
            f"and a brief description. Return as JSON array."
        )

        result = await self._execute_task(
            goal=goal,
            url="https://www.bseindia.com",
            timeout=30,
        )

        filings = result.get("filings", []) if isinstance(result, dict) else []
        await cache.set(cache_key, filings, ttl=3600)  # 1h cache
        return filings

    async def scrape_news(
        self,
        ticker: str,
        sources: list[str] = None,
    ) -> list[dict]:
        """
        Scrape financial news from multiple Indian sources.
        Default sources: Economic Times, LiveMint, MoneyControl.
        """
        if sources is None:
            sources = ["Economic Times", "LiveMint", "MoneyControl"]

        cache_key = f"tinyfish:news:{ticker}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        source_str = ", ".join(sources)
        goal = (
            f"Search for recent news about the Indian stock '{ticker}' from these sources: "
            f"{source_str}. Find the top 5 most recent articles. "
            f"For each article extract: title, source name, publication date, "
            f"URL, and a 1-sentence summary. Return as JSON array."
        )

        result = await self._execute_task(goal=goal, timeout=40)
        articles = result.get("articles", []) if isinstance(result, dict) else []

        # Normalize results
        cleaned = []
        for a in articles[:5]:
            cleaned.append({
                "title": a.get("title", ""),
                "source": a.get("source", "Unknown"),
                "url": a.get("url", ""),
                "summary": a.get("summary", ""),
                "published": a.get("date", a.get("published", "")),
                "time_ago": self._time_ago(a.get("date", "")),
            })

        await cache.set(cache_key, cleaned, ttl=900)  # 15-min cache
        return cleaned

    async def scrape_social_sentiment(self, ticker: str) -> dict:
        """
        Scrape social media sentiment from Reddit, StockTwits, Twitter/X.
        Returns aggregated sentiment score and sample posts.
        """
        cache_key = f"tinyfish:sentiment:{ticker}"
        cached = await cache.get(cache_key)
        if cached:
            return cached

        goal = (
            f"Search for recent social media discussions about the Indian stock '{ticker}'. "
            f"Check Reddit (r/IndianStreetBets, r/IndianStockMarket), Twitter/X, and "
            f"TradingView. Summarize the overall sentiment (bullish/bearish/neutral), "
            f"mention count, and extract 3-5 notable comments. Return as JSON."
        )

        result = await self._execute_task(goal=goal, timeout=45)
        await cache.set(cache_key, result, ttl=1800)  # 30-min cache
        return result

    def _time_ago(self, date_str: str) -> str:
        """Convert date string to 'X hours ago' format."""
        try:
            dt = datetime.fromisoformat(date_str.replace("Z", "+00:00"))
            diff = datetime.utcnow() - dt.replace(tzinfo=None)
            if diff.days > 0:
                return f"{diff.days}d ago"
            hours = diff.seconds // 3600
            if hours > 0:
                return f"{hours}h ago"
            return f"{diff.seconds // 60}m ago"
        except Exception:
            return "recent"

    async def close(self):
        await self._client.aclose()


class TinyFishError(Exception):
    pass
```

### 3.4 Claude API Integration

```python
# services/claude_service.py
"""
Anthropic Claude API wrapper for StockPulse.
Handles: structured analysis output, streaming, token counting, cost tracking, retries.
"""
import json
import logging
import asyncio
import time
from datetime import datetime

import anthropic

from services.cache_service import CacheService
from config import settings

logger = logging.getLogger(__name__)
cache = CacheService()

# Cost tracking (Sonnet 4.5 pricing)
COST_PER_1K_INPUT = 0.003   # $3 per 1M input
COST_PER_1K_OUTPUT = 0.015  # $15 per 1M output


class ClaudeService:
    """Anthropic Claude API client with structured output and cost tracking."""

    def __init__(self):
        self._client = anthropic.AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self._total_input_tokens = 0
        self._total_output_tokens = 0
        self._total_cost = 0.0
        self._request_count = 0

    async def analyze_stock(
        self,
        ticker: str,
        context: str,
        explain_mode: bool = False,
    ) -> dict:
        """
        Generate structured stock analysis using Claude.
        RAG pattern: all data is injected via context — LLM never generates data from memory.
        Returns structured dict with summary, confidence, sources.
        """
        system_prompt = self._build_system_prompt(explain_mode)
        user_prompt = self._build_analysis_prompt(ticker, context)

        result = await self._call_with_retry(
            system=system_prompt,
            messages=[{"role": "user", "content": user_prompt}],
            max_tokens=1500,
        )

        # Parse structured output
        return self._parse_analysis_response(result, ticker)

    async def summarize_news(self, ticker: str, articles: list[dict]) -> str:
        """Summarize news articles into a concise digest."""
        articles_text = "\n".join(
            f"- {a['title']} ({a['source']}, {a.get('published', 'recent')}): {a.get('summary', '')}"
            for a in articles
        )

        result = await self._call_with_retry(
            system="You are a financial news summarizer. Summarize concisely. Never give investment advice.",
            messages=[{
                "role": "user",
                "content": (
                    f"Summarize these news articles about {ticker} into a brief digest "
                    f"(3-5 bullet points, max 200 words total):\n\n{articles_text}"
                ),
            }],
            max_tokens=500,
        )

        return result["content"]

    async def _call_with_retry(
        self,
        system: str,
        messages: list[dict],
        max_tokens: int = 1500,
        max_retries: int = 3,
    ) -> dict:
        """Call Claude API with exponential backoff retry."""
        for attempt in range(max_retries):
            try:
                start = time.monotonic()
                response = await self._client.messages.create(
                    model=settings.CLAUDE_MODEL,  # "claude-sonnet-4-5-20250929"
                    max_tokens=max_tokens,
                    system=system,
                    messages=messages,
                )
                elapsed = time.monotonic() - start

                # Track usage
                self._track_usage(response.usage, elapsed)

                return {
                    "content": response.content[0].text,
                    "input_tokens": response.usage.input_tokens,
                    "output_tokens": response.usage.output_tokens,
                    "model": response.model,
                    "stop_reason": response.stop_reason,
                }

            except anthropic.RateLimitError:
                wait = (2 ** attempt) + (asyncio.get_event_loop().time() % 1)  # jitter
                logger.warning(f"Claude rate limited, waiting {wait:.1f}s (attempt {attempt + 1})")
                await asyncio.sleep(wait)

            except anthropic.APIError as e:
                if attempt == max_retries - 1:
                    raise
                logger.error(f"Claude API error: {e}, retrying...")
                await asyncio.sleep(2 ** attempt)

        raise Exception("Claude API failed after all retries")

    async def stream_analysis(
        self,
        ticker: str,
        context: str,
        on_chunk: callable,
    ) -> dict:
        """Stream Claude response for real-time Telegram updates."""
        system_prompt = self._build_system_prompt(False)
        user_prompt = self._build_analysis_prompt(ticker, context)

        full_text = ""
        async with self._client.messages.stream(
            model=settings.CLAUDE_MODEL,
            max_tokens=1500,
            system=system_prompt,
            messages=[{"role": "user", "content": user_prompt}],
        ) as stream:
            async for text in stream.text_stream:
                full_text += text
                await on_chunk(text)

        final = await stream.get_final_message()
        self._track_usage(final.usage, 0)
        return {"content": full_text}

    def _build_system_prompt(self, explain_mode: bool) -> str:
        """System prompt enforcing data-only output (no advisory language)."""
        base = (
            "You are StockPulse, a financial data summarizer. You aggregate and present "
            "stock market data from multiple verified sources.\n\n"
            "CRITICAL RULES:\n"
            "1. NEVER recommend buying, selling, or holding any stock\n"
            "2. NEVER use words: 'recommend', 'should', 'must', 'target price', 'buy', 'sell', 'hold'\n"
            "3. NEVER predict future prices or movements\n"
            "4. ONLY present factual data from the provided context\n"
            "5. ALWAYS cite the source for every data point\n"
            "6. If data is missing or uncertain, explicitly state that\n"
            "7. End every response with: 'This is a data summary, not investment advice.'\n\n"
            "Output format: structured summary with sections for Price Action, Fundamentals, "
            "News Summary, and Data Confidence level (high/medium/low)."
        )
        if explain_mode:
            base += (
                "\n\nEXPLAIN MODE ON: The user is a beginner. After each financial term, "
                "add a brief plain-English explanation in parentheses."
            )
        return base

    def _build_analysis_prompt(self, ticker: str, context: str) -> str:
        """Build user prompt with all RAG data injected."""
        return (
            f"Summarize the following verified data for {ticker}. "
            f"Use ONLY the data provided below — do NOT add any information from memory.\n\n"
            f"--- BEGIN VERIFIED DATA ---\n{context}\n--- END VERIFIED DATA ---\n\n"
            f"Provide a structured summary covering: Price Action, Key Fundamentals, "
            f"Recent News, and overall Data Confidence score."
        )

    def _parse_analysis_response(self, result: dict, ticker: str) -> dict:
        """Parse Claude's response into structured format."""
        content = result["content"]

        # Determine confidence from content
        confidence = "medium"
        if "high confidence" in content.lower() or "data confidence: high" in content.lower():
            confidence = "high"
        elif "low confidence" in content.lower() or "limited data" in content.lower():
            confidence = "low"

        return {
            "ticker": ticker,
            "summary": content,
            "confidence": confidence,
            "sources": [],  # Populated by analysis_service
            "model": result.get("model", "unknown"),
            "tokens_used": result.get("input_tokens", 0) + result.get("output_tokens", 0),
        }

    def _track_usage(self, usage, elapsed: float):
        """Track token usage and cost."""
        self._total_input_tokens += usage.input_tokens
        self._total_output_tokens += usage.output_tokens
        self._request_count += 1

        cost = (
            (usage.input_tokens / 1000) * COST_PER_1K_INPUT
            + (usage.output_tokens / 1000) * COST_PER_1K_OUTPUT
        )
        self._total_cost += cost

        logger.info(
            f"Claude: {usage.input_tokens}in/{usage.output_tokens}out "
            f"(${cost:.4f}, {elapsed:.1f}s) | "
            f"Session total: ${self._total_cost:.4f} ({self._request_count} calls)"
        )

    @property
    def usage_stats(self) -> dict:
        return {
            "total_input_tokens": self._total_input_tokens,
            "total_output_tokens": self._total_output_tokens,
            "total_cost_usd": round(self._total_cost, 4),
            "request_count": self._request_count,
        }
```

---

## 4. Error Handling & Resilience

### 4.1 Circuit Breaker Pattern

```python
# services/circuit_breaker.py
"""
Circuit breaker for external API calls.
States: CLOSED (normal) → OPEN (failing, reject calls) → HALF_OPEN (testing recovery)
"""
import asyncio
import time
import logging
from enum import Enum
from functools import wraps

logger = logging.getLogger(__name__)


class CircuitState(Enum):
    CLOSED = "closed"        # Normal — requests flow through
    OPEN = "open"            # Tripped — reject all requests
    HALF_OPEN = "half_open"  # Testing — allow 1 request to test


class CircuitBreaker:
    def __init__(
        self,
        name: str,
        failure_threshold: int = 5,
        recovery_timeout: float = 30.0,
        expected_exceptions: tuple = (Exception,),
    ):
        self.name = name
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.expected_exceptions = expected_exceptions

        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = 0.0
        self.success_count = 0

    @property
    def is_open(self) -> bool:
        if self.state == CircuitState.OPEN:
            # Check if recovery timeout elapsed → transition to half-open
            if time.monotonic() - self.last_failure_time > self.recovery_timeout:
                self.state = CircuitState.HALF_OPEN
                logger.info(f"Circuit {self.name}: OPEN → HALF_OPEN")
                return False
            return True
        return False

    async def call(self, func, *args, **kwargs):
        """Execute function through the circuit breaker."""
        if self.is_open:
            raise CircuitOpenError(f"Circuit {self.name} is OPEN — service unavailable")

        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except self.expected_exceptions as e:
            self._on_failure()
            raise

    def _on_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.state = CircuitState.CLOSED
            self.failure_count = 0
            logger.info(f"Circuit {self.name}: HALF_OPEN → CLOSED (recovered)")
        self.success_count += 1

    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.monotonic()

        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
            logger.warning(
                f"Circuit {self.name}: → OPEN after {self.failure_count} failures"
            )


class CircuitOpenError(Exception):
    pass


# Pre-configured circuit breakers for each external service
yfinance_breaker = CircuitBreaker("yfinance", failure_threshold=5, recovery_timeout=60)
fmp_breaker = CircuitBreaker("fmp", failure_threshold=3, recovery_timeout=120)
tinyfish_breaker = CircuitBreaker("tinyfish", failure_threshold=3, recovery_timeout=45)
claude_breaker = CircuitBreaker("claude", failure_threshold=3, recovery_timeout=30)
```

### 4.2 Fallback Chain

```python
# services/fallback.py
"""
Fallback chain: primary → secondary → cache → graceful error.
Each data type has its own fallback priority.
"""
import logging

from services.circuit_breaker import (
    CircuitOpenError,
    yfinance_breaker,
    fmp_breaker,
    tinyfish_breaker,
)
from services.cache_service import CacheService

logger = logging.getLogger(__name__)
cache = CacheService()


class FallbackChain:
    """Orchestrates fallback across data sources."""

    async def get_stock_price(self, ticker: str) -> dict:
        """
        Fallback: yfinance → FMP quote → Redis cache → error.
        """
        # 1. yfinance (primary — free, no quota)
        try:
            from services.stock_service import StockService
            svc = StockService()
            return await yfinance_breaker.call(svc.get_stock_data, ticker)
        except (CircuitOpenError, Exception) as e:
            logger.warning(f"yfinance failed for {ticker}: {e}")

        # 2. FMP (secondary — has daily quota)
        try:
            from services.fmp_service import FMPService
            fmp = FMPService()
            quote = await fmp_breaker.call(fmp.get_quote, ticker)
            return self._fmp_to_standard(quote)
        except (CircuitOpenError, Exception) as e:
            logger.warning(f"FMP failed for {ticker}: {e}")

        # 3. Stale cache (any TTL)
        cached = await cache.get(f"stock:{ticker}", ignore_ttl=True)
        if cached:
            logger.info(f"Serving stale cache for {ticker}")
            cached["stale"] = True
            return cached

        # 4. Error
        return {
            "ticker": ticker,
            "error": "All data sources unavailable",
            "price": 0,
            "source": "none",
        }

    async def get_news(self, ticker: str) -> list[dict]:
        """
        Fallback: TinyFish → yfinance news → cache → empty.
        """
        # 1. TinyFish (primary — rich scraping)
        try:
            from services.tinyfish_service import TinyFishClient
            tf = TinyFishClient()
            return await tinyfish_breaker.call(tf.scrape_news, ticker)
        except (CircuitOpenError, Exception) as e:
            logger.warning(f"TinyFish news failed for {ticker}: {e}")

        # 2. yfinance news (basic)
        try:
            from services.stock_service import StockService
            svc = StockService()
            return await svc.get_news(ticker)
        except Exception as e:
            logger.warning(f"yfinance news failed: {e}")

        # 3. Stale cache
        cached = await cache.get(f"tinyfish:news:{ticker}", ignore_ttl=True)
        if cached:
            return cached

        return []

    def _fmp_to_standard(self, fmp_quote: dict) -> dict:
        """Convert FMP quote format to our standard format."""
        return {
            "ticker": fmp_quote.get("symbol", ""),
            "name": fmp_quote.get("name", ""),
            "price": fmp_quote.get("price", 0),
            "change": fmp_quote.get("change", 0),
            "change_pct": fmp_quote.get("changesPercentage", 0),
            "volume": fmp_quote.get("volume", 0),
            "day_high": fmp_quote.get("dayHigh", 0),
            "day_low": fmp_quote.get("dayLow", 0),
            "week_52_high": fmp_quote.get("yearHigh", 0),
            "week_52_low": fmp_quote.get("yearLow", 0),
            "pe_ratio": fmp_quote.get("pe"),
            "market_cap": fmp_quote.get("marketCap", 0),
            "source": "fmp",
        }


# Degradation matrix: what works when each service is down
DEGRADATION_MATRIX = {
    "yfinance_down": {
        "stock_price": "FMP quote (250/day limit)",
        "fundamentals": "FMP ratios",
        "history": "UNAVAILABLE (no fallback for charts)",
        "impact": "MEDIUM — core data still available via FMP",
    },
    "fmp_down": {
        "stock_price": "yfinance (primary unaffected)",
        "fundamentals": "yfinance info (less detailed)",
        "deep_ratios": "UNAVAILABLE",
        "impact": "LOW — yfinance covers most needs",
    },
    "tinyfish_down": {
        "news": "yfinance news (basic, 2-3 items)",
        "filings": "UNAVAILABLE",
        "sentiment": "UNAVAILABLE",
        "impact": "HIGH — loses key differentiator",
    },
    "claude_down": {
        "analysis": "UNAVAILABLE — core feature broken",
        "news_summary": "Raw articles (no AI summary)",
        "impact": "CRITICAL — product non-functional for /summary",
    },
    "redis_down": {
        "caching": "No cache — direct API calls (slower, more quota usage)",
        "alerts": "Alert checks delayed",
        "rate_limiting": "Rate limits unenforced",
        "impact": "MEDIUM — functional but degraded",
    },
    "mongodb_down": {
        "user_data": "UNAVAILABLE — users can't save watchlists",
        "audit_log": "UNAVAILABLE — compliance gap",
        "impact": "CRITICAL — most features require user context",
    },
}
```

---

## 5. Rate Limiting Architecture

### 5.1 Token Bucket Implementation (Redis)

```python
# services/rate_limiter.py
"""
Multi-layer rate limiting:
- Per-user (free vs premium tiers)
- Per-API (yfinance, FMP, TinyFish, Claude)
- Global (system-wide safety valve)
All backed by Redis for distributed state.
"""
import time
import logging
from dataclasses import dataclass

from services.cache_service import get_redis

logger = logging.getLogger(__name__)


@dataclass
class RateLimit:
    max_tokens: int        # Bucket capacity
    refill_rate: float     # Tokens added per second
    refill_amount: int     # Tokens added per refill


# ── Rate Limit Configs ────────────────────────────────────────

USER_LIMITS = {
    "free": {
        "summary": RateLimit(max_tokens=3, refill_rate=1/3600, refill_amount=1),    # 3/hour
        "data":    RateLimit(max_tokens=30, refill_rate=1/2, refill_amount=1),        # 30/min
        "news":    RateLimit(max_tokens=10, refill_rate=1/360, refill_amount=1),      # 10/hour
        "alert":   RateLimit(max_tokens=5, refill_rate=1/86400, refill_amount=1),     # 5 total
    },
    "premium": {
        "summary": RateLimit(max_tokens=50, refill_rate=1/60, refill_amount=1),      # 50/hour
        "data":    RateLimit(max_tokens=100, refill_rate=2, refill_amount=1),          # 100/min
        "news":    RateLimit(max_tokens=50, refill_rate=1/60, refill_amount=1),       # 50/hour
        "alert":   RateLimit(max_tokens=50, refill_rate=1/86400, refill_amount=1),    # 50 total
    },
}

API_LIMITS = {
    "yfinance":  RateLimit(max_tokens=60, refill_rate=1, refill_amount=1),          # 60/min
    "fmp":       RateLimit(max_tokens=240, refill_rate=240/86400, refill_amount=1),  # 240/day
    "tinyfish":  RateLimit(max_tokens=30, refill_rate=0.5, refill_amount=1),         # 30/min
    "claude":    RateLimit(max_tokens=50, refill_rate=50/60, refill_amount=1),       # 50/min
}


class TokenBucketRateLimiter:
    """Redis-backed token bucket rate limiter."""

    async def check(self, key: str, limit: RateLimit) -> tuple[bool, int]:
        """
        Check if request is allowed. Returns (allowed, remaining_tokens).
        Uses Redis MULTI/EXEC for atomicity.
        """
        redis = get_redis()
        if not redis:
            return True, limit.max_tokens  # No Redis → no limiting

        bucket_key = f"rl:{key}"
        now = time.time()

        # Lua script for atomic token bucket (prevents race conditions)
        lua_script = """
        local key = KEYS[1]
        local max_tokens = tonumber(ARGV[1])
        local refill_rate = tonumber(ARGV[2])
        local now = tonumber(ARGV[3])

        local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
        local tokens = tonumber(bucket[1])
        local last_refill = tonumber(bucket[2])

        if tokens == nil then
            tokens = max_tokens
            last_refill = now
        end

        -- Refill tokens
        local elapsed = now - last_refill
        local new_tokens = math.min(max_tokens, tokens + (elapsed * refill_rate))

        if new_tokens >= 1 then
            new_tokens = new_tokens - 1
            redis.call('HMSET', key, 'tokens', new_tokens, 'last_refill', now)
            redis.call('EXPIRE', key, 86400)
            return {1, math.floor(new_tokens)}
        else
            redis.call('HMSET', key, 'tokens', new_tokens, 'last_refill', now)
            redis.call('EXPIRE', key, 86400)
            return {0, 0}
        end
        """

        result = await redis.eval(
            lua_script, 1, bucket_key,
            str(limit.max_tokens), str(limit.refill_rate), str(now),
        )

        allowed = bool(result[0])
        remaining = int(result[1])

        if not allowed:
            logger.info(f"Rate limit hit: {key}")

        return allowed, remaining

    async def check_user(self, chat_id: int, command: str, tier: str = "free") -> tuple[bool, int]:
        """Check per-user rate limit."""
        limits = USER_LIMITS.get(tier, USER_LIMITS["free"])
        limit = limits.get(command)
        if not limit:
            return True, 999

        return await self.check(f"user:{chat_id}:{command}", limit)

    async def check_api(self, api_name: str) -> tuple[bool, int]:
        """Check per-API rate limit."""
        limit = API_LIMITS.get(api_name)
        if not limit:
            return True, 999

        return await self.check(f"api:{api_name}", limit)


rate_limiter = TokenBucketRateLimiter()
```

### 5.2 Rate Limit Exceeded Handling

```python
# bot/middleware.py
"""
Bot-level middleware: rate limiting decorator and usage tracking.
"""
import functools
import logging

from telegram import Update
from telegram.ext import ContextTypes

from services.rate_limiter import rate_limiter
from services.user_service import UserService

logger = logging.getLogger(__name__)
user_service = UserService()


def rate_limit(max_calls: int = 10, period: int = 60):
    """Decorator for rate-limiting Telegram command handlers."""
    def decorator(func):
        @functools.wraps(func)
        async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE, *args, **kwargs):
            chat_id = update.effective_chat.id

            # Determine user tier
            user = await user_service.get_user(chat_id)
            tier = user.get("tier", "free") if user else "free"

            # Extract command name from function
            command = func.__module__.split(".")[-1].replace("_cmd", "")

            allowed, remaining = await rate_limiter.check_user(chat_id, command, tier)

            if not allowed:
                if tier == "free":
                    await update.message.reply_text(
                        "⏳ You've reached the free tier limit for this command\\.\n"
                        "Upgrade to Premium for higher limits\\!",
                        parse_mode="MarkdownV2",
                    )
                else:
                    await update.message.reply_text(
                        "⏳ Rate limit reached\\. Please wait a moment\\.",
                        parse_mode="MarkdownV2",
                    )
                return

            return await func(update, context, *args, **kwargs)
        return wrapper
    return decorator


def track_usage(command: str):
    """Decorator to track command usage for analytics."""
    def decorator(func):
        @functools.wraps(func)
        async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE, *args, **kwargs):
            chat_id = update.effective_chat.id
            logger.info(f"Command: /{command} by {chat_id}")

            # Track in MongoDB (fire-and-forget)
            from services.database import get_db
            db = get_db()
            if db:
                import asyncio
                asyncio.create_task(
                    db.usage_log.insert_one({
                        "chat_id": chat_id,
                        "command": command,
                        "timestamp": __import__("datetime").datetime.utcnow(),
                    })
                )

            return await func(update, context, *args, **kwargs)
        return wrapper
    return decorator
```

---

## 6. Webhook & Callback Design

### 6.1 Handling Slow Responses

```python
# services/background_tasks.py
"""
Background task pattern for long-running analysis.
Send "analyzing..." placeholder → process in background → edit message with result.
"""
import asyncio
import logging

from telegram import Bot, Message

from services.analysis_service import AnalysisService
from services.compliance_service import ComplianceFilter
from bot.templates import format_ai_summary
from bot.rate_limiter import telegram_limiter

logger = logging.getLogger(__name__)
analysis_service = AnalysisService()
compliance_filter = ComplianceFilter()


async def run_analysis_background(
    bot: Bot,
    chat_id: int,
    message_id: int,
    ticker: str,
    explain_mode: bool = False,
):
    """
    Run stock analysis as background task.
    Updates the placeholder message with progressive status, then final result.
    """
    try:
        # Update 1: Gathering data
        await bot.edit_message_text(
            chat_id=chat_id,
            message_id=message_id,
            text=f"📡 Gathering data for *{_esc(ticker)}*\\.\\.\\.",
            parse_mode="MarkdownV2",
        )

        # Gather data
        result = await analysis_service.full_pipeline(
            ticker=ticker,
            explain_mode=explain_mode,
        )

        # Update 2: AI analyzing
        await bot.edit_message_text(
            chat_id=chat_id,
            message_id=message_id,
            text=f"🧠 AI analyzing *{_esc(ticker)}* data\\.\\.\\.",
            parse_mode="MarkdownV2",
        )

        # Compliance filter
        filtered = await compliance_filter.filter_output(result)

        # Final update: deliver result
        final_text = format_ai_summary(filtered)
        await bot.edit_message_text(
            chat_id=chat_id,
            message_id=message_id,
            text=final_text,
            parse_mode="MarkdownV2",
        )

    except Exception as e:
        logger.error(f"Background analysis failed for {ticker}: {e}")
        await bot.edit_message_text(
            chat_id=chat_id,
            message_id=message_id,
            text=f"❌ Analysis failed for `{_esc(ticker)}`\\. Please try again\\.",
            parse_mode="MarkdownV2",
        )


def _esc(text: str) -> str:
    """Quick escape for MarkdownV2."""
    import re
    return re.sub(r"([_*\[\]()~`>#+=|{}.!\\-])", r"\\\1", str(text))
```

### 6.2 Callback Data Serialization

```python
# bot/callback_data.py
"""
Callback data serialization for inline keyboards.
Telegram limits callback_data to 64 bytes — use compact encoding.
"""
import json
import hashlib
from services.cache_service import CacheService

cache = CacheService()


class CallbackDataManager:
    """
    For simple actions: use prefix_param format (fits in 64 bytes).
    For complex data: store in Redis, use hash as callback_data.
    """

    @staticmethod
    def encode_simple(action: str, **params) -> str:
        """Encode simple callback data. Must be ≤64 bytes."""
        parts = [action] + [f"{k}={v}" for k, v in params.items()]
        data = "|".join(parts)
        if len(data.encode()) > 64:
            raise ValueError(f"Callback data too long: {len(data.encode())} bytes")
        return data

    @staticmethod
    def decode_simple(data: str) -> tuple[str, dict]:
        """Decode simple callback data."""
        parts = data.split("|")
        action = parts[0]
        params = {}
        for p in parts[1:]:
            if "=" in p:
                k, v = p.split("=", 1)
                params[k] = v
        return action, params

    @staticmethod
    async def encode_complex(action: str, data: dict, ttl: int = 3600) -> str:
        """Store complex data in Redis, return compact hash."""
        payload = json.dumps({"action": action, **data})
        hash_key = hashlib.md5(payload.encode()).hexdigest()[:12]
        await cache.set(f"cb:{hash_key}", {"action": action, **data}, ttl=ttl)
        return f"cb_{hash_key}"

    @staticmethod
    async def decode_complex(callback_data: str) -> dict:
        """Retrieve complex data from Redis."""
        if not callback_data.startswith("cb_"):
            return {}
        hash_key = callback_data[3:]
        return await cache.get(f"cb:{hash_key}") or {}
```

---

## 7. API Versioning & Evolution

### 7.1 Handling API Changes (especially yfinance)

```python
# services/api_health.py
"""
API health monitoring and version compatibility layer.
yfinance is unofficial and can break — detect and adapt.
"""
import logging
import asyncio
from datetime import datetime

logger = logging.getLogger(__name__)


class APIHealthMonitor:
    """Monitor external API health and detect breaking changes."""

    # Known yfinance field mappings (changes between versions)
    YFINANCE_FIELD_MAP = {
        # v0.2.x fields → standardized
        "regularMarketPrice": ["regularMarketPrice", "currentPrice", "price"],
        "regularMarketVolume": ["regularMarketVolume", "volume"],
        "marketCap": ["marketCap", "market_cap"],
        "trailingPE": ["trailingPE", "trailingPe", "pe_ratio"],
    }

    @classmethod
    def safe_get(cls, info: dict, field: str, default=None):
        """Get a field from yfinance info, trying multiple known field names."""
        candidates = cls.YFINANCE_FIELD_MAP.get(field, [field])
        for candidate in candidates:
            value = info.get(candidate)
            if value is not None:
                return value
        return default

    @classmethod
    async def check_yfinance_health(cls) -> dict:
        """Test yfinance with a known stock to detect breakage."""
        import yfinance as yf
        test_ticker = "RELIANCE.NS"

        try:
            loop = asyncio.get_event_loop()
            def _test():
                t = yf.Ticker(test_ticker)
                return t.info
            info = await loop.run_in_executor(None, _test)

            price = cls.safe_get(info, "regularMarketPrice")
            return {
                "status": "healthy" if price and price > 0 else "degraded",
                "price_found": price is not None,
                "fields_available": len(info),
                "checked_at": datetime.utcnow().isoformat(),
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "error": str(e),
                "checked_at": datetime.utcnow().isoformat(),
            }
```

### 7.2 Feature Flags

```python
# services/feature_flags.py
"""
Simple feature flag system backed by Redis.
Used for: gradual rollout, A/B testing prompts, kill switches.
"""
import random
from services.cache_service import get_redis


class FeatureFlags:
    """Redis-backed feature flags with percentage rollout."""

    # Default flags (fallback if Redis is down)
    DEFAULTS = {
        "tinyfish_news": True,          # Use TinyFish for news
        "tinyfish_sentiment": False,    # Sentiment scraping (Phase 2)
        "explain_mode_available": True,
        "premium_tier": False,          # Payment features
        "fmp_fallback": True,           # Use FMP when yfinance fails
        "streaming_responses": False,   # Stream Claude responses
        "prompt_v2": False,             # A/B test new prompt template
    }

    async def is_enabled(self, flag: str, chat_id: int = None) -> bool:
        """Check if a feature flag is enabled."""
        redis = get_redis()
        if not redis:
            return self.DEFAULTS.get(flag, False)

        # Check global flag
        value = await redis.hget("feature_flags", flag)
        if value is None:
            return self.DEFAULTS.get(flag, False)

        # Percentage rollout: value is "50" for 50%
        try:
            pct = int(value)
            if pct >= 100:
                return True
            if pct <= 0:
                return False
            # Deterministic per-user (consistent experience)
            if chat_id:
                return (hash(f"{flag}:{chat_id}") % 100) < pct
            return random.randint(0, 99) < pct
        except ValueError:
            return value.lower() in ("true", "1", "yes")

    async def set_flag(self, flag: str, value: str) -> None:
        """Set a feature flag. Value can be 'true', 'false', or percentage (0-100)."""
        redis = get_redis()
        if redis:
            await redis.hset("feature_flags", flag, value)

    async def get_all(self) -> dict:
        """Get all feature flags."""
        redis = get_redis()
        if not redis:
            return self.DEFAULTS
        flags = await redis.hgetall("feature_flags")
        result = dict(self.DEFAULTS)
        result.update(flags)
        return result


feature_flags = FeatureFlags()
```

### 7.3 Config & Environment

```python
# config.py
"""
Application configuration — loaded from environment variables.
"""
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    # App
    DEBUG: bool = False
    BASE_URL: str = "https://stockpulse-bot-xxxx.run.app"
    ADMIN_API_KEY: str = ""

    # Telegram
    TELEGRAM_BOT_TOKEN: str
    WEBHOOK_SECRET: str

    # MongoDB
    MONGODB_URI: str = "mongodb+srv://..."
    MONGODB_DB_NAME: str = "stockpulse"

    # Redis
    REDIS_URL: str = "redis://localhost:6379"

    # Claude / Anthropic
    ANTHROPIC_API_KEY: str
    CLAUDE_MODEL: str = "claude-sonnet-4-5-20250929"

    # FMP
    FMP_API_KEY: str = ""

    # TinyFish
    TINYFISH_API_KEY: str = ""
    TINYFISH_API_URL: str = "https://api.tinyfish.ai/v1"

    class Config:
        env_file = ".env"
        case_sensitive = True


settings = Settings()
```

---

## 8. Cache Service

```python
# services/cache_service.py
"""
Redis cache service — used across all integrations.
"""
import json
import logging

import redis.asyncio as aioredis

from config import settings

logger = logging.getLogger(__name__)

_redis_client: aioredis.Redis | None = None


async def init_redis():
    global _redis_client
    _redis_client = aioredis.from_url(settings.REDIS_URL, decode_responses=True)
    await _redis_client.ping()
    logger.info("Redis connected")


async def close_redis():
    global _redis_client
    if _redis_client:
        await _redis_client.close()


def get_redis() -> aioredis.Redis | None:
    return _redis_client


class CacheService:
    """Simple JSON cache backed by Redis."""

    async def get(self, key: str, ignore_ttl: bool = False) -> dict | list | None:
        redis = get_redis()
        if not redis:
            return None
        raw = await redis.get(f"cache:{key}")
        if raw:
            return json.loads(raw)
        return None

    async def set(self, key: str, value, ttl: int = 300) -> None:
        redis = get_redis()
        if not redis:
            return
        await redis.set(f"cache:{key}", json.dumps(value, default=str), ex=ttl)

    async def delete(self, key: str) -> None:
        redis = get_redis()
        if redis:
            await redis.delete(f"cache:{key}")

    async def get_summary(self, ticker: str) -> dict | None:
        return await self.get(f"summary:{ticker}")

    async def set_summary(self, ticker: str, data: dict, ttl: int = 300) -> None:
        await self.set(f"summary:{ticker}", data, ttl=ttl)
```

---

*Document complete. Covers: Telegram bot architecture (webhook, handlers, keyboards, templates, rate limiting), FastAPI internals (routes, middleware, DI), external API integrations (yfinance, FMP, TinyFish, Claude), error handling (circuit breakers, fallback chains, degradation matrix), rate limiting (Redis token bucket), webhook/callback design, and API versioning (feature flags, health monitoring). All code is copy-pasteable Python.*

*Architecture: API/Integration Architect — 2026-02-25*
```
