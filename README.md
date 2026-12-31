# JB³ Clipboard — Shared Workspace Prototype

**A workspace for organising links, tasks, notes and project information.**

## Overview

Clipboard is a React/TypeScript project with workspaces, boards, pinboard items, task states, search, sharing-oriented components and a Supabase integration layer. It also contains chat, media-upload, metadata-enrichment and administrative interface modules.

The repository contains both application code and development/deployment documentation; individual security properties and production services are **not independently verified** by this README.

## Repository guide

- `App.tsx`, `components/` — interactive application and workspace UI.
- `services/` — backend integration and data services.
- `supabase/`, `SQL.sql`, `BOOTSTRAP.sql` — Supabase-related resources.
- `PRODUCT_SPEC.md` — product specification and historical acceptance checklist.
- `RUN_LOCAL.md` — local setup notes (including a documented **mock authentication** path).
- `DEPLOYMENT.md`, `DEPLOY_CPANEL.md` — deployment instructions.
- `SESSION_STATE.md` — development notes.

## Local development

Requires Node.js and npm:

```bash
npm install
npm run dev
```

Optional Supabase configuration is documented in `RUN_LOCAL.md`:

```dotenv
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

Use the correct database migrations and RLS policies for your own environment. **Never put a service-role key or other privileged secret in a `VITE_*` variable or client-side source.**

```bash
npm run lint
npm run build
```

The commands are from `package.json`; they were not run in this documentation review.

## Development resources

- [Original Clipboard project in Google AI Studio](https://ai.studio/apps/046763cc-3b4f-4ea7-a354-0c6a15aee757)

## Security and release status

**Development / production security review required.** The `RUN_LOCAL.md` mock-authentication instructions describe a **historical prototype flow**, not a security assurance for the current application. Current source includes Supabase authentication integration and an Edge Function call for PIN verification (`services/auth.ts`), but these implementations have **not been independently validated**. Before handling sensitive data, verify the deployed authentication flow, server-side PIN enforcement, authorisation, row-level security policies, storage access and deployment configuration. This README does not certify production access controls.

## JB³ ecosystem

Clipboard is a JB³ collaboration project. A verified OS³ runtime integration is not claimed.

[JB³ project portfolio](https://github.com/JB3Ai/JB3Ai)
