---
title: "Personal Finance Management"
status: "in-development"
featured: true
date: "2026-12"
summary: "Working MVP for recording income and expenses in seconds: cent-precise values, CSV statement import, debt tracking, and a dashboard of the month's financial health."
technologies:
  - "Python 3.12 / FastAPI"
  - "SQLAlchemy 2 / Alembic"
  - "React 19 / TypeScript"
  - "Vite / TanStack Query"
  - "PostgreSQL / SQLite"
  - "Docker / Railway"
  - "pytest / Vitest"
skills:
  - "UX Fast-Input"
  - "Monetary precision (integer cents)"
  - "CSV import with deduplication"
  - "Data visualization (charts)"
  - "User data isolation"
  - "Automated tests (169 backend + 30 frontend)"
links:
  demo: "https://gestaofinanceira-production-7dc36770.up.railway.app/"
  repository: "https://github.com/LucasAlvesLougon/gestao_financeira"
---

## 1. Problem

Many people give up on spreadsheets and finance apps because recording is slow and bureaucratic. Small expenses pile up unrecorded, and the monthly picture becomes hard to read.

## 2. Target audience

People who want to record income and expenses quickly and understand, at a glance, how much came in, how much went out, what the balance is, and where the money is going.

## 3. Solution

A web application with a REST API and a single-page interface. The entry form remembers the last account and category of each type, so repeating an expense is **amount + Enter**. The dashboard summarizes the month in one screen.

## 4. Main features

- **Fast entry:** The amount field works like an ATM (typing `1050` becomes `10,50`), with focus returning to it after each entry.
- **Accounts and categories:** Multiple accounts with an initial balance, a default category set created at sign-up, and custom categories.
- **Transactions:** Income and expense CRUD, period filters, and bulk delete, category change, and account change.
- **Dashboard:** Total balance, income × expenses × month balance, six-month evolution, expenses by category, and balance by account.
- **Recurring entries:** Rent, subscriptions, and salary are posted on their due date; upcoming ones appear as "To be paid" with the month's forecast balance.
- **CSV import:** Nubank card statements and account statements plus a generic CSV, with a preview, a category suggested from history, and **deduplication** so resending a file creates no duplicates.
- **Debts:** Total, amount paid, deadline, progress, and suggested monthly installment; each payment becomes an expense.
- **Export:** Statement in a pt-BR CSV for Excel, with protection against formula injection.

## 5. Architecture and technical decisions

```mermaid
flowchart LR
   U([User])

   UI["Interface<br/>React + TypeScript + Vite<br/>Fast entry, dashboard, import"]

   API["API<br/>FastAPI + Pydantic<br/>JWT auth and business rules"]

   SVC["Services<br/>Reports, import,<br/>recurring entries, debts"]

   DB[("Data<br/>PostgreSQL (production)<br/>SQLite (development)")]

   U --> UI
   UI -->|"/api"| API
   API --> SVC
   SVC --> DB
   DB --> SVC
   SVC --> API
   API --> UI
```

<br>

- **Integer cents:** Every monetary value is stored as an integer (R$ 10,50 = `1050`), from the database to the interface. Sums run in the database with `SUM` over integers, and the frontend formats values with integer arithmetic only.
- **Dates as `YYYY-MM-DD` text:** Avoids the UTC shift of `new Date("YYYY-MM-DD")` in Brazil.
- **Debt as an expense:** Each payment is a transaction linked to the debt, so balance, reports, and progress always agree.
- **Idempotent recurring entries:** A unique constraint on (`recurring_rule_id`, `date`) prevents duplicated postings, even with the app open in two tabs.
- **CSV import without banking integration:** Manual upload in two steps (preview and confirmation), with deduplication by bank identifier or a hash of date, amount, description, and occurrence.
- **Single-service deploy:** A multi-stage Docker image builds the frontend and serves it together with the API under `/api`, on Railway with managed PostgreSQL. One origin means no CORS.
- **Database portability:** Enums stored as `VARCHAR` and Alembic in batch mode keep SQLite and PostgreSQL migrations identical.

## 6. Security and privacy

- Passwords hashed with argon2; JWT tokens with expiration.
- Every query filters by `user_id`, and another user's resource answers `404`, covered by dedicated isolation tests.
- Login attempt limit (`429` with `Retry-After`), `/docs` disabled in production, and the app refuses to start in production with a weak secret key.
- New sign-ups can be turned off for personal use (`ALLOW_REGISTRATION`).

## 7. Implementation challenges

- **Future recurring entries counted early:** The first version posted every occurrence of the month, including future ones, discounting them from the balance too soon. Generation now creates only occurrences up to today.
- **Duplicate generation under StrictMode:** The second call hit the unique constraint and returned a 500. The conflict is now handled by rolling back, recalculating, and retrying.
- **Real bank statement format:** A real card statement showed Nubank uses comma decimals and quotes (`"1.234,56"`), so the real format became a test.

## 8. Result

The repository documents the API, the frontend, and the decisions (ADRs). The suite has **169 backend tests** and **30 frontend tests**, with isolation between users and financial calculations covered. The application is published on Railway; the remaining post-deploy checks (database backup and verification against the local data) are still in progress.

## 9. Next steps

- Set up database backups.
- Prevent a deleted recurring-generated entry from being recreated on app open.
- Add reports comparing planned and actual budgets by category.
