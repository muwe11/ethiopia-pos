# Ethiopia POS

Multi-tenant, multi-branch Point of Sale system built for Ethiopian businesses.

## Stack

| Layer    | Tech                                           |
|----------|------------------------------------------------|
| Frontend | React 18 + TypeScript + Vite + Tailwind CSS    |
| Backend  | Node.js + Express + TypeScript                 |
| Database | MongoDB Atlas (Mongoose)                       |
| Auth     | JWT (access + refresh tokens)                  |
| Payment  | Cash + Chapa (Telebirr / CBE)                  |
| i18n     | i18next — English (default) + Amharic          |
| State    | Zustand + TanStack Query                       |

## Roles

| Role           | Scope                                        |
|----------------|----------------------------------------------|
| Platform Admin | Manage all businesses and subscriptions      |
| Business Owner | Manage own business, branches, users         |
| Store Manager  | Manage assigned branch, inventory, reports   |
| Cashier        | Scan products and process sales on POS       |

## Quick Start

### 1. Clone and configure

```bash
cp backend/.env.example backend/.env
# Fill in MONGODB_URI, JWT secrets, Chapa keys, PLATFORM_ADMIN_* 
```

### 2. Backend

```bash
cd backend
npm install
npm run dev        # starts on :5000
```

The platform admin account is auto-seeded on first start using `PLATFORM_ADMIN_EMAIL` and `PLATFORM_ADMIN_PASSWORD` from `.env`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev        # starts on :5173, proxies /api → :5000
```

## API Base

```
http://localhost:5000/api/v1
```

### Key endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/register` | Register new business + owner |
| POST | `/auth/login` | Login, returns access + refresh tokens |
| POST | `/auth/refresh` | Rotate access token |
| GET  | `/auth/me` | Current user profile |
| GET  | `/businesses/me` | Business details + subscription |
| GET/POST | `/branches` | List / create branches |
| GET/POST | `/products` | Product catalog |
| GET  | `/branches/:id/inventory` | Branch stock levels |
| POST | `/branches/:id/inventory/adjust` | Adjust stock |
| POST | `/branches/:id/sales` | Create a sale (cash or Chapa) |
| GET  | `/reports/summary` | Sales summary with date range |
| POST | `/payments/webhook/chapa` | Chapa webhook (HMAC verified) |

## Subscription Plans

| Plan       | Branches | Users |
|------------|----------|-------|
| Free       | 1        | 3     |
| Growth     | 5        | 15    |
| Enterprise | Unlimited| Unlimited |

New businesses start on a 30-day free trial automatically.

## Currency & Localization

- Currency: **ETB** (Ethiopian Birr)
- Admin/settings UI: English
- POS, receipts, product labels: Amharic (`am-ET`)
- Dates: `Intl.DateTimeFormat('am-ET')` on Amharic screens
- Numbers: `Intl.NumberFormat('am-ET', { style: 'currency', currency: 'ETB' })`
