# Stock Forge New — Product Requirements Document (PRD)

**Version:** 1.0  
**Team:** Khush Dobariya (Full Stack), Rajvi Lunagariya (Backend), Jainil Trivedi (Frontend / Figma)  
**Target User:** Hardware shops (single-store or small multi-counter retail)

---

## 1. Product Goal
Build a fast, reliable **POS Billing, Inventory, GST Invoicing, and *Udhaar* (Credit) Management System** for hardware shops that works smoothly on desktop/laptops, supports 80mm thermal & A4 GST printing, and accepts Cash, UPI (Dynamic QR), Split, and Credit payments.

---

## 2. User Roles & Permissions
| Role | Capabilities |
| :--- | :--- |
| **Admin (Shop Owner)** | Full access: Dashboard, POS Billing, Products & Stock, Purchases (Stock-In), Suppliers, Customers (*Udhaar*), Reports, User Management, Store Settings. |
| **Cashier (Staff)** | POS Billing, Customer lookup & *Udhaar* collection, View Products/Stock (read-only). Cannot edit product prices, delete/void bills, or view profit/margin reports. |

---

## 3. Core Screens & Functional Requirements

### 3.1 Authentication
- **Login Screen:** Email/username + password login.
- **Role-Based Redirect:** Redirects to Dashboard (`Admin`) or POS Billing (`Cashier`).

### 3.2 Dashboard (`Admin` only)
- Today's Total Sales, Cash vs. UPI vs. *Udhaar* breakdown.
- Low-stock product alerts (items below `min_stock_level`).
- Pending *Udhaar* total & top debtors.

### 3.3 POS Billing Screen (Core)
- **Item Search:** Instant search by **barcode** (scanner-ready) or **product name/SKU**.
- **Cart:** Add/remove items, adjust quantity, select unit (e.g., `pcs`, `kg`, `box`, `meter`), apply item-level or bill-level discount.
- **GST Calculation:** Auto-calculate CGST + SGST (or IGST) per item based on product GST slab.
- **Checkout Modal:**
  - **Cash:** Enter cash received -> auto-calculate change.
  - **UPI (Dynamic QR):** Generate exact-amount QR via Razorpay/Cashfree -> auto-confirm via webhook (with manual "Check Status" fallback).
  - **Split:** Part Cash + Part UPI (or Part *Udhaar*).
  - **Credit (*Udhaar*):** Select/create customer -> add remaining balance to customer's *Udhaar* ledger.
- **Receipt Printing:**
  - **80mm Thermal Receipt** (default for fast counter billing).
  - **A4 GST Invoice** (for B2B / contractor bills).

### 3.4 Products & Inventory
- **Product Catalog:** Name, SKU, Barcode, Category, Unit, Purchase Price, Selling Price, GST %, Current Stock, Min Stock Level.
- **Stock Movements Log:** Read-only audit trail showing every stock-in (purchase), stock-out (sale), or manual adjustment.

### 3.5 Purchases (Stock-In)
- Record supplier bill (Supplier, Invoice No, Date, Items, Quantities, Cost).
- Saving a purchase automatically increases product stock and logs `stock_movements`.

### 3.6 Customers & *Udhaar* Ledger
- Customer list with Name, Phone, Address, and Current *Udhaar* Balance.
- **Collect Payment:** Record Cash or UPI payment against a customer's due balance and update their ledger.

### 3.7 Reports & Store Settings (`Admin` only)
- **Reports:** Daily/Monthly Sales, GST Summary (GSTR-1 style export), Low-Stock Report, CSV Export.
- **Store Settings:** Shop Name, Logo, GSTIN, Address, Phone, Invoice Prefix (e.g., `INV-2026-`), Default Print Format (`80mm` or `A4`).

---

## 4. Non-Functional Requirements
- **Speed:** POS search and bill checkout must feel instant (< 300ms for local/API responses).
- **Data Integrity:** No negative stock on concurrent sales; no duplicate invoices on double-click.
- **Security:** HTTPS in production, hashed passwords, role-based API protection, no hardcoded secrets.

---

## 5. Glossary
- **POS (Point of Sale):** The digital billing and checkout counter where items are scanned/searched, GST is calculated, payment is collected, and receipts are printed.
- **80mm Thermal Receipt:** A narrow (80mm wide) paper bill printed on a heat-based POS thermal printer for fast counter checkout.
- **A4 GST Invoice:** A full-page tax invoice with GSTIN and tax breakdown, typically used for B2B or contractor orders.
- **Udhaar (Credit Ledger):** A record of pending payments owed by regular customers who buy on credit and pay later.
