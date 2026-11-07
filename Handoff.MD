# Afferent (Human Firewall) - AI Model & Engineering Handoff (v5)

> **Document Target:** AI Coding Assistants & Security Engineering Team  
> **Repository:** `https://github.com/Llovind/Human_Firewall`  
> **Workspace Path:** `c:\Human_Firewall`  
> **Commit Hash:** `4c58735` (Release v5 Final Build Verification)  
> **Last Updated:** October 2026

---

## 1. Executive Summary

**Afferent** (formerly *Human Firewall*) has transitioned from an early prototype with mocked security telemetry and simulated threat detection into an **enterprise-grade, hybrid cyberdefense platform**. 

The v5 architecture bridges human behavioral security (GoPhish simulations, security awareness training, employee self-service scanners) with automated perimeter enforcement (centralized TLS-intercepting proxy, dual-tier machine learning inference, asynchronous audit workers, and a modern SOC administrative portal).

This handoff provides the comprehensive delta between the legacy codebase and the current architecture, detailing component interactions, behavioral boundaries, ML models, database schemas, and operational runbooks.

---

## 2. What Changed: Delta Analysis (Legacy vs. v5)

### 2.1 Removed / Deprecated Components

| Legacy Component | Replacement / Status | Rationale |
| :--- | :--- | :--- |
| `backend/mock_ml_service.py` | `backend/char_bilstm_scanner.py` + `backend/services/ml_service.py` | Replaced synthetic scores with real deep learning & calibrated inference. |
| `dashboard/src/components/.../DirectThreatScanner.tsx` | `EmployeeUrlScanner.tsx` + `ThreatEvidence.tsx` | Decoupled employee self-service URL scanning from proxy ML pipeline. Uses VirusTotal + URLScan. |
| `dashboard/src/components/layout/SidebarNav.tsx` | Unified layout in `dashboard/src/components/layout/` | Navigation consolidated into modular responsive layout. |
| `dashboard/replace-emp.js`, `dashboard/replace.js` | Removed | Temporary debug/migration scripts deleted. |
| `dashboard/src/app/test-ai-section/` | Removed | Experimental test route deleted prior to release. |
| `dashboard/src/lib/seed.ts`, `store.ts` | Backend API (`/api/stats`, `/api/threats`, `/api/users`) | Removed in-memory client mocks; dashboard now strictly consumes live REST APIs. |
| `Project Desc/` directory | Moved to `archive/planning/Project Desc/` | Cleaned repository root; historical planning docs archived. |
| `malicious-pdf/` submodule | Removed | Eliminated unmaintained submodule. |
| `n8n-workflows/` | Excluded from git tracking | Excluded for security compliance (contained environment tokens). |

### 2.2 Added & Refactored Subsystems

| Subsystem / Path | Primary Author / Contributor | Description & Purpose |
| :--- | :--- | :--- |
| **Char-BiLSTM DL Scanner** (`backend/char_bilstm_scanner.py`, `backend/models/char_bilstm.pt`) | `@flyingsundaman` | Character-level CNN + BiLSTM + Attention model trained on PhishTank, URLhaus, and Judol datasets. Detects obfuscated URLs. |
| **Domain ML Classifier** (`backend/services/domain_scanner.py`, `backend/models/domain_v3/`) | `@flyingsundaman` | Lightweight TF-IDF + Logistic Regression hostname classifier deployed strictly on the centralized proxy path. |
| **Tiered Domain Reputation** (`backend/domain_reputation.py`) | `@flyingsundaman` | Multi-tier reputation engine (Apex match, TLD filter, brand impersonation heuristic) preventing false positives on trusted origins. |
| **Local LLM Advisory** (`backend/services/local_llm_service.py`) | Engineering Core | Local Qwen3 4B integration for deep threat reasoning and contextual explanations. Strictly advisory (read-only). |
| **Centralized TLS Proxy** (`centralized_proxy/`) | `@dafaaputera` | Transparent / explicit HTTP & TLS proxy with dynamic block page injection, real-time ML blocking, and telemetry capture. |
| **Proxy PostgreSQL & Redis** (`hfl-proxy-postgres`, `hfl-proxy-redis`) | `@dafaaputera` | Dedicated relational audit store for proxy verdicts and Redis cache/pubsub for high-throughput decision deduplication. |
| **Notification Worker** (`backend/workers/notification_worker.py`) | Engineering Core | Celery/Redis background worker handling transactional emails (Mailpit / SMTP) and GoPhish campaign sync. |
| **Review Worker** (`backend/workers/review_worker.py`) | Engineering Core | Background worker managing asynchronous file scans and local LLM secondary reviews. |
| **File Scanner Pipeline** (`backend/routes/threat.py`, `backend/services/report_service.py`, `backend/review_worker.py`) | Engineering Core | Asynchronous hash lookup and VirusTotal file scanning. Quarantined file bytes in `file_analysis_jobs` are polled by `review_worker.py` (`process_file_one`) without raising SOC alarms, penalizing employee score, or mutating proxy policies (strictly honoring Guardrail 6.2). |
| **Mailpit Service** (`hfl-mailpit`) | DevOps Core | Local SMTP testing and OTP/educational email capture service on ports 1025/8025. |
| **Secret & Build Verifier** (`scripts/check_submission.cjs`) | CI/CD Core | Automated pre-commit/pre-release scanner preventing credential leaks and verifying clean builds. |

---

## 3. High-Level Architecture (v5)

```mermaid
flowchart TB
    subgraph Client_Perimeter [End-User & Employee Traffic]
        UserBrowser[Employee Web Traffic]
        UserApp[Employee Dashboard SPA]
    end

    subgraph Proxy_Subsystem [Centralized Proxy Tier]
        Proxy[Centralized Proxy :8080]
        ProxyDB[(PostgreSQL Proxy DB)]
        ProxyRedis[(Redis Cache & PubSub)]
        DomainML[Domain v3 LogReg Engine]
        DomainRep[Domain Reputation Tier]
    end

    subgraph Core_Backend [Core Security API & Intelligence]
        FlaskAPI[Flask API Backend :5000]
        SQLite[(SQLite Primary DB)]
        CharLSTM[Char-BiLSTM URL Engine]
        LocalLLM[Local LLM Service - Qwen3 4B]
        NotifWorker[Notification Worker]
        ReviewWorker[Review Worker]
    end

    subgraph External_Services [Simulations & Integrations]
        GoPhish[GoPhish Simulation Engine :3333]
        Mailpit[Mailpit Mail Server :1025/:8025]
        VirusTotal[VirusTotal API / URLScan]
    end

    UserBrowser -->|HTTP/HTTPS| Proxy
    Proxy --> DomainRep
    DomainRep --> DomainML
    Proxy --> ProxyRedis
    Proxy --> ProxyDB
    Proxy -->|Sync Decision & Policy Check| FlaskAPI

    UserApp -->|Dashboard REST / JWT| FlaskAPI
    FlaskAPI --> SQLite
    FlaskAPI --> CharLSTM
    FlaskAPI --> VirusTotal
    FlaskAPI --> LocalLLM

    ReviewWorker --> FlaskAPI
    NotifWorker --> GoPhish
    NotifWorker --> Mailpit
```

Proxy berkomunikasi langsung ke FlaskAPI secara sinkron (`POST /api/proxy/decision` dan `/api/proxy/enforcement/check` dengan autentikasi `SERVICE_API_KEY`) untuk meminta keputusan akses setiap koneksi. Pada alur evaluasi ini, FlaskAPI memprioritaskan kebijakan manual SOC (`source: 'soc'`) di atas prediksi ML model sesuai Guardrail 6.3 sebelum keputusan dikembalikan ke proxy.

---

## 4. Docker Infrastructure & Microservices Matrix

The application stack has expanded from a 4-container setup to **9 coordinated services** (plus 1 optional GPU-profile service) defined in `docker-compose.yml`:

| Service Name | Container Name | Port Mappings | Primary Role / Dependencies |
| :--- | :--- | :--- | :--- |
| `proxy_postgres` | `hfl-proxy-postgres` | `5432:5432` | Stores proxy logs, TLS interception events, and ML blocked telemetry. |
| `proxy_redis` | `hfl-proxy-redis` | `6379:6379` | High-throughput verdict caching, URL scan TTL cache, and task queues. |
| `mailpit` | `hfl-mailpit` | `1025:1025`, `8025:8025` | SMTP inbox emulator for OTP verification, alert dispatches, and training notifications. |
| `flask_api` | `hfl-backend` | `5000:5000` | Main application REST API, auth engine, database manager, and ML coordinator. |
| `dashboard` | `hfl-dashboard` | `3000:3000` | Next.js 14 frontend (Tailwind CSS, Lucide icons, Recharts, dark cybersecurity UI). |
| `gophish` | `hfl-gophish` | `3333:3333`, `8088:80` | Phishing simulation platform with automated campaign webhooks. |
| `centralized_proxy`| `hfl-centralized-proxy`| `8080:8080` | TLS-intercepting network proxy enforcing domain policy & ML verdicts. |
| `notification_worker` | `hfl-notification-worker` | Internal | Asynchronous email dispatch and GoPhish timeline polling. |
| `review_worker` | `hfl-review-worker` | Internal | Asynchronous file scanning queue and secondary LLM analysis. |
| `local_llm` *(Optional)*| `hfl-local-llm` | `8000:8000` | Optional Ollama/vLLM Qwen3 container enabled via `--profile llm`. |

---

## 5. Machine Learning & Detection Subsystem

The ML layer is divided into specialized, decoupled components to ensure high throughput at network line rate and deep inspection for security operations.

```
┌────────────────────────────────────────────────────────────────────────┐
│                       AFFERENT ML SUBSYSTEM                            │
├──────────────────────────────────┬─────────────────────────────────────┤
│ MODEL A: Char-BiLSTM Scanner     │ MODEL B: domain_v3 LogReg           │
│ Path: backend/char_bilstm_scanner│ Path: backend/services/domain_scan  │
│ Weights: backend/models/char_*   │ Weights: backend/models/domain_v3/  │
│ Scope: Deep Full-URL Scanner     │ Scope: Proxy Hostname-Only Filter   │
│ Architecture:                    │ Architecture:                       │
│  - Char Embedding (dim 64)       │  - Character n-grams (3-5)          │
│  - 1D CNN Feature Extractor      │  - TF-IDF Vectorizer                │
│  - Bidirectional LSTM (hidden 128│  - Calibrated Logistic Regression   │
│  - Attention Pooling Layer       │ Threshold: 0.9659 (Strict)          │
│ Classes: Benign, Phish, Malware, │ Metrics:                            │
│          Judol (Online Gambling) │  - FPR: 0.098% (ultra-low)          │
│ Deployment: Flask API Background │  - Precision: 99.67%                │
│             Review Worker        │  - Recall: 21.18%                   │
│                                  │ Deployment: Centralized Proxy Loop  │
└──────────────────────────────────┴─────────────────────────────────────┘
```

### 5.1 Model A: Char-BiLSTM URL Scanner
- **Target:** Full raw URL strings submitted via investigation or caught by secondary reviews.
- **Features:** Detects path manipulation, sub-domain hijacking, entropy spikes, and homograph characters without depending on DNS availability.
- **Classes:** `clean`, `phishing`, `malware`, `judol` (Indonesian gambling threat vector).
- **Execution Constraints:** Run inside CPU-bounded threads (`ML_CPU_THREADS=2`) to prevent starvation of the Flask web server.

### 5.2 Model B: domain_v3 Proxy Classifier
- **Target:** Network-level hostnames (e.g. `client.bad-phish.top`) during HTTP/HTTPS CONNECT handshakes.
- **Key Decision Metric:** To avoid breaking business operations, the classification threshold is pegged at **0.9659**. At this threshold, the False Positive Rate (FPR) is **0.098%** with a **99.67% Precision**.
- **Fail-Safe Mechanism:** Only high-confidence threats trigger immediate network cuts; borderline scores are routed to audit logging for SOC triage.

### 5.3 Domain Reputation Engine (`domain_reputation.py`)
- Executes **before** ML inference on the proxy path.
- **Tier 1 (Apex Whitelist):** Known safe enterprise infrastructure (e.g., `google.com`, `microsoft.com`, `github.com`) bypasses ML checks entirely.
- **Tier 2 (TLD Heuristics):** High-risk TLDs (e.g., `.top`, `.xyz`, `.click`, `.buzz`) receive adjusted risk weights.
- **Tier 3 (Brand Mimicry):** Algorithmic Levenshtein distance checks against corporate targets (e.g., `paypa1`, `micros0ft`).

### 5.4 Local LLM Advisory Service (`local_llm_service.py`)
- Built to communicate with local quantized models (default: **Qwen3 4B**).
- **Historical Note:** Experimental custom fine-tunes (`v1` and `v2`) failed rigorous benchmark quality gates (instability and hallucination on edge-case threat logs). The production system defaults to stock Qwen3 with structured few-shot safety prompts.
- **Boundary:** Read-only advisory role. The LLM can generate threat summaries for SOC analysts, but **cannot directly alter proxy access control policies or firewall rules**.

### 5.5 Threat Reports & Model Verdict Impact on Proxy Policy
- **Laporan Employee URL (`backend/routes/threat.py` -> `employee_reports`, `backend/services/report_service.py` -> `submit`):**
  Laporan URL dari employee dipindai melalui reputasi eksternal (VirusTotal & URLScan via `analyze_url`). Hasilnya disimpan di SQLite (`employee_url_reports`, `threat_reports`) dan jika terindikasi malicious/unknown akan mengantrekan entri ke tabel PostgreSQL `proxy_alerts` dengan `source: 'employee_report'`. Alur ini **bersifat advisory/triage dan TIDAK OTOMATIS mengubah policy proxy** maupun menulis ke tabel `policies` / `proxy_url_verdicts`.
- **Eskalasi Manual SOC (`backend/routes/proxy.py` -> `alert_decision` / `manual_decision`, `backend/services/proxy_service.py` -> `manual_decision`):**
  Efek ke proxy baru tercipta jika analis SOC meninjau alert tersebut dan menetapkan keputusan manual (`ALLOW` atau `BLOCK`). Tindakan ini memanggil `proxy_store.apply_manual_decision` untuk menulis record dengan `source: 'soc'` ke tabel `proxy_url_verdicts` serta Redis cache, yang kemudian dihormati langsung oleh proxy decision engine.
- **Verdict Char-BiLSTM (`backend/routes/threat.py` -> `scan_dl`, `backend/services/ml_service.py` -> `scan`, `backend/char_bilstm_scanner.py`):**
  Inference Char-BiLSTM hanya dijalankan untuk inspeksi raw URL penuh secara eksplisit (endpoint `/api/threat/scan-dl`) dan hasilnya dicache ke Redis (`proxy:ml-url:...`). Verdict Char-BiLSTM **bersifat advisory/triage**; model ini tidak berada di dalam proxy decision loop (proxy loop hanya mengeksekusi Model B `domain_scanner.py`) dan **tidak otomatis mengubah policy proxy** ataupun menulis ke tabel `policies` / `proxy_url_verdicts`.

---

## 6. Strict Behavioral Guardrails

When modifying or interacting with the codebase, any AI agent or engineer must obey the following architectural contracts:

1. **Employee URL Scanner Isolation:**
   - The end-user self-service scanner (`/dashboard/scanner`) uses **VirusTotal & URLScan external APIs ONLY**.
   - It **NEVER** calls the internal ML model. Internal ML is reserved for proxy traffic and internal telemetry to protect model privacy and avoid employee confusion from heuristic false positives.
2. **File Scanner Privacy:**
   - Scanned employee files are processed in ephemeral containers.
   - Files marked clean do **not** trigger SOC audit alarms, do **not** penalize the employee's security posture score, and do **not** block network domains.
3. **SOC Policy Hierarchy:**
   - Manual SOC rules (`ALLOW` / `BLOCK` entered in the Admin Dashboard) **always override** ML verdicts.
   - If an ML model flags an apex domain that an administrator explicitly set to `ALLOW`, the proxy must permit the traffic and record an audit log with `override=true`.
4. **Unknown ≠ Safe Principle:**
   - If an external lookup times out or an ML model produces ambiguous confidence, the verdict must be marked `UNKNOWN` or `PENDING_REVIEW`. The system **must never fabricate a `CLEAN` verdict** due to a service outage.
5. **No Synthetic / Mock Data in Production:**
   - All legacy fallback mocks (`mock_ml_service.py`, `seed.ts`) are abolished. If backend services are unreachable, the UI must show standard error/retry states.

---

## 7. Environment & Configuration Matrix

Below are the environment variables configured in `.env`, including the new variables added in the v5 release:

| Variable | Default Value | Scope / Usage |
| :--- | :--- | :--- |
| `FLASK_ENV` | `production` | Flask runtime mode |
| `SECRET_KEY` | *(Set securely)* | Session and CSRF token signing |
| `JWT_SECRET` | *(Set securely)* | Dashboard authentication token signing |
| `DATABASE_URL` | `sqlite:///backend/afferent.db` | Primary application metadata store |
| **`PROXY_DB_NAME`** *(New)* | `afferent_proxy` | PostgreSQL proxy telemetry database name |
| **`PROXY_DB_USER`** *(New)* | `proxy_admin` | PostgreSQL proxy database user |
| **`PROXY_DB_PASSWORD`** *(New)* | *(Set securely)* | PostgreSQL proxy database password |
| **`PROXY_DB_HOST`** *(New)* | `proxy_postgres` | PostgreSQL host |
| **`PROXY_DB_PORT`** *(New)* | `5432` | PostgreSQL port |
| **`REDIS_PASSWORD`** *(New)* | *(Set securely)* | Proxy Redis instance authentication |
| **`ML_LOCAL_ENABLED`** *(New)* | `true` | Toggles local ML inference pipeline |
| **`ML_DOMAIN_MODEL_DIR`** *(New)*| `backend/models/domain_v3`| Path to calibrated domain classifier artifacts |
| **`ML_CPU_THREADS`** *(New)* | `2` | Bounded PyTorch/Scikit CPU core allocation |
| **`ML_URL_CACHE_TTL_SECONDS`** *(New)*| `3600` | Expiration time for Redis domain verdicts |
| **`ML_WEBHOOK_SECRET`** *(New)* | *(Set securely)* | Signing secret for internal proxy-to-backend webhooks |
| **`ML_TLS_CA_BUNDLE`** *(New)* | `/etc/ssl/certs/ca-certificates.crt` | Trusted root certificates for proxy SSL inspection |
| `GOPHISH_API_KEY` | *(Provisioned)* | Integration key for campaign automation |
| `VIRUSTOTAL_API_KEY` | *(Configured)* | External API key for employee URL scanner |
| `MAILPIT_HOST` | `mailpit` | Notification worker SMTP target |
| `MAILPIT_PORT` | `1025` | Notification worker SMTP port |

---

## 8. Database Architecture & Schemas

### 8.1 SQLite Primary Store (`backend/afferent.db`)
Handles relational application logic:
- `users`: Employee accounts, roles (`admin`, `soc_analyst`, `employee`), and phishing resilience scores.
- `threat_reports`: Incident submissions created by employees or SOC operators.
- `policies`: Global block/allow rules entered by administrators.
- `audit_logs`: Admin activities, login attempts, policy edits.
- `simulation_campaigns`: GoPhish tracking events and employee vulnerability metrics.

### 8.2 PostgreSQL Proxy Telemetry (`afferent_proxy`)
Handles high-volume network telemetry generated by `centralized_proxy`:
- `proxy_requests`: Timestamp, client IP, destination hostname, port, protocol, action (`ALLOWED`, `BLOCKED`, `ALERT`).
- `ml_verdicts`: Hostname, model version, calculated probability, threshold applied, latency in ms.
- `tls_metadata`: JA3/JA4 fingerprints, SNI mismatches, certificate validation status.

### 8.3 Redis Key Spaces
- `cache:domain:<hostname>`: Cached ML/Reputation verdict with TTL (default 1 hour).
- `queue:notification`: Transactional email jobs for `notification_worker`.
- `queue:review`: Async file/URL analysis jobs for `review_worker`.
- `pubsub:threat_events`: Real-time WebSocket feed broadcast to SOC dashboard.

---

## 9. Developer & Operational Runbook

### 9.1 Starting the Complete Environment
```bash
# From workspace root (c:\Human_Firewall)
docker compose up -d

# Verify all 9 containers are running and healthy
docker compose ps
```

### 9.2 Running with Local LLM (Optional)
```bash
# Starts the core 9 services plus local_llm (Qwen3 4B)
docker compose --profile llm up -d
```

### 9.3 Running Backend & ML Tests
The test suite contains 55+ automated integration tests covering the proxy, ML classifiers, and database sync:
```bash
# Execute within backend container or virtual environment:
pytest backend/tests/ -v
```

### 9.4 Submission and Security Leak Verification
Before committing code or preparing submission packages:
```bash
# Run security secret and asset validator
node scripts/check_submission.cjs
```

---

## 10. Repository Sitemap

```
c:\Human_Firewall\
├── .env                              # Environment configuration (PostgreSQL, Redis, ML, Keys)
├── docker-compose.yml                # 9-service orchestration file
├── Handoff.MD                        # This master handoff document
│
├── backend/                          # Core Flask Application & Threat Intelligence
│   ├── app.py                        # Flask server initialization and route registration
│   ├── database.py                   # SQLAlchemy connection & ORM model definitions
│   ├── policy.py                     # Policy management and access rule resolution
│   ├── char_bilstm_scanner.py        # Deep learning URL scanner (CNN + BiLSTM + Attention)
│   ├── domain_reputation.py          # Multi-tier domain reputation & apex whitelist
│   ├── models/                       # Pretrained model weights
│   │   ├── char_bilstm.pt            # PyTorch Deep Learning model weights
│   │   ├── calibrators.pkl           # Probability calibration matrices
│   │   └── domain_v3/                # Production proxy domain classifier artifacts
│   ├── routes/                       # REST API controllers
│   │   ├── auth.py                   # Authentication, login, password reset, JWT
│   │   ├── threat.py                 # Threat triage, reporting, and inspection
│   │   ├── admin.py                  # User management, system metrics, audit
│   │   ├── proxy_api.py              # Inter-service routes for centralized proxy
│   │   └── gophish_routes.py         # GoPhish campaign sync & webhooks
│   ├── services/                     # Reusable business logic
│   │   ├── ml_service.py             # CPU-bounded ML inference dispatcher
│   │   ├── domain_scanner.py         # Fast hostname classifier
│   │   ├── report_service.py         # Link reputation triage and async file scan processing
│   │   ├── local_llm_service.py      # Qwen3 4B advisory integration
│   │   └── virustotal_service.py     # VirusTotal & URLScan external API wrappers
│   └── workers/                      # Background task workers
│       ├── notification_worker.py    # Email & notification worker
│       └── review_worker.py          # Asynchronous file & deep URL review worker
│
├── centralized_proxy/                # High-Throughput Network Interception Proxy
│   ├── Dockerfile                    # Proxy container definition
│   ├── proxy_server.py               # Async proxy core (TLS interception + ML hooks)
│   ├── block_page.html               # Branded employee block page with warning details
│   └── certs/                        # Dynamic CA generation for TLS inspection
│
├── dashboard/                        # Next.js 14 Web Application
│   ├── package.json                  # Dependencies (Tailwind, Lucide, Recharts)
│   ├── next.config.js                # Next.js build configuration
│   └── src/
│       ├── app/                      # App router pages (auth, soc, employee)
│       ├── components/               # Modular UI components
│       │   ├── admin/                # SOC monitoring, telemetry, policy editors
│       │   ├── employee/             # Employee scanner, training modules, reports
│       │   ├── layout/               # Header, sidebar, and notification wrappers
│       │   └── common/               # Shared badges, modals, charts, buttons
│       └── lib/                      # API client, auth token helpers, utilities
│
├── dataset/                          # Training datasets & corpus (PhishTank, URLhaus, Judol)
├── notebooks/                        # Jupyter notebooks detailing ML training & validation
├── scripts/                          # DevOps, DB migrations, and verification tools
└── archive/                          # Historical documentation and legacy planning
```

---

## 11. Known Limitations & Future Roadmap

1. **Local LLM Compute Overhead:** The local Qwen3 4B container requires ~6GB RAM on CPU or a dedicated NVIDIA GPU with CUDA. In resource-constrained environments, keep `--profile llm` disabled; the system degrades gracefully without breaking proxy or backend features.
2. **Proxy Root CA Trust:** For full TLS inspection on client workstations, the CA certificate generated in `centralized_proxy/certs/` must be installed into the client operating system or browser trusted root store. Unmanaged clients will see certificate warnings on intercepted HTTPS traffic.
3. **External API Rate Limits:** The employee URL scanner relies on VirusTotal public API keys by default (4 requests/minute). For high-concurrency enterprise trials, configure enterprise API keys or rely on cached URLscan results.

---
*End of Handoff. Produced for autonomous AI agents and engineering contributors.*
