---
layout: section
---

# Assignment

Build your own backend module on Next.js / Vercel / Neon / Drizzle / Better Auth and open a Pull Request

---

# What We Did In The Workshop

<v-clicks>

- Wired the **five backend context layers** (product / engineering / architecture / operational / verification) into a real repo
- Built a `Posts` REST API on **Next.js 16 + Neon Postgres + Drizzle + Better Auth + Zod + Vitest**
- Added **RBAC** (user / admin) and put auth + validation **inside every mutation**
- Set up **GitHub Actions CI** (lint / typecheck / test / build, parallel matrix)
- Wired **CodeRabbit** to auto-review PRs against a backend rubric (Ukrainian mentor tone)
- Verified the **canonical backend loop**: schema → API → auth → tests → CI → Vercel preview → review.

</v-clicks>

---

# Starter Repository

For the homework we use a clean starter:

**[koldovsky/is-06-backend-project-task-starter](https://github.com/koldovsky/is-06-backend-project-task-starter)**

```bash
# Fork via GitHub UI, then:
git clone https://github.com/<your-username>/is-06-backend-project-task-starter.git
cd is-06-backend-project-task-starter
npm install
cp .cursor/mcp.json.example .cursor/mcp.json
cp .env.example .env.local
# fill in DATABASE_URL (Neon) and BETTER_AUTH_SECRET
npm run dev
```

<v-click>

The starter ships with:

- Empty Next.js 16 + React 19 + TypeScript scaffold (App Router, Turbopack)
- Drizzle + Better Auth + Zod + Vitest installed and wired
- Better Auth tables in `lib/db/schema.ts` — domain tables left as TODO
- `app/api/health/route.ts` — one working endpoint so CI is green from day one
- `AGENTS.md` (comprehensive) + `CLAUDE.md` (pointer) — 10-step backend agent loop
- `docs/prd.md`, `docs/ARCHITECTURE.md`, `docs/ENV.md`, `docs/SECURITY.md` — fill-in templates
- `.cursor/mcp.json.example` — filesystem (scoped), context7, postgres, vercel, github
- `.agents/skills/` — `vercel-react-best-practices` pinned via `skills-lock.json`
- `.github/workflows/ci.yml` — passes on the empty repo
- `.coderabbit.yaml` — backend rubric ready for your PR.

</v-click>

---

# Assignment

<v-clicks>

1. **Pick a domain** — Tasks, Bookmarks, Comments, Habit Tracker, Notes, Polls — anything with a clear `entity + owner + admin` model
2. **Fill `docs/prd.md`** — endpoint table, request/response shapes, auth requirements
3. **Fill `docs/ARCHITECTURE.md`** — data model, layers, RBAC rules
4. **Define Drizzle schema** in `lib/db/schema.ts` and run `npm run db:generate && npm run db:migrate`
5. **Implement ≥ 5 endpoints** (CRUD + a list with pagination) under `app/api/v1/<entity>/`
6. **Wire Better Auth** + add `requireSession()` to **every** mutation (no exceptions)
7. **Add ≥ 1 RBAC rule** (e.g. only `admin` can hard-delete, or only the owner can edit)
8. **Write ≥ 3 Vitest tests** — at minimum: happy path, unauthorized path, validation failure
9. **Make CI green** — `npm run lint && npm run typecheck && npm run test && npm run build`
10. **Open a PR** against `koldovsky/is-06-backend-project-task-starter` from branch `backend/<your-github-username>` — let CodeRabbit review it.

</v-clicks>

---

# Bonus Tasks

<v-clicks>

- **(Bonus 1)** Deploy to **Vercel** with **Neon** from the Marketplace — put the preview URL in the PR description
- **(Bonus 2)** Add **rate limiting** on auth + mutation endpoints (Upstash Redis from the Marketplace)
- **(Bonus 3)** Use Next.js **`after()`** to write an audit-log row after every mutation without blocking the response
- **(Bonus 4)** Add a **Server Action** variant of one endpoint — and prove it has the same auth check
- **(Bonus 5)** Generate an **OpenAPI** spec from your Zod schemas (`zod-to-openapi`) and serve it at `/api/openapi.json`
- **(Bonus 6)** Enable **Vercel Agent** for AI code review on the PR, or wire **Cursor Bugbot** — screenshot the result
- **(Bonus 7)** Add a **`docs/backend-testing/<your-module>.md`** A/B comparison: same prompt with vs without the `reviewing-backend-changes` skill / your `.coderabbit.yaml` — show the difference.

</v-clicks>

---

# Acceptance Criteria

| # | Criterion | How to verify |
|---|-----------|---------------|
| 1 | `docs/prd.md` lists ≥ 5 endpoints with method, path, auth, body, returns | Visible table |
| 2 | `docs/ARCHITECTURE.md` describes data model, layers, RBAC | Sections present |
| 3 | Drizzle schema generates a migration that applies cleanly | `npm run db:migrate` exits 0 |
| 4 | Every mutation route handler calls `requireSession()` or `requireRole()` | grep `app/api/**/route.ts` |
| 5 | Every input is parsed with a Zod schema (no raw `req.json()` into DB) | grep for `safeParse` / `.parse` |
| 6 | `lib/env.ts` validates `process.env` with Zod | File exists, throws on missing |
| 7 | ≥ 3 Vitest tests including unauthorized + validation failure paths | `tests/` files + `npm run test` |
| 8 | GitHub Actions CI is **green** on the PR | Checks tab |
| 9 | CodeRabbit has **no `❌` checks** in pre-merge review | PR comments |
| 10 | PR opened from `backend/<your-username>` to `koldovsky/is-06-backend-project-task-starter` | GitHub UI |

---

# Suggested Project Ideas

| Name | Why it's a good fit |
|------|---------------------|
| **Tasks API** | Classic CRUD + status enum + assignee → easy RBAC story |
| **Bookmarks API** | URL validation with Zod, tags as text[], owner-scoped lists |
| **Comments API** | Nested resource (`/posts/:id/comments`), edit window, admin moderation |
| **Polls API** | Vote-once-per-user constraint → great for testing transactions |
| **Habit Tracker** | Per-user streaks, time-bucketing → tests for date logic |
| **Notes API** | Soft delete + restore → tests for state transitions |
| **Webhook Receiver** | Idempotency keys, signature verification, replay protection |

<v-click>

Pick whatever your **day job** would benefit from — the point is to wire up a real backend workflow, not to ship a portfolio piece.

</v-click>

---

# Deliverables Checklist

<v-clicks>

- **Fork** [koldovsky/is-06-backend-project-task-starter](https://github.com/koldovsky/is-06-backend-project-task-starter)
- Create a branch: `backend/<your-github-username>`
- Push:
  - `lib/db/schema.ts` + generated `drizzle/*.sql` migration
  - `app/api/v1/<entity>/route.ts` (and `[id]/route.ts`) — ≥ 5 endpoints total
  - `lib/validation/<entity>.ts` — Zod schemas
  - `lib/rbac.ts` (or extend it) — at least one role / ownership check
  - `tests/**` — ≥ 3 Vitest tests
  - `docs/prd.md` + `docs/ARCHITECTURE.md` filled
  - `.env.example` updated with any new env vars
  - Optionally: `vercel.json`, Vercel preview link in the PR description
- Open a **Pull Request** back to the original repo
- Be ready to demo your endpoints (via `curl` or the Vercel preview) in 5 minutes.

</v-clicks>

---

# Expected Result

> Your starter repo turns into a **production-ready backend module** that any agent — Cursor, Claude Code, Codex — can extend safely, and that any reviewer — human or CodeRabbit — can sign off on without anxiety.

<v-clicks>

- Same `AGENTS.md` + `docs/ARCHITECTURE.md` works in Cursor, Claude Code, Codex
- Same Zod schemas validate both the HTTP boundary and the client form
- Same `requireSession()` primitive covers every mutation
- Same CI green-light gates every merge
- Your team — and your AI — share **one data model, one auth primitive, one validation layer, one verification loop**.

</v-clicks>

---
layout: center
---

# Questions?

Good luck with your backend assignment — see you in PRs.
