# Low-Level Design (LLD) — Notora

> **Repository:** `ShivanshGarg007/Notora`  
> **Runtime:** Node.js (Express 5.1.0, Mongoose 8.13.2, Socket.IO 4.8.1, Redis 5.5.5) & React 18.3.1 (Vite 6.3.0, Tailwind CSS 4.1.8)  

---

## 1. Repository & Module Structure

```text
Notora/
├── .github/workflows/
│   └── keep-alive.yml            # 5-minute Render cold-start prevention cron
├── Bruno/Notora/                 # Bruno & Postman API test collections
├── backend/
│   ├── server.js                 # Express app, Socket.IO server, cron jobs, lifecycle
│   ├── config/
│   │   ├── db.js                 # MongoDB connection helper
│   │   └── redis.js              # RedisClient singleton with exponential backoff
│   ├── controllers/
│   │   ├── authController.js     # register, login, getCurrentUser, logout, validateCachedToken
│   │   ├── googleAuthController.js
│   │   ├── noteController.js     # CRUD + admin review + Cloudinary stream + cache
│   │   ├── ocrController.js      # performOCR, performBatchOCR (OCR.space + MD5 cache)
│   │   └── contactController.js  # sendContactEmail (Nodemailer Gmail SMTP)
│   ├── middlewares/
│   │   ├── authMiddleware.js     # Bearer JWT verification + tokenStore blacklist check
│   │   ├── adminMiddleware.js    # Checks User.role === 'admin'
│   │   ├── cache.js              # checkCache & invalidateCache Express middlewares
│   │   ├── rateLimit.js          # RateLimiter class + 8 preconfigured rateLimits
│   │   └── upload.js             # Multer memoryStorage (10 MB, PDF/DOCX/TXT)
│   ├── models/
│   │   ├── User.js               # Primary User schema (bcryptjs pre-save hook)
│   │   ├── Note.js               # Note schema + ALLOWED_SUBJECTS validator
│   │   └── chatModel.js          # Primary Message schema (room + timestamp index)
│   ├── passport/
│   │   └── google.js             # passport-google-oauth20 strategy & serialize/deserialize
│   ├── routes/
│   │   ├── authRoutes.js         # /api/auth/*
│   │   ├── googleAuthRoutes.js   # /auth/*
│   │   ├── noteRoutes.js         # /api/notes/*
│   │   ├── chatRoutes.js         # /api/chat/*
│   │   ├── ocrRoutes.js          # /api/ocr/*
│   │   ├── paymentRoutes.js      # /api/payment/*
│   │   ├── contactRoutes.js      # /api/contact/*
│   │   ├── rateLimitRoutes.js    # /api/rate-limit/*
│   │   └── healthRoutes.js       # /api/health
│   ├── scripts/
│   │   ├── cacheManager.js       # CLI tool (stats, clear, warm, list, monitor)
│   │   └── makeAdmin.js          # Utility script to promote user to admin
│   └── utils/
│       ├── cache.js              # CacheService singleton
│       ├── cloudinary.js         # Cloudinary v2 config + CloudinaryStorage
│       └── tokenStore.js         # In-memory Map blacklist with setTimeout TTL
└── frontend/
    ├── public/_redirects         # Netlify SPA fallback rewrite
    └── src/
        ├── App.jsx               # React Router route definitions
        ├── context/AuthContext.jsx # Axios interceptors, JWT/user state, localStorage
        ├── utils/analytics.js    # Google Analytics event helpers (trackUserAction)
        ├── components/           # Navbar, Chat, OCRComponent, PaymentForm, RateLimitMonitor, Guards, UI
        └── pages/                # HomePage, NotesPage, UploadPage, OCRPage, ChatPage, PremiumPage, AdminDashboard, Policy pages
```

---

## 2. Database Schema & Entity-Relationship Design

### 2.1 Entity-Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ NOTE : "uploads (uploadedBy)"
    USER ||--o{ NOTE : "reviews (reviewedBy)"
    USER ||--o{ MESSAGE : "sends (sender)"

    USER {
        ObjectId _id PK
        String name "required"
        String email "required, unique"
        String password "required, bcryptjs hash"
        Boolean isPremium "default: false"
        String role "enum: user|admin, default: user"
        ObjectId[] notes "ref: Note"
        Date createdAt
        Date updatedAt
    }

    NOTE {
        ObjectId _id PK
        String title "required"
        String content "required"
        String status "enum: pending|approved|rejected, default: pending"
        String reviewComment "default: empty"
        ObjectId reviewedBy FK "ref: User"
        Date reviewedAt
        String subject "required, validated against 6 subjects"
        String fileUrl "required (Cloudinary secure_url)"
        String cloudinaryId "required (Cloudinary public_id)"
        Boolean isPremium "default: false"
        ObjectId uploadedBy FK "ref: User, required"
        Date createdAt
        Date updatedAt
    }

    MESSAGE {
        ObjectId _id PK
        String content "required"
        ObjectId sender FK "ref: User, required"
        String senderName "required"
        String room "enum: general|doubt|kalvium|reviews, required"
        Boolean isAdmin "default: false"
        Date timestamp "default: Date.now"
        Date createdAt
        Date updatedAt
    }
```

### 2.2 Schema Specifications & Constraints
- **`User` (`backend/models/User.js`):**
  - `timestamps: true`
  - Pre-save hook hashes `password` using `bcrypt.genSalt(10)` + `bcrypt.hash()` whenever `this.isModified("password")`.
- **`Note` (`backend/models/Note.js`):**
  - `ALLOWED_SUBJECTS`: `["Java", "C++", "Web Development", "Python", "Data Structures", "Algorithms"]` (validated case-insensitively).
  - Note: `noteController.js` `reviewNote` assigns `note.adminComment`, whereas `Note.js` defines `reviewComment` and `AdminDashboard.jsx` sends `reviewComment` in the request body. Aligning the schema/controller property name (`reviewComment`) is tracked as a low-level fix.
- **`Message` (`backend/models/chatModel.js`):**
  - Compound index: `messageSchema.index({ room: 1, timestamp: -1 })` for fast chronological room queries.
  - Note: `backend/models/Message.js` and `backend/models/userModel.js` exist as legacy/alternate definitions; `server.js` and `chatRoutes.js` actively bind `chatModel.js` and `User.js`.

---

## 3. REST API Specification

### 3.1 Authentication & User Endpoints

| Method | Path | Middlewares | Request Body / Headers | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | `rateLimits.auth` | `{ name, email, password }` | `201` `{ token, user }` |
| `POST` | `/api/auth/login` | `rateLimits.auth` | `{ email, password }` | `200` `{ token, user }` |
| `POST` | `/api/auth/logout` | `rateLimits.auth` | Header `Authorization: Bearer <token>` | `200` `{ message }` |
| `GET` | `/api/auth/me` | `authMiddleware` | Header `Authorization: Bearer <token>` | `200` `{ user, _cached? }` |
| `PATCH` | `/api/auth/update-premium` | `rateLimits.general` | `{ userId, isPremium }` | `200` `{ message, user }` |
| `GET` | `/auth/google` | Passport | — | `302` Google Consent Screen |
| `GET` | `/auth/google/callback` | Passport (`session: false`) | OAuth code | `302` `${FRONTEND_URL}/auth/google/callback?token=...&user=...` |
| `GET/POST` | `/auth/logout` | — | — | `200` `{ message }` |

### 3.2 Notes Endpoints (`/api/notes`)

| Method | Path | Middlewares | Request | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/notes` | `rateLimits.notes` | Query `?subject=<subject>` | `200` `{ notes, _cached? }` (approved only) |
| `POST` | `/api/notes` | `rateLimits.notesUpload`, `authMiddleware`, `upload`, `handleMulterError` | Multipart: `file` (PDF/DOCX/TXT <=10MB), `title`, `description`, `subject`, `isPremium` | `201` `{ message, note }` (`status: "pending"`) |
| `GET` | `/api/notes/:id` | `rateLimits.notes`, `authMiddleware` | Param `id` | `200` `note` (cached 30m) |
| `PUT` | `/api/notes/:id` | `rateLimits.notesUpload`, `authMiddleware`, `upload`, `handleMulterError` | Multipart/JSON: `title`, `description`, `subject`, optional `file` | `200` `{ message, note }` |
| `DELETE` | `/api/notes/:id` | `rateLimits.notes`, `authMiddleware` | Param `id` | `200` `{ message }` (deletes Cloudinary asset + DB record) |
| `GET` | `/api/notes/admin/all` | `rateLimits.admin`, `authMiddleware`, `adminMiddleware` | Query `?status=&subject=&page=1&limit=10` | `200` `{ notes, pagination }` |
| `GET` | `/api/notes/admin/pending` | `rateLimits.admin`, `authMiddleware`, `adminMiddleware` | — | `200` `Note[]` |
| `POST` | `/api/notes/admin/review/:noteId` | `rateLimits.admin`, `authMiddleware`, `adminMiddleware` | `{ status: "approved" \| "rejected", adminComment? }` | `200` `{ message, note }` |

### 3.3 Chat, OCR, Payment, Contact & Operational Endpoints

| Method | Path | Middlewares | Request / Query / Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/chat/messages/:room` | `rateLimits.chat` | Param `room` (`general`\|`doubt`\|`kalvium`\|`reviews`) | `200` `FormattedMessage[]` |
| `DELETE` | `/api/chat/messages/:messageId` | `rateLimits.admin`, `authMiddleware`, `adminMiddleware` | Param `messageId` | `200` `{ message }` |
| `POST` | `/api/ocr/process` | `rateLimits.ocr`, `upload.single('image')` | Multipart `image` (`jpeg`/`png`/`gif`/`webp` <=5MB) | `200` `{ text, confidence, language, warning?, processedAt, _cached? }` |
| `GET` | `/api/payment/razorpay-key` | — | — | `200` `{ key }` |
| `POST` | `/api/contact` | — | `{ name, email, message }` | `200` `{ success: true }` |
| `GET` | `/api/health` | — | — | `200` `{ status, uptime, timestamp, environment, redis, mongodb, cache }` |
| `GET` | `/api/cache/health` | — | — | `200` `{ health, stats }` |
| `GET` | `/api/cache/stats` | — | — | `200` `{ memory, connected }` |
| `POST` | `/api/cache/clear` | — | `{ pattern? }` | `200` `{ message }` |
| `GET` | `/api/rate-limit/info/:type?` | `rateLimitInfo('general')` | Query `?type=` or Param `:type` | `200` `{ type, limit, windowMs, remaining, resetTime }` |
| `GET` | `/api/rate-limit/config` | — | — | `200` `{ limits, description }` |
| `GET` | `/api/rate-limit/admin/stats` | `authMiddleware`, `adminMiddleware` | — | `200` `{ totalKeys, stats, summary }` |
| `POST` | `/api/rate-limit/admin/reset` | `authMiddleware`, `adminMiddleware`, `rateLimitReset('general')` | `{ identifier, type }` | `200` `{ message }` |
| `POST` | `/api/rate-limit/admin/reset/:type` | `authMiddleware`, `adminMiddleware` | Param `type` | `200` `{ message, resetKeys }` |
| `POST` | `/api/rate-limit/admin/reset-all` | `authMiddleware`, `adminMiddleware` | — | `200` `{ message, resetKeys }` |
| `GET` | `/api/rate-limit/admin/info/:identifier` | `authMiddleware`, `adminMiddleware` | Param `identifier`, Query `?type=` | `200` `{ identifier, type, remaining, resetTime, limit, windowMs }` |

---

## 4. WebSocket (Socket.IO) Event Contract

- **Handshake Middleware (`io.use`):**
  - Client passes `{ auth: { token } }` on `io(VITE_API_URL, ...)`.
  - Server checks `cacheService.getCachedAuthToken(token)` first; on miss, verifies JWT with `JWT_SECRET` and fetches `User.findById(decoded.userId)`. Attaches `socket.user`.

| Direction | Event Name | Payload | Server Behavior |
| :--- | :--- | :--- | :--- |
| Client -> Server | `join_room` | `room: string` | Calls `socket.join(room)`; checks `cacheService.getCachedChatMessages(room)`; on miss, fetches last 50 messages sorted ascending by `timestamp` and caches for 1800s; emits `room_messages`. |
| Server -> Client | `room_messages` | `Message[]` | Delivers room message history to the joining socket. |
| Client -> Server | `send_message` | `{ content: string, room: string }` | Saves `Message` (`sender: socket.user._id`, `senderName: socket.user.name`, `isAdmin: socket.user.role === 'admin'`), calls `invalidateChatCache(room)`, and broadcasts `receive_message` to `io.to(room)`. |
| Server -> Client | `receive_message` | `{ _id, content, room, sender, senderName, isAdmin, timestamp }` | Real-time broadcast to all connected clients in `room`. |
| Server -> Client | `error` | `string` | Emitted if `join_room` or `send_message` throws. |

---

## 5. Core Services, Middlewares & Algorithms

### 5.1 Rate Limiter (`backend/middlewares/rateLimit.js`)
- **Key Formula:** `ratelimit:{type}:{identifier}:{window}` where `window = Math.floor(epochSeconds / (windowMs / 1000))`.
- **Identifier Selection:** `getIdentifier(req)` if provided; else `user:{req.user._id}` if authenticated; else `ip:{req.ip || req.connection.remoteAddress}`.
- **Configured Tiers (`defaultLimits`):**

| Type | Window (`windowMs`) | Max Requests | Tracking Scope |
| :--- | :--- | :--- | :--- |
| `general` | 15 min (`900000`) | `100` | User / IP |
| `auth` | 15 min (`900000`) | `5` | IP only |
| `notes` | 1 min (`60000`) | `30` | User / IP |
| `notesUpload` | 1 min (`60000`) | `3` | User / IP |
| `chat` | 1 min (`60000`) | `25` | User / IP |
| `ocr` | 1 min (`60000`) | `5` | User / IP |
| `admin` | 1 min (`60000`) | `100` | User / IP |
| `public` | 1 min (`60000`) | `60` | IP only |

- **HTTP Response Headers:** `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (epoch seconds), and `Retry-After` (seconds, on HTTP `429`).

### 5.2 Redis Client & CacheService (`config/redis.js`, `utils/cache.js`)
- **Reconnect Strategy:** `Math.min(Math.pow(2, retries) * 100, 30000)` ms.
- **Health Check:** `CacheService.healthCheck()` writes `health:test` (TTL 10s), reads it back, compares serialized JSON, and deletes it.
- **Cache Prefixes:** `notes:`, `users:`, `auth:`, `chat:`, `ocr:`, `subjects:`, `stats:`.
- **Note Cache Invalidation:** `invalidateNoteCache(noteId)` deletes `notes:{noteId}` and pattern `notes:list:*`.

### 5.3 Note Upload Filename & Cloudinary Stream (`controllers/noteController.js`)
- Sanitizes title: `title.trim().toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '')`.
- Appends 6-digit timestamp suffix: `publicId = ${cleanTitle}-${Date.now().toString().slice(-6)}`.
- Streams `req.file.buffer` via `streamifier.createReadStream()` into `cloudinary.uploader.upload_stream({ folder: 'notora', resource_type: 'raw', public_id, format: fileExtension })`.

### 5.4 OCR Pipeline (`controllers/ocrController.js`)
- Computes `imageHash = crypto.createHash('md5').update(req.file.buffer).digest('hex')`.
- Looks up `ocr:{imageHash}` in Redis (TTL `86400`s).
- On miss, posts `FormData` (`apikey`, `language='eng'`, `isOverlayRequired='false'`, `OCREngine='2'`, `file`) to `https://api.ocr.space/parse/image`.
- Validates `ParsedResults[0].ParsedText.trim()` length `>= 2`; flags `warning: "Low confidence in text recognition"` when `confidence < 30`.
- `performBatchOCR` processes up to **5 images**, checking cache per image before dispatching external OCR requests for uncached images.

### 5.5 In-Memory Token Store (`utils/tokenStore.js`)
- Wraps an ES6 `Map()` with `setEx(key, ttl, value)` scheduling `setTimeout(() => this.store.delete(key), ttl * 1000)` and `SIGTERM` cleanup.

---

## 6. Frontend Component & State Design

### 6.1 Routing Table (`frontend/src/App.jsx`)

| Path | Component | Guard / Navbar Visibility |
| :--- | :--- | :--- |
| `/` | `HomePage` | Public / Navbar visible |
| `/login` | `LoginPage` | Public / Navbar hidden |
| `/signup` | `SignupPage` | Public / Navbar hidden |
| `/auth/google/callback` | `GoogleCallback` | Public / Navbar hidden |
| `/notes` | `NotesPage` | Public (downloads gated for premium notes) |
| `/upload` | `UploadPage` | Login prompt in component if unauthenticated |
| `/chat` | `ChatPage` -> `Chat` | Public history read; login required for Socket.IO send |
| `/ocr` | `OCRPage` -> `OCRComponent` | Public |
| `/premium` | `PremiumPage` | Public view; login required to trigger Razorpay checkout |
| `/admin` | `AdminDashboard` | Wrapped in `AdminRoute` (`user.role === 'admin'`) |
| `/privacy-policy`, `/terms-and-conditions`, `/cancellation-and-refund`, `/shipping-and-delivery`, `/contact-us` | Policy & Contact Pages | Public |
| `*` | `Navigate to "/"` | Fallback redirect |

### 6.2 `AuthContext` (`frontend/src/context/AuthContext.jsx`)
- Creates a shared Axios instance (`baseURL: import.meta.env.VITE_API_URL`).
- **Request Interceptor:** Injects `Authorization: Bearer ${localStorage.getItem('token')}` on every request.
- **Response Interceptor:** On `401` (excluding `/api/auth/login`), clears `localStorage` (`token`, `user`) and redirects to `/login`.
- Exposes `{ user, setUser, token, setToken, loading, login, logout, api, updatePremiumStatus }`.

---

## 7. Scheduled Jobs, CLI Scripts & CI Workflows

| Mechanism | Schedule / Command | Action |
| :--- | :--- | :--- |
| `node-cron` (`server.js`) | `0 */6 * * *` | Executes `cacheService.warmNotesCache()` (caches first 100 approved notes). |
| `node-cron` (`server.js`) | `0 * * * *` | Executes `cacheService.healthCheck()` and logs warning if unhealthy. |
| `npm run cache:stats` / `clear` / `warm` / `list` / `monitor` | CLI (`backend/scripts/cacheManager.js`) | Interactive or command-line Redis cache administration. |
| `node scripts/makeAdmin.js` | Manual CLI | Promotes a target user account to `role: 'admin'`. |
| `.github/workflows/keep-alive.yml` | `*/5 * * * *` & `workflow_dispatch` | Curls `https://notora-backend.onrender.com/api/health` (`--max-time 30 --retry 2`). |

---

## 8. Environment Variables Reference

### 8.1 Backend (`backend/.env`)
- **Server & Database:** `PORT`, `NODE_ENV`, `MONGO_URI`, `REDIS_URL`, `DISABLE_CACHE`
- **Auth & Sessions:** `JWT_SECRET`, `SESSION_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `BACKEND_URL`, `FRONTEND_URL`
- **Storage & OCR:** `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `OCR_SPACE_API_KEY`
- **Payments & Email:** `RAZORPAY_KEY_ID`, `CONTACT_EMAIL_USER`, `CONTACT_EMAIL_PASS`

### 8.2 Frontend (`frontend/.env`)
- `VITE_API_URL` (Backend base URL for Axios, Fetch, and Socket.IO)
