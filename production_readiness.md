# Stock Forge New — Production Readiness & Free-Tier Blueprint

This document extends [roadmap_development.md](./roadmap_development.md) with everything needed to make **Stock Forge New** reliable, secure, and production-ready on a **$0/month student / open-source budget**.

---

## 1. Concurrency & Data Integrity (POS Core)
- **Row-Level Locking:** Use `SELECT ... FOR UPDATE` inside MySQL InnoDB transactions in `POST /api/sales` so concurrent cashiers cannot oversell or create negative stock.
- **Idempotency Keys:** Generate a unique `idempotency_key` per checkout attempt on the frontend and enforce a `UNIQUE` constraint on it in `sales` so double-clicks or network retries never create duplicate invoices.
- **Gapless Invoice Numbers:** Generate sequential `invoice_no` values (e.g., `INV-2026-0001`) inside the database transaction for GST compliance.
- **Immutable Audit Trail:** Never hard-delete `sales` or `stock_movements`. Use void/return entries so every stock change is traceable to a `user_id` and timestamp.

---

## 2. Security & Auth Hardening
- **Password & Token Security:** Hash passwords with `bcrypt` or `argon2`. Use short-lived JWT access tokens + `httpOnly` refresh tokens.
- **Webhook Verification:** Verify Razorpay/Cashfree webhook signatures against the **raw request body** (`express.raw()`) before JSON parsing.
- **API Hardening:**
  - Strict `cors` allowlist (frontend origin only).
  - `helmet` for security headers.
  - `express-rate-limit` on `/api/auth/login` and `/api/payments/create-order`.
  - Input validation with `zod` on all endpoints.
  - Never commit `.env` files; keep all secrets out of source control.

---

## 3. Database Migrations & Backups
- **Schema Migrations:** Use **Knex** or **Prisma** (free, open source) instead of manual SQL edits so schema changes are versioned and repeatable.
- **Automated Backups:** Schedule daily `mysqldump` backups via cron/Task Scheduler. Store backups in **Cloudflare R2** / **Backblaze B2** (10 GB free tier) or a synced local/Google Drive folder.

---

## 4. Reliability, Deployment & HTTPS ($0/Month Stack)
- **Frontend:** Host on **Vercel**, **Netlify**, or **Cloudflare Pages** (free tiers).
- **Backend + MySQL:**
  - *Cloud Option:* **Render** (free web service) + **TiDB Cloud** / **Aiven** (free MySQL tier), or **Oracle Cloud Always Free** VPS.
  - *Zero-Cloud / Shop PC Option:* Run Node.js (managed by **PM2** or **Docker**) + **MySQL Community Edition** directly on the shop's PC, exposed securely via **Cloudflare Tunnel** (free HTTPS for UPI webhooks).
- **HTTPS / SSL:** Free via **Let's Encrypt (Certbot)** + **Nginx**, or automatically handled by Vercel/Cloudflare.
- **Graceful Shutdown:** Handle `SIGTERM`/`SIGINT` in Express so active MySQL transactions finish cleanly before restart.
- **Health Check:** Expose `GET /api/health` (verifying MySQL connectivity) for uptime monitoring.

---

## 5. Observability & Testing
- **Structured Logging:** Use **Pino** (free, open source) with request IDs; redact passwords, JWTs, and payment keys.
- **Error Tracking:** **Sentry** free Developer plan (5,000 errors/month) for React + Express.
- **Automated Tests:** Use **Vitest** / **Jest** + **Supertest** (free, open source) to cover:
  - Stock deduction & transaction rollback on failure
  - GST calculation & rounding
  - *Udhaar* balance updates
  - UPI webhook signature verification & idempotency
