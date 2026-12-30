# mou7asib — محاسب

An open-source accounting & financial management system with a modern web dashboard and a PyQt desktop companion.

> **مُحاسِب** (mou7asib) means "accountant" in Arabic.

## ✨ Features

- **Chart of accounts** — asset, liability, equity, revenue and expense accounts with hierarchical groups
- **Journal entries** — double-entry with approval workflow and balance validation
- **General ledger** — account statements with running balances
- **Invoices & payments** — customer/supplier invoicing with tax calculation and payment tracking
- **Budget commitments** — track allocations against actual spending
- **Fiscal periods & reports** — period closing and financial statements
- **Contacts & audit log** — customers, suppliers, and a full audit trail of every change
- **Multilingual & RTL-ready** — Arabic, English and French interface

## 🏗️ Repository layout

```
mou7asib/
├── api/   # Next.js 16 web app + REST API routes + Prisma schema (PostgreSQL)
└── app/   # PyQt6 desktop client (accounting workbench)
```

### Web app (`api/`)

| Layer | Stack |
|---|---|
| Framework | Next.js 16 (App Router, Server Components), React 19, TypeScript |
| Database | PostgreSQL (Neon / Prisma Postgres / any Postgres) + Prisma ORM |
| UI | Tailwind CSS v4, shadcn/ui, Lucide icons |
| State | Zustand + SWR |
| i18n | next-intl (ar / en / fr) |

```bash
cd api
pnpm install
cp .env.example .env        # set DATABASE_URL to your PostgreSQL connection string
pnpm db:push                # or: pnpm db:migrate
pnpm db:seed                # optional sample data
pnpm dev                    # http://localhost:3000
```

See [`api/README.md`](api/README.md) and [`api/QUICKSTART.md`](api/QUICKSTART.md) for details.

### Desktop app (`app/`)

PyQt6 desktop interface built with the Fluent-style component set (`qfluentwidgets`).

```bash
cd app
pip install -r requirements.txt
python main.py
```

## 🔐 Environment variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (never commit real credentials) |
| `CLAIM_URL` | Optional one-click claim link for temporary Prisma Postgres databases |

## 📄 License

MIT © Aissa Souieh
