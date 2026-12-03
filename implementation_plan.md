# Artha — Personal Finance Management & AI Budget Platform

Artha is an AI-powered personal finance, budgeting, and wealth management platform built around the exact accounting logic of your **Master of Accounting** spreadsheet, backed by Cloud SQL (PostgreSQL), Firebase Google Sign-In, live Google Sheets synchronization, and a data-grounded Gemini AI Financial Assistant.

---

## User Review & Critical Decisions

> [!IMPORTANT]
> **Confirmed Preferences**: All four setup decisions from our initial alignment are locked into this blueprint. Upon approval, two brief platform confirmation cards will appear during provisioning: one to create your **Cloud SQL PostgreSQL** instance and one to authorize **Google Sheets** access for live spreadsheet sync.

- **Confirmed — Brand Identity**: **Artha**
- **Confirmed — Spreadsheet Data Strategy**: **Live Google Sheets sync** (read/write with deduplication and explicit write confirmation) **plus initial seed** from your uploaded `Master_of_Accounting` Dashboard CSV.
- **Confirmed — Database & Authentication**: **Cloud SQL (PostgreSQL)** via Drizzle ORM paired with **Google Sign-In (Firebase Authentication)**.
- **Confirmed — Theme & Language**: **Light and Dark mode toggle** in **English** with INR (`₹`) formatting and `DD-MM-YYYY` dates.
- **Recommended Default — AI Model**: Server-side `gemini-4-hydrogen` with structured function calling over verified PostgreSQL financial queries (ensuring fast responses and exact backend math with no paid-tier gate required).

---

## 1. Spreadsheet Analysis (`Master_of_Accounting`)

Inspection of your uploaded `Master_of_Accounting` file confirmed it is a single-sheet CSV export of the **Personal Finance Dashboard** worksheet. Because CSV exports flatten formulas and omit secondary tabs, Artha preserves every accounting rule revealed by the Dashboard Data Engine and provides live Google Sheets sync to pull your remaining itemized worksheets once connected.

### Accounting Formulas & Exact Baseline Preserved

| Financial Dimension | Extracted Structure & Seed Baseline | Preserved Accounting Rule |
| :--- | :--- | :--- |
| **Liquidity Accounts (4)** | `Primary Savings Bank` (₹5,300.00 · 16.2%), `Cash in Hand` (₹27,400.00 · 83.8%), `Digital Wallet` (₹0.00), `Primary Credit Card` (₹0.00) | `Net Liquidity = (Bank + Cash + Wallet) − Credit Card` = **₹32,700.00**. Credit card spend increments card balance (`+`); card bill payments from bank reduce both bank balance and card liability (`−`). |
| **Asset Classes (4)** | `Bank Balance` (₹5,300.00), `Cash & Wallets` (₹27,400.00), `Investments & FDs` (₹0.00), `Physical Assets` (₹105,000.00) | `Total Assets = Liquid Assets + Investments & FDs + Physical Assets` = **₹137,700.00**. |
| **Liabilities & Net Worth** | `Total Liabilities` (₹0.00) | `Total Net Worth = Total Assets − Total Liabilities` = **₹137,700.00**. |
| **Monthly Cash Flow** | December baseline: Income **₹30,000.00**, Expenses **₹11,500.00**, Net Savings **₹18,500.00**, Savings Rate **61.7%** | `Monthly Savings = Income − Expenses` (excluding internal transfers). `Savings Rate = (Savings / Income) × 100`. |
| **Expense Categories (14)** | `Food` (₹1,500), `Education` (₹10,000), `Travel`, `Fuel`, `Shopping`, `Mobile & Internet`, `Electricity`, `Entertainment`, `Healthcare`, `Personal Care`, `Subscriptions`, `Family Expenses`, `Bike Maintenance`, `Other Expenses` | Seeded directly as default categories with optional subcategories and monthly budget caps. |
| **Transfers & Integrity** | Account-to-account moves (e.g., Bank → Cash ATM withdrawal, Bank → Credit Card bill) | Modeled as first-class `transfer` records linking source and destination accounts so they adjust balances accurately without inflating Income or Expenses (zero double counting). |

---

## 2. Overview & Core Concept

- **What It Does**: Replaces error-prone manual spreadsheet maintenance with a unified fintech workspace for tracking daily Cash, UPI, Bank, and Credit Card transactions, planning monthly budgets, reconciling accounts, monitoring net worth (assets minus liabilities), tracking savings goals, syncing with Google Sheets, and consulting an AI Financial Assistant grounded directly in your PostgreSQL ledger.
- **Target Audience**: Individual earners and household finance managers in India who want Apple/Stripe-grade visual clarity without sacrificing true double-check accounting rigor in INR (`₹`).
- **Key Value**: Transforms passive transaction logging into active financial guidance—answering real affordability, cash-flow, and budget questions using verified backend math, and proposing concrete budgets or savings plans that require explicit user approval before saving.

---

## 3. User Experience & Visual Design

### Key User Flows

1. **Sign-In & Workspace Initialization**: User signs in via the official **Sign in with Google** button. On first login, Artha automatically provisions their personal ledger in PostgreSQL seeded with the exact 4 accounts, 14 categories, ₹105,000 physical asset baseline, and December ₹30,000 income / ₹11,500 expense entries so every dashboard metric reconciles immediately to **₹137,700.00 Net Worth** and **₹32,700.00 Net Liquidity**.
2. **Overview & Date Exploration**: The Overview screen leads with primary wealth metrics (Net Worth, Available Liquidity, Monthly Income, Expenses, Savings & Savings Rate) and interactive date range filters (`Today`, `This Week`, `This Month`, `Last Month`, `This Year`, `Custom Range`). Charts update dynamically from live database queries.
3. **Daily Transaction & Transfer Logging**: From any view via the top bar primary action (`+ Add Transaction`) or the **Transactions** screen, users log Income, Expense, or Transfer entries (specifying date, category, subcategory, account, payment method `UPI / Cash / Bank Transfer / Card`, recurring cadence, and notes). Account balances, budgets, and net worth update atomically.
4. **Budgeting & Proactive Alerts**: In **Budgets**, users set monthly limits per category and overall savings targets, viewing Planned vs. Actual utilization bars with explicit text status labels (`On Track`, `Approaching Limit`, `Exceeded`). Smart notifications surface approaching/exceeded budgets, unusual spending spikes, and upcoming recurring bills.
5. **AI Financial Assistant & Approval Workflow**: In **AI Financial Assistant**, users pick suggested prompts (e.g., *"Can I afford a ₹15,000 purchase?"*, *"Create a monthly budget for me"*) or ask natural follow-ups. The server invokes deterministic PostgreSQL calculation tools, renders clear answers separating **Verified Facts** from **Recommendations** (with inline mini-charts where helpful), and renders an interactive **Review & Approve Proposal** card whenever proposing a new budget or savings goal—never mutating records without explicit confirmation.
6. **Live Google Sheets Sync**: In **Settings → Google Sheets Sync**, users paste or select a Google Spreadsheet ID, inspect detected tabs dynamically (never hardcoding sheet names), preview deduplicated rows to import into PostgreSQL, or export/append new transactions back to Sheets behind a mandatory confirmation dialog detailing the exact rows affected.

### Visual Identity & Theme

- **Aesthetic Direction**: Precision fintech minimalism modeled after Stripe, Linear, Revolut, and Apple Finance—calm neutral space, crisp 1px hairline structure, high-density scannable ledgers, and zero decorative clutter.
- **Color Palette & Dual-Theme Tokens (60-30-10 Discipline)**:
  - *Light Mode (Default)*: Canvas `--background: #F8FAFC`, elevated flat surfaces `--surface: #FFFFFF`, hairline dividers `--border: #E2E8F0`, primary ink `--foreground: #0F172A`, secondary text `--muted: #64748B`.
  - *Dark Mode (`<html class="dark">` with Tailwind v4 `@custom-variant dark`)*: Canvas `--background: #0B1120`, elevated flat surfaces `--surface: #111827`, hairline borders `--border: #1E293B`, primary ink `--foreground: #F8FAFC`, secondary text `--muted: #94A3B8`.
  - *Accent & Semantic States (10% Budget)*: High-contrast primary actions (`#0F172A` light / `#F8FAFC` dark) with refined Indigo (`#4F46E5` / `#6366F1`) for active chart series and focus rings. Semantic status hues—Emerald (`#16A34A`), Amber (`#D97706`), Crimson (`#DC2626`)—are always paired with clear text labels, never color alone.
- **Typography & Tabular Discipline (2+1 Rule)**:
  - *Display & Navigation*: **Plus Jakarta Sans** (crisp geometric clarity for page titles, KPIs, and sidebar items).
  - *Body & Dense UI*: **DM Sans** (high legibility across forms, tables, and chat prose).
  - *Financial Figures & Dates*: **JetBrains Mono** with `tabular-nums` on every currency figure, percentage, and `DD-MM-YYYY` date so columns align cleanly with zero jitter.
- **Layout & Restraint Rules**:
  - Persistent `256px` left sidebar with the exact 9 navigation views (`Overview`, `Transactions`, `Budgets`, `AI Financial Assistant`, `Accounts`, `Assets & Liabilities`, `Financial Reports`, `Goals & Planning`, `Settings`) collapsing cleanly into a responsive drawer on tablet/mobile.
  - Clean single-row top bar with current view breadcrumb on the left and focused primary actions on the right (Smart Notifications trigger, Theme toggle, `+ Add Transaction`, and User Profile menu).
  - Strict zero-pill metadata discipline (unboxed text separated by `·`), single-elevation flat cards with 1px hairlines (no cards nested inside cards, no thick left accent borders, no pulsing status dots).

### Interactive Feedback & Motion

- Sub-200ms hover and active transitions (`cubic-bezier(0.16, 1, 0.3, 1)`), smooth theme switching without contrast flicker, matched-geometry skeleton loaders while fetching data, clean empty states with primary CTAs, inline form validation, and non-intrusive toast confirmations for ledger writes.

---

## 4. Key Product Decisions & Trade-Offs

- **Decision 1 — PostgreSQL as System of Record + Controlled Google Sheets Sync**
  - *Chosen Approach*: Cloud SQL PostgreSQL (via Drizzle ORM) serves as the authoritative transactional database; Google Sheets operates as an optional bi-directional synchronized source with hash-based deduplication (`external_sync_hash`) and explicit confirmation before writeback.
  - *Why*: Google Sheets API rate limits and flattened cell formats cannot guarantee ACID atomicity, fast multi-filter reporting, or safe concurrent edits. Keeping PostgreSQL authoritative guarantees instant dashboard accuracy while preserving your spreadsheet workflow.
  - *Alternatives Considered*: Reading/writing Google Sheets directly on every page load (rejected due to latency, formula breakage risk, and rate limits).
- **Decision 2 — Deterministic Backend Financial Engine + Gemini Tool Calling**
  - *Chosen Approach*: All balances, savings rates, budget variances, affordability checks, and anomalies are computed by pure, unit-tested TypeScript financial functions over PostgreSQL rows. Gemini (`gemini-4-hydrogen`) invokes these backend tools via `FunctionDeclaration` and synthesizes explanations, charts, and actionable proposals.
  - *Why*: Eliminates LLM arithmetic hallucinations and ensures every rupee figure cited in chat matches the Overview and Reports screens down to the paise.
  - *Alternatives Considered*: Dumping raw transaction CSV into a prompt (rejected due to context limits and arithmetic drift).
- **Decision 3 — Exact Paise Storage & First-Class Transfers**
  - *Chosen Approach*: Store all monetary amounts as exact integer paise (`bigint`/`integer` where `₹1.00 = 100 paise`) or fixed `numeric(14,2)` converted cleanly in the financial calculation layer, and separate `income`, `expense`, and `transfer` transaction types.
  - *Why*: Prevents binary floating-point rounding errors (e.g., `0.1 + 0.2 !== 0.3`) and guarantees internal transfers never corrupt savings rates.

---

## 5. Technical Architecture & Data Strategy

### System & Component Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        Browser Client (React + Tailwind v4)                │
│                                                                            │
│  ┌─────────────────────┐  ┌─────────────────────────────────────────────┐  │
│  │ Auth & Token Store  │  │ 9-View Workspace Shell + Light/Dark Theme   │  │
│  │ • Firebase Auth     │  │ • Overview       • Accounts & Reconcile     │  │
│  │ • In-memory Google  │  │ • Transactions   • Assets & Liabilities     │  │
│  │   Sheets OAuth token│  │ • Budgets        • Reports & CSV Export     │  │
│  └──────────┬──────────┘  │ • AI Assistant   • Goals & Planning         │  │
│             │             │ • Settings & Google Sheets Sync             │  │
│             │             │ • Smart Notifications Drawer                │  │
│             │             └──────────────────────┬──────────────────────┘  │
└─────────────┼────────────────────────────────────┼─────────────────────────┘
              │ Bearer Firebase ID Token           │ JSON REST + In-Memory
              │ (+ Sheets OAuth Token on sync)     │ Sheets Bearer Header
              ▼                                    ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   Express Backend Server (Port 3000 + Vite)                │
│                                                                            │
│  ┌──────────────────────────┐    ┌──────────────────────────────────────┐  │
│  │ Auth Middleware          │    │ Deterministic Financial Engine       │  │
│  │ • Firebase Admin verify  │───▶│ • Balance & Net Liquidity Math       │  │
│  │ • Upsert user in PG      │    │ • Cash Flow, Budgets & Anomalies     │  │
│  │ • Strict user_id scoping │    │ • Affordability & Goal Projections   │  │
│  └──────────────────────────┘    └───────────┬──────────────┬───────────┘  │
│                                              │              │              │
│  ┌──────────────────────────┐    ┌───────────▼──────────┐   │              │
│  │ Gemini AI Orchestrator   │───▶│ Drizzle ORM + pg Pool│   │              │
│  │ • gemini-4-hydrogen      │    │ (Cloud SQL Object    │   │              │
│  │ • Verified Finance Tools │    │  Pool via SQL_* env) │   │              │
│  │ • Proposal-only Actions  │    └───────────┬──────────┘   │              │
│  └──────────────────────────┘                │              │              │
│                                              │              ▼              │
│  ┌──────────────────────────┐                │   ┌──────────────────────┐  │
│  │ Google Sheets Sync Proxy │────────────────┘   │ Sheets v4 REST API   │  │
│  │ • Sheet tab discovery    │───────────────────▶│ • Read tabs & values │  │
│  │ • Hash deduplication     │                    │ • Confirmed append   │  │
│  └──────────────────────────┘                    └──────────────────────┘  │
└──────────────────────────────────────────────┼─────────────────────────────┘
                                               ▼
                        ┌────────────────────────────────────┐
                        │   Cloud SQL (PostgreSQL) Database  │
                        └────────────────────────────────────┘
```

### Relational Database Schema (PostgreSQL / Drizzle)

All tables scope every row to `user_id` (referencing `users.id`, linked to Firebase `uid`) with foreign key integrity and exact monetary precision:

- **`users`**: `id`, `uid` (unique Firebase UID), `email`, `display_name`, `currency` (`INR`), `theme_preference`, `notification_prefs` (JSONB), `seeded_at`, `created_at`.
- **`accounts`**: `id`, `user_id`, `name`, `type` (`savings_bank` | `cash` | `digital_wallet` | `credit_card`), `opening_balance_paise`, `reconciled_balance_paise`, `last_reconciled_at`, `notes`, `is_archived`.
- **`categories`**: `id`, `user_id`, `name`, `type` (`expense` | `income`), `subcategories` (JSONB array), `is_default`.
- **`transactions`**: `id`, `user_id`, `type` (`income` | `expense` | `transfer`), `amount_paise`, `date` (`YYYY-MM-DD`), `account_id`, `destination_account_id` (for transfers), `category_id`, `subcategory`, `payment_method` (`UPI` | `Cash` | `Bank Transfer` | `Credit Card` | `Debit Card`), `description`, `notes`, `is_recurring`, `recurrence_interval`, `next_due_date`, `is_reconciled`, `external_sync_hash` (unique per user for Google Sheets deduplication), `created_at`.
- **`budgets`**: `id`, `user_id`, `month` (`YYYY-MM`), `category_id` (nullable for overall monthly savings target), `limit_paise`, `savings_target_paise`, `notes`.
- **`assets_liabilities`**: `id`, `user_id`, `kind` (`asset` | `liability`), `asset_class` (`investments_fds` | `physical_assets` | `vehicle` | `electronics` | `jewellery` | `loan` | `other`), `name`, `current_value_paise`, `previous_value_paise`, `notes`, `updated_at`.
- **`goals`**: `id`, `user_id`, `name`, `target_amount_paise`, `saved_amount_paise`, `deadline` (`YYYY-MM-DD`), `monthly_contribution_paise`, `notes`, `status`.
- **`ai_conversations` & `ai_messages`**: `id`, `user_id`, `title`, `role` (`user` | `assistant`), `content`, `structured_data` (JSONB for inline charts & verified metrics), `proposed_action` (JSONB for pending/approved/dismissed budget or goal proposals), `created_at`.
- **`sheet_sync_configs`**: `id`, `user_id`, `spreadsheet_id`, `spreadsheet_name`, `sheet_mappings` (JSONB mapping discovered tab names to transactions/accounts/assets), `last_synced_at`, `last_sync_status`.

### Interactive Component & State Mapping

- **Global Ledger Mutations**: Creating, editing, or deleting a transaction, transfer, budget, asset, liability, or goal validates inputs client- and server-side, executes atomically in PostgreSQL, and triggers immediate state refresh across Dashboard KPIs, Charts, Account Balances, Notifications, and AI tool queries.
- **AI Financial Assistant Tools (Read-Only + Proposal Generation)**:
  1. `get_financial_summary(startDate, endDate)` — Income, expenses, savings, savings rate, net liquidity, net worth.
  2. `get_category_breakdown(startDate, endDate)` — Ranked category spend, share %, and MoM comparison.
  3. `get_budget_status(month)` — Planned vs. actual per category, exceeded/approaching alerts, safe weekly spend allowance.
  4. `check_affordability(amountInr, description)` — Evaluates purchase impact against net liquidity, remaining monthly budget, recurring bills, and savings goals.
  5. `get_recurring_and_goals()` — Upcoming bills, subscriptions, and goal contribution schedules.
  6. `propose_monthly_budget(month, allocations, savingsTarget, rationale)` — Returns a structured proposal card rendered in chat with **Review & Approve** / **Dismiss** buttons; clicking **Approve** calls the budget upsert API.
  7. `propose_savings_goal(name, targetAmount, deadline, monthlyContribution, rationale)` — Returns a structured approval card; never saves without user confirmation.
- **Google Sheets Synchronization Flow**:
  - Client authenticates via Firebase Google Sign-In with `https://www.googleapis.com/auth/spreadsheets` scope (access token cached strictly in memory, never `localStorage`).
  - **Import**: Fetches spreadsheet metadata to list actual worksheet tabs, parses selected Ledger/Dashboard/Assets rows, computes deterministic hashes (`date|type|amount|account|description`), previews new vs. already-imported rows, and commits only new rows to PostgreSQL.
  - **Export / Writeback**: Computes unsynced local transactions, opens a mandatory confirmation modal listing exact row counts and destination tab, and appends rows via the Sheets v4 API only after explicit user confirmation.

### Security & Privacy Safeguards

- **Server-Side Secret Isolation**: `GEMINI_API_KEY` and Cloud SQL credentials (`SQL_HOST`, `SQL_USER`, `SQL_PASSWORD`, `SQL_DB_NAME`) remain strictly on the Express backend and never enter the browser bundle.
- **Verified Identity & Strict Data Scoping**: Every `/api/*` endpoint verifies the caller's Firebase ID token using `firebase-admin` and filters all queries by the authenticated user's PostgreSQL `user_id`, preventing cross-user data access.
- **Parameterized Queries & Safe Handling**: All database operations use Drizzle ORM's parameterized query builder with strict schema validation; OAuth access tokens remain in browser memory only and are cleared on sign-out.

---

## 6. Verification & Testing Plan

- **Unit Tests (`node:test`)**: Deterministic tests covering INR formatting, paise arithmetic, Net Liquidity formula (including credit card sign convention), Net Worth formula, transfer non-double-counting, budget utilization statuses, affordability calculations, and Sheets sync hash deduplication.
- **Database Schema Verification**: Push Drizzle schema to Cloud SQL and verify all tables/columns via `information_schema.columns`.
- **End-to-End Browser Verification**: Inspect rendered desktop (`1440×900`) and mobile (`390×844`) layouts in both Light and Dark themes, verify zero console/API errors, and test live journeys across Overview filters, Transaction creation/transfer, Budget editing, AI Assistant insights/proposals, Account reconciliation, and Settings.
