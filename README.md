# Creator Rights Manager

Creator Rights Manager is a web platform for influencer and UGC agencies to organize creators, brand clients, content assets, usage permissions, license dates, campaign clearance, and permission documents.

## Live Demo

https://backend-integration-five.vercel.app/

## Screenshots

<!-- Add screenshots of the dashboard, usage-rights page, and campaign clearance view. -->

## Features

- Creator and brand-client records
- Content asset library
- Usage permissions and license dates
- Platforms, usage types, territories, exclusivity terms, and restrictions
- Active, upcoming, expiring, and expired rights monitoring
- Campaign clearance checks across assets, platforms, usage types, territories, and dates
- Permission documents, evidence, and document audit history
- Creator and client approval portals
- Creator workflow and deliverable review
- Campaign tasks, issues, and impression targets
- Spark Codes, which track TikTok Spark Ads authorization codes linked to a content asset and its usage-right record, with start and expiration dates, duration, and upcoming, active, expired, or revoked status
- Team invitations and workspace roles
- Expiration notifications and renewal reminders
- Supabase authentication and persistent workspace data

## Tech Stack

- React 19, TypeScript, Vite, Tailwind CSS
- Supabase: PostgreSQL, Auth, Storage, Edge Functions, row-level security
- Lucide React, Motion
- Vercel (hosting), GitHub Actions (CI)

## Project Structure

```text
src/
├── components/      # Auth, dashboard, marketing, public, and UI components
├── context/         # Workspace state and shared application operations
├── data/            # Workspace seed data
├── hooks/           # React hooks
├── lib/             # Supabase client configuration
├── services/        # Storage and Supabase services
├── types/           # Domain models
└── utils/           # Rights logic and tests

supabase/
├── functions/       # Approval, reminder, invitation, and workflow functions
├── migrations/      # Database schema, RLS, audit, and workflow migrations
└── schedules/       # Scheduled reminder jobs
```

## Setup

### Prerequisites

- Node.js and npm
- A Supabase project

### Installation

1. Clone the repository:

```bash
git clone https://github.com/umer29github/creator-rights-manager.git
cd creator-rights-manager
```

2. Install dependencies:

```bash
npm install
```

3. Copy `.env.example` to `.env` and fill in your Supabase values:

```bash
VITE_SUPABASE_URL=YOUR_SUPABASE_PROJECT_URL
VITE_SUPABASE_PUBLISHABLE_KEY=YOUR_SUPABASE_PUBLISHABLE_KEY
```

4. Apply the SQL migrations in `supabase/migrations` to your Supabase project (for example with the Supabase CLI).

5. Start the development server:

```bash
npm run dev
```

6. Run the tests:

```bash
npm test
```

## Deployment

The frontend is deployed to Vercel. `vercel.json` contains an SPA rewrite that routes application paths to `index.html`.

Supabase provides authentication, database access, row-level security, private document storage, Edge Functions, and scheduled expiry reminders.

## Team

- [Umer Hussain](https://github.com/umer29github)
- [Shehryar Ahmed](https://github.com/shehryar1212)
