# High-Level Design (HLD) — Notora

> **System Name:** Notora  
> **Architecture Style:** Modular Monolith MERN Application + Real-Time WebSocket Server + Redis Cache-Aside & Rate Limiter  
> **Repository:** `ShivanshGarg007/Notora`  

---

## 1. Architectural Overview

Notora follows a decoupled **Client–Server + Event-Driven** architecture built on the MERN stack:
- **Presentation Tier:** A React 18 + Vite Single Page Application (SPA) styled with Tailwind CSS and Radix UI primitives, deployed on **Netlify**.
- **Application & Real-Time Tier:** A Node.js + Express 5 REST API sharing an HTTP server with a **Socket.IO** WebSocket engine, deployed on **Render**.
- **Data & Caching Tier:** **MongoDB Atlas** (via Mongoose ODM) as the primary system of record, paired with **Redis** for low-latency cache-aside reads and fixed-window API rate limiting.
- **External Integrations:** **Cloudinary** (binary/raw note storage), **OCR.space** (text extraction), **Google OAuth 2.0** (federated login), **Razorpay** (premium upgrade checkout), **Gmail SMTP / Nodemailer** (contact emails), and **Google Analytics** (telemetry).

---

## 2. System Context & Component Architecture

```mermaid
flowchart TD
    User["Student / Contributor / Admin Browser"]

    subgraph Frontend["Frontend SPA (Netlify / Vite + React 18)"]
        SPA["React Router SPA + AuthContext"]
        WSClient["Socket.IO Client"]
        GA["Google Analytics (gtag)"]
    end

    subgraph Backend["Backend Service (Render / Node.js + Express 5)"]
        HTTP["Express REST API"]
        IO["Socket.IO Server (JWT Handshake)"]
        AuthMW["Auth / Admin / RateLimit Middlewares"]
        CacheSvc["CacheService & Cron Jobs"]
        UploadMW["Multer Memory Buffers"]
    end

    subgraph Data["Data & Cache Layer"]
        Mongo[("MongoDB Atlas\nUsers, Notes, Messages")]
        Redis[("Redis\nCache + Rate Limits")]
    end

    subgraph External["External Cloud Services"]
        Cloudinary["Cloudinary\nRaw Files: PDF / DOCX / TXT"]
        OCRSpace["OCR.space API v2\nImage-to-Text"]
        GoogleOAuth["Google OAuth 2.0"]
        Razorpay["Razorpay Checkout"]
        SMTP["Gmail SMTP (Nodemailer)"]
    end

    GHA["GitHub Actions\nKeep-Alive Cron (*/5 min)"]

    User --> SPA
    SPA -->|"HTTPS REST + Bearer JWT"| HTTP
    WSClient <-->|"WSS / WebSocket Events"| IO
    SPA --> GA
    SPA -->|"Checkout Modal"| Razorpay

    HTTP --> AuthMW
    AuthMW --> Redis
    HTTP --> CacheSvc
    CacheSvc --> Redis
    HTTP --> Mongo
    IO --> Mongo
    IO --> CacheSvc

    HTTP --> UploadMW
    UploadMW -->|"Streamifier Upload"| Cloudinary
    UploadMW -->|"Multipart POST"| OCRSpace
    HTTP <-->|"Passport Strategy"| GoogleOAuth
    HTTP -->|"Contact Mail"| SMTP

    GHA -->|"GET /api/health"| HTTP
```

---

## 3. Deployment & Infrastructure Topology

| Layer | Platform / Provider | Responsibilities & Configuration |
| :--- | :--- | :--- |
| **Frontend Hosting** | **Netlify** (`shivansh-notora.netlify.app`, `notora.netlify.app`) | Serves static Vite bundle (`frontend/dist`); `frontend/public/_redirects` rewrites client routes to `index.html`. |
| **Backend Compute** | **Render** (`notora-backend.onrender.com`) | Hosts `backend/server.js` binding Express + Socket.IO on `process.env.PORT || 5000`. |
| **Cold-Start Keep-Alive** | **GitHub Actions** (`.github/workflows/keep-alive.yml`) | Scheduled every 5 minutes (`*/5 * * * *`) to curl `GET /api/health` with a 30s timeout and 2 retries. |
| **Primary Database** | **MongoDB Atlas** | Stores `User`, `Note`, and `Message` collections via Mongoose (`MONGO_URI`). Startup exits if connection fails. |
| **In-Memory Store / Cache** | **Redis** (`REDIS_URL`) | Stores cached notes, user profiles, auth tokens, chat room messages, OCR hashes, and `ratelimit:*` counters. Degrades gracefully if unavailable. |
| **Object Storage** | **Cloudinary** | Stores uploaded study files (`pdf`, `docx`, `txt`) in folder `notora` under `resource_type: "raw"`. |

---

## 4. Core Subsystem Architectures & Data Flows

### 4.1 Authentication & Authorization Subsystem
Notora supports two authentication flows that converge on a unified **7-day JWT** (`JWT_SECRET`):
1. **Email/Password Flow:** `POST /api/auth/register` or `POST /api/auth/login` verifies credentials with `bcryptjs`, signs a JWT containing `{ userId }`, and returns `{ token, user }`.
2. **Google OAuth 2.0 Flow:** `GET /auth/google` delegates to Passport (`passport-google-oauth20`). On callback (`/auth/google/callback`), the user is looked up or created in MongoDB, a 7-day JWT is minted, and the browser is redirected to `${FRONTEND_URL}/auth/google/callback?token=...&user=...`, where `GoogleCallback.jsx` hydrates `AuthContext` and `localStorage`.
3. **Logout & Token Invalidation:** `POST /api/auth/logout` decodes the JWT expiry and stores `blacklist_<token>` in `tokenStore` (in-memory `Map` with TTL eviction). `authMiddleware` checks this blacklist on every protected request.

```mermaid
sequenceDiagram
    participant C as React Client
    participant API as Express Auth Router
    participant G as Google OAuth 2.0
    participant DB as MongoDB
    participant TS as TokenStore (Memory)

    alt Email / Password Login
        C->>API: POST /api/auth/login { email, password }
        API->>DB: User.findOne({ email })
        API->>API: bcrypt.compare() & jwt.sign(7d)
        API-->>C: 200 { token, user }
    else Google OAuth 2.0
        C->>API: GET /auth/google
        API->>G: Redirect to Google Consent
        G-->>API: GET /auth/google/callback
        API->>DB: Find or create User
        API-->>C: 302 /auth/google/callback?token=...&user=...
    end

    C->>API: POST /api/auth/logout (Bearer JWT)
    API->>TS: setEx("blacklist_" + token, remainingTTL, "true")
    API-->>C: 200 Logout successful
```

### 4.2 Note Upload, Moderation & Cache-Aside Retrieval
Notes undergo a strict **human-in-the-loop moderation lifecycle**:
1. **Upload:** Authenticated user submits multipart form data (`file`, `title`, `description`, `subject`, `isPremium`) to `POST /api/notes`. Multer validates MIME type (`pdf`, `docx`, `txt`) and 10 MB limit in memory, then streams the buffer via `streamifier` to Cloudinary (`raw` resource).
2. **Persistence:** A `Note` document is created with `status: "pending"` and linked to `User.notes`. Related note caches are invalidated.
3. **Admin Review:** Admins view pending items (`GET /api/notes/admin/pending`) and call `POST /api/notes/admin/review/:noteId` with `approved` or `rejected`. Cache invalidation ensures newly approved notes appear immediately.
4. **Public Read Path (Cache-Aside):** `GET /api/notes` checks Redis (`notes:list:all` or `notes:list:{subject}`). On cache miss, it queries MongoDB for `{ status: "approved" }`, populates `uploadedBy`, caches for 15 minutes, and returns `{ notes }`.

```mermaid
sequenceDiagram
    participant U as Contributor
    participant API as Express / NoteController
    participant CL as Cloudinary
    participant DB as MongoDB
    participant R as Redis Cache
    participant A as Admin

    U->>API: POST /api/notes (Multipart PDF/DOCX/TXT)
    API->>CL: upload_stream(buffer, folder="notora")
    CL-->>API: { secure_url, public_id }
    API->>DB: Save Note (status="pending") & push to User.notes
    API->>R: invalidateNoteCache(noteId)
    API-->>U: 201 Note uploaded (pending review)

    A->>API: POST /api/notes/admin/review/:noteId { status: "approved" }
    API->>DB: Update status, reviewedBy, reviewedAt
    API->>R: invalidateNoteCache(noteId)

    U->>API: GET /api/notes
    API->>R: GET notes:list:all
    alt Cache Hit
        R-->>API: Cached Notes[]
    else Cache Miss
        API->>DB: Note.find({ status: "approved" })
        API->>R: SETEX notes:list:all (900s)
    end
    API-->>U: 200 { notes }
```

### 4.3 OCR Digitization Subsystem
1. Client uploads an image (`JPEG`, `PNG`, `GIF`, `WEBP` <= 5 MB) to `POST /api/ocr/process`.
2. `ocrController.js` computes an **MD5 digest** of `req.file.buffer`.
3. Redis is queried for `ocr:{imageHash}`. On cache hit, the stored result is returned immediately with `_cached: true`.
4. On cache miss, the image buffer is forwarded via `multipart/form-data` to `https://api.ocr.space/parse/image` using `OCREngine=2` (optimized for handwriting).
5. Extracted text and confidence metadata are cached in Redis for **24 hours (86,400s)** and returned to the user.

### 4.4 Real-Time Community Chat Subsystem
Chat operates over **both** WebSocket (live messaging) and REST (initial fetch / moderation):
1. **Handshake Authentication:** Socket.IO `io.use()` middleware extracts `socket.handshake.auth.token`, checks Redis `auth:{token}` cache, or verifies JWT via `User.findById()`.
2. **Joining Rooms (`join_room`):** Socket joins one of the 4 rooms (`general`, `doubt`, `kalvium`, `reviews`), checks Redis `chat:{room}`, and falls back to MongoDB (`Message.find({ room }).sort({ timestamp: 1 }).limit(50)`), caching the result for 30 minutes.
3. **Sending Messages (`send_message`):** Persists the `Message` document (automatically tagging `isAdmin: user.role === "admin"`), invalidates `chat:{room}` in Redis, and broadcasts `receive_message` to all sockets in that room via `io.to(room).emit(...)`.
4. **Moderation:** Admins can delete messages via `DELETE /api/chat/messages/:messageId`.

### 4.5 Premium Upgrade & Payment Subsystem
1. User navigates to `/premium` and initiates an upgrade.
2. Frontend dynamically loads `https://checkout.razorpay.com/v1/checkout.js` and fetches the public key from `GET /api/payment/razorpay-key`.
3. Upon Razorpay checkout success handler execution, the client calls `PATCH /api/auth/update-premium` with `{ userId, isPremium: true }`, updating MongoDB and refreshing `AuthContext` + `localStorage`.

---

## 5. Caching & Rate Limiting Strategy

### 5.1 Redis Cache-Aside & Warming Architecture
- **Connection Resilience:** `RedisClient` (`backend/config/redis.js`) uses exponential backoff (`min(2^retries * 100ms, 30,000ms)`) and never crashes the Node.js process on disconnect.
- **Cache Warming:**
  - **Startup:** Non-blocking `setImmediate()` warms `notes:list:all` (up to 100 approved notes) if empty.
  - **Scheduled (`node-cron`):** Runs `warmNotesCache()` every **6 hours** (`0 */6 * * *`) and `healthCheck()` every **1 hour** (`0 * * * *`).
- **TTL Policy:**

| Domain | Key Pattern | TTL |
| :--- | :--- | :--- |
| Individual Note | `notes:{noteId}` | 30 min (1,800s) |
| Notes Catalog | `notes:list:all`, `notes:list:{subject}` | 15 min (900s) |
| User Profile | `users:{userId}` | 1 hour (3,600s) |
| Auth Token | `auth:{token}` | 7 days (604,800s) |
| Chat Room History | `chat:{roomId}` | 30 min (1,800s) |
| OCR Image Result | `ocr:{md5Hash}` | 24 hours (86,400s) |

### 5.2 Fixed-Window Redis Rate Limiting
- Implemented in `backend/middlewares/rateLimit.js` using `ratelimit:{type}:{identifier}:{window}` keys with atomic `INCR` + `EXPIRE`.
- **Fail-Open Design:** If Redis is offline, requests are allowed through with warning logs rather than causing a service outage.
- **Admin Visibility:** `RateLimitMonitor` in `/admin` consumes `/api/rate-limit/admin/stats` and exposes reset controls.

---

## 6. Security, Observability & Fault Tolerance

### 6.1 Security Controls
- **CORS Allowlist:** Configured for `http://localhost:5173`, `https://shivansh-notora.netlify.app`, `https://notora-backend.onrender.com`, and `https://notora.netlify.app` with `credentials: true`.
- **Credential Protection:** Passwords hashed via `bcryptjs` (salt rounds = 10); JWT signed with `JWT_SECRET`.
- **Input & Upload Bounds:** Multer memory storage caps uploads at 10 MB (notes) and 5 MB (OCR images) with strict MIME filtering.
- **Role Guards:** `adminMiddleware` verifies `user.role === 'admin'` against MongoDB on privileged routes.

### 6.2 Observability & Graceful Shutdown
- **Health Probes:** `GET /api/health` returns HTTP `200` with `{ status: "ok" | "degraded", uptime, mongodb, redis, cache }` for Render and GitHub Actions monitoring.
- **Cache Diagnostics:** `/api/cache/health` and `/api/cache/stats` expose Redis memory info and round-trip read/write verification.
- **Graceful Shutdown:** `SIGTERM` and `SIGINT` handlers cleanly close the Redis connection before process exit.

---

## 7. Architectural Trade-offs & Hardening Recommendations

1. **In-Memory Token Blacklist (`tokenStore.js`) vs. Redis:** Currently, `POST /api/auth/logout` blacklists tokens in a local `Map`, meaning blacklists are lost on server restart and not shared across replicas. Moving token blacklisting to `cacheService` / Redis resolves this.
2. **Unauthenticated Cache & Premium Endpoints:**
   - `POST /api/cache/clear` in `server.js` is documented as admin-only but currently lacks `authMiddleware` and `adminMiddleware`.
   - `PATCH /api/auth/update-premium` currently accepts `{ userId, isPremium }` without `authMiddleware` or server-side Razorpay signature (`razorpay_signature`) verification. Adding HMAC verification (`RAZORPAY_KEY_SECRET`) is critical before production billing.
3. **Single-Instance Socket.IO:** Socket.IO currently uses the default in-memory adapter. Scaling backend horizontally beyond 1 instance will require `@socket.io/redis-adapter`.
4. **In-Controller vs. Middleware Consistency:** `authRoutes.js` defines inline `/login` and `/register` handlers rather than calling `authController.js`, leading to slight divergence in JWT payload claims (`{ userId }` vs `{ id }`) and cache population. Consolidating onto `authController` will unify behavior.
