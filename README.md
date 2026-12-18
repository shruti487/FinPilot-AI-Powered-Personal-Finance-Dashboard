# FinPilot – AI-Powered Personal Finance Dashboard

A full-stack personal finance management and analytics application built with **Next.js 15, TypeScript, MongoDB, and Mongoose**. It helps users import and manage transactions, categorise expenses manually or through rule-based and optional AI-powered workflows, set monthly budgets, and understand their financial activity through interactive charts and generated insights.

The application also includes a dedicated review workflow for uncategorised transactions, bulk actions, filter-aware CSV exports, and a dark-mode-friendly interface.

---

## Overview

FinPilot brings everyday personal finance tasks into one place. Users can import transaction data from CSV files, organise transactions by category, review and correct categorisation suggestions, and monitor spending against monthly budgets.

The dashboard presents key financial totals, spending trends, category breakdowns, and automatically generated insights. Filtering, pagination, and CSV export make it easier to work with transaction data.

## Features

### Transaction Import and Management

Import bank or credit card transactions using CSV files. The transactions page provides server-side filtering by text, category, date, and amount, along with pagination and inline category editing. CSV exports use the active filters, so the downloaded records match the current transaction view.

### Transaction Categorisation and Review

Transactions can be categorised manually or through predefined rules. Optional AI endpoints can preview and apply AI-generated category suggestions. The Review page provides a focused workflow for uncategorised transactions, including selection, bulk category updates, and pagination.

### Monthly Budget Management

Create and manage monthly budgets by category. Budget views display the amount spent, the remaining balance, and any overspending, supported by progress indicators. The dashboard also surfaces budget alerts, and the application includes an option to copy the previous month's budgets.

### Financial Dashboard and Insights

The dashboard summarises net totals and budget-versus-spending information. It includes daily income and expense trends, category-level breakdowns, and insight cards highlighting the top category, changes compared with the previous month, and spending spike days.

### Export and Reporting

Export transaction data to CSV while retaining the active search, category, date, amount, uncategorised-status, and sorting filters.

> **Date filter note:** The `To` date filter currently uses an exclusive end date. For example, filtering from `2025-08-01` to `2025-08-31` returns records before `2025-08-31`. To include the final day, use the following date (`2025-09-01`).

---

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 15 (App Router), TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js Route Handlers (Edge/Node) |
| Database | MongoDB, Mongoose |
| Charts | Recharts |
| AI integration | Optional LLM-assisted categorisation and monthly insights |
| Deployment target | Vercel |
| Database hosting | MongoDB Atlas |

---

## Getting Started

### Prerequisites

Make sure you have **Node.js 18 or later**, npm, and access to a MongoDB database. You can use a local MongoDB instance or a MongoDB Atlas connection string.

### 1. Clone the repository

```bash
# HTTPS
git clone https://github.com/7AbdUrRehman7/finance-dashboard.git
cd finance-dashboard
```

Alternatively, use SSH:

```bash
git clone git@github.com:7AbdUrRehman7/finance-dashboard.git
```

### 2. Configure environment variables

Create your local environment file from the example:

```bash
cp .env.example .env.local
```

Set the required MongoDB connection string:

```env
MONGODB_URI=your_mongodb_connection_string
```

For optional AI functionality, configure the model provider key:

```env
OPENAI_API_KEY=your_openai_api_key
```

`MONGODB_URI` is required to connect the application to the database. `OPENAI_API_KEY` is optional and is used for AI categorisation and insights when those features are enabled. Keep credentials private and do not commit `.env.local` to the repository.

### 3. Install dependencies and run locally

```bash
npm install
npm run dev    # http://localhost:3000
```

Open `http://localhost:3000` in your browser to use the application.

> **Troubleshooting:** If Turbopack displays a workspace-root warning because multiple lockfiles are present, remove any extra `package-lock.json` outside this project folder, or set `turbopack.root` in `next.config.ts`.

### 4. Initialise application data

The following endpoints can be opened in a browser or called with curl to initialise categories and sample transaction data.

| Purpose | Endpoint |
|---|---|
| Seed default categories | `http://localhost:3000/api/setup/categories` |
| Seed sample data | `http://localhost:3000/api/seed` |

You can also import your own CSV file through `/import`. Refer to the `samples/` directory for the expected format.

### 5. Build for production

```bash
npm run build
npm start      # serves the production build
```

---

## Screenshots

The screenshots below show the main application pages and their interfaces. Ensure the image files remain in the paths referenced here so that GitHub can display them correctly.

### Dashboard

<p align="center">
  <img src="public/screenshots/dashboard1.png" width="900" alt="Dashboard (top)" /><br/>
  <img src="public/screenshots/dashboard2.png" width="900" alt="Dashboard (middle)" /><br/>
  <img src="public/screenshots/dashboard3.png" width="900" alt="Dashboard (bottom)" />
</p>

### Transactions

<p align="center">
  <img src="public/screenshots/Transactions.png" width="900" alt="Transactions" />
</p>

### Review

<p align="center">
  <img src="public/screenshots/Review.png" width="900" alt="Review" />
</p>

### Budgets

<p align="center">
  <img src="public/screenshots/Budgets.png" width="900" alt="Budgets" />
</p>

---

## Project Structure

The codebase is organised by application pages, API route handlers, reusable components, shared utilities, and database models.

```text
src/
  app/
    dashboard/            # main analytics view
    transactions/         # table + filters + export + pagination
    review/               # review queue with selection and bulk apply
    budgets/              # budgets CRUD + progress/usage
    import/               # CSV importer
    api/
      transactions/
        search/           # server-side filtering + pagination (JSON)
        export/           # CSV export (respects filters)
        [id]/             # per-transaction update (e.g., category)
        uncat/count/
      categorize/         # rules + AI preview/apply
      review/             # bulk apply/reject/pending/populate
      analytics/          # summary/timeseries/insights
      budgets/            # GET/PUT/DELETE, /copy
      setup/categories    # seed categories
      seed                # optional sample seed
  components/             # UI pieces (filters, tables, badges, charts)
  lib/                    # db, budgets, date, suggest, etc.
  models/                 # Mongoose models: Transaction, Category, Budget, Suggestion
```

---

## Application Pages

| Route | Purpose |
|---|---|
| `/dashboard` | Displays net totals, budget-versus-spending information, insights, daily trends, and category summaries. |
| `/transactions` | Supports transaction filtering, CSV export, inline category editing, and pagination. |
| `/review` | Displays uncategorised transactions and supports selection, bulk actions, and pagination. |
| `/budgets` | Manages monthly category budgets and displays spent, remaining, and over-budget amounts with progress indicators. |
| `/import` | Imports CSV files and maps the data to the `Transaction` schema. |

---

## API Reference

The following endpoints cover the application's main transaction, budget, review, analytics, and categorisation workflows.

### Transactions

**`GET /api/transactions/search`**

Returns a server-side filtered and paginated transaction list in JSON format.

| Query parameter | Description |
|---|---|
| `text` | Text search |
| `categoryId` | Category filter |
| `from` | Start date (`YYYY-MM-DD`) |
| `to` | End date (`YYYY-MM-DD`, exclusive) |
| `min`, `max` | Amount range, in cents |
| `onlyUncategorized` | Filter for uncategorised transactions |
| `page`, `limit` | Pagination settings |
| `sort` | `dateAsc`, `dateDesc`, `amountAsc`, or `amountDesc` |

Response shape: `{ page, pageSize, total, items[] }`

**`GET /api/transactions/export`**

Returns a CSV export using the same filters as the search endpoint. Supported query parameters are `text, categoryId, from, to, min, max, onlyUncategorized, sort`.

The CSV includes: Date, Merchant, Description, Category, Amount (CAD), AmountCents, and Id.

### Budgets

| Method | Endpoint | Description |
|---|---|---|
| GET/PUT/DELETE | `/api/budgets` | Upsert or remove a budget using `{ month, categoryId, limitCents }`. |
| POST | `/api/budgets/copy` | Copy the previous month's budgets to the current month. |

### Review

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/review/apply` | Bulk-apply a category using `{ ids: string[], categoryId: string|null }`. |
| POST | `/api/review/reject` | Reject a suggestion, if used. |
| GET | `/api/review/pending` | Retrieve pending suggestions, if used. |
| POST | `/api/review/populate` | Populate suggestions, if used. |

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/summary` | Returns dashboard totals. |
| GET | `/api/analytics/timeseries` | Returns daily data points for charts. |
| GET | `/api/analytics/insights` | Returns insights such as top category, monthly changes, and spending spike day. |

### Categorisation

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/categorize/preview` | Previews suggestions from the rules engine. |
| POST | `/api/categorize/apply` | Applies rule-based categorisation. |
| POST | `/api/categorize/ai/preview` | Previews AI categorisation (optional). |
| POST | `/api/categorize/ai/apply` | Applies AI categorisation (optional). |

---

## Deployment

The application is intended for deployment on **Vercel**, with **MongoDB Atlas** used as the database provider.

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Add the environment variables configured in `.env.local`.
4. Use `npm run build` as the build command for Next.js 15.
5. Keep the default start command.
6. Ensure MongoDB network access settings permit connections from the deployment environment. Configure the appropriate IP access rules or use an authenticated MongoDB SRV connection.

---

## Future Enhancements

The following items are potential improvements and are not represented as completed functionality unless implemented separately.

### Authentication and Validation

Add authentication with NextAuth using email or Google sign-in, and protect `/transactions`, `/review`, and `/budgets`. This would require `NEXTAUTH_URL`, `NEXTAUTH_SECRET`, and Google OAuth credentials when Google sign-in is enabled.

Introduce Zod to validate API query parameters and request bodies, including those used by `/api/transactions/search` and `/api/transactions/export`. Shared schemas could be used by both server handlers and client forms.

### Database Performance and Deeper Insights

Add indexes to the `Transaction` model to improve query performance:

```ts
TransactionSchema.index({ postedAt: -1 });
TransactionSchema.index({ categoryId: 1, postedAt: -1 });
TransactionSchema.index({ amountCents: -1, postedAt: -1 });
TransactionSchema.index({ merchant: "text", rawDesc: "text" }); // optional
```

Financial insights could be extended with top-merchant analysis, burn-rate comparisons against the previous month, and projected month-end spending.

### Scheduled Tasks, Testing, and Reliability

Vercel Cron could run a nightly rollup endpoint (`/api/cron/rollup`) to precompute insights. Scheduled weekly or monthly budget summaries could be delivered through email services such as Resend or SendGrid, or through in-app notifications.

Testing could be expanded with Vitest for utility functions and API handlers, React Testing Library for component and UI behaviour, and Playwright for end-to-end workflows such as import, categorisation, review, and budget management.

Further reliability improvements include loading skeletons, informative empty states, user-friendly 404 and 500 pages, and error monitoring through Sentry or a similar service.

### Additional Finance and Platform Features

Potential extensions include direct bank imports through Plaid or Salt Edge, financial goal tracking with what-if calculations, and PDF exports for filtered dashboard reports.

Accessibility and internationalisation improvements could include keyboard navigation, ARIA roles and labels, and configurable locale, date, and number formatting.

AI functionality could be extended with model confidence scores, explanations for category suggestions, and prompt caching or request consolidation to reduce latency and API costs.

### Deployment Considerations

The planned deployment uses Vercel for the web application and API routes, with MongoDB Atlas as the database provider. Keep the required environment variables documented in `.env.example`. Review Next.js caching behaviour and consider `dynamic = 'force-dynamic'` where appropriate.

---

## Acknowledgements

This project is inspired by real-world personal finance and fintech workflows. Thanks to the open-source maintainers and communities behind **Next.js, TypeScript, Tailwind CSS, MongoDB, Mongoose, and Recharts**.

---

**Note:** Optional AI functionality depends on configuring a supported model provider and enabling the corresponding endpoints. Items listed in **Future Enhancements** describe possible next steps, not necessarily features available in the current implementation.
