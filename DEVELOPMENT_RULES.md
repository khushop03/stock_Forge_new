# Stock Forge New — AI & Developer Rules

Any AI assistant or developer working on this repository **must** follow these rules to keep the codebase clean, modular, and production-ready.

---

## 1. Architecture & Folder Structure
Keep frontend and backend strictly separated:
- `frontend/` — React + Vite + Tailwind CSS
  - `src/components/` — Reusable UI components (buttons, modals, tables)
  - `src/pages/` — Route-level screens (POS, Products, Customers, Reports)
  - `src/services/` — API client calls (no `fetch`/`axios` directly inside UI components)
  - `src/utils/` — Pure helpers (GST math, currency formatting, date formatting)
- `backend/` — Node.js + Express
  - `src/routes/` — Route definitions only (no business logic)
  - `src/controllers/` — Request/response handling & `zod` validation
  - `src/services/` — Business logic & MySQL transactions
  - `src/middleware/` — Auth, RBAC, error handling, rate limiting
  - `src/db/` — Connection pool & migrations

---

## 2. Code Quality & Cleanliness
- **No Mega-Files:** Keep files focused and under ~250 lines. Split large components or services into smaller modules.
- **No Duplicated Logic:** Extract shared helpers (e.g., GST calculation, stock movement logging, API error responses) instead of copy-pasting.
- **Early Returns:** Prefer shallow nesting and early returns over deep `if/else` chains.
- **Naming:** Use clear, consistent names (`camelCase` for JS/TS variables & functions, `PascalCase` for React components, `snake_case` for MySQL tables/columns).

---

## 3. Database & Transaction Rules (MySQL InnoDB)
- **Never** deduct or add stock outside a MySQL transaction (`BEGIN` / `COMMIT` / `ROLLBACK`).
- **Always** use `SELECT ... FOR UPDATE` when checking stock before a sale.
- **Always** log every stock change in `stock_movements` inside the same transaction.
- **Never** hard-delete financial records (`sales`, `purchases`, `payments`). Use status flags (`VOID`, `RETURNED`).
- **Parameterized Queries Only:** Never concatenate user input into SQL strings.

---

## 4. API & Security Rules
- **Validate Everything:** Every `POST`/`PUT`/`PATCH` endpoint must validate `req.body` with `zod` before touching the database.
- **Centralized Error Handling:** Never leak raw stack traces or SQL errors to the client; pass errors to a global Express error middleware.
- **No Hardcoded Secrets:** All keys, DB credentials, and JWT secrets must come from `.env` (with a `.env.example` committed).
- **Idempotency:** `POST /api/sales` and `POST /api/webhooks/upi` must check idempotency keys before processing.

---

## 5. Git & Change Discipline
- **One Task = One Focused Change:** Do not refactor unrelated files while implementing a feature.
- **Verify Before Finishing:** Run lint/tests/build after every change; never claim something works without running it.
- **Preserve Existing Docs & Comments:** Do not delete existing comments or documentation unless they are outdated by your change.

---

## 6. Proposed Branching & Formatting Workflow *(Pending Team Review)*
> **Status:** Draft — not confirmed yet; needs review and approval from **Rajvi Lunagariya** and **Jainil Trivedi**.

- **Branches:**
  - `master` — Always stable, production-ready code (no direct pushes).
  - `dev` — Shared integration branch for testing completed features.
  - `feat/<name>` / `fix/<name>` — Feature and bug-fix branches created from `dev`, merged back via Pull Request.
- **Code Formatting & Checks:**
  - **Prettier + ESLint** for consistent formatting and lint checks across `frontend/` and `backend/`.
  - **Husky + `lint-staged`** to auto-format staged files on `git commit`.
  - **GitHub Actions** to run lint and build checks on every Pull Request.
