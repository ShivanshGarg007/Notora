# Product Requirements Document (PRD) — Notora

> **Product Name:** Notora  
> **Version:** 1.0  
> **Repository:** `ShivanshGarg007/Notora`  
> **Author:** Shivansh Garg  
> **Last Updated:** December 2026  

---

## 1. Executive Summary & Vision

**Notora** is a full-stack MERN (MongoDB, Express.js, React.js, Node.js) collaborative learning and study-companion web application built to streamline how students organize, digitize, share, and discover lecture notes. By combining moderated academic note sharing, Optical Character Recognition (OCR) for physical/handwritten notes, subject-oriented real-time peer chat rooms, and a freemium content model, Notora aims to make academic collaboration faster, structured, and accessible across devices.

---

## 2. Problem Statement

Students frequently struggle with:
1. **Fragmented Study Materials:** Lecture notes are scattered across messaging apps, local folders, and physical notebooks without subject categorization or quality vetting.
2. **Undigitized Handwritten Notes:** Physical notebook pages cannot be searched, copied, or easily edited into digital study guides.
3. **Isolated Learning:** Learners lack dedicated, real-time spaces tied to their study platform to clarify doubts and discuss concepts with peers and moderators.
4. **Unverified Content Quality:** Open note-sharing repositories often suffer from spam, mislabeled subjects, or low-quality uploads without an editorial approval workflow.

---

## 3. Target Audience & User Personas

| Persona | Description | Primary Goals | Key Pain Points Solved |
| :--- | :--- | :--- | :--- |
| **Free Student (Learner)** | College or self-taught CS/engineering student seeking study resources | Browse, search, filter, and download approved free notes; ask questions in chat; digitize personal notebook photos via OCR | Disorganized resources; unreadable handwritten notes; lack of quick peer Q&A |
| **Content Contributor** | Student or educator sharing lecture notes | Upload structured PDF/DOCX/TXT notes by subject; optionally mark notes as premium | No central place to publish notes with clear subject tagging and moderation status |
| **Premium Subscriber** | Dedicated learner upgrading for full catalog access | Download gated premium notes, unlock advanced features, and study without limits | Paywall friction; fragmented premium study materials |
| **Admin / Moderator** | Platform maintainer overseeing content & system health | Review pending uploads (approve/reject with comments), moderate chat rooms, monitor & reset API rate limits | Preventing spam/low-quality uploads; managing abuse and platform stability |

---

## 4. Product Goals & Success Metrics (KPIs)

### 4.1 Business & Product Goals
- Provide a single hub for curated technical lecture notes across core computer science subjects.
- Digitize physical study materials accurately using OCR with minimal latency.
- Foster active peer-to-peer learning through persistent, moderated real-time chat rooms.
- Sustain platform operations through a tiered Freemium / Premium subscription model.

### 4.2 Measurable KPIs (Aligned with Built-in Analytics & Telemetry)
- **User Acquisition & Auth:** Signups and logins segmented by method (`email/password` vs. `Google OAuth`) tracked via Google Analytics (`trackUserAction.login`, `signup`).
- **Content Engagement:** Note views (`view_note`), downloads (`download_note`), uploads (`upload_note`), and search queries (`search_notes`).
- **Moderation Throughput:** Percentage of pending notes reviewed and approved/rejected within target SLA (24–48 hours stated in upload guidelines).
- **OCR Adoption:** Images processed (`process_image`) and Redis OCR cache hit rate (avoiding redundant external API calls).
- **Community Activity:** Chat room joins (`join_chat_room`) and messages sent (`send_message`) across active rooms.
- **Monetization Conversion:** Premium upgrade clicks (`upgrade_premium`) and blocked premium content views (`view_premium_content`).
- **Platform Reliability:** API uptime via `/api/health`, Redis cache health, and rate-limit enforcement accuracy (`429` blocks vs. legitimate traffic).

---

## 5. Functional Requirements

### 5.1 Authentication & User Management (FR-1)
- **FR-1.1 Registration & Login:** Users must be able to register with `name`, `email`, and `password` and log in with email/password. Passwords must be hashed using `bcryptjs` before persistence.
- **FR-1.2 Google OAuth 2.0:** Users must be able to sign up/sign in via Google OAuth (`/auth/google` and `/auth/google/callback`), automatically creating or updating their user record and issuing a 7-day JWT.
- **FR-1.3 Session & Logout:** Authenticated requests must carry a `Bearer <JWT>` token. Logout (`POST /api/auth/logout`) must blacklist the token for its remaining TTL, and the client must clear `localStorage` session state.
- **FR-1.4 Role-Based Access Control (RBAC):** Users have roles (`user`, `admin`) and an `isPremium` boolean flag. Admin routes (`/admin`, `/api/notes/admin/*`, `/api/rate-limit/admin/*`, `DELETE /api/chat/messages/:messageId`) must restrict access to `admin` users only.
- **FR-1.5 Current User Profile:** `GET /api/auth/me` must return the authenticated user's profile (`id`, `name`, `email`, `role`, `isPremium`).

### 5.2 Note Management & Moderation Workflow (FR-2)
- **FR-2.1 Note Upload:** Authenticated users can upload notes (`POST /api/notes`) with:
  - **File:** `PDF`, `DOCX`, or `TXT` up to **10 MB** (stored in Cloudinary).
  - **Metadata:** `title` (min 3 chars), `description`/`content` (min 5 chars), `subject` (validated against allowed list: `Java`, `C++`, `Web Development`, `Python`, `Data Structures`, `Algorithms`), and `isPremium` toggle.
- **FR-2.2 Editorial Moderation Lifecycle:**
  - Newly uploaded notes default to `status: "pending"`.
  - Only notes with `status: "approved"` are returned to the public catalog (`GET /api/notes`).
  - Admins can list pending notes (`GET /api/notes/admin/pending`), view paginated all-status notes (`GET /api/notes/admin/all`), and approve or reject notes (`POST /api/notes/admin/review/:noteId`) with review metadata (`reviewedBy`, `reviewedAt`, `reviewComment`).
- **FR-2.3 Discovery, Filtering & Sorting:**
  - Users can browse approved notes on `/notes`, search by title, filter by subject, and sort by Latest (`date`), Most Downloaded (`downloads`), or Highest Rated (`rating`).
- **FR-2.4 Note Update & Deletion:** Authenticated users/owners can update (`PUT /api/notes/:id`) or delete (`DELETE /api/notes/:id`) notes, cleaning up associated Cloudinary assets and user references.
- **FR-2.5 Download & Premium Gating:**
  - Free notes are downloadable directly via their Cloudinary URL.
  - Premium notes (`isPremium: true`) require `user.isPremium === true` (or `admin` role); non-premium users attempting to download are redirected to `/premium`.

### 5.3 OCR Text Extraction (FR-3)
- **FR-3.1 Image Upload:** Users can upload an image (`JPEG`, `PNG`, `GIF`, `WEBP`, max **5 MB**) via `/ocr` (`POST /api/ocr/process`).
- **FR-3.2 Text Extraction:** The backend extracts English text using the OCR.space API (`OCREngine=2`, optimized for handwritten and printed text) and returns `text`, `confidence`, `language`, and `processedAt`.
- **FR-3.3 Quality Feedback:** If OCR confidence is below `30`, a low-confidence warning is returned. If no readable text is detected, a `400` error with actionable guidance is returned.
- **FR-3.4 Deduplication Caching:** Identical images (identified via MD5 buffer hash) must be served from Redis cache (24-hour TTL) to minimize latency and external API quota usage.
- **FR-3.5 Batch Processing Support:** Backend controller supports batch OCR (`performBatchOCR`, up to 5 images per request) with per-image cache lookup.

### 5.4 Real-Time Community Chat (FR-4)
- **FR-4.1 Subject/Topic Rooms:** Support four dedicated rooms:
  - `general` (General)
  - `doubt` (Doubt Clarification)
  - `kalvium` (Kalvium Students)
  - `reviews` (Reviews)
- **FR-4.2 Real-Time Messaging:** Authenticated users connect via Socket.IO with JWT handshake authentication, join rooms (`join_room`), receive recent message history (`room_messages`, up to 50 messages), and send/receive messages in real time (`send_message` / `receive_message`).
- **FR-4.3 Message History & Persistence:** Messages are persisted in MongoDB (`Message` collection in `chatModel.js`) and also fetchable via REST (`GET /api/chat/messages/:room`).
- **FR-4.4 Admin Identification & Moderation:** Messages sent by admins are flagged with `isAdmin: true` and visually highlighted in the UI. Admins can delete inappropriate messages (`DELETE /api/chat/messages/:messageId`).
- **FR-4.5 Unauthenticated Viewing Guard:** Unauthenticated visitors can view room feeds via REST, while sending messages prompts login.

### 5.5 Premium Tiers & Payments (FR-5)
- **FR-5.1 Pricing Plans Presentation (`/premium`):**
  - **Free Plan (₹0/forever):** Access to free notes, basic search, community chat, limited monthly downloads.
  - **Premium Plan (₹199/month displayed; ₹1 test-mode checkout):** Access to all premium notes, advanced filters, priority chat support, unlimited downloads, offline access, ad-free experience.
  - **Pro Plan (₹499/month — Coming Soon):** Everything in Premium plus 1-on-1 tutoring, custom note requests, API access, dedicated support.
- **FR-5.2 Razorpay Integration:** Clicking "Upgrade Now" loads Razorpay Checkout (`https://checkout.razorpay.com/v1/checkout.js`) using the key from `GET /api/payment/razorpay-key`. On payment completion, the client invokes `PATCH /api/auth/update-premium` to set `isPremium: true` and updates local auth state.

### 5.6 Admin Dashboard & Operations (FR-6)
- **FR-6.1 Content Moderation Tab:** Pending review queue with Approve / Reject actions and optional review comment; full history list of all notes with status badges.
- **FR-6.2 Rate Limit Monitor Tab (`RateLimitMonitor`):** Real-time view of active Redis rate-limit keys, per-type request summaries, limit configuration reference, and one-click reset actions (per-identifier, per-type, or global reset).

### 5.7 Support, Legal Compliance & UX (FR-7)
- **FR-7.1 Contact Form:** `/contact-us` submits `name`, `email`, and `message` to `POST /api/contact`, dispatching an email via Nodemailer.
- **FR-7.2 Policy Pages:** Dedicated pages for Privacy Policy (`/privacy-policy`), Terms & Conditions (`/terms-and-conditions`), Cancellation & Refund (`/cancellation-and-refund`), and Shipping & Delivery (`/shipping-and-delivery`) to satisfy payment gateway compliance.
- **FR-7.3 Theme & Responsiveness:** Responsive mobile/desktop navigation with light/dark theme toggle (`ThemeToggle`).

---

## 6. Non-Functional Requirements (NFR)

| Category | Requirement | Implementation Target / Mechanism |
| :--- | :--- | :--- |
| **Performance** | Sub-50ms responses on repeated reads for notes, user profiles, chat rooms, and OCR hashes | Redis cache-aside (`notes:*`, `users:*`, `auth:*`, `chat:*`, `ocr:*`) + startup & 6-hourly cache warming |
| **Availability & Resilience** | App must remain operational even if Redis cache is unreachable | Graceful degradation: MongoDB failure exits startup; Redis failure logs warning and bypasses cache & rate limiting |
| **Cold-Start Mitigation** | Prevent Render free-tier spin-down during idle periods | GitHub Actions cron (`*/5 * * * *`) pinging `GET /api/health` |
| **Security** | Protect credentials, uploads, and API endpoints | `bcryptjs` password hashing, 7-day JWT, CORS allowlist, Multer MIME & size limits (10 MB notes / 5 MB OCR), tiered Redis rate limiting |
| **Abuse Protection** | Prevent brute-force auth, upload spam, and OCR quota exhaustion | 8 endpoint-specific rate limits (`auth`: 5/15m, `notesUpload`: 3/m, `ocr`: 5/m, `chat`: 25/m, `notes`: 30/m, `general`: 100/15m, `admin`: 100/m, `public`: 60/m) |
| **Observability** | Expose runtime and cache health metrics | `GET /api/health`, `GET /api/cache/health`, `GET /api/cache/stats`, `GET /api/rate-limit/admin/stats`, Google Analytics |

---

## 7. Current Scope vs. Planned Roadmap

### 7.1 Implemented in Current Codebase
- Email/Password + Google OAuth 2.0 authentication and RBAC (`user`, `admin`).
- Note upload to Cloudinary (`PDF`, `DOCX`, `TXT`), subject validation (6 CS subjects), admin approval workflow, client-side search/filter/sort.
- Single-image OCR endpoint via OCR.space Engine 2 with MD5 Redis caching (plus batch OCR controller method ready for routing).
- Socket.IO real-time chat across 4 rooms (`general`, `doubt`, `kalvium`, `reviews`) with MongoDB persistence, Redis room caching, and admin moderation.
- Razorpay test-mode checkout flow and user `isPremium` upgrade.
- Redis caching, rate limiting, `cacheManager.js` CLI, Admin Dashboard, Contact Us emailer, Policy pages, and Render keep-alive workflow.

### 7.2 Gaps & Roadmap Enhancements (from `README.md` & Code Audit)
1. **Note Engagement Counters & Ratings:** `NotesPage.jsx` displays `downloads`, `views`, and `rating` fields, which are not yet persisted or incremented in `Note.js` / `noteController.js`.
2. **Server-Side Payment Verification & Revenue Sharing:** Implement Razorpay/Stripe order creation, webhook/HMAC signature verification, authenticated authorization on `PATCH /api/auth/update-premium`, and creator revenue sharing.
3. **Pro Tier & Creator Features:** 1-on-1 tutoring, custom note requests, developer API access.
4. **Expanded Platform Capabilities (from `README.md` Future Enhancements):**
   - Mobile application & offline mode
   - Advanced analytics dashboard
   - AI-powered note recommendations
   - Collaborative note editing & video content support
   - Multi-format note export & OCR-to-Note direct saving
   - Role/permission enforcement on `POST /api/cache/clear` (currently unauthenticated in `server.js`) and Redis-backed distributed token blacklisting (replacing in-memory `tokenStore.js`).
