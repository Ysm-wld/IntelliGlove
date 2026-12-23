# IntelliGlove technical reference

Detail for people running or extending the platform. Start with the [README](../README.md) for what the project is and what is still missing.

- [Architecture](#architecture)
- [Model artifact format](#model-artifact-format)
- [API](#api)
- [Repository structure](#repository-structure)
- [Configuration](#configuration)
- [Security controls](#security-controls)

> The diagrams below show the design. The live glove-to-backend link is not implemented, and the ML service does not yet compute the features the thesis classifier needs. In development, the admin Seed Tool stands in for the glove.

## Architecture

### Overview

The system follows a **four-layer distributed architecture** aligned with the separation between physical sensing, embedded processing, server-side inference, and user-facing applications:

```mermaid
graph TB
    subgraph L1["Layer 1 — Sensing"]
        GLOVE["IntelliGlove Glove\n5× Flex Sensors + MPU-6050\nESP32"]
    end

    subgraph L2["Layer 2 — Embedded"]
        FW["Glove Firmware\nADC digitisation\nSignal preprocessing\nWireless transmission"]
    end

    subgraph L3["Layer 3 — Processing"]
        API["FastAPI Backend\nport 8000 · REST + WebSocket"]
        INGEST["Ingestion Watcher\nJSON file polling ~1s"]
        ML["ML Inference Service\nport 8080 · Extra Trees .joblib"]
        PG["PostgreSQL 16\n13 tables · Alembic migrations"]
    end

    subgraph L4["Layer 4 — Application"]
        APP["Flutter Mobile App\n27 screens · Android + iOS"]
        DASH["React Admin Dashboard\nVite + TypeScript · port 5173"]
        FB["Firebase Auth\nsole cloud dependency"]
    end

    GLOVE --> FW
    FW -.->|"planned: relay writes session entries"| INGEST
    INGEST -->|"INSERT translation_history"| PG
    INGEST -->|"WebSocket push"| APP
    API -->|"POST /predict · X-Internal-API-Key"| ML
    API --> PG
    APP -->|"REST + WS · Firebase ID Token"| API
    DASH -->|"admin REST"| API
    FB -->|"ID Token verification"| API
```

### Integration Contract

The boundary between the embedded layer and the processing layer is a **per-session JSON file**. The backend's ingestion watcher polls `TRANSLATION_JSON_DIR/{session_id}.json` at ~1 second intervals, detects newly appended entries, persists them to `translation_history`, and pushes each entry to the user's open WebSocket. This design deliberately decouples the firmware and ML inference internals from the server-side platform: any process that writes to the file — the glove firmware, a BLE relay script, or the admin Seed Tool — is a valid producer.

**JSON file structure** (one file per active session, entries appended as array elements):

```json
[
  { "text": "ب",  "timestamp": "2026-06-21T10:15:03.120Z", "gestureLabel": "Ba",  "confidence": 0.97, "modelId": "arsl_v1-ab12cd34ef56" },
  { "text": "ت",  "timestamp": "2026-06-21T10:15:04.900Z", "gestureLabel": "Ta",  "confidence": 0.94, "modelId": "arsl_v1-ab12cd34ef56" },
  { "text": "ث",  "timestamp": "2026-06-21T10:15:06.310Z", "gestureLabel": "Tha", "confidence": 0.91, "modelId": "arsl_v1-ab12cd34ef56" }
]
```

- `text` — the display text shown to the user (mapped via `labels` dict)
- `timestamp` — ISO 8601 UTC, when the gesture was recognised
- `gestureLabel`, `confidence`, `modelId` — model metadata (optional; absent in admin/seed entries)

The backend **creates** the file as `[]` on `POST /sessions/start` and **deletes** it after the final DB commit on `POST /sessions/{id}/stop`. The database row is the authoritative durable record; the file is only the live ingestion buffer.

### Translation Session Lifecycle

```mermaid
sequenceDiagram
    participant A as Flutter App
    participant API as FastAPI Backend
    participant J as JSON File
    participant W as SessionWatcher
    participant DB as PostgreSQL
    participant WH as WebSocket Hub

    A->>API: POST /sessions/start
    API->>J: create {session_id}.json = []
    API->>W: asyncio.create_task(watcher)
    API-->>A: { sessionId, sessionNumber }
    A->>WH: WS /ws/translation/{uid}

    loop Live translation (~1 s poll)
        Note over J: Glove / BLE relay appends entry
        W->>J: poll file
        W->>DB: INSERT translation_history
        W->>WH: push latest entry
        WH-->>A: { type:"translation", translatedText, confidence }
    end

    A->>API: POST /sessions/{id}/stop
    API->>W: cancel watcher task
    API->>DB: flush remaining + close session
    API->>J: delete file
    API-->>A: session summary
```

### Authentication

Every non-public request carries a **Firebase ID token** (`Authorization: Bearer`). The backend verifies it with the Firebase Admin SDK on each request. The token's `uid` claim is used as the primary key to look up the corresponding PostgreSQL `users` row.

```mermaid
sequenceDiagram
    participant U as User
    participant APP as Flutter App
    participant FB as Firebase Auth
    participant BE as FastAPI Backend

    U->>APP: Email + Password (or Google OAuth)
    APP->>FB: signInWithEmailAndPassword()
    FB-->>APP: Firebase User + ID Token

    APP->>BE: POST /api/v1/auth/sync
    Note over APP,BE: Authorization: Bearer {idToken}
    BE->>FB: Firebase Admin SDK verify(idToken)
    FB-->>BE: { uid, email, email_verified }
    BE->>BE: upsert users row (PostgreSQL)
    BE-->>APP: { data: { id, name, email, role } }

    Note over APP,BE: All subsequent requests carry Bearer token
```

Two separate dependency functions enforce access tiers:
- `get_current_user` — validates token, returns `User` ORM object
- `get_current_admin` — additionally requires membership in the `admin_users` table

The WebSocket endpoint performs a token-challenge handshake with a 10-second timeout before accepting the connection, and validates that the `uid` in the URL path matches the token's `uid` claim.

### ML Inference Pipeline

The ML service is internal-only. The Flutter app never contacts it directly; the backend is the sole HTTP caller, authenticated with `X-Internal-API-Key`.

```
  ┌─────────┐  sensor frames   ┌───────────────┐  POST /predict       ┌──────────────────┐
  │  Glove  │ ───────────────► │   Backend     │ ───────────────────► │  ML service      │
  │ (BLE)   │  (JSON file)     │  (FastAPI)    │  X-Internal-API-Key  │ python_ml_service│
  └─────────┘                  │  port 8000    │ ◄─────────────────── │  port 8080       │
       │                       └───────┬───────┘  { translatedText,   │  loads .joblib   │
       │  Flutter App                  │            gestureLabel,      └──────────────────┘
       │  (phone)                      │            confidence }              │
       │                               │                                      │ reads (ro)
       ▼                               ▼                                      ▼
  ┌─────────────┐  WebSocket    ┌───────────┐                          ┌──────────┐
  │  translate  │ ◄──────────── │ Postgres  │                          │ models/  │
  │  screen     │  live entries │ history   │                          │ *.joblib │
  └─────────────┘               └───────────┘                          └──────────┘
```

**`POST /predict` contract** (ML service, port 8080):

```json
// Request  (header: X-Internal-API-Key: <key>)
{
  "modelPath": "arsl_v1.joblib",
  "rawSensorData": {
    "flex1": 0.1, "flex2": 0.2, "flex3": 0.3, "flex4": 0.4, "flex5": 0.5,
    "accelX": 0.6, "accelY": 0.7, "accelZ": 0.8,
    "gyroX":  0.9, "gyroY": 1.0, "gyroZ":  1.1
  }
}

// Response
{
  "translatedText": "ب",
  "gestureLabel":   "Ba",
  "confidence":     0.9412,
  "modelPath":      "arsl_v1.joblib"
}
```

**`POST /validate` contract** (used during admin model registration):

```json
// Request
{ "modelPath": "arsl_v1.joblib" }

// Response
{ "valid": true, "modelPath": "arsl_v1.joblib", "classes": ["Alef","Ba","Ta",...], "labels": {"Ba":"ب"} }
```

### Admin Architecture

The admin API uses a **hub-and-spoke router pattern**. A parent `APIRouter` at `/admin` includes four sub-routers as separate files (`admin_config_routes`, `admin_user_routes`, `admin_translation_routes`, `admin_seed_routes`). New administrative concerns are added as new files; the hub file is never modified. All admin actions are persisted to `audit_logs` with actor identity, action type, target, and a before/after details payload.

### Database Schema

13 PostgreSQL tables managed by Alembic with full migration history:

```mermaid
erDiagram
    users {
        UUID id PK
        string firebase_uid UK
        string email UK
        string name
        string role
        bool email_verified
        string status
    }
    devices {
        UUID id PK
        UUID user_id FK
        string device_name
        string hardware_id UK
        string connection_status
        int battery_level
        int signal_strength
        string firmware_version
    }
    sessions {
        UUID id PK
        string session_id UK
        UUID user_id FK
        UUID device_id FK
        string status
        int translated_letters_count
        float average_confidence
    }
    translation_history {
        UUID id PK
        UUID session_id FK
        UUID user_id FK
        UUID device_id FK
        jsonb raw_input
        text translated_text
        string gesture_label
        float confidence
        UUID model_id FK
    }
    models {
        UUID id PK
        string model_id UK
        string file_path UK
        string version
        string status
        bool is_active
        jsonb metadata
    }
    admin_config {
        UUID id PK
        string system_status
        UUID active_model_id FK
        jsonb service_toggles
    }
    analytics_data { UUID id PK }
    practice_signs { UUID id PK }
    practice_mode_data { UUID id PK }
    health_monitor_data { UUID id PK }
    smart_house_data { UUID id PK }
    feedback_reports { UUID id PK }
    audit_logs { UUID id PK }

    users ||--o{ devices : owns
    users ||--o{ sessions : initiates
    sessions ||--o{ translation_history : contains
    models ||--o{ translation_history : produced_by
    admin_config }o--|| models : active_model
```

### Model Deployment Workflow

```mermaid
flowchart LR
    A["1. Place .joblib\nin models/"] --> B["2. Admin Dashboard\nSystem & Models"]
    B --> C["3. POST /admin/models\nregister record"]
    C --> D["4. Validate\nPOST /admin/models/{id}/validate"]
    D --> E["5. Activate\nPOST /admin/models/{id}/activate\n⚠ system must be OFF"]
    E --> F["6. Toggle system ON\nPATCH /admin/config/system-status"]
    F --> G["✅ Live translation active\nAll /ml/translate calls\nroute through active model"]
```

## Model artifact format

The ML inference service (`python_ml_service/`) accepts `.joblib` files in two formats:

```python
# Option A — bundle (recommended)
{
    "model": <fitted ExtraTreesClassifier>,   # must expose predict_proba() and classes_
    "labels": {"gesture_class": "display text", ...}
}

# Option B — bare estimator
<fitted ExtraTreesClassifier>   # label lookup falls back to raw class_ strings
```

The `ModelRegistry` checks `mtime_ns` on each call and reloads from disk only when the artifact has changed — enabling zero-downtime model hot-swaps without restarting the service.

**Pre-flight validation** (run before registering any artifact):

```python
import joblib
b = joblib.load("arsl_v1.joblib")
m = b["model"] if isinstance(b, dict) else b
assert callable(getattr(m, "predict_proba", None)) and hasattr(m, "classes_")
probs = m.predict_proba([[0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0, 1.1]])[0]
print("classes:", list(m.classes_))
print("top-1  :", m.classes_[probs.argmax()])
```

> **Version pinning**: The ML service targets **scikit-learn 1.7.0 + joblib 1.5.1** (`python_ml_service/requirements.txt`). Pickled sklearn estimators are not guaranteed to load across minor versions — train and export with the same versions.

## API

All endpoints are prefixed `/api/v1`. Every response follows a consistent envelope:

```json
{ "data": { ... } }
{ "code": "SNAKE_CASE_ERROR", "message": "...", "details": null, "requestId": "uuid" }
```

**Endpoint groups:**

| Group | Methods | Path pattern |
|:---|:---|:---|
| Identity | `POST GET PATCH` | `/auth/sync` · `/me` |
| Devices | `GET POST PATCH DELETE` | `/devices` · `/devices/{id}` · `/devices/provision` |
| Sessions | `POST GET` | `/sessions/start` · `/sessions/{id}/stop` · `/sessions` |
| Translation | `POST GET DELETE` | `/ml/translate` · `/translations` · `/translations/history` |
| WebSocket | persistent | `WS /ws/translation/{uid}` |
| Analytics | `GET` | `/analytics?range=day\|week\|month` |
| Health | `GET` | `/health-monitor` |
| Smart home | `GET POST PATCH DELETE` | `/smart-house` · `/smart-house/{id}` |
| Practice | `GET POST` | `/practice-mode` · `/practice-mode/results` |
| Firmware | `GET` | `/firmware/devices/{id}` |
| Alerts | `GET PATCH POST` | `/alerts` · `/alerts/{id}/read` · `/alerts/read-all` |
| Reports | `POST` | `/reports` |
| Service status | `GET` | `/service-status` |
| Admin — config | `GET PATCH` | `/admin/config` · `/admin/config/system-status` · `/admin/config/services` |
| Admin — models | `GET POST PATCH POST POST` | `/admin/models` · `/admin/models/{id}` · activate · validate |
| Admin — users | `GET PATCH` | `/admin/users` · `/admin/users/{id}/status` |
| Admin — seed | `POST POST GET PATCH` | `/admin/seed` · `/admin/seed/wipe` · `/admin/testing/demo-glove` |
| Admin — audit | `GET` | `/admin/audit-logs` |

Full interactive documentation is available at `http://localhost:8000/docs` when running locally.

## Repository structure

```
intelliglove/
│
├── lib/                              # Flutter mobile application
│   ├── main.dart                     # Entry point · DI wiring · GoRouter
│   ├── app_routes.dart               # Typed route constants
│   ├── screens/                      # 27 screens
│   │   ├── translate_screen.dart         # Live translation (WebSocket + TTS)
│   │   ├── analytics_screen.dart         # Day / Week / Month gesture analytics
│   │   ├── practice_mode_screen.dart     # Guided sign practice with scoring
│   │   ├── sos_screen.dart               # GPS-attached emergency alert
│   │   ├── smart_home_screen.dart        # Gesture-controlled IoT devices
│   │   ├── health_screen.dart            # Biometric data display
│   │   ├── devices_screen.dart           # Glove device management
│   │   ├── device_pairing_screen.dart    # BLE pairing flow
│   │   └── ...
│   ├── services/                     # 22 ChangeNotifier controllers
│   │   ├── translation_controller.dart   # Session lifecycle · WS · TTS
│   │   ├── auth_provider.dart
│   │   ├── pairing_controller.dart       # 4-second device poll
│   │   ├── sos_controller.dart
│   │   └── ...
│   ├── repositories/                 # 15 repository interfaces + implementations
│   │   ├── backend_repositories.dart     # All HTTP calls (15 s timeout)
│   │   └── firebase_auth_repository.dart
│   ├── models/                       # 8 domain model classes
│   ├── components/                   # 19 shared UI widgets
│   └── theme/                        # Light / dark / system theme
│
├── backend/                          # FastAPI backend
│   ├── app/
│   │   ├── main.py                   # App factory · lifespan · middleware
│   │   ├── models.py                 # 13 SQLAlchemy ORM models
│   │   ├── ingestion.py              # WebSocketHub + SessionWatcher
│   │   ├── ml_client.py              # HTTP client for ML service
│   │   ├── firebase_identity.py      # Firebase Admin SDK token verification
│   │   ├── errors.py                 # Unified error envelope + exception handlers
│   │   ├── dependencies.py           # get_current_user / get_current_admin
│   │   ├── system_config.py          # AdminConfig singleton + require_service()
│   │   ├── auth_routes.py
│   │   ├── core_routes.py            # Devices · sessions · alerts · firmware
│   │   ├── translation_routes.py
│   │   ├── feature_routes.py         # Analytics · health · smart-home · practice
│   │   ├── report_routes.py
│   │   ├── ws_routes.py
│   │   ├── admin_routes.py           # Hub router
│   │   ├── admin_config_routes.py    # System status · model registry
│   │   ├── admin_user_routes.py
│   │   ├── admin_translation_routes.py
│   │   └── admin_seed_routes.py      # Demo data · demo-glove simulation
│   ├── alembic/versions/             # 3 migration files
│   ├── tests/                        # pytest integration tests
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   └── Dockerfile                    # Non-root appuser · healthcheck
│
├── python_ml_service/                # Standalone inference microservice
│   ├── main.py                       # /health · /validate · /predict
│   ├── model_registry.py             # .joblib loader · mtime hot-reload
│   ├── schemas.py                    # Pydantic I/O types
│   └── Dockerfile
│
├── admin_dashboard/                  # React 19 + TypeScript admin SPA
│   └── src/
│       ├── App.tsx                   # Shell · Firebase auth · sidebar routing
│       ├── api.ts                    # Typed fetch wrapper
│       └── pages/
│           ├── SystemControl.tsx         # System on/off · model activation
│           ├── Services.tsx              # Per-feature service toggles
│           ├── AuditLog.tsx              # Admin action history
│           ├── SeedTool.tsx              # Demo data · demo-glove toggle
│           ├── LiveTranslation.tsx       # Real-time session monitor
│           └── ...
│
├── models/                           # ML artifacts — gitignored; deploy via release
├── docs/                             # This reference and README images
├── docker-compose.yml                # 4-service local stack
├── .env.example                      # Documented environment template
└── .github/workflows/ci.yml          # Parallel CI: backend · dashboard · Flutter
```

## Configuration

Copy `.env.example` to `.env` and populate:

| Variable | Required | Default | Description |
|:---|:---:|:---|:---|
| `POSTGRES_PASSWORD` | ✅ | — | PostgreSQL password |
| `DATABASE_URL` | — | auto-composed | Full psycopg3 connection string |
| `FIREBASE_PROJECT_ID` | ✅ | — | Firebase project ID |
| `FIREBASE_CREDENTIALS_PATH` | — | — | Service account JSON (production) |
| `DEVELOPMENT_AUTH_BYPASS` | — | `true` | Enable `testing`/`1234` dev login |
| `REQUIRE_VERIFIED_EMAIL` | — | `true` | Reject unverified Firebase accounts |
| `ML_SERVICE_URL` | — | `http://localhost:8080` | ML service endpoint |
| `ML_INTERNAL_API_KEY` | — | `` | Shared secret — backend → ML |
| `MODEL_DIR` | — | `../models` | `.joblib` artifact directory |
| `TRANSLATION_JSON_DIR` | — | `./translation_output` | Per-session JSON buffer directory |
| `TRANSLATION_POLL_INTERVAL` | — | `1.0` | Watcher poll interval (seconds) |
| `CORS_ORIGINS` | — | localhost | Comma-separated allowed origins |
| `RATE_LIMIT_ENABLED` | — | `false` | Per-IP rate limiting |
| `RATE_LIMIT_REQUESTS` | — | `120` | Max requests per window |
| `RATE_LIMIT_WINDOW_SECONDS` | — | `60` | Rate limit window (seconds) |
| `VITE_API_BASE_URL` | ✅ (admin) | — | Backend URL baked into admin JS bundle |
| `VITE_FIREBASE_*` | ✅ (admin) | — | Firebase SDK config for admin dashboard |

## Security controls

| Control | Implementation |
|:---|:---|
| Authentication | Firebase ID token verified per-request via Firebase Admin SDK |
| Authorisation | `get_current_user` / `get_current_admin` FastAPI dependencies; role check + `admin_users` table membership |
| WebSocket auth | Token-challenge handshake with 10 s deadline; `uid` path param cross-checked against token claim |
| Email verification | `REQUIRE_VERIFIED_EMAIL=true` rejects unverified accounts at the dependency layer |
| ML service isolation | `python_ml_service` is internal-only; clients never contact it directly; authenticated via `X-Internal-API-Key` |
| Rate limiting | In-memory per-IP limiter (120 req / 60 s); auto-enabled outside development environment |
| CORS | Configurable allow-list; `localhost:*` pattern permitted in dev/test |
| Private Network Access | `Access-Control-Allow-Private-Network` header set for LAN clients |
| Container hardening | Backend runs as non-root `appuser`; Docker healthcheck on `/health` |
| Audit trail | Every admin action persisted to `audit_logs` with actor, action type, target ID, and before/after payload |
| Request tracing | `X-Request-ID` header attached to every request and included in all error responses |
