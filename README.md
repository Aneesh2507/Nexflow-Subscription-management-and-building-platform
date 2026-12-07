# NexFlow — Subscription Management & Automated Billing Platform

NexFlow is a full-stack SaaS **Subscription Management and Automated Billing Platform** built with **React 18 + TypeScript + Vite** on the frontend and **FastAPI + SQLAlchemy + Alembic** on the backend. It provides role-based **Admin** and **Customer** portals for managing subscription plans, mid-cycle plan upgrades with daily proration, scheduled downgrades, automated GST invoicing, payment processing, refunds, client-side PDF exports, support tickets, and revenue analytics.

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Subscription Tiers & Pricing](#subscription-tiers--pricing)
- [Project Structure](#project-structure)
- [Database Models](#database-models)
- [API Overview](#api-overview)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Database Migrations & Utilities](#database-migrations--utilities)
- [Default Admin Account](#default-admin-account)

---

## Key Features

### Dual Role-Based Portals
- **Admin Portal (`/admin/*`)**
  - **Dashboard & Analytics**: Live KPI metrics, revenue/MRR insights, plan distribution, and financial summaries (`/admin/dashboard`, `/admin/analytics`, `/admin/reports`).
  - **Customer Lifecycle Management**: Customer directory and detail views with account **suspend**, **restore**, and **soft-delete** workflows (`/admin/customers`, `/admin/customers/:id`).
  - **Plan & Subscription Oversight**: Manage subscription tiers (`Starter Tier`, `Pro Business`, `Enterprise Scale`) across Monthly, Quarterly, and Yearly cycles and monitor active/canceled subscriptions.
  - **Invoices, Payments & Payment Calendar**: Transaction ledger, invoice tracking, and an interactive **Payment Calendar** (`PaymentCalendar`) with monthly payment summaries and per-day payment detail modals.
  - **Support Desk**: View customer support tickets, reply in threaded messages, and update ticket statuses.

- **Customer Portal (`/customer/*`)**
  - **Dashboard & Billing Summary**: Overview of active subscription status, upcoming renewal dates, recent payments, and billing summary (`/customer/dashboard`, `/customer/billing-summary`).
  - **Plan Catalog & Checkout**: Browse available plans, compare Monthly/Quarterly/Yearly pricing, preview calculated 10% GST totals, and complete checkout (`/customer/plans`, `/customer/payment`).
  - **Self-Service Subscription Changes**:
    - **Upgrades**: Mid-cycle upgrades with daily proration calculations.
    - **Downgrades**: Scheduled for the next billing cycle (`next_plan_id`).
    - **Cancellations**: Cancel at period end (`cancel_at_period_end`) or immediately with unused-period refund calculation.
  - **Invoices, Payments & Support**: View invoice line items, inspect payment history, download PDF documents, manage profile/billing address details, and submit support tickets.

### Billing, Proration & Invoicing Engine
- **Precision Decimal Math**: Uses Python `Decimal` with `ROUND_HALF_UP` rounding across proration, GST, and invoice calculations (`backend2/app/billing/proration.py`, `backend2/app/billing/invoicing.py`).
- **Daily Mid-Cycle Proration**: Computes unused credit from the previous plan (`old_plan_daily_rate * days_remaining`) and prorated charge for the new plan (`new_plan_daily_rate * days_remaining`), producing itemized `proration_credit` and `proration_debit` entries.
- **Automated Invoice Generation**: Generates unique invoice numbers (`INV-YYYYMM-XXXXXX`), persists itemized `InvoiceLineItem` records (`plan_fee`, `proration_credit`, `proration_debit`, `usage`, `tax`), applies **10% GST** (`DEFAULT_TAX_RATE = 0.10`), and assigns a 7-day due window.
- **Mock Payment Gateway, Webhooks & Refunds**: Generates mock payment (`PAY-*`) and webhook event (`EVT-*`) IDs, dispatches payment webhooks to synchronize invoice and subscription statuses (`backend2/app/services/billing_sync.py`), and computes straight-line unused-period refunds (`backend2/app/services/refund_service.py`).

### Client-Side PDF Exports
Generated directly in the browser using **jsPDF** and **jsPDF-AutoTable** (`frontend/src/utils/pdf/`):
- **Tax Invoices** (`taxInvoicePdf.ts`)
- **Payment Receipts** (`paymentReceiptPdf.ts`)
- **Payment History** (`paymentHistoryPdf.ts`)
- **Billing Statements** (`billingStatementPdf.ts`)
- **Admin Financial Reports** (`reportsPdf.ts`)

### Authentication & Security
- **JWT Authentication & Token Revocation**: `HS256` JWT access tokens (`PyJWT` / `python-jose`) with `jti` tracking in `revoked_tokens` so logged-out tokens are rejected before natural expiry.
- **Email Verification & Recovery**: 6-digit OTP registration verification, OTP resend, and tokenized password reset via SMTP (`backend2/app/auth/email.py`, plus `backend2/nodemailer_service.js`).
- **OAuth 2.0**: Backend support for Google, Microsoft (Azure AD / Entra ID), and Apple Sign In (`backend2/app/auth/oauth.py`) with signed `itsdangerous` CSRF state cookies; Google OAuth is enabled by default in `frontend/src/config/authConfig.ts`.
- **Rate Limiting**: In-process sliding-window rate limiters (`backend2/app/auth/rate_limit.py`) on login (`10/min`), registration (`5/hr`), OTP (`5/10min`), and password reset (`5/15min`).
- **Account Status Enforcement**: `ACTIVE`, `SUSPENDED`, and `DELETED` states enforced across login and protected routes.

---

## Tech Stack

### Frontend (`frontend/`)
- **Framework**: React 18, TypeScript 5, Vite 5
- **Routing**: React Router v6 (`ProtectedRoute`, `AdminRoute`, `CustomerRoute`)
- **Styling & UI**: Tailwind CSS 3, CSS custom properties (`light` / `dark` themes), Framer Motion, Lucide React
- **PDF Generation**: `jspdf`, `jspdf-autotable`

### Backend (`backend2/`)
- **Framework**: FastAPI, Uvicorn, Pydantic v2 & `pydantic-settings`
- **ORM & Migrations**: SQLAlchemy 2.0, Alembic (PostgreSQL via `psycopg2-binary` or SQLite)
- **Auth & Security**: `PyJWT`, `python-jose`, `passlib` / `bcrypt`, `Authlib`, `itsdangerous`
- **HTTP & Email**: `httpx`, `aiosmtplib` / Python `smtplib` (STARTTLS), optional Nodemailer helper (`nodemailer_service.js`)

---

## Subscription Tiers & Pricing

Seeded in `backend2/app/routers/billing_routes.py` (`DEFAULT_PLANS_SEED`, currency `INR`, plus 10% GST at checkout/invoicing):

| Plan | Code | Monthly | Quarterly | Yearly | Highlights |
| :--- | :--- | ---: | ---: | ---: | :--- |
| **Starter Tier** | `starter_tier` | ₹1,999.00 | ₹5,399.00 | ₹19,990.00 | Automated Invoicing & Tax, Standard Revenue Dashboards, Standard Webhook Triggers |
| **Pro Business** *(Popular)* | `pro_business` | ₹4,999.00 | ₹13,499.00 | ₹49,990.00 | Advanced Revenue Analytics, Custom Payment Gateways, Webhook Integrations, Multi-currency Conversion |
| **Enterprise Scale** | `enterprise_scale` | ₹14,999.00 | ₹40,499.00 | ₹1,49,990.00 | Dedicated Account Manager, Custom Database SLA (99.99%), Custom SAML & SSO, Custom Security Compliance |

---

## Project Structure

```text
.
├── README.md
├── .gitignore
├── backend2/
│   ├── .env.example                 # Environment variable template
│   ├── alembic.ini                  # Alembic migration configuration
│   ├── alembic/
│   │   ├── env.py
│   │   └── versions/                # Schema migrations (users, auth, tokens, billing, status)
│   ├── app/
│   │   ├── main.py                  # FastAPI app, CORS, schema checks, router mounting, startup seeding
│   │   ├── config.py                # Pydantic settings loaded from backend2/.env
│   │   ├── database.py              # SQLAlchemy engine & SessionLocal
│   │   ├── models.py                # User, RevokedToken, Ticket, TicketMessage
│   │   ├── payment_models.py        # Payment, Refund, Notification
│   │   ├── auth/
│   │   │   ├── dependencies.py      # Current user & admin dependencies
│   │   │   ├── email.py             # SMTP email templates & delivery
│   │   │   ├── jwt.py               # JWT creation & verification
│   │   │   ├── oauth.py             # Google, Microsoft & Apple OAuth routes
│   │   │   ├── password.py          # Bcrypt password hashing
│   │   │   ├── rate_limit.py        # Sliding-window request rate limiter
│   │   │   └── routes.py            # Auth, OTP, password reset, profile & customer lifecycle routes
│   │   ├── billing/
│   │   │   ├── models.py            # Plan, Subscription, Invoice, InvoiceLineItem
│   │   │   ├── proration.py         # Mid-cycle daily proration calculator
│   │   │   ├── invoicing.py         # Invoice & line-item generator (10% GST)
│   │   │   └── schemas.py
│   │   ├── routers/
│   │   │   ├── billing_routes.py    # Plans, subscriptions, billing summary, analytics, reports, tickets
│   │   │   └── payment.py           # Payment processing, webhook receiver, refunds
│   │   ├── schemas/
│   │   │   ├── payment.py
│   │   │   └── user.py
│   │   └── services/
│   │       ├── billing_sync.py      # Syncs invoice/subscription status on payment/refund events
│   │       ├── payment_gateway.py   # Mock gateway IDs, outcomes & webhook dispatch
│   │       └── refund_service.py    # Straight-line unused-period refund calculation
│   ├── nodemailer_service.js        # Optional Node.js SMTP email helper
│   ├── requirements.txt             # Python dependencies
│   ├── reset_db.py                  # Dev script to wipe customer test data while preserving admin & plans
│   └── seed_admin.py                # Idempotent admin account seeder
└── frontend/
    ├── index.html
    ├── package.json
    ├── tailwind.config.js
    ├── tsconfig.json
    ├── vite.config.ts               # Dev server on port 3000 with proxy to backend on port 8000
    ├── public/                      # Logos and favicons
    └── src/
        ├── App.tsx                  # Router, context providers & role-guarded routes
        ├── config/authConfig.ts     # Enabled OAuth providers configuration
        ├── contexts/                # Auth, Theme, Settings, Notification & UnsavedChanges contexts
        ├── hooks/                   # Custom hooks (useAuth, useTheme, useSettings, useNotifications, useSearch)
        ├── routes/                  # ProtectedRoute, AdminRoute, CustomerRoute
        ├── components/
        │   ├── auth/                # SocialAuthButtons
        │   ├── calendar/            # PaymentCalendar, CalendarGrid, MonthlyPaymentSummary & modals
        │   ├── common/              # Button, Card, Input, Modal, Table, Toast, MetricCard, Badge, etc.
        │   ├── customers/           # CreateCustomerModal, CustomerDetailsModal
        │   └── layout/              # MainLayout, Navbar, Sidebar, NotificationDropdown, SearchModal
        ├── pages/
        │   ├── landing/             # Public LandingPage
        │   ├── auth/                # Login, Register, VerifyEmail, ResetPassword, AuthCallback
        │   ├── dashboard/           # AdminDashboard, CustomerDashboard
        │   ├── customers/           # CustomersPage, CustomerDetailsPage
        │   ├── plans/               # PlansPage (Admin), CustomerPlansPage (Customer)
        │   ├── subscriptions/       # SubscriptionsPage
        │   ├── invoices/            # InvoicesPage
        │   ├── payments/            # PaymentsPage, PaymentPage, PaymentSuccessPage, PaymentFailedPage
        │   ├── billing/             # BillingSummaryPage
        │   ├── analytics/           # AnalyticsPage
        │   ├── reports/             # ReportsPage
        │   ├── support/             # SupportPage
        │   ├── profile/             # ProfilePage
        │   └── settings/            # SettingsPage
        ├── services/
        │   ├── api/                 # client.ts, authApi, billingApi, customerApi, paymentApi, planApi, subscriptionApi, ticketApi
        │   ├── authService.ts
        │   └── mockDataService.ts   # Plan defaults & localStorage helpers
        ├── types/                   # TypeScript interfaces for auth, billing, customer, invoice, payment, plan, ticket
        └── utils/
            ├── formatters.ts        # Currency & date formatters
            ├── storage.ts
            ├── validators.ts
            └── pdf/                 # jsPDF generators for invoices, receipts, history, statements & reports
```

---

## Database Models

| Model | Table | Purpose |
| :--- | :--- | :--- |
| `User` | `users` | Customer & Admin accounts, address fields, OTP/reset tokens, OAuth IDs, and `account_status` lifecycle (`ACTIVE`, `SUSPENDED`, `DELETED`) |
| `RevokedToken` | `revoked_tokens` | Invalidated JWT `jti` entries created on logout |
| `Plan` | `plans` | Subscription tiers with monthly, quarterly, and yearly pricing (`INR` default) |
| `Subscription` | `subscriptions` | Active/canceled/superseded user subscriptions, billing cycle, period dates, `next_plan_id`, and `cancel_at_period_end` |
| `Invoice` | `invoices` | Cycle invoices (`INV-YYYYMM-XXXXXX`) with subtotal, 10% GST tax, total, status, and `payment_reference` |
| `InvoiceLineItem` | `invoice_line_items` | Line items for `plan_fee`, `proration_credit`, `proration_debit`, `usage`, and `tax` |
| `Payment` | `payments` | Payment records (`PAY-*`), method, status, and failure reasons |
| `Refund` | `refunds` | Refund transactions tied to payments, invoices, and unused period dates |
| `Notification` | `notifications` | User-targeted billing/payment notifications |
| `Ticket` & `TicketMessage` | `support_tickets`, `support_ticket_messages` | Support tickets and threaded conversation messages |

---

## API Overview

Once the backend is running, interactive OpenAPI/Swagger documentation is available at `http://localhost:8000/docs`.

### Authentication & OAuth (`/auth`)
- `POST /auth/register` — Register a customer account and send a 6-digit verification OTP
- `POST /auth/verify-otp` / `POST /auth/resend-otp` — Verify or resend email OTP
- `POST /auth/login` — Authenticate and receive a JWT access token
- `POST /auth/logout` — Revoke the active JWT token (`jti`)
- `GET /auth/me` — Fetch the authenticated user profile
- `PUT|PATCH /auth/profile`, `PUT /auth/profile/address` — Update user profile and billing address
- `POST /auth/forgot-password` / `POST /auth/reset-password` — Email password reset flow
- `GET /auth/google/login`, `/auth/microsoft/login`, `/auth/apple/login` (and callbacks) — OAuth 2.0 flows

### Plans, Subscriptions & Billing
- `GET /plans` / `GET /admin/plans` — List active plans or all plans for admin
- `POST /billing/calculate` — Preview plan subtotal, 10% GST, and total
- `GET /subscriptions/me` / `GET /admin/subscriptions` — View current user subscription or all subscriptions
- `POST /subscriptions/upgrade` — Mid-cycle upgrade with daily proration
- `POST /subscriptions/downgrade` — Schedule downgrade for next renewal cycle
- `POST /subscriptions/cancel` — Cancel subscription (at period end or immediately)
- `GET /billing/summary`, `GET /invoices/me`, `GET /payments/me` — Customer billing summary, invoices, and payment history

### Payments, Webhooks & Refunds
- `POST /payments/process` (and `/billing/process-payment`) — Process payment and generate/update invoice
- `POST /webhooks/payment` — Handle payment gateway webhook events
- `POST /payments/refund` — Process unused-period refund
- `GET /payments/{payment_id}` — Retrieve payment details

### Admin, Analytics & Support
- `GET /auth/admin/customers` — List customers
- `POST /auth/admin/customers/{user_id}/suspend` | `restore` | `soft-delete` — Customer account lifecycle actions
- `GET /admin/dashboard/stats`, `GET /admin/analytics`, `GET /admin/reports/summary` — Admin metrics & reporting
- `GET|POST /support/tickets`, `POST /support/tickets/{ticket_id}/messages`, `PATCH /support/tickets/{ticket_id}/status` — Support ticket system

---

## Getting Started

### Prerequisites
- **Node.js** 18+ and `npm`
- **Python** 3.10+
- **PostgreSQL** (or **SQLite** for local development via `DATABASE_URL`)

### 1. Backend Setup (`backend2`)

```bash
cd backend2

# Create and activate a virtual environment
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit backend2/.env with your DATABASE_URL, SECRET_KEY, SMTP, and OAuth credentials
```

Run migrations and start the FastAPI server:

```bash
# Apply Alembic migrations (recommended for PostgreSQL)
alembic upgrade head

# Start the API server on port 8000
uvicorn app.main:app --reload --port 8000
```

> On startup, `backend2/app/main.py` creates tables if missing, runs `ensure_db_schema()`, seeds the default Admin account via `seed_admin()`, and logs SMTP configuration diagnostics.

### 2. Frontend Setup (`frontend`)

```bash
cd frontend

# Install Node dependencies
npm install

# Start Vite development server on port 3000
npm run dev
```

The Vite dev server (`frontend/vite.config.ts`) runs on **`http://localhost:3000`** and automatically proxies `/auth` (except `/auth/callback`), `/api` (rewritten to `/`), and `/invoices` requests to **`http://127.0.0.1:8000`**.

#### Available Frontend Scripts
- `npm run dev` — Start Vite development server (`http://localhost:3000`)
- `npm run build` — Type-check with `tsc` and build production bundle (`dist/`)
- `npm run lint` — Run TypeScript type checking (`tsc --noEmit`)
- `npm run preview` — Preview the production build locally

---

## Environment Configuration

Configure `backend2/.env` based on [`backend2/.env.example`](backend2/.env.example):

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL or SQLite connection string | `postgresql://username:password@localhost:5432/subscription_db` |
| `SECRET_KEY` | Secret key used to sign JWTs & OAuth state cookies | Replace with a strong random string |
| `ALGORITHM` | JWT signing algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT expiration window | `60` |
| `JWT_ISSUER` / `JWT_AUDIENCE` | JWT claims validation values | `subscription-management-api` / `subscription-management-frontend` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_FROM` | SMTP credentials (e.g., Gmail App Password) for OTP & billing emails | `smtp.gmail.com` / `587` |
| `FRONTEND_URL` / `BACKEND_URL` | Base URLs for OAuth callbacks and password reset links | `http://localhost:3000` / `http://localhost:8000` |
| `OTP_EXPIRE_MINUTES` / `RESET_TOKEN_EXPIRE_MINUTES` | Verification & reset token lifetimes | `10` / `30` |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth 2.0 credentials | Optional |
| `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT` | Microsoft Entra ID OAuth credentials | Optional (`common`) |
| `APPLE_CLIENT_ID`, `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY` | Apple Sign In credentials | Optional |
| `PAYMENT_SUCCESS_RATE`, `PAYMENT_WEBHOOK_URL` | Mock gateway configuration | `0.80` / `http://localhost:8000/webhooks/payment` |

For the frontend, you may optionally set `VITE_API_BASE_URL` if deploying the frontend and backend on separate origins without the Vite dev proxy.

---

## Database Migrations & Utilities

Run from inside `backend2/`:

- **Apply migrations**:
  ```bash
  alembic upgrade head
  ```
- **Seed / promote admin manually**:
  ```bash
  python seed_admin.py
  ```
- **Reset customer test data** (removes customer users, subscriptions, payments, invoices, refunds, notifications, revoked tokens, and support tickets while preserving the Admin account and plans):
  ```bash
  python reset_db.py
  ```

---

## Default Admin Account

`seed_admin.py` runs idempotently on FastAPI startup (and can be overridden with `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_FIRST_NAME`, and `ADMIN_LAST_NAME` environment variables):

- **Email**: `admin@billingplatform.com`
- **Password**: `Admin@123`
- **Role**: `Admin`

> **Security Note**: Change the default admin password immediately after your first login in any shared or production environment.
