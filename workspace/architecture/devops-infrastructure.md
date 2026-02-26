# DevOps & Infrastructure Architecture: StockPulse

> Author: DevOps/Infrastructure Architect
> Date: 2026-02-25
> Product: StockPulse — AI-Powered Telegram Bot for Indian Retail Investors
> Platform: Google Cloud (asia-south1 / Mumbai)

---

## Table of Contents

1. [Docker Configuration](#1-docker-configuration)
2. [Google Cloud Run Deployment](#2-google-cloud-run-deployment)
3. [CI/CD Pipeline (GitHub Actions)](#3-cicd-pipeline-github-actions)
4. [Google Cloud Scheduler Configuration](#4-google-cloud-scheduler-configuration)
5. [Secret Management](#5-secret-management)
6. [Monitoring & Alerting](#6-monitoring--alerting)
7. [Logging Architecture](#7-logging-architecture)
8. [Cost Optimization](#8-cost-optimization)
9. [Local Development Setup](#9-local-development-setup)
10. [Disaster Recovery](#10-disaster-recovery)

---

## 1. Docker Configuration

### 1.1 Dockerfile (Multi-Stage Build)

```dockerfile
# ============================================================
# Stage 1: Builder — install dependencies in a clean layer
# ============================================================
FROM python:3.12-slim AS builder

# Prevent Python from writing .pyc files and enable unbuffered output
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Install build dependencies (gcc needed for some Python packages like pandas)
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc libffi-dev && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /build

# Copy only requirements first — Docker layer caching optimization
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ============================================================
# Stage 2: Runtime — minimal image with only what's needed
# ============================================================
FROM python:3.12-slim AS runtime

# Security: run as non-root user
RUN groupadd -r stockpulse && useradd -r -g stockpulse -d /app -s /sbin/nologin stockpulse

# Install runtime-only system dependencies
# libgomp1 is needed by pandas/numpy; curl for health checks
RUN apt-get update && \
    apt-get install -y --no-install-recommends libgomp1 curl && \
    rm -rf /var/lib/apt/lists/*

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app

WORKDIR /app

# Copy installed Python packages from builder
COPY --from=builder /install /usr/local

# Copy application code
COPY . .

# Remove unnecessary files that slipped in
RUN rm -rf tests/ docs/ .git/ .github/ *.md docker-compose*.yml .env*

# Switch to non-root user
USER stockpulse

# Cloud Run uses PORT env var (default 8080)
ENV PORT=8080
EXPOSE 8080

# Health check for local Docker usage (Cloud Run ignores this, uses its own)
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:${PORT}/health || exit 1

# Run with uvicorn — Cloud Run sends SIGTERM for graceful shutdown
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "1", "--timeout-graceful-shutdown", "30"]
```

**Image Size Optimization Strategies:**

| Strategy | Savings | Applied? |
|----------|---------|----------|
| Multi-stage build (don't ship gcc, build tools) | ~200MB | Yes |
| `python:3.12-slim` instead of full Python image | ~700MB | Yes |
| `--no-cache-dir` on pip install | ~50-100MB | Yes |
| Remove tests, docs, .git from final image | ~10-50MB | Yes |
| Single `RUN` commands with `&&` chaining | Layer reduction | Yes |
| `.dockerignore` to exclude build artifacts | Build speed | Yes |

**Expected final image size: ~250-350MB** (dominated by pandas/numpy/scipy).

### 1.2 .dockerignore

```dockerignore
# Version control
.git
.gitignore

# Python
__pycache__
*.pyc
*.pyo
*.pyd
.Python
*.egg-info/
dist/
build/
.eggs/

# Virtual environments
venv/
.venv/
env/

# IDE
.vscode/
.idea/
*.swp
*.swo

# Docker
Dockerfile
docker-compose*.yml
.dockerignore

# CI/CD
.github/

# Environment files (NEVER ship these in the image)
.env
.env.*
!.env.example

# Tests (not needed in production image)
tests/
pytest.ini
.pytest_cache/
.coverage
htmlcov/

# Documentation
docs/
*.md
LICENSE

# OS files
.DS_Store
Thumbs.db

# Notebooks
*.ipynb
```

### 1.3 docker-compose.yml (Local Development)

```yaml
# docker-compose.yml — Local development environment
# Usage: docker compose up -d
# This spins up MongoDB + Redis locally to mirror production dependencies.
# The app itself runs on the host (not in Docker) for fast iteration.

version: "3.9"

services:
  # ─── MongoDB (mirrors MongoDB Atlas in production) ───
  mongodb:
    image: mongo:7.0
    container_name: stockpulse-mongo
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: stockpulse
      MONGO_INITDB_ROOT_PASSWORD: localdevpassword
      MONGO_INITDB_DATABASE: stockpulse
    volumes:
      - mongodb_data:/data/db
      - ./scripts/mongo-init.js:/docker-entrypoint-initdb.d/init.js:ro
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ─── Redis (mirrors Upstash Redis in production) ───
  redis:
    image: redis:7.2-alpine
    container_name: stockpulse-redis
    ports:
      - "6379:6379"
    command: redis-server --maxmemory 64mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ─── Mongo Express (optional: web UI for MongoDB) ───
  mongo-express:
    image: mongo-express:1.0
    container_name: stockpulse-mongo-ui
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: stockpulse
      ME_CONFIG_MONGODB_ADMINPASSWORD: localdevpassword
      ME_CONFIG_MONGODB_URL: mongodb://stockpulse:localdevpassword@mongodb:27017/
      ME_CONFIG_BASICAUTH: "false"
    depends_on:
      mongodb:
        condition: service_healthy
    restart: unless-stopped

  # ─── RedisInsight (optional: web UI for Redis) ───
  redis-insight:
    image: redis/redisinsight:2.40
    container_name: stockpulse-redis-ui
    ports:
      - "5540:5540"
    depends_on:
      redis:
        condition: service_healthy
    restart: unless-stopped

volumes:
  mongodb_data:
    driver: local
  redis_data:
    driver: local
```

**Usage Notes:**
- The app runs on your host machine (not containerized) for fast code reloading during development.
- `docker compose up -d` starts only the dependencies (MongoDB + Redis).
- Mongo Express at `http://localhost:8081` for browsing MongoDB data.
- RedisInsight at `http://localhost:5540` for inspecting Redis cache.

---

## 2. Google Cloud Run Deployment

### 2.1 Cloud Run Service Configuration (service.yaml)

```yaml
# service.yaml — Cloud Run service definition
# Deploy with: gcloud run services replace service.yaml --region asia-south1
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: stockpulse-bot
  labels:
    app: stockpulse
    environment: production
  annotations:
    run.googleapis.com/description: "StockPulse AI Telegram Bot"
    run.googleapis.com/ingress: all  # Telegram webhooks need public access
    run.googleapis.com/launch-stage: GA
spec:
  template:
    metadata:
      annotations:
        # ─── Scaling Configuration ───
        autoscaling.knative.dev/minScale: "0"       # Scale to zero when idle (cost savings)
        autoscaling.knative.dev/maxScale: "5"        # Max 5 instances (MVP ceiling)
        run.googleapis.com/startup-cpu-boost: "true"  # Extra CPU during cold start

        # ─── Execution Environment ───
        run.googleapis.com/execution-environment: gen2  # gen2 = full Linux, better perf
        run.googleapis.com/cpu-throttling: "true"       # CPU only during request processing

    spec:
      containerConcurrency: 80  # Handle 80 concurrent requests per instance
      timeoutSeconds: 300       # 5 min timeout (LLM calls can be slow)
      serviceAccountName: stockpulse-bot@stockpulse-prod.iam.gserviceaccount.com

      containers:
        - image: asia-south1-docker.pkg.dev/stockpulse-prod/stockpulse/bot:latest
          ports:
            - containerPort: 8080

          # ─── Resource Limits ───
          resources:
            limits:
              cpu: "1"          # 1 vCPU (sufficient for I/O-bound workload)
              memory: 512Mi     # 512MB (Python + pandas + numpy baseline)

          # ─── Environment Variables (non-secret) ───
          env:
            - name: ENVIRONMENT
              value: "production"
            - name: LOG_LEVEL
              value: "INFO"
            - name: GCP_PROJECT_ID
              value: "stockpulse-prod"
            - name: GCP_REGION
              value: "asia-south1"
            - name: CACHE_TTL_PRICE
              value: "300"          # 5 min cache for stock prices
            - name: CACHE_TTL_FUNDAMENTALS
              value: "86400"        # 24 hour cache for fundamentals
            - name: CACHE_TTL_NEWS
              value: "1800"         # 30 min cache for news
            - name: MAX_DAILY_FREE_SUMMARIES
              value: "3"
            - name: SUPPORTED_EXCHANGES
              value: "NSE,BSE"
            - name: MARKET_OPEN_HOUR_IST
              value: "9"
            - name: MARKET_OPEN_MINUTE_IST
              value: "15"
            - name: MARKET_CLOSE_HOUR_IST
              value: "15"
            - name: MARKET_CLOSE_MINUTE_IST
              value: "30"

            # ─── Secret References (from Google Secret Manager) ───
            - name: TELEGRAM_BOT_TOKEN
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: telegram-bot-token
            - name: CLAUDE_API_KEY
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: claude-api-key
            - name: OPENAI_API_KEY
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: openai-api-key
            - name: TINYFISH_API_KEY
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: tinyfish-api-key
            - name: MONGODB_URI
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: mongodb-uri
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: redis-url
            - name: FMP_API_KEY
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: fmp-api-key
            - name: SENTRY_DSN
              valueFrom:
                secretKeyRef:
                  key: latest
                  name: sentry-dsn

          # ─── Probes ───
          startupProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 10     # 50 seconds to start up
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            periodSeconds: 30
            failureThreshold: 3

  traffic:
    - percent: 100
      latestRevision: true
```

### 2.2 Resource Sizing Rationale

| Parameter | Value | Reasoning |
|-----------|-------|-----------|
| **CPU** | 1 vCPU | Workload is I/O-bound (API calls to Claude, yfinance, TinyFish). CPU usage is minimal between requests. |
| **Memory** | 512Mi | Python runtime ~80MB + pandas/numpy ~150MB + app code ~50MB + request overhead ~100MB. 512MB leaves headroom. Bump to 1Gi if OOM errors occur. |
| **Concurrency** | 80 | Each request is mostly waiting on external APIs (Claude ~3-8s, yfinance ~1-2s). asyncio handles this efficiently. 80 concurrent = ~80 users simultaneously querying. |
| **Min instances** | 0 | Scale-to-zero saves money during off-hours (midnight-7AM IST). Acceptable cold start for non-market hours. |
| **Max instances** | 5 | 5 instances x 80 concurrency = 400 simultaneous users. Far beyond MVP needs. Prevents runaway scaling/cost. |
| **Timeout** | 300s | Complex analysis: Claude API call (~5-10s) + TinyFish scraping (~5-15s) + data aggregation (~2-5s). 300s covers worst case with retries. |
| **CPU throttling** | true | CPU only allocated during request processing. Saves cost. Disable when switching to always-on. |

### 2.3 Region Selection

**Primary region: `asia-south1` (Mumbai)**

| Criteria | asia-south1 (Mumbai) | asia-southeast1 (Singapore) |
|----------|----------------------|----------------------------|
| Latency to Indian users | ~10-30ms | ~50-100ms |
| NSE/BSE data endpoints | Closest | 3x further |
| Cloud Run availability | Full | Full |
| Pricing | Standard | Standard |
| MongoDB Atlas region match | Yes (Mumbai available) | No |

### 2.4 Cold Start Mitigation

Cloud Run cold starts occur when scaling from 0 or adding instances.

| Strategy | Applied | Impact |
|----------|---------|--------|
| `startup-cpu-boost: true` | Yes | Extra CPU during container init, ~40% faster start |
| `gen2` execution environment | Yes | Faster sandbox init than gen1 |
| Slim Docker image (~300MB) | Yes | Faster image pull |
| Lazy imports in Python | Recommended | Defer heavy imports (pandas, numpy) until first request |
| `minScale: 1` during market hours | Phase 2 | Eliminates cold starts during trading, costs ~$15-25/mo |

**Expected cold start time: ~3-6 seconds** (Python 3.12-slim + FastAPI + dependencies)

---

## 3. CI/CD Pipeline (GitHub Actions)

### 3.1 Deploy Workflow (`.github/workflows/deploy.yml`)

```yaml
# .github/workflows/deploy.yml
# Triggers: push to main branch
# Pipeline: lint → test → build Docker image → push to Artifact Registry → deploy to Cloud Run

name: Deploy to Cloud Run

on:
  push:
    branches: [main]
  workflow_dispatch:      # Manual trigger for emergency deploys

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false  # Never cancel a running deploy

env:
  PROJECT_ID: stockpulse-prod
  REGION: asia-south1
  SERVICE_NAME: stockpulse-bot
  REGISTRY: asia-south1-docker.pkg.dev
  IMAGE: asia-south1-docker.pkg.dev/stockpulse-prod/stockpulse/bot

jobs:
  # ─── Job 1: Lint & Type Check ───
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install linting tools
        run: pip install ruff mypy

      - name: Run Ruff linter
        run: ruff check .

      - name: Run Ruff formatter check
        run: ruff format --check .

      - name: Run type checking
        run: mypy app/ --ignore-missing-imports

  # ─── Job 2: Test ───
  test:
    runs-on: ubuntu-latest
    services:
      mongodb:
        image: mongo:7.0
        ports: ["27017:27017"]
      redis:
        image: redis:7.2-alpine
        ports: ["6379:6379"]

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Run tests
        env:
          MONGODB_URI: mongodb://localhost:27017/stockpulse_test
          REDIS_URL: redis://localhost:6379/1
          ENVIRONMENT: test
          TELEGRAM_BOT_TOKEN: "test-token-not-real"
          CLAUDE_API_KEY: "test-key-not-real"
          TINYFISH_API_KEY: "test-key-not-real"
          FMP_API_KEY: "test-key-not-real"
        run: pytest tests/ -v --tb=short --cov=app --cov-report=term-missing

      - name: Upload coverage
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: htmlcov/

  # ─── Job 3: Build & Push Docker Image ───
  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write  # Required for Workload Identity Federation

    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}

    steps:
      - uses: actions/checkout@v4

      - name: Authenticate to Google Cloud
        id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.WIF_PROVIDER }}
          service_account: ${{ secrets.WIF_SERVICE_ACCOUNT }}

      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: Configure Docker for Artifact Registry
        run: gcloud auth configure-docker ${{ env.REGISTRY }} --quiet

      - name: Extract metadata for Docker
        id: meta
        run: |
          SHORT_SHA=$(echo ${{ github.sha }} | cut -c1-7)
          echo "tags=${{ env.IMAGE }}:${SHORT_SHA},${{ env.IMAGE }}:latest" >> $GITHUB_OUTPUT
          echo "short_sha=${SHORT_SHA}" >> $GITHUB_OUTPUT

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=registry,ref=${{ env.IMAGE }}:latest
          cache-to: type=inline

  # ─── Job 4: Deploy to Cloud Run ───
  deploy:
    needs: [build]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write

    steps:
      - uses: actions/checkout@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.WIF_PROVIDER }}
          service_account: ${{ secrets.WIF_SERVICE_ACCOUNT }}

      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: Deploy to Cloud Run
        id: deploy
        run: |
          SHORT_SHA=$(echo ${{ github.sha }} | cut -c1-7)
          gcloud run deploy ${{ env.SERVICE_NAME }} \
            --image ${{ env.IMAGE }}:${SHORT_SHA} \
            --region ${{ env.REGION }} \
            --platform managed \
            --quiet

      - name: Verify deployment health
        run: |
          SERVICE_URL=$(gcloud run services describe ${{ env.SERVICE_NAME }} \
            --region ${{ env.REGION }} \
            --format "value(status.url)")
          echo "Service URL: ${SERVICE_URL}"

          # Wait for the service to become healthy
          for i in $(seq 1 10); do
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" "${SERVICE_URL}/health" \
              -H "Authorization: Bearer $(gcloud auth print-identity-token)")
            if [ "$STATUS" = "200" ]; then
              echo "Deployment healthy!"
              exit 0
            fi
            echo "Attempt $i: Got status $STATUS, waiting..."
            sleep 5
          done
          echo "Deployment health check failed!"
          exit 1

      - name: Post deployment summary
        if: success()
        run: |
          echo "### Deployment Successful :rocket:" >> $GITHUB_STEP_SUMMARY
          echo "- **Service:** ${{ env.SERVICE_NAME }}" >> $GITHUB_STEP_SUMMARY
          echo "- **Region:** ${{ env.REGION }}" >> $GITHUB_STEP_SUMMARY
          echo "- **Image:** ${{ env.IMAGE }}:$(echo ${{ github.sha }} | cut -c1-7)" >> $GITHUB_STEP_SUMMARY
          echo "- **Commit:** ${{ github.sha }}" >> $GITHUB_STEP_SUMMARY
```

### 3.2 Test Workflow (`.github/workflows/test.yml`)

```yaml
# .github/workflows/test.yml
# Triggers: pull requests targeting main
# Runs: lint + test suite with service containers

name: Test Suite

on:
  pull_request:
    branches: [main]
    paths-ignore:
      - "*.md"
      - "docs/**"
      - ".gitignore"

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.12"]

    services:
      mongodb:
        image: mongo:7.0
        ports: ["27017:27017"]
        options: >-
          --health-cmd "mongosh --eval 'db.adminCommand({ping: 1})'"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7.2-alpine
        ports: ["6379:6379"]
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Lint with Ruff
        run: |
          ruff check .
          ruff format --check .

      - name: Run tests with coverage
        env:
          MONGODB_URI: mongodb://localhost:27017/stockpulse_test
          REDIS_URL: redis://localhost:6379/1
          ENVIRONMENT: test
          TELEGRAM_BOT_TOKEN: "test-token-not-real"
          CLAUDE_API_KEY: "test-key-not-real"
          TINYFISH_API_KEY: "test-key-not-real"
          FMP_API_KEY: "test-key-not-real"
        run: |
          pytest tests/ -v \
            --tb=short \
            --cov=app \
            --cov-report=term-missing \
            --cov-fail-under=70

      - name: Comment coverage on PR
        if: github.event_name == 'pull_request'
        uses: orgoro/coverage@v3.2
        with:
          coverageFile: coverage.xml
          token: ${{ secrets.GITHUB_TOKEN }}
          thresholdAll: 0.70
```

### 3.3 Environment Management

```
┌─────────────────────────────────────────────────────┐
│  Environment Strategy (3 environments)              │
├─────────────┬──────────────┬────────────────────────┤
│ Environment │ Trigger      │ GCP Project            │
├─────────────┼──────────────┼────────────────────────┤
│ dev         │ feature/*    │ stockpulse-dev         │
│ staging     │ develop      │ stockpulse-staging     │
│ production  │ main         │ stockpulse-prod        │
└─────────────┴──────────────┴────────────────────────┘
```

**MVP simplification:** Start with just `production` (main branch). Add staging when the team grows beyond one person. Dev environment = local Docker Compose.

### 3.4 Deployment Rollback Strategy

```bash
# ─── Option 1: Instant rollback to previous revision (< 30 seconds) ───
# List recent revisions
gcloud run revisions list --service stockpulse-bot --region asia-south1

# Route 100% traffic to previous revision
gcloud run services update-traffic stockpulse-bot \
  --region asia-south1 \
  --to-revisions stockpulse-bot-00042-abc=100

# ─── Option 2: Redeploy a known-good image tag ───
gcloud run deploy stockpulse-bot \
  --image asia-south1-docker.pkg.dev/stockpulse-prod/stockpulse/bot:abc1234 \
  --region asia-south1

# ─── Option 3: Canary rollback ───
# If you deployed with traffic splitting (e.g., 90/10), just flip back:
gcloud run services update-traffic stockpulse-bot \
  --region asia-south1 \
  --to-latest
```

Cloud Run keeps the last 100 revisions. Each revision is an immutable snapshot of the container image + config. Rollbacks are instant because the old container image is already cached in Artifact Registry.

### 3.5 GitHub Actions Secrets

| Secret Name | Description | Where to Set |
|-------------|-------------|--------------|
| `WIF_PROVIDER` | Workload Identity Federation provider resource name | GitHub repo settings → Secrets |
| `WIF_SERVICE_ACCOUNT` | GCP service account email for CI/CD | GitHub repo settings → Secrets |
| `SENTRY_DSN` | Sentry error tracking DSN | GitHub repo settings → Secrets |

**Note:** Application secrets (API keys, DB strings) are NOT stored in GitHub Actions. They live in Google Secret Manager and are injected into Cloud Run at runtime via `service.yaml` secretKeyRef. GitHub Actions only needs GCP auth credentials.

---

## 4. Google Cloud Scheduler Configuration

### 4.1 Cron Job Definitions

All times in IST (UTC+5:30). Cloud Scheduler uses POSIX timezone `Asia/Kolkata`.

```bash
# ─── Prerequisites ───
export PROJECT_ID=stockpulse-prod
export REGION=asia-south1
export SERVICE_URL=$(gcloud run services describe stockpulse-bot \
  --region ${REGION} --format "value(status.url)")

# ─────────────────────────────────────────────────────
# Job 1: Morning Market Brief (7:00 AM IST, Mon-Sat)
# ─────────────────────────────────────────────────────
# Generates and sends personalized morning briefs to all active users.
# Runs Mon-Sat because Indian markets are open Mon-Fri, but Saturday
# is needed for weekend review. Skips Sundays.
gcloud scheduler jobs create http morning-market-brief \
  --project=${PROJECT_ID} \
  --location=${REGION} \
  --schedule="30 1 * * 1-6" \
  --time-zone="Asia/Kolkata" \
  --uri="${SERVICE_URL}/api/v1/scheduler/morning-brief" \
  --http-method=POST \
  --oidc-service-account-email=stockpulse-scheduler@${PROJECT_ID}.iam.gserviceaccount.com \
  --headers="Content-Type=application/json" \
  --message-body='{"trigger": "scheduled", "job": "morning_brief"}' \
  --attempt-deadline=600s \
  --max-retry-attempts=2 \
  --min-backoff=30s \
  --description="Generate and send morning market briefs to active users"

# Cron: "30 1 * * 1-6" = 7:00 AM IST (1:30 AM UTC) Mon-Sat
# IST is UTC+5:30, so 7:00 IST = 1:30 UTC

# ─────────────────────────────────────────────────────
# Job 2: Stock Data Pre-Computation (Every 5 min, market hours)
# ─────────────────────────────────────────────────────
# Pre-fetches and caches price/volume data for top 30 watched stocks.
# Runs only during NSE/BSE market hours: 9:15 AM - 3:30 PM IST.
# 9:15 IST = 3:45 UTC, 3:30 IST = 10:00 UTC
# Scheduler doesn't support hour ranges, so we use minute-level cron
# and the app checks market hours itself.
gcloud scheduler jobs create http stock-data-precompute \
  --project=${PROJECT_ID} \
  --location=${REGION} \
  --schedule="*/5 3-10 * * 1-5" \
  --time-zone="Asia/Kolkata" \
  --uri="${SERVICE_URL}/api/v1/scheduler/precompute-stocks" \
  --http-method=POST \
  --oidc-service-account-email=stockpulse-scheduler@${PROJECT_ID}.iam.gserviceaccount.com \
  --headers="Content-Type=application/json" \
  --message-body='{"trigger": "scheduled", "job": "precompute_stocks", "top_n": 30}' \
  --attempt-deadline=120s \
  --max-retry-attempts=1 \
  --description="Pre-compute stock data for top 30 watched stocks during market hours"

# Cron: "*/5 3-10 * * 1-5" = Every 5 min, 9:15 AM-3:30 PM IST window, Mon-Fri
# (Using UTC hours 3-10 to cover 9:15 AM IST to 4:00 PM IST)
# The app endpoint checks exact market hours and skips if outside 9:15-15:30

# ─────────────────────────────────────────────────────
# Job 3: Alert Check (Every 1 min, market hours)
# ─────────────────────────────────────────────────────
# Checks price alerts for all active alert subscriptions.
# Must be high frequency during market hours.
gcloud scheduler jobs create http alert-check \
  --project=${PROJECT_ID} \
  --location=${REGION} \
  --schedule="*/1 3-10 * * 1-5" \
  --time-zone="Asia/Kolkata" \
  --uri="${SERVICE_URL}/api/v1/scheduler/check-alerts" \
  --http-method=POST \
  --oidc-service-account-email=stockpulse-scheduler@${PROJECT_ID}.iam.gserviceaccount.com \
  --headers="Content-Type=application/json" \
  --message-body='{"trigger": "scheduled", "job": "check_alerts"}' \
  --attempt-deadline=55s \
  --max-retry-attempts=0 \
  --description="Check and trigger price alerts during market hours"

# Cron: "*/1 3-10 * * 1-5" = Every minute, market hours, Mon-Fri
# Note: 0 retries — if it fails, next minute's run will catch it.
# attempt-deadline=55s ensures it completes before the next run.

# ─────────────────────────────────────────────────────
# Job 4: Daily Cache Cleanup (12:30 AM IST)
# ─────────────────────────────────────────────────────
# Clears stale cache entries, expired sessions, old precomputed data.
gcloud scheduler jobs create http daily-cache-cleanup \
  --project=${PROJECT_ID} \
  --location=${REGION} \
  --schedule="0 19 * * *" \
  --time-zone="Asia/Kolkata" \
  --uri="${SERVICE_URL}/api/v1/scheduler/cache-cleanup" \
  --http-method=POST \
  --oidc-service-account-email=stockpulse-scheduler@${PROJECT_ID}.iam.gserviceaccount.com \
  --headers="Content-Type=application/json" \
  --message-body='{"trigger": "scheduled", "job": "cache_cleanup"}' \
  --attempt-deadline=300s \
  --max-retry-attempts=2 \
  --description="Daily cleanup of stale cache entries and expired data"

# Cron: "0 19 * * *" = 12:30 AM IST (7:00 PM UTC previous day)

# ─────────────────────────────────────────────────────
# Job 5: Weekly Analytics Rollup (Sunday 2:00 AM IST)
# ─────────────────────────────────────────────────────
# Aggregates weekly usage metrics, generates analytics summary,
# stores in MongoDB for dashboard queries.
gcloud scheduler jobs create http weekly-analytics-rollup \
  --project=${PROJECT_ID} \
  --location=${REGION} \
  --schedule="30 20 * * 6" \
  --time-zone="Asia/Kolkata" \
  --uri="${SERVICE_URL}/api/v1/scheduler/analytics-rollup" \
  --http-method=POST \
  --oidc-service-account-email=stockpulse-scheduler@${PROJECT_ID}.iam.gserviceaccount.com \
  --headers="Content-Type=application/json" \
  --message-body='{"trigger": "scheduled", "job": "weekly_analytics"}' \
  --attempt-deadline=600s \
  --max-retry-attempts=2 \
  --description="Weekly aggregation of usage analytics"

# Cron: "30 20 * * 6" = 2:00 AM IST Sunday (8:30 PM UTC Saturday)
```

### 4.2 How Cloud Scheduler Triggers Cloud Run

```
┌──────────────────┐     HTTPS POST      ┌──────────────────┐
│  Cloud Scheduler │ ──────────────────→  │   Cloud Run      │
│  (cron trigger)  │   + OIDC token       │   /api/v1/       │
│                  │   (auto-generated)    │   scheduler/*    │
└──────────────────┘                      └──────────────────┘
```

Cloud Scheduler sends an HTTPS POST to the Cloud Run service URL with an OIDC identity token. Cloud Run validates the token automatically. No API keys needed for this internal communication.

**Required IAM:**
```bash
# Allow the scheduler service account to invoke Cloud Run
gcloud run services add-iam-policy-binding stockpulse-bot \
  --region=asia-south1 \
  --member="serviceAccount:stockpulse-scheduler@stockpulse-prod.iam.gserviceaccount.com" \
  --role="roles/run.invoker"
```

### 4.3 Handling Market Holidays

Indian markets close on ~15 holidays/year (Republic Day, Holi, Diwali, etc.). NSE publishes the holiday calendar annually.

**Strategy: App-level check, not Scheduler-level.**

```python
# app/services/market_calendar.py
"""Market holiday handling for NSE/BSE."""

from datetime import date
from functools import lru_cache

import httpx

# NSE holiday calendar — updated annually
# Source: https://www.nseindia.com/resources/exchange-communication-holidays
NSE_HOLIDAYS_2026 = {
    date(2026, 1, 26),   # Republic Day
    date(2026, 2, 17),   # Mahashivratri (tentative)
    date(2026, 3, 10),   # Holi
    date(2026, 3, 30),   # Id-Ul-Fitr (tentative)
    date(2026, 4, 2),    # Ram Navami
    date(2026, 4, 3),    # Good Friday
    date(2026, 4, 14),   # Dr. Ambedkar Jayanti
    date(2026, 5, 1),    # Maharashtra Day
    date(2026, 5, 25),   # Buddha Purnima (tentative)
    date(2026, 6, 5),    # Bakri Id (tentative)
    date(2026, 7, 5),    # Muharram (tentative)
    date(2026, 8, 15),   # Independence Day
    date(2026, 10, 2),   # Mahatma Gandhi Jayanti
    date(2026, 10, 20),  # Dussehra
    date(2026, 11, 9),   # Diwali (Laxmi Pujan)
    date(2026, 11, 10),  # Diwali (Balipratipada)
    date(2026, 11, 30),  # Guru Nanak Jayanti
    date(2026, 12, 25),  # Christmas
}


def is_market_open_today() -> bool:
    """Check if Indian stock market is open today."""
    today = date.today()
    # Weekends
    if today.weekday() >= 5:  # Saturday=5, Sunday=6
        return False
    # Holidays
    if today in NSE_HOLIDAYS_2026:
        return False
    return True


def should_run_market_job() -> bool:
    """Called by scheduler endpoints to skip on holidays/weekends."""
    return is_market_open_today()
```

```python
# In the scheduler endpoint:
@router.post("/api/v1/scheduler/check-alerts")
async def check_alerts(request: SchedulerRequest):
    if not should_run_market_job():
        return {"status": "skipped", "reason": "market_closed"}
    # ... proceed with alert checks
```

**Why app-level, not scheduler-level?**
- Cloud Scheduler doesn't support "skip these specific dates" natively.
- Holidays change every year and some are tentative (lunar calendar).
- Cheaper to let the Cloud Run instance return early than to maintain complex scheduler configs.
- The cold-start cost of a skipped request is negligible (~$0.0001).

---

## 5. Secret Management

### 5.1 Complete Secrets Inventory

| # | Secret Name | Description | Rotation Frequency | Phase |
|---|-------------|-------------|--------------------|-------|
| 1 | `telegram-bot-token` | Telegram Bot API token from @BotFather | Yearly or on compromise | MVP |
| 2 | `claude-api-key` | Anthropic Claude API key for AI analysis | Quarterly | MVP |
| 3 | `openai-api-key` | OpenAI API key (GPT-4o-mini fallback) | Quarterly | MVP |
| 4 | `tinyfish-api-key` | TinyFish Web Agent API key | Per accelerator cycle | MVP |
| 5 | `mongodb-uri` | MongoDB Atlas connection string (includes credentials) | Yearly | MVP |
| 6 | `redis-url` | Upstash Redis URL (includes auth token) | Yearly | MVP |
| 7 | `fmp-api-key` | Financial Modeling Prep API key | Yearly | MVP |
| 8 | `sentry-dsn` | Sentry error tracking Data Source Name | Rarely | MVP |
| 9 | `razorpay-key-id` | Razorpay payment gateway key ID | Yearly | Phase 3 |
| 10 | `razorpay-key-secret` | Razorpay payment gateway secret | Yearly | Phase 3 |
| 11 | `telegram-webhook-secret` | Secret token for Telegram webhook verification | Yearly | MVP |

### 5.2 Google Cloud Secret Manager Setup

```bash
# ─── Create all secrets (one-time setup) ───
export PROJECT_ID=stockpulse-prod

# Create secrets (empty initially)
for SECRET in telegram-bot-token claude-api-key openai-api-key tinyfish-api-key \
  mongodb-uri redis-url fmp-api-key sentry-dsn telegram-webhook-secret; do
  gcloud secrets create ${SECRET} \
    --project=${PROJECT_ID} \
    --replication-policy=user-managed \
    --locations=asia-south1 \
    --labels="app=stockpulse,managed-by=gcloud"
done

# ─── Add secret values ───
# (Run each of these with your actual values)
echo -n "YOUR_TELEGRAM_BOT_TOKEN" | \
  gcloud secrets versions add telegram-bot-token --data-file=-

echo -n "sk-ant-YOUR_CLAUDE_KEY" | \
  gcloud secrets versions add claude-api-key --data-file=-

echo -n "sk-YOUR_OPENAI_KEY" | \
  gcloud secrets versions add openai-api-key --data-file=-

echo -n "YOUR_TINYFISH_KEY" | \
  gcloud secrets versions add tinyfish-api-key --data-file=-

echo -n "mongodb+srv://user:pass@cluster.mongodb.net/stockpulse?retryWrites=true" | \
  gcloud secrets versions add mongodb-uri --data-file=-

echo -n "rediss://default:YOUR_TOKEN@your-endpoint.upstash.io:6379" | \
  gcloud secrets versions add redis-url --data-file=-

echo -n "YOUR_FMP_API_KEY" | \
  gcloud secrets versions add fmp-api-key --data-file=-

echo -n "https://YOUR_SENTRY_DSN@sentry.io/PROJECT_ID" | \
  gcloud secrets versions add sentry-dsn --data-file=-

# ─── Grant Cloud Run service account access to all secrets ───
export SA=stockpulse-bot@${PROJECT_ID}.iam.gserviceaccount.com

for SECRET in telegram-bot-token claude-api-key openai-api-key tinyfish-api-key \
  mongodb-uri redis-url fmp-api-key sentry-dsn telegram-webhook-secret; do
  gcloud secrets add-iam-policy-binding ${SECRET} \
    --project=${PROJECT_ID} \
    --member="serviceAccount:${SA}" \
    --role="roles/secretmanager.secretAccessor"
done
```

### 5.3 Secret Rotation Strategy

```
┌─────────────────────────────────────────────────────────┐
│               Secret Rotation Procedure                  │
├──────────┬──────────────────────────────────────────────┤
│ Step 1   │ Generate new secret value at the provider    │
│ Step 2   │ Add new version in Secret Manager            │
│          │ (old version stays active)                   │
│ Step 3   │ Deploy new Cloud Run revision                │
│          │ (picks up "latest" version automatically)    │
│ Step 4   │ Verify new revision works                    │
│ Step 5   │ Disable old version in Secret Manager        │
│ Step 6   │ Revoke old credential at the provider        │
└──────────┴──────────────────────────────────────────────┘
```

```bash
# Example: Rotate Claude API key
# Step 1: Generate new key at console.anthropic.com

# Step 2: Add new version
echo -n "sk-ant-NEW_KEY_HERE" | \
  gcloud secrets versions add claude-api-key --data-file=-

# Step 3: Redeploy (service.yaml references "latest" version)
gcloud run services update stockpulse-bot \
  --region asia-south1 \
  --update-secrets=CLAUDE_API_KEY=claude-api-key:latest

# Step 4: Test with a sample request

# Step 5: Disable old version
gcloud secrets versions disable 1 --secret=claude-api-key

# Step 6: Delete old API key at console.anthropic.com
```

### 5.4 Local Development: `.env` File

```bash
# .env.example — Copy to .env and fill in real values
# NEVER commit .env to git. .gitignore must include .env*

# ─── Core ───
ENVIRONMENT=development
LOG_LEVEL=DEBUG
GCP_PROJECT_ID=stockpulse-dev

# ─── Telegram ───
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
TELEGRAM_WEBHOOK_SECRET=local-dev-webhook-secret

# ─── AI / LLM ───
CLAUDE_API_KEY=sk-ant-api03-xxxxx
OPENAI_API_KEY=sk-xxxxx
TINYFISH_API_KEY=tf-xxxxx

# ─── Data APIs ───
FMP_API_KEY=xxxxx

# ─── Database (local Docker) ───
MONGODB_URI=mongodb://stockpulse:localdevpassword@localhost:27017/stockpulse?authSource=admin
REDIS_URL=redis://localhost:6379/0

# ─── Monitoring ───
SENTRY_DSN=https://xxxxx@xxxxx.ingest.sentry.io/xxxxx

# ─── Cache TTLs (seconds) ───
CACHE_TTL_PRICE=300
CACHE_TTL_FUNDAMENTALS=86400
CACHE_TTL_NEWS=1800

# ─── Rate Limits ───
MAX_DAILY_FREE_SUMMARIES=3

# ─── Market Config ───
SUPPORTED_EXCHANGES=NSE,BSE
MARKET_OPEN_HOUR_IST=9
MARKET_OPEN_MINUTE_IST=15
MARKET_CLOSE_HOUR_IST=15
MARKET_CLOSE_MINUTE_IST=30
```

---

## 6. Monitoring & Alerting

### 6.1 Sentry Integration (Error Tracking)

```python
# app/core/monitoring.py
"""Sentry initialization and custom monitoring for StockPulse."""

import sentry_sdk
from sentry_sdk.integrations.fastapi import FastApiIntegration
from sentry_sdk.integrations.httpx import HttpxIntegration
from sentry_sdk.integrations.pymongo import PyMongoIntegration
from sentry_sdk.integrations.redis import RedisIntegration
from sentry_sdk.integrations.logging import LoggingIntegration

from app.core.config import settings


def init_sentry() -> None:
    """Initialize Sentry with all relevant integrations."""
    if not settings.SENTRY_DSN:
        return

    sentry_sdk.init(
        dsn=settings.SENTRY_DSN,
        environment=settings.ENVIRONMENT,  # "production", "staging", "development"
        release=settings.APP_VERSION,      # e.g., "1.0.0" or git SHA

        # ─── Performance Monitoring ───
        traces_sample_rate=0.1 if settings.ENVIRONMENT == "production" else 1.0,
        # 10% of transactions in prod, 100% in dev

        # ─── Profiling ───
        profiles_sample_rate=0.05,  # 5% of transactions get profiled

        # ─── Integrations ───
        integrations=[
            FastApiIntegration(transaction_style="endpoint"),
            HttpxIntegration(),       # Traces outbound HTTP calls (Claude API, yfinance, etc.)
            PyMongoIntegration(),     # Traces MongoDB queries
            RedisIntegration(),       # Traces Redis operations
            LoggingIntegration(
                level=40,             # Capture ERROR and above as breadcrumbs
                event_level=50,       # Only send CRITICAL as Sentry events
            ),
        ],

        # ─── Data Scrubbing ───
        send_default_pii=False,
        before_send=_scrub_sensitive_data,

        # ─── Filtering ───
        ignore_errors=[
            KeyboardInterrupt,
            ConnectionResetError,    # Common with Telegram long-polling
        ],
    )


def _scrub_sensitive_data(event, hint):
    """Remove sensitive data before sending to Sentry."""
    # Never send API keys, tokens, or user financial data to Sentry
    if "exception" in event:
        for value in event["exception"].get("values", []):
            if "stacktrace" in value:
                for frame in value["stacktrace"].get("frames", []):
                    # Scrub local variables that might contain secrets
                    if "vars" in frame:
                        for key in list(frame["vars"].keys()):
                            if any(s in key.lower() for s in
                                   ["token", "key", "secret", "password", "dsn", "uri"]):
                                frame["vars"][key] = "[REDACTED]"
    return event


# ─── Custom Context for Financial Requests ───
def set_stock_context(ticker: str, user_id: int, request_type: str) -> None:
    """Set Sentry context for stock-related requests."""
    sentry_sdk.set_tag("stock.ticker", ticker)
    sentry_sdk.set_tag("request.type", request_type)
    sentry_sdk.set_user({"id": str(user_id)})
    sentry_sdk.set_context("stock_request", {
        "ticker": ticker,
        "request_type": request_type,
        "exchange": "NSE" if ticker.endswith(".NS") else "BSE",
    })
```

```python
# app/main.py — Sentry initialization at startup
from app.core.monitoring import init_sentry

# Initialize Sentry before app creation
init_sentry()

app = FastAPI(title="StockPulse Bot API")
```

### 6.2 Custom Metrics (Google Cloud Monitoring)

```python
# app/core/metrics.py
"""Custom metrics for Google Cloud Monitoring."""

import time
from contextlib import contextmanager
from functools import wraps

from google.cloud import monitoring_v3
from google.api import metric_pb2

from app.core.config import settings


class StockPulseMetrics:
    """Custom metrics reporter for Cloud Monitoring."""

    def __init__(self):
        if settings.ENVIRONMENT == "production":
            self.client = monitoring_v3.MetricServiceClient()
            self.project_name = f"projects/{settings.GCP_PROJECT_ID}"
        else:
            self.client = None  # No-op in development

    def _write_time_series(self, metric_type: str, value: float, labels: dict = None):
        """Write a single metric data point to Cloud Monitoring."""
        if not self.client:
            return

        series = monitoring_v3.TimeSeries()
        series.metric.type = f"custom.googleapis.com/stockpulse/{metric_type}"
        series.resource.type = "cloud_run_revision"
        series.resource.labels["project_id"] = settings.GCP_PROJECT_ID
        series.resource.labels["service_name"] = "stockpulse-bot"
        series.resource.labels["revision_name"] = settings.CLOUD_RUN_REVISION or "unknown"
        series.resource.labels["location"] = settings.GCP_REGION

        if labels:
            for key, val in labels.items():
                series.metric.labels[key] = str(val)

        now = time.time()
        interval = monitoring_v3.TimeInterval(
            {"end_time": {"seconds": int(now), "nanos": int((now % 1) * 1e9)}}
        )
        point = monitoring_v3.Point(
            {"interval": interval, "value": {"double_value": value}}
        )
        series.points = [point]

        self.client.create_time_series(
            name=self.project_name, time_series=[series]
        )

    # ─── Analysis Metrics ───

    @contextmanager
    def track_analysis_time(self, ticker: str):
        """Track how long an AI analysis takes."""
        start = time.monotonic()
        yield
        duration = time.monotonic() - start
        self._write_time_series(
            "analysis/generation_time_seconds",
            duration,
            {"ticker": ticker}
        )

    # ─── TinyFish Metrics ───

    def record_tinyfish_result(self, success: bool, site: str):
        """Track TinyFish scrape success rate."""
        self._write_time_series(
            "tinyfish/scrape_result",
            1.0 if success else 0.0,
            {"success": str(success).lower(), "site": site}
        )

    # ─── Compliance Metrics ───

    def record_compliance_trigger(self, trigger_type: str, ticker: str):
        """Track when compliance filter blocks or modifies output."""
        self._write_time_series(
            "compliance/filter_triggered",
            1.0,
            {"trigger_type": trigger_type, "ticker": ticker}
        )

    # ─── Cache Metrics ───

    def record_cache_result(self, hit: bool, cache_type: str):
        """Track cache hit/miss rates."""
        self._write_time_series(
            "cache/result",
            1.0 if hit else 0.0,
            {"hit": str(hit).lower(), "cache_type": cache_type}
        )

    # ─── API Quota Metrics ───

    def record_api_usage(self, api_name: str, tokens_used: int = 0):
        """Track API usage against quotas."""
        self._write_time_series(
            "api/usage_count",
            1.0,
            {"api": api_name}
        )
        if tokens_used > 0:
            self._write_time_series(
                "api/tokens_used",
                float(tokens_used),
                {"api": api_name}
            )


# Singleton
metrics = StockPulseMetrics()
```

### 6.3 Google Cloud Monitoring Dashboards

Create dashboards via `gcloud` or Terraform. Below is the JSON config for a comprehensive dashboard:

```json
{
  "displayName": "StockPulse - Operations Dashboard",
  "dashboardFilters": [],
  "mosaicLayout": {
    "tiles": [
      {
        "width": 6, "height": 4,
        "widget": {
          "title": "Request Latency (P50, P95, P99)",
          "xyChart": {
            "dataSets": [{
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "resource.type=\"cloud_run_revision\" AND metric.type=\"run.googleapis.com/request_latencies\"",
                  "aggregation": {
                    "alignmentPeriod": "300s",
                    "perSeriesAligner": "ALIGN_PERCENTILE_99"
                  }
                }
              }
            }]
          }
        }
      },
      {
        "width": 6, "height": 4,
        "widget": {
          "title": "Error Rate (%)",
          "xyChart": {
            "dataSets": [{
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "resource.type=\"cloud_run_revision\" AND metric.type=\"run.googleapis.com/request_count\" AND metric.labels.response_code_class!=\"2xx\"",
                  "aggregation": {
                    "alignmentPeriod": "300s",
                    "perSeriesAligner": "ALIGN_RATE"
                  }
                }
              }
            }]
          }
        }
      },
      {
        "width": 6, "height": 4,
        "widget": {
          "title": "Active Instances",
          "xyChart": {
            "dataSets": [{
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "resource.type=\"cloud_run_revision\" AND metric.type=\"run.googleapis.com/container/instance_count\"",
                  "aggregation": {
                    "alignmentPeriod": "60s",
                    "perSeriesAligner": "ALIGN_MAX"
                  }
                }
              }
            }]
          }
        }
      },
      {
        "width": 6, "height": 4,
        "widget": {
          "title": "Analysis Generation Time (seconds)",
          "xyChart": {
            "dataSets": [{
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "metric.type=\"custom.googleapis.com/stockpulse/analysis/generation_time_seconds\"",
                  "aggregation": {
                    "alignmentPeriod": "300s",
                    "perSeriesAligner": "ALIGN_PERCENTILE_95"
                  }
                }
              }
            }]
          }
        }
      },
      {
        "width": 6, "height": 4,
        "widget": {
          "title": "TinyFish Scrape Success Rate (%)",
          "xyChart": {
            "dataSets": [{
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "metric.type=\"custom.googleapis.com/stockpulse/tinyfish/scrape_result\" AND metric.labels.success=\"true\"",
                  "aggregation": {
                    "alignmentPeriod": "3600s",
                    "perSeriesAligner": "ALIGN_FRACTION_TRUE"
                  }
                }
              }
            }]
          }
        }
      },
      {
        "width": 6, "height": 4,
        "widget": {
          "title": "Cache Hit Rate (%)",
          "xyChart": {
            "dataSets": [{
              "timeSeriesQuery": {
                "timeSeriesFilter": {
                  "filter": "metric.type=\"custom.googleapis.com/stockpulse/cache/result\" AND metric.labels.hit=\"true\"",
                  "aggregation": {
                    "alignmentPeriod": "3600s",
                    "perSeriesAligner": "ALIGN_FRACTION_TRUE"
                  }
                }
              }
            }]
          }
        }
      }
    ]
  }
}
```

### 6.4 Alerting Policies

```bash
# ─── Alert 1: Error Rate > 5% for 5 minutes ───
gcloud alpha monitoring policies create \
  --display-name="StockPulse: High Error Rate" \
  --condition-display-name="Error rate exceeds 5%" \
  --condition-filter='resource.type="cloud_run_revision" AND metric.type="run.googleapis.com/request_count" AND metric.labels.response_code_class!="2xx"' \
  --condition-threshold-value=0.05 \
  --condition-threshold-comparison=COMPARISON_GT \
  --condition-threshold-duration=300s \
  --notification-channels=CHANNEL_ID_HERE \
  --combiner=OR \
  --documentation="Error rate exceeded 5% on StockPulse. Check Sentry for details."

# ─── Alert 2: API Quota > 80% (daily) ───
# (Implemented in-app — see metrics.py API usage tracking)
# The app checks daily usage counts against known limits and triggers alerts.

# ─── Alert 3: Cloud Run Monthly Cost > $50 ───
# (Use GCP Budget Alerts — see Section 8: Cost Optimization)
```

**Alert Notification Channels:**

| Channel | Use For | Setup |
|---------|---------|-------|
| **Telegram (self)** | All alerts | Bot sends message to admin chat via Telegram API |
| **Email** | Critical alerts | Google Cloud notification channel |
| **PagerDuty** | Production outages (Phase 2+) | When you have paying users |

```python
# app/core/alerting.py
"""Send alerts to admin Telegram chat."""

import httpx
from app.core.config import settings


async def send_admin_alert(message: str, severity: str = "warning"):
    """Send an alert message to the admin Telegram chat."""
    prefix = {
        "critical": "🔴 CRITICAL",
        "warning": "🟡 WARNING",
        "info": "🔵 INFO",
    }.get(severity, "⚪ ALERT")

    text = f"{prefix}: {message}"

    async with httpx.AsyncClient() as client:
        await client.post(
            f"https://api.telegram.org/bot{settings.TELEGRAM_BOT_TOKEN}/sendMessage",
            json={
                "chat_id": settings.ADMIN_TELEGRAM_CHAT_ID,
                "text": text,
                "parse_mode": "Markdown",
            },
        )
```

---

## 7. Logging Architecture

### 7.1 Structured JSON Logging Configuration

```python
# app/core/logging_config.py
"""Structured JSON logging for StockPulse.

All logs are JSON-formatted for Cloud Logging ingestion.
Separate loggers for app logs vs. compliance audit logs.
"""

import logging
import sys
import json
from datetime import datetime, timezone
from typing import Any

from app.core.config import settings


class JSONFormatter(logging.Formatter):
    """Format log records as JSON for Google Cloud Logging."""

    def format(self, record: logging.LogRecord) -> str:
        log_entry: dict[str, Any] = {
            # Google Cloud Logging severity mapping
            "severity": record.levelname,
            "message": record.getMessage(),
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "logger": record.name,
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno,
        }

        # Add Cloud Run trace context if available
        if hasattr(record, "trace_id"):
            log_entry["logging.googleapis.com/trace"] = (
                f"projects/{settings.GCP_PROJECT_ID}/traces/{record.trace_id}"
            )

        # Add extra fields from record
        if hasattr(record, "extra_fields"):
            log_entry.update(record.extra_fields)

        # Add exception info if present
        if record.exc_info and record.exc_info[0] is not None:
            log_entry["exception"] = {
                "type": record.exc_info[0].__name__,
                "message": str(record.exc_info[1]),
                "traceback": self.formatException(record.exc_info),
            }

        return json.dumps(log_entry, default=str)


class ComplianceAuditFormatter(logging.Formatter):
    """Specialized formatter for compliance/audit logs.

    These logs are legally significant — they record every AI output
    and its data sources for regulatory defensibility.
    """

    def format(self, record: logging.LogRecord) -> str:
        audit_entry = {
            "severity": "AUDIT",
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "audit_type": getattr(record, "audit_type", "unknown"),
            "user_id": getattr(record, "user_id", None),
            "ticker": getattr(record, "ticker", None),
            "request_type": getattr(record, "request_type", None),
            "data_sources": getattr(record, "data_sources", []),
            "llm_model": getattr(record, "llm_model", None),
            "llm_input_tokens": getattr(record, "llm_input_tokens", None),
            "llm_output_tokens": getattr(record, "llm_output_tokens", None),
            "compliance_check_passed": getattr(record, "compliance_passed", None),
            "compliance_flags": getattr(record, "compliance_flags", []),
            "output_hash": getattr(record, "output_hash", None),
            "message": record.getMessage(),
        }
        return json.dumps(audit_entry, default=str)


def setup_logging() -> None:
    """Configure logging for the entire application."""

    # ─── Root Logger (Application Logs) ───
    root_logger = logging.getLogger()
    root_logger.setLevel(getattr(logging, settings.LOG_LEVEL, logging.INFO))

    # Clear existing handlers
    root_logger.handlers.clear()

    # JSON handler → stdout (Cloud Logging picks this up automatically)
    json_handler = logging.StreamHandler(sys.stdout)
    json_handler.setFormatter(JSONFormatter())
    root_logger.addHandler(json_handler)

    # ─── Compliance Audit Logger (Separate Stream) ───
    audit_logger = logging.getLogger("stockpulse.audit")
    audit_logger.setLevel(logging.INFO)
    audit_logger.propagate = False  # Don't send to root logger

    audit_handler = logging.StreamHandler(sys.stderr)  # stderr = separate log stream
    audit_handler.setFormatter(ComplianceAuditFormatter())
    audit_logger.addHandler(audit_handler)

    # ─── Suppress noisy third-party loggers ───
    logging.getLogger("httpx").setLevel(logging.WARNING)
    logging.getLogger("httpcore").setLevel(logging.WARNING)
    logging.getLogger("telegram").setLevel(logging.WARNING)
    logging.getLogger("pymongo").setLevel(logging.WARNING)
    logging.getLogger("uvicorn.access").setLevel(logging.WARNING)
```

### 7.2 Log Levels: What Goes Where

| Level | What Gets Logged | Example |
|-------|-----------------|---------|
| **DEBUG** | Detailed execution flow, cache hits/misses, API request/response bodies (dev only) | `Cache HIT for RELIANCE.NS price data` |
| **INFO** | Normal operations: user requests, analysis completions, scheduler runs | `Analysis generated for RELIANCE.NS (user=12345, 8.2s)` |
| **WARNING** | Recoverable issues: API rate limits hit, cache fallback, slow queries | `yfinance rate limited, falling back to FMP for RELIANCE.NS` |
| **ERROR** | Failed operations: API errors, unhandled exceptions, data quality issues | `Claude API returned 500 for RELIANCE.NS analysis` |
| **CRITICAL** | System-wide failures: DB connection lost, all API sources down | `MongoDB connection pool exhausted — no connections available` |
| **AUDIT** | (Separate logger) Every AI-generated output with full provenance | `Analysis delivered: ticker=RELIANCE, sources=[yfinance,tinyfish,fmp], compliance=PASS` |

### 7.3 Compliance Audit Logging

```python
# app/core/audit.py
"""Compliance audit logging — records every AI output for regulatory defensibility.

IMPORTANT: This is a LEGAL requirement, not optional.
Every AI-generated analysis must be traceable to:
1. What data was fed to the LLM
2. What the LLM produced
3. Whether compliance filters passed/failed
4. What was actually delivered to the user
"""

import hashlib
import logging
from dataclasses import dataclass, field

audit_logger = logging.getLogger("stockpulse.audit")


@dataclass
class AuditRecord:
    """A single auditable AI interaction."""
    user_id: int
    ticker: str
    request_type: str                # "summary", "news", "morning_brief"
    data_sources: list[str]          # ["yfinance", "tinyfish:moneycontrol", "fmp"]
    llm_model: str                   # "claude-sonnet-4-5-20250929"
    llm_input_tokens: int = 0
    llm_output_tokens: int = 0
    compliance_passed: bool = True
    compliance_flags: list[str] = field(default_factory=list)
    raw_llm_output: str = ""         # What the LLM actually said
    delivered_output: str = ""       # What was sent to the user (after compliance filter)

    def log(self):
        """Write this audit record to the compliance log."""
        # Hash the output for tamper detection
        output_hash = hashlib.sha256(self.delivered_output.encode()).hexdigest()[:16]

        record = audit_logger.makeRecord(
            name="stockpulse.audit",
            level=logging.INFO,
            fn="audit.py",
            lno=0,
            msg=f"Analysis delivered: ticker={self.ticker}, user={self.user_id}, compliance={'PASS' if self.compliance_passed else 'FAIL'}",
            args=(),
            exc_info=None,
        )
        record.audit_type = "analysis_delivery"
        record.user_id = self.user_id
        record.ticker = self.ticker
        record.request_type = self.request_type
        record.data_sources = self.data_sources
        record.llm_model = self.llm_model
        record.llm_input_tokens = self.llm_input_tokens
        record.llm_output_tokens = self.llm_output_tokens
        record.compliance_passed = self.compliance_passed
        record.compliance_flags = self.compliance_flags
        record.output_hash = output_hash

        audit_logger.handle(record)
```

### 7.4 Log Retention Policies

| Log Type | Retention | Rationale |
|----------|-----------|-----------|
| **Application logs** (stdout) | 30 days | Sufficient for debugging recent issues |
| **Compliance audit logs** (stderr) | **7 years** | SEBI record-keeping guidelines for financial service providers |
| **Error logs** (Sentry) | 90 days (Sentry free tier) | Enough for trend analysis |
| **Request logs** (Cloud Run built-in) | 30 days (default) | Standard ops |

**Configure in Cloud Logging:**
```bash
# Create a log sink for long-term compliance audit storage
# Route audit logs to a Cloud Storage bucket (cheap long-term storage)
gcloud logging sinks create compliance-audit-sink \
  storage.googleapis.com/stockpulse-audit-logs \
  --log-filter='resource.type="cloud_run_revision" AND severity="AUDIT"' \
  --description="Long-term storage for compliance audit logs (7 year retention)"

# Create the Cloud Storage bucket with lifecycle policy
gcloud storage buckets create gs://stockpulse-audit-logs \
  --location=asia-south1 \
  --default-storage-class=COLDLINE \
  --retention-period=220752000s  # 7 years in seconds
```

### 7.5 Cloud Logging Sample Queries

```
# ─── Find all errors in the last hour ───
resource.type="cloud_run_revision"
resource.labels.service_name="stockpulse-bot"
severity>=ERROR
timestamp>="-1h"

# ─── Find analysis requests for a specific stock ───
resource.type="cloud_run_revision"
jsonPayload.ticker="RELIANCE.NS"
jsonPayload.request_type="summary"

# ─── Find compliance filter failures ───
resource.type="cloud_run_revision"
jsonPayload.severity="AUDIT"
jsonPayload.compliance_check_passed=false

# ─── Find slow analysis requests (> 15 seconds) ───
resource.type="cloud_run_revision"
jsonPayload.message=~"Analysis generated"
jsonPayload.duration_seconds>15

# ─── Find TinyFish scraping failures ───
resource.type="cloud_run_revision"
jsonPayload.message=~"TinyFish"
severity>=WARNING

# ─── Count analyses per user (last 24h) ───
resource.type="cloud_run_revision"
jsonPayload.severity="AUDIT"
jsonPayload.audit_type="analysis_delivery"
timestamp>="-24h"

# ─── Find all requests from a specific Telegram user ───
resource.type="cloud_run_revision"
jsonPayload.user_id="123456789"
```

---

## 8. Cost Optimization

### 8.1 Cloud Run Billing Model

Cloud Run has two billing modes:

| Mode | How It Works | Cost Basis | Best For |
|------|-------------|------------|----------|
| **Request-based** (default) | CPU allocated only during request processing | Per-request + CPU/memory during request | Low traffic, bursty workloads (MVP) |
| **Always-on (CPU always allocated)** | Instance stays warm, CPU available between requests | CPU/memory for full instance lifetime | High traffic, background processing |

**For StockPulse MVP: Use request-based billing.**

### 8.2 Cost Estimation ($2,000 Credit Burn Rate)

```
┌─────────────────────────────────────────────────────────┐
│           Monthly Cloud Run Cost Estimate (MVP)         │
├─────────────────────────────────┬───────────────────────┤
│ Component                       │ Est. Monthly Cost     │
├─────────────────────────────────┼───────────────────────┤
│ Cloud Run compute               │                       │
│   Request-based pricing:        │                       │
│   - 50K requests/month          │ $0.20                 │
│   - ~500 CPU-seconds/day        │ $4.32                 │
│   - ~500 GB-seconds/day         │ $0.84                 │
│   Subtotal:                     │ ~$5.36                │
├─────────────────────────────────┼───────────────────────┤
│ Artifact Registry (container)   │ $0.10                 │
│ Cloud Scheduler (5 jobs)        │ $0.00 (3 free, then   │
│                                 │  $0.10/job/month)     │
│ Secret Manager (11 secrets)     │ $0.00 (free tier)     │
│ Cloud Logging (5 GB/month)      │ $0.00 (50GB free)     │
│ Cloud Monitoring                │ $0.00 (free tier)     │
│ Networking (egress)             │ ~$0.50                │
├─────────────────────────────────┼───────────────────────┤
│ TOTAL GCP Monthly               │ ~$6-8                 │
│ $2,000 credits last:            │ ~250-330 months       │
│                                 │ (effectively infinite │
│                                 │  for MVP phase)       │
└─────────────────────────────────┴───────────────────────┘
```

**At scale (1,000 DAU, Phase 2+):**
```
┌─────────────────────────────────────────────────────────┐
│      Monthly Cloud Run Cost at 1,000 DAU                │
├─────────────────────────────────┬───────────────────────┤
│ Cloud Run (request-based)       │ ~$25-40               │
│ Cloud Scheduler                 │ ~$0.50                │
│ Cloud Logging (50 GB)           │ ~$25 (over free tier) │
│ Cloud Monitoring (custom)       │ ~$5                   │
│ Networking                      │ ~$5                   │
├─────────────────────────────────┼───────────────────────┤
│ TOTAL GCP Monthly               │ ~$60-75               │
│ $2,000 credits last:            │ ~26-33 months         │
└─────────────────────────────────┴───────────────────────┘
```

### 8.3 When to Switch to Always-On

| Trigger | Action |
|---------|--------|
| Cold starts > 5% of requests during market hours | Set `minScale: 1` during market hours |
| Background processing needed (alert checks, precompute) | Switch to always-on for 1 instance |
| > 500 RPM sustained | Always-on becomes cheaper than request-based |
| Revenue > cost of always-on instance (~$30-50/mo) | Worth it for latency improvement |

**Hybrid approach (recommended at scale):**
```yaml
# Market hours (9 AM - 4 PM IST): minScale: 1, always-on
# Off hours: minScale: 0, request-based
# Implement via Cloud Scheduler + gcloud CLI:
```

```bash
# Scale up at market open (9:00 AM IST = 3:30 AM UTC)
gcloud scheduler jobs create http scale-up-market-open \
  --schedule="30 3 * * 1-5" \
  --time-zone="Asia/Kolkata" \
  --uri="https://run.googleapis.com/v2/projects/stockpulse-prod/locations/asia-south1/services/stockpulse-bot" \
  --http-method=PATCH \
  --headers="Content-Type=application/json" \
  --message-body='{"template":{"scaling":{"minInstanceCount":1}}}' \
  --oauth-service-account-email=stockpulse-scheduler@stockpulse-prod.iam.gserviceaccount.com

# Scale down after market close (4:00 PM IST = 10:30 AM UTC)
gcloud scheduler jobs create http scale-down-market-close \
  --schedule="30 10 * * 1-5" \
  --time-zone="Asia/Kolkata" \
  --uri="https://run.googleapis.com/v2/projects/stockpulse-prod/locations/asia-south1/services/stockpulse-bot" \
  --http-method=PATCH \
  --headers="Content-Type=application/json" \
  --message-body='{"template":{"scaling":{"minInstanceCount":0}}}' \
  --oauth-service-account-email=stockpulse-scheduler@stockpulse-prod.iam.gserviceaccount.com
```

### 8.4 GCP Budget Alerts

```bash
# Create a budget with alerts at 50%, 80%, 100% thresholds
gcloud billing budgets create \
  --billing-account=YOUR_BILLING_ACCOUNT_ID \
  --display-name="StockPulse Monthly Budget" \
  --budget-amount=50.00USD \
  --threshold-rule=percent=0.5,basis=current-spend \
  --threshold-rule=percent=0.8,basis=current-spend \
  --threshold-rule=percent=1.0,basis=current-spend \
  --filter-projects=projects/stockpulse-prod \
  --notifications-rule-pubsub-topic=projects/stockpulse-prod/topics/budget-alerts \
  --notifications-rule-monitoring-notification-channels=CHANNEL_ID
```

### 8.5 Non-GCP Cost Tracking

| Service | Free Tier Limit | Est. Monthly Cost (MVP) | Monitor How |
|---------|----------------|------------------------|-------------|
| Claude API (Sonnet 4.5) | Pay-per-use | $15-30 | Anthropic dashboard + in-app tracking |
| MongoDB Atlas M0 | 512MB forever | $0 | Atlas dashboard |
| Upstash Redis | 10K commands/day | $0 | Upstash dashboard |
| yfinance | Unlimited (unofficial) | $0 | N/A (monitor for blocking) |
| FMP | 250 req/day | $0 | In-app counter |
| TinyFish | Accelerator credits | $0 | TinyFish dashboard |
| Sentry | 5K events/month | $0 | Sentry dashboard |
| **TOTAL (non-GCP)** | | **~$15-30** | |

---

## 9. Local Development Setup

### 9.1 Prerequisites

```bash
# ─── Required Software ───
# Python 3.12
python3 --version  # Should be 3.12.x

# Docker (for MongoDB + Redis)
docker --version   # 24.x+
docker compose version  # v2.20+

# Google Cloud CLI
gcloud --version   # For deploying and managing secrets

# ngrok (for Telegram webhook testing)
ngrok --version    # For exposing local server to Telegram
```

### 9.2 One-Time Setup Script

```bash
#!/bin/bash
# scripts/setup-local.sh — One-time local development setup
# Usage: chmod +x scripts/setup-local.sh && ./scripts/setup-local.sh

set -euo pipefail

echo "=== StockPulse Local Dev Setup ==="

# ─── Step 1: Python virtual environment ───
echo "→ Creating Python virtual environment..."
python3.12 -m venv .venv
source .venv/bin/activate

# ─── Step 2: Install dependencies ───
echo "→ Installing Python dependencies..."
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt

# ─── Step 3: Create .env from template ───
if [ ! -f .env ]; then
    echo "→ Creating .env from .env.example..."
    cp .env.example .env
    echo "⚠️  IMPORTANT: Edit .env and fill in your API keys!"
else
    echo "→ .env already exists, skipping..."
fi

# ─── Step 4: Start Docker services ───
echo "→ Starting MongoDB + Redis via Docker Compose..."
docker compose up -d

# Wait for services to be healthy
echo "→ Waiting for MongoDB to be ready..."
until docker exec stockpulse-mongo mongosh --eval "db.adminCommand('ping')" &>/dev/null; do
    sleep 1
done
echo "  MongoDB is ready!"

echo "→ Waiting for Redis to be ready..."
until docker exec stockpulse-redis redis-cli ping &>/dev/null; do
    sleep 1
done
echo "  Redis is ready!"

# ─── Step 5: Initialize MongoDB collections and indexes ───
echo "→ Initializing MongoDB indexes..."
python -c "
import asyncio
from app.core.database import init_db
asyncio.run(init_db())
print('  MongoDB indexes created!')
"

# ─── Step 6: Verify everything works ───
echo ""
echo "=== Setup Complete ==="
echo ""
echo "Services running:"
echo "  MongoDB:       mongodb://localhost:27017"
echo "  Redis:         redis://localhost:6379"
echo "  Mongo Express: http://localhost:8081"
echo "  RedisInsight:  http://localhost:5540"
echo ""
echo "Next steps:"
echo "  1. Edit .env with your API keys"
echo "  2. Run the bot: ./scripts/run-local.sh"
echo "  3. In another terminal: ngrok http 8080"
echo "  4. Set Telegram webhook: python scripts/set-webhook.py <ngrok-url>"
```

### 9.3 Running the Bot Locally

```bash
#!/bin/bash
# scripts/run-local.sh — Start the bot in development mode
# Usage: ./scripts/run-local.sh

set -euo pipefail

# Activate venv
source .venv/bin/activate

# Load env vars
set -a
source .env
set +a

# Run with auto-reload
echo "Starting StockPulse in development mode..."
echo "API docs: http://localhost:8080/docs"
echo "Health:   http://localhost:8080/health"
echo ""

uvicorn app.main:app \
    --host 0.0.0.0 \
    --port 8080 \
    --reload \
    --reload-dir app/ \
    --log-level debug
```

### 9.4 Telegram Webhook with ngrok

Telegram bots need a public HTTPS URL for webhooks. In development, use ngrok:

```bash
# Terminal 1: Start the bot
./scripts/run-local.sh

# Terminal 2: Start ngrok tunnel
ngrok http 8080

# Terminal 3: Set the Telegram webhook
python scripts/set-webhook.py
```

```python
# scripts/set-webhook.py
"""Set Telegram webhook URL for local development."""

import os
import sys
import httpx

TELEGRAM_TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN")
WEBHOOK_SECRET = os.environ.get("TELEGRAM_WEBHOOK_SECRET", "dev-secret")


def set_webhook(ngrok_url: str = None):
    """Set the Telegram bot webhook to the ngrok URL."""
    if not ngrok_url:
        # Auto-detect ngrok URL
        try:
            resp = httpx.get("http://localhost:4040/api/tunnels")
            tunnels = resp.json()["tunnels"]
            ngrok_url = next(
                t["public_url"] for t in tunnels if t["proto"] == "https"
            )
        except Exception:
            print("Could not auto-detect ngrok URL.")
            print("Usage: python scripts/set-webhook.py <ngrok-https-url>")
            sys.exit(1)

    webhook_url = f"{ngrok_url}/api/v1/telegram/webhook"
    print(f"Setting webhook to: {webhook_url}")

    resp = httpx.post(
        f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/setWebhook",
        json={
            "url": webhook_url,
            "secret_token": WEBHOOK_SECRET,
            "allowed_updates": ["message", "callback_query"],
            "drop_pending_updates": True,
        },
    )

    result = resp.json()
    if result.get("ok"):
        print(f"Webhook set successfully!")
        print(f"  URL: {webhook_url}")
    else:
        print(f"Failed: {result}")


if __name__ == "__main__":
    url = sys.argv[1] if len(sys.argv) > 1 else None
    set_webhook(url)
```

### 9.5 Testing Individual Components

```bash
# ─── Run all tests ───
pytest tests/ -v

# ─── Run specific test module ───
pytest tests/test_analysis_engine.py -v

# ─── Run with coverage ───
pytest tests/ --cov=app --cov-report=html
open htmlcov/index.html

# ─── Test stock data fetching (manual) ───
python -c "
import yfinance as yf
stock = yf.Ticker('RELIANCE.NS')
print(stock.info.get('currentPrice'))
print(stock.info.get('marketCap'))
"

# ─── Test Claude API connection (manual) ───
python -c "
import anthropic
client = anthropic.Anthropic()
msg = client.messages.create(
    model='claude-sonnet-4-5-20250929',
    max_tokens=100,
    messages=[{'role': 'user', 'content': 'Say hello in one word.'}]
)
print(msg.content[0].text)
"

# ─── Test Redis connection (manual) ───
python -c "
import redis
r = redis.from_url('redis://localhost:6379/0')
r.set('test', 'hello')
print(r.get('test'))
r.delete('test')
print('Redis OK!')
"

# ─── Test MongoDB connection (manual) ───
python -c "
from pymongo import MongoClient
client = MongoClient('mongodb://stockpulse:localdevpassword@localhost:27017/stockpulse?authSource=admin')
db = client.stockpulse
db.test.insert_one({'test': True})
print(db.test.find_one({'test': True}))
db.test.drop()
print('MongoDB OK!')
"

# ─── Lint and format ───
ruff check .
ruff format .

# ─── Type check ───
mypy app/ --ignore-missing-imports
```

---

## 10. Disaster Recovery

### 10.1 What Happens If Cloud Run Goes Down?

Cloud Run is managed infrastructure — full outages are rare but possible.

| Scenario | Impact | Recovery |
|----------|--------|----------|
| **Single instance crash** | Zero impact. Cloud Run auto-restarts. Other instances handle traffic. | Automatic (seconds) |
| **All instances OOM/crash** | 30-60s downtime. Auto-scaling creates new instances. | Automatic (< 1 min) |
| **Bad deployment (code bug)** | Service 500s on all requests. | Rollback to previous revision (< 30s). See Section 3.4. |
| **asia-south1 region outage** | Full service outage. | Switch to asia-southeast1 (Singapore). Pre-configure backup service. ~15 min manual. |
| **Artifact Registry down** | Can't deploy new versions. Existing instances unaffected. | Wait for resolution. Existing revisions keep running. |
| **Secret Manager down** | New instances can't start (can't read secrets). Existing instances unaffected. | Wait for resolution. Existing instances use cached secret values. |

### 10.2 MongoDB Atlas Backup/Restore

MongoDB Atlas provides automated backups on all paid tiers (M10+). On the free tier (M0), you need manual backups.

**For MVP (M0 Free Tier) — Manual Backup:**

```bash
#!/bin/bash
# scripts/backup-mongodb.sh — Manual MongoDB backup
# Run weekly or before major changes
# Usage: ./scripts/backup-mongodb.sh

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="backups/mongodb/${TIMESTAMP}"
mkdir -p "${BACKUP_DIR}"

# mongodump from Atlas
mongodump \
  --uri="mongodb+srv://user:pass@cluster.mongodb.net/stockpulse" \
  --out="${BACKUP_DIR}" \
  --gzip

echo "Backup saved to ${BACKUP_DIR}"
echo "Backup size: $(du -sh ${BACKUP_DIR} | cut -f1)"

# Upload to Cloud Storage (optional, for off-site backup)
gsutil -m cp -r "${BACKUP_DIR}" "gs://stockpulse-backups/mongodb/${TIMESTAMP}/"
echo "Uploaded to gs://stockpulse-backups/mongodb/${TIMESTAMP}/"
```

**Restore procedure:**
```bash
# Restore from backup
mongorestore \
  --uri="mongodb+srv://user:pass@cluster.mongodb.net/stockpulse" \
  --gzip \
  --dir="backups/mongodb/20260225_120000/" \
  --drop  # WARNING: drops existing collections first
```

**For Production (M10+ Paid Tier):**
- Atlas provides continuous backups with point-in-time recovery (PITR).
- Restore to any point in the last 7 days (M10) or 30 days (M30+).
- Restore via Atlas UI: Clusters → Backup → Restore.

### 10.3 Redis Data Loss Impact

**Impact: LOW. Redis is a cache, not primary storage.**

| Data in Redis | Impact of Loss | Recovery |
|---------------|---------------|----------|
| Stock price cache | Users see slightly slower responses until cache repopulates | Auto-repopulates on next request |
| Analysis cache | LLM re-generates analyses (costs ~$0.01-0.03 each) | Auto-repopulates on next request |
| Session state | Users may need to re-start conversations | Graceful — bot sends "Let's start fresh" |
| Alert subscriptions | **MEDIUM** — alerts stored only in Redis could be lost | **Fix: Store alerts in MongoDB. Use Redis only as hot queue.** |
| Rate limit counters | Users get extra free summaries for the day | Acceptable |

**Upstash Redis** (serverless): Data is persisted to disk. Upstash handles replication and failover. Data loss is extremely unlikely unless Upstash itself has an outage.

### 10.4 Full Redeploy From Scratch Runbook

If everything is lost and you need to rebuild from zero:

```bash
#!/bin/bash
# DISASTER RECOVERY: Full redeploy from scratch
# Prerequisites: GitHub repo is intact, GCP account is active

# ─── Step 1: Create GCP Project (if needed) ───
gcloud projects create stockpulse-prod --name="StockPulse Production"
gcloud config set project stockpulse-prod

# ─── Step 2: Enable required APIs ───
gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com \
  cloudscheduler.googleapis.com \
  cloudbuild.googleapis.com \
  monitoring.googleapis.com \
  logging.googleapis.com

# ─── Step 3: Create Artifact Registry ───
gcloud artifacts repositories create stockpulse \
  --repository-format=docker \
  --location=asia-south1

# ─── Step 4: Create service accounts ───
gcloud iam service-accounts create stockpulse-bot \
  --display-name="StockPulse Bot Service Account"
gcloud iam service-accounts create stockpulse-scheduler \
  --display-name="StockPulse Scheduler Service Account"

# ─── Step 5: Recreate secrets ───
# (Refer to Section 5.2 — you need the actual secret values)
echo "⚠️  You need to re-enter all secret values manually."
echo "Refer to Section 5.2 of the DevOps doc."

# ─── Step 6: Build and push Docker image ───
cd /path/to/stockpulse-repo
gcloud builds submit --tag asia-south1-docker.pkg.dev/stockpulse-prod/stockpulse/bot:latest

# ─── Step 7: Deploy to Cloud Run ───
gcloud run services replace service.yaml --region asia-south1

# ─── Step 8: Set up Cloud Scheduler jobs ───
# (Refer to Section 4.1 — run the gcloud scheduler commands)
echo "Run the Cloud Scheduler setup commands from Section 4.1"

# ─── Step 9: Set Telegram webhook ───
SERVICE_URL=$(gcloud run services describe stockpulse-bot \
  --region asia-south1 --format "value(status.url)")
curl -X POST "https://api.telegram.org/bot${TELEGRAM_TOKEN}/setWebhook" \
  -H "Content-Type: application/json" \
  -d "{\"url\": \"${SERVICE_URL}/api/v1/telegram/webhook\"}"

# ─── Step 10: Verify ───
curl "${SERVICE_URL}/health"
echo "Send /start to your Telegram bot to verify it's working."
```

**Estimated time to full redeploy: ~30-60 minutes** (assuming all secret values are available and MongoDB Atlas cluster is intact).

### 10.5 Incident Response Runbook

| Incident | Severity | First Response | Resolution |
|----------|----------|----------------|------------|
| **Bot not responding** | P1 | Check Cloud Run logs. Check Telegram webhook status. | Restart service: `gcloud run deploy ...` |
| **Wrong stock data** | P1 | Disable analysis endpoint. Send admin alert. | Check data source APIs. Fix and redeploy. |
| **Compliance filter failure** | P0 | **Immediately pause all analysis delivery.** | Audit last 100 outputs. Fix filter. Re-enable only after verification. |
| **API quota exhausted** | P2 | Switch to fallback data sources. | Increase quota or implement more aggressive caching. |
| **High error rate (>5%)** | P1 | Check Sentry for root cause. | Fix code or config. Rollback if needed. |
| **Cost spike** | P2 | Check billing dashboard. Identify runaway resource. | Scale down, add rate limits, investigate cause. |
| **SEBI notice received** | P0 | **Stop all operations immediately.** Contact lawyer. | Legal review. Do not resume without legal clearance. |

---

## Appendix A: GCP IAM Setup

```bash
# ─── Service Account Roles ───

# Bot service account (used by Cloud Run)
export BOT_SA=stockpulse-bot@stockpulse-prod.iam.gserviceaccount.com

gcloud projects add-iam-policy-binding stockpulse-prod \
  --member="serviceAccount:${BOT_SA}" \
  --role="roles/secretmanager.secretAccessor"

gcloud projects add-iam-policy-binding stockpulse-prod \
  --member="serviceAccount:${BOT_SA}" \
  --role="roles/monitoring.metricWriter"

gcloud projects add-iam-policy-binding stockpulse-prod \
  --member="serviceAccount:${BOT_SA}" \
  --role="roles/logging.logWriter"

# Scheduler service account (used by Cloud Scheduler)
export SCHED_SA=stockpulse-scheduler@stockpulse-prod.iam.gserviceaccount.com

gcloud run services add-iam-policy-binding stockpulse-bot \
  --region=asia-south1 \
  --member="serviceAccount:${SCHED_SA}" \
  --role="roles/run.invoker"
```

## Appendix B: Project File Structure

```
stockpulse/
├── app/
│   ├── __init__.py
│   ├── main.py                     # FastAPI app entry point
│   ├── core/
│   │   ├── config.py               # Settings (pydantic-settings)
│   │   ├── database.py             # MongoDB + Redis connections
│   │   ├── logging_config.py       # Structured JSON logging
│   │   ├── monitoring.py           # Sentry + custom metrics
│   │   ├── audit.py                # Compliance audit logging
│   │   ├── alerting.py             # Admin alert notifications
│   │   └── market_calendar.py      # NSE holiday handling
│   ├── api/
│   │   ├── v1/
│   │   │   ├── telegram.py         # Telegram webhook endpoint
│   │   │   ├── scheduler.py        # Scheduler trigger endpoints
│   │   │   └── health.py           # Health check endpoint
│   ├── bot/
│   │   ├── handlers/               # Telegram command handlers
│   │   ├── keyboards/              # Inline keyboard builders
│   │   └── middleware/             # Rate limiting, compliance
│   ├── services/
│   │   ├── analysis.py             # AI analysis engine (Claude)
│   │   ├── stock_data.py           # yfinance + FMP data fetching
│   │   ├── tinyfish.py             # TinyFish Web Agent integration
│   │   ├── compliance.py           # Output compliance filter
│   │   ├── cache.py                # Redis cache layer
│   │   └── alerts.py               # Price alert system
│   └── models/                     # MongoDB document models
├── tests/
│   ├── conftest.py
│   ├── test_analysis_engine.py
│   ├── test_compliance_filter.py
│   ├── test_stock_data.py
│   └── test_bot_handlers.py
├── scripts/
│   ├── setup-local.sh
│   ├── run-local.sh
│   ├── set-webhook.py
│   ├── backup-mongodb.sh
│   └── mongo-init.js
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       └── test.yml
├── Dockerfile
├── .dockerignore
├── docker-compose.yml
├── service.yaml                    # Cloud Run config
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── .gitignore
├── pyproject.toml                  # Ruff, mypy config
└── README.md
```

---

*Document generated: 2026-02-25*
*Author: DevOps/Infrastructure Architect*
*Product: StockPulse — AI-Powered Telegram Bot*
*Platform: Google Cloud Run (asia-south1, Mumbai)*
