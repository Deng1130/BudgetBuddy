# 💰 BudgetBuddy

> A modern, intuitive personal finance and subscription tracking application built with **Next.js 16 (App Router)**, **React 19**, **Supabase**, and **Tailwind CSS v4**.

![Next.js](https://img.shields.io/badge/Next.js-16.3.8-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19.2.8-61dafb?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Auth-3ecf8e?style=for-the-badge&logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.0-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture & Tech Stack](#-architecture--tech-stack)
- [Database Schema & Security](#-database-schema--security)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Database Setup](#database-setup)
  - [Authentication & External Resources](#authentication--external-resources)
  - [Environment Configuration](#environment-configuration)
  - [Running the App](#running-the-app)
- [Deploying to Vercel](#-deploying-to-vercel)
- [Application Routes](#-application-routes)
- [Available Scripts](#-available-scripts)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

**BudgetBuddy** is a full-featured personal finance tracker designed to provide clarity and control over daily expenses and recurring bills. Whether tracking coffee purchases, analyzing monthly groceries, or managing multi-frequency recurring bills (utilities, subscriptions, rent), BudgetBuddy combines modern UI aesthetics with resilient backend data isolation via Supabase Row Level Security (RLS).

### Core Highlights
- **Real-Time Financial Dashboard**: Bento-grid layout showing monthly commitments, spent totals, upcoming bills, and dynamic category breakdowns.
- **Automated Recurring Bills**: Intelligent recurrence engine that calculates due dates, tracks payment completion, and projects upcoming dues.
- **Interactive 30-Day Due Timeline**: Visual calendar strip to preview and mark bill instances as paid or unpaid with one click.
- **Customizable Theming**: Full Light and Dark mode support coupled with 5 accent color themes (*Emerald*, *Ocean*, *Sunset*, *Royal*, *Rose*).
- **Responsive Experience**: Optimized for mobile and desktop with an adaptive side rail on widescreen and a floating bottom tab bar on mobile.

---

## ✨ Key Features

### 📊 1. Comprehensive Financial Dashboard
- **Personalized Greeting**: Time-aware greeting based on the user's localized time.
- **This Month's Total Card**: Big-number typography breaking down total monthly commitments, actual money spent, and pending bills.
- **Quick Add Trigger**: Instant in-place expense logger directly from the dashboard.
- **Category Spending Distribution**: Visual progress bars highlighting top spending categories with percentage allocations.
- **Upcoming Bills Preview**: Quick glimpse at the most urgent pending commitments.

### 💳 2. Expense Tracking & Management
- **Full CRUD Lifecycle**: Add, update, view, and delete expenses with instantaneous UI updates and path revalidation.
- **Multi-Filter Engine**:
  - Filter by date range: *This Month*, *Last Month*, *All Time*, or *Custom Date Range*.
  - Filter by category: Food & Dining, Transport, Housing, Utilities, Entertainment, Healthcare, Education, Shopping, Subscriptions, and Other.
- **Live Summary**: Real-time sum calculation based on currently applied filters.
- **Strict Validation**: Powered by Zod schemas validating amounts, categories, and calendar dates.

### 🔁 3. Recurring Bills & Subscription Lifecycle
- **Flexible Recurrence Frequencies**: Support for `daily`, `weekly`, `biweekly`, `monthly`, `quarterly`, and `yearly` cycles with customizable intervals (e.g., every 2 weeks, every 3 months).
- **Finite or Infinite Recurrence**: Track subscriptions that repeat indefinitely or auto-expire after a specified repetition count.
- **PostgreSQL Instance Generator**: Database-level function (`generate_bill_instances`) that computes concrete payment instances into `recurring_bill_instances`.
- **Payment Status Toggle**: One-click toggle between paid and unpaid statuses with timestamped payment history (`paid_at`).
- **Interactive 30-Day Timeline**: Horizontal timeline spanning 3 days in the past, today, and 26 days forward to monitor payment schedules.

### 🎨 4. Theme & Appearance Personalization
- **Dark & Light Mode**: Seamless theme switching using CSS variables and HTML `data-theme` attributes.
- **5 Curated Color Accents**:
  - 🟢 **Emerald**: Fresh green finance aesthetic (Default).
  - 🔵 **Ocean**: Crisp blue corporate tone.
  - 🟠 **Sunset**: Energetic warm orange.
  - 🟣 **Royal**: Elegant purple accent.
  - 🔴 **Rose**: Vibrant crimson tone.
- **Local Persistence**: Remembers theme mode and accent color choices via `localStorage`.

### 🔒 5. Enterprise-Grade Security & Auth
- **Supabase Authentication**: Secure session handling with Email/Password and Google OAuth.
- **Next.js Middleware Session Refresh**: Cookie-based server-side session refreshing via `@supabase/ssr`.
- **Row Level Security (RLS)**: Strict PostgreSQL security policies ensuring users can only read, insert, update, and delete their own records.
- **Automated Profile Provisioning**: Database trigger (`handle_new_user`) that creates a `profiles` entry whenever a new user signs up.

---

## 🛠 Architecture & Tech Stack

```mermaid
graph TD
    Client[Browser / Mobile Client] -->|HTTPS / Next.js SSR| NextServer[Next.js 16 App Router]
    NextServer -->|Server Actions & Middleware| SupabaseAuth[Supabase Auth]
    NextServer -->|Data Access Layer DAL| SupabaseDB[(PostgreSQL Database)]
    SupabaseDB -->|RLS Policies| ProtectedData[User Expenses & Bills]
    SupabaseDB -->|Triggers & Stored Procs| StoredProcs[generate_bill_instances / handle_new_user]
```

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Framework** | [Next.js 16](https://nextjs.org/) | App Router, Server Actions, Server Components, Route Handlers |
| **Frontend UI** | [React 19](https://react.dev/) | React Server Components (RSC) and client-side interactivity |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) | CSS variables-driven tokens, inline theme configurations |
| **Motion** | [Framer Motion](https://www.framer.com/motion/) | Smooth modal transitions and timeline animations |
| **Icons** | [Lucide React](https://lucide.dev/) | Modern, lightweight SVG iconography |
| **Database & Auth** | [Supabase](https://supabase.com/) | PostgreSQL, Auth, Row Level Security (RLS), PL/pgSQL functions |
| **Validation** | [Zod](https://zod.dev/) | Type-safe schema validation on client and server |
| **Dates** | [date-fns](https://date-fns.org/) | Date arithmetic, window generation, and timezone formatting |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | Strict type checking across database models and components |

---

## 🗄 Database Schema & Security

The database schema is defined in [`supabase/migrations/001_initial_schema.sql`](supabase/migrations/001_initial_schema.sql).

### Entity Relationship Model

```
profiles
├── id (UUID, PK -> auth.users.id)
├── display_name (TEXT)
├── avatar_url (TEXT)
├── preferred_currency (TEXT, default 'USD' / 'PHP')
└── created_at (TIMESTAMPTZ)
     │
     ├──< expenses
     │    ├── id (UUID, PK)
     │    ├── user_id (UUID, FK -> profiles.id)
     │    ├── title (TEXT)
     │    ├── amount (NUMERIC(12, 2))
     │    ├── category (expense_category ENUM)
     │    ├── expense_date (DATE)
     │    └── notes (TEXT)
     │
     └──< recurring_bills
          ├── id (UUID, PK)
          ├── user_id (UUID, FK -> profiles.id)
          ├── title (TEXT)
          ├── amount (NUMERIC(12, 2))
          ├── category (expense_category ENUM)
          ├── frequency (bill_frequency ENUM)
          ├── interval_value (INT)
          ├── start_date (DATE)
          ├── total_repetitions (INT, NULL = infinite)
          ├── repetitions_completed (INT)
          ├── is_active (BOOLEAN)
          └── notes (TEXT)
               │
               └──< recurring_bill_instances
                    ├── id (UUID, PK)
                    ├── bill_id (UUID, FK -> recurring_bills.id)
                    ├── user_id (UUID, FK -> profiles.id)
                    ├── due_date (DATE)
                    ├── amount (NUMERIC(12, 2))
                    ├── is_paid (BOOLEAN)
                    └── paid_at (TIMESTAMPTZ)
```

### Stored Procedures & Triggers
- **`handle_new_user()`**: Trigger on `auth.users` insertion to automatically create a corresponding `profiles` row.
- **`generate_bill_instances(p_bill_id UUID, p_count INT)`**: Automatically calculates future payment schedules according to the specified frequency and interval.
- **Row Level Security**: Explicit policies enforce that `auth.uid() = user_id` across `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.

---

## 📁 Project Structure

```text
BudgetBuddy/
├── docs/                                # Technical setup guides
│   └── SUPABASE_AUTH_SETUP.md           # Supabase Auth & Google OAuth guide
├── public/                              # Static public assets
├── src/
│   ├── app/                             # Next.js App Router
│   │   ├── auth/
│   │   │   └── callback/route.ts        # OAuth exchange callback handler
│   │   ├── dashboard/
│   │   │   ├── bills/                   # Recurring bills page & server actions
│   │   │   │   ├── actions.ts           # Bill CRUD & pay/unpay actions
│   │   │   │   └── page.tsx
│   │   │   ├── expenses/                # Expenses page & server actions
│   │   │   │   ├── actions.ts           # Expense CRUD server actions
│   │   │   │   └── page.tsx
│   │   │   ├── settings/                # User preferences & account settings
│   │   │   │   └── page.tsx
│   │   │   ├── error.tsx                # Dashboard error boundary
│   │   │   ├── layout.tsx               # AppShell wrapper with auth check
│   │   │   └── page.tsx                 # Main dashboard bento grid
│   │   ├── login/                       # Authentication (Sign In & Sign Up)
│   │   │   ├── actions.ts               # Sign in, sign up, sign out actions
│   │   │   └── page.tsx                 # Login UI with OAuth & email form
│   │   ├── globals.css                  # Tailwind v4 theme & CSS custom variables
│   │   ├── layout.tsx                   # Root HTML layout with ThemeProvider
│   │   └── page.tsx                     # Root page (redirects to /dashboard)
│   ├── components/                      # Modular UI components
│   │   ├── bills/                       # Bill management components
│   │   │   ├── bill-card.tsx            # Bill card with frequency badge & actions
│   │   │   ├── bill-form.tsx            # Add/Edit bill modal dialog
│   │   │   ├── bills-view.tsx           # Bills overview & filter controls
│   │   │   └── upcoming-timeline.tsx    # 30-day interactive calendar timeline
│   │   ├── dashboard/                   # Dashboard widgets
│   │   │   └── dashboard-quick-add.tsx  # Quick expense addition trigger
│   │   ├── expenses/                    # Expense tracking components
│   │   │   ├── expense-card.tsx         # Expense item card
│   │   │   ├── expense-form.tsx         # Expense add/edit modal form
│   │   │   └── expenses-view.tsx        # Expense list, filters, and stats
│   │   ├── nav/                         # Navigation system
│   │   │   ├── app-shell.tsx            # Desktop side rail & mobile tab wrapper
│   │   │   ├── bottom-tab-bar.tsx       # Floating mobile bottom navigation
│   │   │   ├── side-rail.tsx            # Desktop left sidebar with tooltips
│   │   │   └── theme-toggle.tsx         # Quick dark/light toggle button
│   │   ├── settings/                    # Settings view
│   │   │   └── settings-view.tsx        # Accent picker, dark mode, sign out
│   │   └── ui/                          # Design system primitives (Button, Card)
│   ├── lib/
│   │   ├── constants/
│   │   │   └── categories.ts            # Category metadata, colors, and formatters
│   │   ├── data/                        # Data Access Layer (DAL)
│   │   │   ├── expenses.ts              # Queries: totals, category breakdowns, CRUD
│   │   │   └── recurring-bills.ts       # Queries: upcoming instances, bills CRUD
│   │   ├── hooks/                       # Custom React hooks (e.g., useMounted)
│   │   ├── supabase/                    # Supabase SSR clients
│   │   │   ├── client.ts                # Browser client
│   │   │   ├── middleware.ts            # Session refresh middleware helper
│   │   │   └── server.ts                # Server component & action client
│   │   ├── theme/                       # Theming system
│   │   │   ├── colors.ts                # Color palettes for accents
│   │   │   ├── theme-provider.tsx       # ThemeContext and DOM variable injector
│   │   │   └── use-theme.ts             # useTheme hook
│   │   ├── validations/                 # Zod validation schemas
│   │   │   └── expense.ts               # Expense form validator
│   │   ├── auth.ts                      # getUser & requireUser session helpers
│   │   └── utils.ts                     # cn utility (clsx + twMerge)
│   ├── proxy.ts                         # Next.js request matcher for session refresh
│   └── types/
│       └── database.ts                  # TypeScript definitions for Supabase entities
├── supabase/
│   ├── migrations/
│   │   └── 001_initial_schema.sql       # PostgreSQL initial migration
│   ├── config.jsonc                     # Supabase CLI project configuration
│   └── seed.sql                         # No-op seed notes (user data is auth-scoped)
├── .env.example                         # Example environment variables (canonical)
├── .env.local.example                   # Local environment template
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to fork, configure, and run your own copy of **BudgetBuddy** locally using your own Supabase project.

### Prerequisites
- **Node.js**: `v18.18.0` or higher (Node 20+ recommended)
- **Package Manager**: `npm` (included with Node.js)
- **Supabase Account**: A free Supabase project at [supabase.com](https://supabase.com)
- **Vercel Account** *(for deployment)*: A free account at [vercel.com](https://vercel.com)
- **Google Cloud Console** *(optional)*: Only needed if you enable Google OAuth sign-in

---

### Installation

1. **Fork & clone the repository:**
   Click **Fork** on GitHub to create your own copy, then clone your fork:
   ```bash
   git clone https://github.com/<your-username>/BudgetBuddy.git
   cd BudgetBuddy
   ```

2. **Install project dependencies:**
   ```bash
   npm install
   ```
   *(This also installs the `supabase` CLI locally as a devDependency so you can run `npx supabase` commands without installing it globally.)*

---

### Database Setup

Create a new project in your [Supabase Dashboard](https://supabase.com/dashboard), then apply the database schema using **either** the Supabase CLI (recommended) or the SQL Editor.

#### Option A: Using Supabase CLI (Recommended)

1. Log in to the Supabase CLI:
   ```bash
   npx supabase login
   ```
2. Link your **own** Supabase project (find your Reference ID under **Project Settings** → **General**):
   ```bash
   npx supabase link --project-ref <your-supabase-project-ref>
   ```
3. Push the migrations to your remote Supabase database:
   ```bash
   npx supabase db push --remote
   ```

#### Option B: Using the Supabase SQL Editor

1. Open your [Supabase Project Dashboard](https://supabase.com/dashboard) and go to **SQL Editor**.
2. Copy the entire contents of [`supabase/migrations/001_initial_schema.sql`](supabase/migrations/001_initial_schema.sql), paste it into a new query, and click **Run**.

Both options create:
- Enums (`bill_frequency`, `expense_category`)
- Tables (`profiles`, `expenses`, `recurring_bills`, `recurring_bill_instances`) with foreign keys, check constraints, and indexes
- Row Level Security (RLS) policies on all tables
- Stored procedure `generate_bill_instances`
- Auth trigger `on_auth_user_created` → `handle_new_user`

> **Seed Data:** No seed SQL is required. All tables are user-scoped via `auth.users` and RLS; signing up creates your profile automatically, and expense categories are defined in code.

---

### Authentication & External Resources

Database migrations do **not** configure Supabase Dashboard Auth settings. Before signing in:

1. Follow [`docs/SUPABASE_AUTH_SETUP.md`](docs/SUPABASE_AUTH_SETUP.md) to configure:
   - **Email/Password** provider settings
   - **Google OAuth** *(optional)* in Google Cloud Console + Supabase Auth Providers
   - **URL Configuration** (`Site URL` and `Redirect URLs` including `http://localhost:3000/auth/callback`)
2. **No additional Supabase services required:** BudgetBuddy does **not** use Supabase Storage buckets, Storage policies, or Edge Functions.

---

### Environment Configuration

Create a `.env.local` file in the root directory from `.env.example`:

```bash
cp .env.example .env.local
```

Populate the following variables (get your Supabase URL and Anon Key from **Supabase Dashboard** → **Project Settings** → **API**):

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key-here

# Public Site URL (Required for email confirmation redirects)
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

> **Security:** Never commit `.env.local` or share your real keys. `.gitignore` already excludes all `.env*` files except `.env.example` and `.env.local.example`.

---

### Running the App

Start the Next.js local development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. You will be redirected to `/login` (or `/dashboard` once authenticated).

---

## ▲ Deploying to Vercel

Once your Supabase database and Auth settings are ready, deploy your forked repository to your own Vercel account:

1. Push your fork to GitHub (make sure you have **not** committed `.env.local`).
2. Log in to [Vercel](https://vercel.com), click **Add New…** → **Project**, and import your forked `BudgetBuddy` repository.
3. Keep the default **Next.js** framework preset and root directory.
4. Add the following **Environment Variables** in Vercel (**Project Settings** → **Environment Variables**; find your Supabase values under **Supabase Dashboard** → **Project Settings** → **API**):
   - `NEXT_PUBLIC_SUPABASE_URL` → Your Supabase Project URL (`https://<your-project-ref>.supabase.co`)
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY` → Your Supabase `anon` public key
   - `NEXT_PUBLIC_SITE_URL` → Your expected Vercel production URL (e.g., `https://your-budgetbuddy.vercel.app`)
5. Click **Deploy**.
6. Copy the live production domain Vercel assigns (e.g., `https://your-budgetbuddy.vercel.app`). If it differs from what you entered in Step 4, update `NEXT_PUBLIC_SITE_URL` in Vercel **Environment Variables** and trigger a **Redeploy**.
7. Update your Supabase Dashboard under **Authentication** → **URL Configuration**:
   - Set **Site URL** to `https://your-budgetbuddy.vercel.app`
   - Add `https://your-budgetbuddy.vercel.app/auth/callback` (and optionally `https://*.vercel.app/auth/callback` for preview deployments) to **Redirect URLs**.
8. *(If using Google OAuth)* Confirm `https://<your-project-ref>.supabase.co/auth/v1/callback` is listed under **Authorized redirect URIs** in Google Cloud Console.

---

## 🗺 Application Routes

| Path | Access | Description |
| :--- | :--- | :--- |
| `/` | Public | Automatic redirect to `/dashboard`. |
| `/login` | Public | User authentication screen (Sign In, Sign Up, Google OAuth). |
| `/auth/callback` | Public | Route handler resolving OAuth authorization codes. |
| `/dashboard` | Authenticated | Main Bento-grid dashboard with spend summary, quick add, and trends. |
| `/dashboard/expenses` | Authenticated | Expense management with full filtering, editing, and deletion. |
| `/dashboard/bills` | Authenticated | Recurring bills management with 30-day upcoming timeline and payment toggles. |
| `/dashboard/settings` | Authenticated | Appearance customization (Dark/Light mode, Accent color) and sign out. |

---

## 📜 Available Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server at `http://localhost:3000` |
| `npm run build` | Compiles and builds the production application |
| `npm run start` | Launches the built production server |
| `npm run lint` | Runs ESLint checks across the repository |
| `npx tsc --noEmit` | Runs TypeScript compiler to verify static types without emitting output |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'feat: add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License - feel free to customize and expand it for personal or organizational use.
