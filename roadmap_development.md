# Stock Forge New — Hardware Shop Management System
## End-to-End Development Roadmap (UI to Sellable Product)

**Tech Stack:**
- **Frontend:** React (Vite) + Tailwind CSS
- **Backend:** Node.js + Express (REST API)
- **Database:** MySQL (InnoDB)
- **Payments:** UPI Integration (Razorpay / Cashfree — Dynamic QR + Webhook verification)

---

## Phase 1: UI / Frontend (React + Vite + Tailwind CSS)
1. **Layout & Navigation:**
   - Sidebar + Topbar: Dashboard, POS Billing, Products, Inventory, Purchases, Suppliers, Customers (*Udhaar*), Reports, Settings.
2. **Auth Screens:**
   - Login, Register, Role-based UI (`Admin` vs. `Cashier`).
3. **POS Billing Screen (Core):**
   - Barcode/name search, cart table, quantity/unit selector, discount, GST calculation.
   - Checkout modal: **Cash**, **UPI (Dynamic QR)**, **Split**, or **Credit (*Udhaar*)**.
   - Printable **80mm Thermal Receipt** & **A4 GST Invoice**.
4. **Management Screens:**
   - Products & Stock (with low-stock badges and unit conversions).
   - Purchases (Stock-In from suppliers).
   - Customers & *Udhaar* Ledger (with "Collect Payment" button).

---

## Phase 2: Backend REST API (Node.js + Express)
1. **Auth & RBAC Middleware:**
   - JWT authentication + role/permission checks.
2. **Core APIs:**
   - `POST /api/auth/login`, `POST /api/auth/register`
   - `CRUD /api/products`, `GET /api/inventory/movements`
   - `POST /api/sales` (creates invoice, deducts stock, logs movement in one MySQL transaction)
   - `POST /api/purchases` (records supplier bill, adds stock)
   - `CRUD /api/customers`, `POST /api/customers/:id/pay` (*Udhaar* collection)
3. **Security & Validation:**
   - Input validation (`zod`), rate limiting, `helmet`, `cors`, `.env` secrets.

---

## Phase 3: Database (MySQL — InnoDB)
- **Tables:**
  - `users`, `roles`, `categories`, `products`, `customers`, `suppliers`
  - `sales`, `sale_items`, `payments`
  - `purchases`, `purchase_items`, `stock_movements`, `store_settings`
- **Integrity:**
  - Foreign keys, `UNIQUE` constraints on `invoice_no` & `upi_transaction_id`.
  - ACID transactions (`BEGIN` / `COMMIT` / `ROLLBACK`) for every sale and purchase.

---

## Phase 4: UPI Payment Integration (Razorpay / Cashfree)
1. **Create Order:** `POST /api/payments/create-order` -> calls Payment Gateway API, returns QR/order ID.
2. **Webhook:** `POST /api/webhooks/upi` -> verifies PG signature, checks idempotency, marks invoice `PAID`, and updates `payments` table.
3. **Fallback:** Status-check endpoint (`GET /api/payments/:orderId/status`) in case webhook is delayed.

---

## Phase 5: Making It "Sellable" (Commercial Readiness)
1. **Store Settings:** Shop name, logo, GSTIN, address, invoice prefix, thermal/A4 toggle (configurable without touching code).
2. **Backup & Export:** One-click MySQL dump / CSV export for sales & GST reports.
3. **Deployment:**
   - Frontend on Vercel/Netlify or served by Nginx.
   - Backend + MySQL on a VPS (DigitalOcean / AWS EC2 / Railway) with HTTPS (SSL) — **HTTPS is mandatory for UPI webhooks**.
4. **Onboarding & Licensing (Optional):** Setup wizard on first launch + license key check if selling to multiple shops.
