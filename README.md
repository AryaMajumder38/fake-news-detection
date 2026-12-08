# Veritas — Go API Gateway & Grounded RAG Fake-News Verification Platform

A full-stack, multi-service news verification system combining a **resilient Go API Gateway** (atomic Redis Lua rate limiting, custom 3-state circuit breaker, response caching, scheduled ingestion) with a **hybrid Transformer + Qdrant RAG microservice** and a **Chrome Manifest V3 extension**.

---

## Architecture

```mermaid
flowchart LR
    EXT["Chrome Extension (MV3)<br/>JSON-LD / Readability"] -->|POST /predict + Bearer Key| GW
    subgraph GW["Go API Gateway (Fly.io · Distroless)"]
        direction LR
        AUTH["API-Key Auth"] --> RL["Redis Lua<br/>Token Bucket"] --> CACHE["Redis Cache<br/>1h TTL"] --> CB["3-State<br/>Circuit Breaker"]
    end
    GW -->|HTTP Proxy · 120s timeout| ML
    subgraph ML["Python ML + RAG Service (FastAPI)"]
        direction TB
        CLS["Fine-Tuned Classifier<br/>(BigBird / RoBERTa)<br/>+ Domain Credibility"]
        GATE{"conf < 0.85 OR<br/>cred <= 0.4 OR<br/>unknown domain?"}
        RAG["Advanced RAG<br/>Top-15 Qdrant Cosine →<br/>3-Layer Dedup → Composite<br/>Re-Rank → Diversity Top-5"]
        LLM["Grounded LLM<br/>temp=0.1 · Numbered Sentences<br/>Strict JSON + Safe Fallback"]
        CLS --> GATE
        GATE -->|No — Fast Path| OUT["Verdict JSON"]
        GATE -->|Yes — RAG Path| RAG --> LLM --> OUT
    end
    GW -.->|"20h Goroutine Ticker<br/>POST /ingest"| ING["Async Ingestion<br/>30+ RSS · NewsAPI · spaCy NER<br/>Google Fact Check API"]
    ING -->|384-dim MiniLM · MD5 IDs| QD[("Qdrant Vector DB")]
    RAG <--> QD
    RL <--> RD[("Redis")]
    CACHE <--> RD
```

---

## Key Engineering Highlights

### 1. Go API Gateway (`go-gateway/`)
- **Middleware Pipeline (`server/server.go`):** `API-Key Auth → Rate Limit → Redis Cache → Circuit Breaker + HTTP Proxy`. Placing the cache *outside* the circuit breaker ensures cached articles still return `200 OK` even when the ML backend is unavailable.
- **Atomic Redis Lua Token Bucket (`ratelimit/ratelimit.go`):** Lazy-refill token bucket (`10` burst, `2 req/s` refill, 1h key expiry) executed inside a single atomic Redis Lua script to eliminate read-modify-write race conditions across concurrent goroutines/instances. Configured **fail-open** if Redis is unreachable.
- **Custom 3-State Circuit Breaker (`circuitbreaker/circuitbreaker.go`):** `Closed → Open (5 failures, 30s fast-fail 503) → Half-Open (single-probe halfOpenInFlight guard, 2 consecutive successes to close)`. Protects shared state with `sync.Mutex` while unlocking *before* executing downstream network calls.
- **Response Caching (`cache/cache.go`):** Caches serialized verdict JSON keyed by hashed `(text + source_url)` (`1h TTL`). Restores `r.Body` via `io.NopCloser` and wraps `http.ResponseWriter` in a custom `responseRecorder` to cache only `HTTP 200` responses.
- **Production Packaging (`Dockerfile`, `fly.toml`):** Multi-stage Go build into `gcr.io/distroless/static-debian12:nonroot`, deployed to **Fly.io** with HTTPS termination and scale-to-zero.

### 2. Automated Knowledge Ingestion & Grounded RAG (`ml-service/`)
- **Hybrid Classifier Gating (`app/main.py`, `app/credibility.py`):** Runs a fine-tuned Transformer classifier (RoBERTa / BigBird-4096 trained on deduplicated WELFake with stratified 80/10/10 zero-overlap splits) plus domain credibility scoring as a fast first filter — only triggering RAG + LLM when confidence `< 0.85`, credibility `<= 0.4`, or the domain is unknown.
- **Automated 20h Ingestion (`ingest.py`):** Scrapes 30+ trusted RSS feeds (Reuters, BBC, AP, The Hindu, WHO, CDC, Snopes, AltNews, etc.) + NewsAPI, runs **spaCy NER** (`en_core_web_sm`) on titles to discover trending entities for **Google Fact Check API** queries, embeds with `all-MiniLM-L6-v2` (384-dim), and upserts idempotently into **Qdrant** (`COSINE` distance) using deterministic `md5(url)` point IDs.
- **Post-Retrieval Re-Ranking & Guardrails (`app/rag.py`):**
  - Focused query construction (`Claim: <headline>. Context: <first 250 chars>`) to avoid embedding dilution.
  - Two-stage retrieval: fetches `top_k = 15`, early-exits `"uncertain"` if `top_score < 0.35`.
  - **3-layer deduplication** (URL, overlapping title, first 150 chars) to prevent syndicated wire clones from filling all 5 LLM slots.
  - **Composite re-ranking:** `similarity × (0.5 + 0.5 × credibility) × (0.5 + 0.5 × recency)` + **source diversity** guaranteeing `fact-check`, `news`, and `official` representation.
  - Second weak-evidence guardrail (`max(sim) < 0.4` or `max(cred) < 0.3` → `"uncertain"`).
- **Anti-Hallucination LLM Layer (`app/llm.py`):** Numbered sentence indexing (`[0], [1], ...`) so the LLM returns integer indices mapped verbatim back to original sentences (preventing misquotes), `temperature = 0.1`, strict evidence-only citations, 2-stage JSON extraction, and safe timeout fallback.

### 3. Chrome Extension (`chrome-extension/`)
- Manifest V3 extension that extracts clean article content via **JSON-LD `articleBody` → Mozilla Readability → `innerText`**, calls `POST /predict` on the Go gateway, and renders the verdict, confidence, reasoning, flagged sentences, and fact-check links inline.

---

## Repository Structure

```text
├── go-gateway/          # Go API gateway (auth, Lua rate limiter, cache, circuit breaker, proxy, scheduler)
├── ml-service/          # FastAPI classifier + Qdrant RAG + LLM grounding + RSS/Fact-Check ingestion
├── chrome-extension/    # Manifest V3 browser extension (Readability extraction + popup UI)
├── scripts/             # Qdrant snapshot helper scripts
└── docker-compose.yml   # Local 4-service stack (gateway, ml-service, qdrant, redis)
```

---

## Quick Start (Docker Compose)

1. Create a `.env` file in the repo root with:
   ```env
   API_KEY=your-gateway-api-key
   REDIS_URL=redis://redis:6379
   GROQ_API_KEY=your-llm-api-key
   LLM_BASE_URL=https://api.groq.com/openai/v1
   GOOGLE_FACT_CHECK_API_KEY=your-google-key
   NEWS_API_KEY=your-newsapi-key
   INGEST_SECRET=your-ingest-secret
   ```
2. Start all 4 services:
   ```bash
   docker compose up --build
   ```
   - Go API Gateway: `http://localhost:8080` (`POST /predict`)
   - Python ML Service: `http://localhost:8001` (`GET /health`, `POST /predict`, `POST /ingest`)
   - Qdrant: `http://localhost:6333`
   - Redis: `localhost:6379` (with `--appendonly yes`)
3. Load the Chrome extension from [`chrome-extension/`](chrome-extension/README.md) (`npm install && npm run build`, then Load Unpacked in `chrome://extensions`).
