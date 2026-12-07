# Fina App

**Fina** is a personal finance tracker powered by Next.js, Supabase (with `pgvector`), and Google Gemini AI. It combines standard transaction management with AI-driven workflows—including natural-language and voice transaction logging, receipt scanning, semantic transaction search, generative charts, and an interactive financial advisor chatbot (**Finabot**).

## Features

- **Dashboard & Balance Overview (`/dashboard`)**
  - Real-time summary cards for **Total Income**, **Total Expense**, and **Savings**.
  - **AI Wizard Input**: Create, update, or delete transactions using natural-language text or audio recordings via Gemini function calling (`get_transaction`, `create_transaction`, `update_transaction`, `delete_transaction`).
  - **Generative Charts**: Ask for spending breakdowns or trends in plain language to dynamically generate **Bar** or **Pie** charts (`recharts`) backed by `pgvector` semantic search and Gemini structured JSON output. *(Image and video generation endpoints in `src/features/ai/generative-content.ts` currently return placeholder URLs.)*
  - **Finabot AI Assistant**: Streaming chat drawer with optional thinking/reasoning display and two modes:
    - **General Mode**: Financial advisor persona (in Indonesian) with Google Search and URL Context tools.
    - **Personal Mode**: Personal financial analyst that retrieves and calculates insights from your own transaction history using vector similarity search.
- **Transaction Management (`/dashboard/transaction`)**
  - Create, search, paginate, update, and delete transactions across predefined categories (`Food & Drink`, `Shopping`, `Housing`, `Transportation`, `Entertainment`, `Salary`, `Others`).
  - **Receipt Extraction**: Upload receipt images to automatically extract `amount`, `type`, `category`, `description`, and `date` via multimodal Gemini processing.
  - **Automatic Embeddings**: Every created or updated transaction generates a 768-dimensional embedding (`gemini-embedding-2`) stored in Supabase for semantic search.

## Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router, React 19, React Compiler)
- **Language**: TypeScript
- **Styling & UI**: Tailwind CSS v4, shadcn (`base-rhea` / `@base-ui/react`), Lucide Icons, Sonner, Recharts, React Markdown
- **Data & Forms**: TanStack React Query v5, React Hook Form, Zod
- **Database & Vector Search**: [Supabase](https://supabase.com/) (`@supabase/ssr`, `@supabase/supabase-js`) with PostgreSQL `pgvector`
- **AI SDK**: [Google GenAI SDK](https://www.npmjs.com/package/@google/genai) (`gemini-2.5-flash`, `gemini-3.5-flash`, `gemini-embedding-2`)

## Project Structure

```text
├── migrations/
│   ├── 1.setup-db.sql           # Enables pgvector, creates transactions table & RLS policy
│   └── 2.setup-vector.sql       # Creates match_transactions RPC for vector similarity search
├── src/
│   ├── app/
│   │   ├── dashboard/           # Dashboard page, AI wizard, balance cards, charts & chatbot
│   │   │   └── transaction/     # Transaction CRUD pages and components
│   │   ├── types/               # TypeScript declarations (ai.d.ts, transaction.d.ts)
│   │   ├── layout.tsx           # Root layout with QueryProvider, TooltipProvider, Toaster
│   │   └── page.tsx             # Landing page
│   ├── components/
│   │   ├── layout/              # AppSidebar navigation
│   │   └── ui/                  # Reusable UI primitives
│   ├── config/
│   │   └── environment.ts       # Typed environment variable mapping
│   ├── constants/
│   │   └── transaction-constant.ts # Transaction categories and Zod schema
│   ├── features/
│   │   ├── ai/                  # Gemini AI logic (chat, wizard, multimodal, embeddings, charts)
│   │   └── transaction/         # Server actions for transaction CRUD & balance summary
│   ├── hooks/                   # Custom React hooks
│   ├── lib/
│   │   └── supabase/            # Supabase browser, server, and proxy clients
│   └── providers/               # TanStack Query client provider
├── .env.example                 # Required environment variables template
└── next.config.ts               # Next.js config (React Compiler, 5MB server action body limit)
```

## Getting Started

### 1. Prerequisites

- Node.js 20+
- [pnpm](https://pnpm.io/) (recommended; `pnpm-lock.yaml` is included)
- A [Supabase](https://supabase.com/) project
- A [Google AI Studio / Gemini API](https://aistudio.google.com/) key

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env.local` (or `.env`) and fill in your credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_or_anon_key
GOOGLE_GEN_AI_API_KEY=your_google_genai_api_key
```

### 4. Set Up the Database

Run the SQL scripts in the `migrations/` folder in order inside your Supabase SQL Editor:

1. `migrations/1.setup-db.sql` — enables the `vector` extension, creates the `public.transactions` table (including the `VECTOR(768)` embedding column), and configures Row Level Security.
2. `migrations/2.setup-vector.sql` — creates the `match_transactions` RPC function used for cosine similarity search.

### 5. Run the Development Server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Script | Description |
| --- | --- |
| `pnpm dev` | Starts the Next.js development server |
| `pnpm build` | Builds the application for production |
| `pnpm start` | Runs the built production server |
| `pnpm lint` | Runs ESLint across the project |
