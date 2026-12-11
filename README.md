# Stock Forge New — Hardware Shop Management System

A full-stack **Point of Sale (POS), Inventory, GST Billing, and *Udhaar* (Credit) Management System** built for hardware shops.

---

## Key Features
- **POS Billing:** Fast barcode/name search, cart management, unit conversions, GST calculation, and **80mm Thermal Receipt** + **A4 GST Invoice** printing.
- **Payments:** Cash, **UPI Dynamic QR** (Razorpay / Cashfree with webhook verification), Split payments, and Credit (*Udhaar*).
- **Inventory & Purchases:** Real-time stock tracking, low-stock alerts, supplier purchase bills, and immutable `stock_movements` audit logs.
- **Customer *Udhaar* Ledger:** Track customer credit balances and record partial or full payment collections.
- **Role-Based Access Control:** `Admin` and `Cashier` roles with JWT authentication.

---

## Tech Stack
- **Frontend:** React (Vite) + Tailwind CSS
- **Backend:** Node.js + Express (REST API)
- **Database:** MySQL (InnoDB with ACID transactions)
- **Payments:** Razorpay / Cashfree (UPI Dynamic QR + Webhooks)

---

## Documentation
- [Development Roadmap](./roadmap_development.md) — End-to-end phases from UI to sellable product
- [Production Readiness](./production_readiness.md) — Concurrency, security, backups, and $0/month deployment guide
- [Development Rules](./DEVELOPMENT_RULES.md) — Coding standards and architecture rules for contributors & AI assistants

---

## Team
- **[Khush Dobariya](https://github.com/khushop03)** — Full Stack Developer
- **[Rajvi Lunagariya](https://github.com/RJV-44)** — Backend Developer
- **[Jainil Trivedi](https://github.com/jainil1207)** — Frontend / Figma Developer

---

## Getting Started (Coming Soon)
Project scaffolding for `frontend/` and `backend/` is in progress. Follow [DEVELOPMENT_RULES.md](./DEVELOPMENT_RULES.md) when contributing.
