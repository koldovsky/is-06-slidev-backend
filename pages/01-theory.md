---
layout: section
---

# Part 1: Theory

AI backend in 2026 — the agentic backend loop, what makes backend code different, and how to keep AI safe in this part of the stack

---
layout: center
---

# 1.1 Recap: From Prompts → Rules → Skills → MCP → Frontend → Backend

---

# Where We Are After Days 1–5

<v-clicks>

- **Day 1 — Prompts:** ad-hoc instructions in chat
- **Day 2 — Rules & Commands:** persistent constraints (`.cursor/rules/*.mdc`) and reusable templates
- **Day 3 — Skills:** portable, on-demand capability packages (`SKILL.md` + scripts/references)
- **Day 4 — MCP:** open protocol that gives agents real **hands** (tools, resources, prompts)
- **Day 5 — Frontend:** five context layers (product / engineering / design / components / verification) — agent ships a screen
- **Day 6 — Backend:** the agent now has to deal with **state, secrets, side effects, and security** — that requires extra guardrails.

</v-clicks>

---

# Why Backend Is Harder for AI Than Frontend

<v-clicks>

> Frontend mistakes ship a broken pixel. Backend mistakes ship **a CVE, a data leak, or a 4 AM page**.

| Dimension | Frontend | Backend |
|-----------|----------|---------|
| **State** | mostly local, ephemeral | persistent, shared, versioned |
| **Side effects** | DOM, animation | DB writes, emails, payments, audit logs |
| **Failure modes** | flicker, layout shift | data loss, race conditions, replay attacks |
| **Security surface** | XSS, CSP | auth, RBAC, SSRF, SQLi, IDOR, secrets, rate limits |
| **Idempotency** | cheap (re-render) | mandatory (retry-safe mutations) |
| **Visual verification** | screenshot diff | impossible — need contract tests + integration tests |

- The agent gets less feedback per attempt → it needs **more context and more guardrails per attempt**.

</v-clicks>

---
layout: center
---

# 1.2 The Canonical Agentic Backend Loop

---

# What Actually Happens Now

```mermaid
graph LR
    PI[Product intent<br/>docs/prd.md] --> SC[Schema design<br/>Drizzle + migrations]
    SC --> API[API surface<br/>Route Handlers + Server Actions]
    API --> AUTH[Auth + RBAC<br/>Better Auth]
    AUTH --> VAL[Input validation<br/>Zod everywhere]
    VAL --> TST[Tests<br/>Vitest unit + integration]
    TST --> CI[CI<br/>GitHub Actions + CodeRabbit]
    CI --> DEP[Preview deploy<br/>Vercel]
    DEP --> REV[Review<br/>human + AI]
    REV --> MRG[Merge]
```

<v-clicks>

- Same loop shape as Day 5 frontend, but **two new mandatory steps**: `AUTH` and `VAL`
- Each box is a place where the agent can be **wrong** and needs a check
- AI is a great **junior backend engineer** — fast at boilerplate, sloppy at boundaries.

</v-clicks>

---

# Five Layers of Backend Context for an Agent

| Layer | Asks | Lives in |
|-------|------|----------|
| **Product intent** | _What endpoints / business rules?_ | `docs/prd.md` |
| **Engineering context** | _How is this codebase built?_ | `AGENTS.md`, `CLAUDE.md` |
| **Architecture context** | _Data model, auth, layers, env?_ | `docs/ARCHITECTURE.md`, `lib/db/schema.ts` |
| **Operational context** | _What runs where, what env vars?_ | `docs/ENV.md`, `vercel.json`, Marketplace bindings |
| **Verification context** | _How do we know it's right and safe?_ | tests, lint, CI, CodeRabbit, preview |

<v-click>

> AI writes good backend **only when all five layers agree** — and when **auth + validation are inside every mutation**.

</v-click>

---
layout: center
---

# 1.3 The Next.js 16 Backend Surface

---

# What Next.js 16 Gives You on the Server

<v-clicks>

- **Route Handlers** (`app/api/.../route.ts`) — typed `GET/POST/PATCH/DELETE/PUT`, web-standard `Request`/`Response`
- **Server Actions** (`"use server"`) — RPC-style mutations callable from client components
- **Middleware / Routing Middleware** (`middleware.ts`) — runs **before** cache, perfect for auth gating
- **Cache Components** — `use cache` directive, `cacheLife`, `cacheTag`, `updateTag` (replaces `unstable_cache`)
- **`after()`** — schedule work that runs **after** the response is sent (logging, analytics, audit, cleanup)
- **Fluid Compute** — concurrent requests share an instance — module-level caches actually work

</v-clicks>

---

# Route Handler vs Server Action — When To Use Which

| Use | Route Handler | Server Action |
|-----|---------------|---------------|
| Public REST API for non-Next clients | ✅ | ❌ |
| Mobile / 3rd-party access | ✅ | ❌ |
| Versioned API (`/v1/...`) | ✅ | ❌ |
| Form submission from same Next app | OK | ✅ (less boilerplate) |
| Internal mutation co-located with UI | OK | ✅ |
| Webhook receiver | ✅ | ❌ |
| Streaming response | ✅ | OK |

<v-click>

> Both are **public endpoints**. Both require auth + validation inside. There is no "this Server Action is private because it's not in a URL" — it is in a URL.

</v-click>

---
layout: center
---

# 1.4 Database With AI — Drizzle + Neon

---

# Drizzle Is The AI-Friendly ORM

<v-clicks>

- **Schema-first TypeScript** — schema is your source of truth, types are inferred from it
- **No runtime DSL surprises** — generated SQL is predictable and AI can reason about it
- **Migrations are SQL files** — agent can read them in `drizzle/` and answer "what changed when"
- **Works perfectly with Neon HTTP driver** — zero connections to manage in serverless
- **Vercel Marketplace integration** — `DATABASE_URL` auto-provisioned per environment (preview / production)

```ts
// lib/db/schema.ts — the single source of truth
import { pgTable, text, timestamp, boolean } from 'drizzle-orm/pg-core'

export const post = pgTable('post', {
  id: text('id').primaryKey(),
  authorId: text('author_id').notNull().references(() => user.id),
  title: text('title').notNull(),
  published: boolean('published').notNull().default(false),
  createdAt: timestamp('created_at').defaultNow(),
})
```

</v-clicks>

---

# Neon On Vercel Marketplace — One-Click Postgres

<v-clicks>

- Install from Vercel Marketplace → **`DATABASE_URL` and `DATABASE_URL_UNPOOLED`** appear in your project env
- **Preview branches** of the DB are created per PR — your CI sees a real DB without polluting prod
- HTTP driver = no connection pool pain on serverless / Fluid Compute
- Free tier is generous enough for the entire workshop

```bash
# After install in Vercel dashboard:
vercel env pull .env.local        # DATABASE_URL ends up here
npm run db:generate                # drizzle-kit generate
npm run db:migrate                 # apply migrations
```

> Don't `npm install pg` and configure a connection pool manually. On serverless, that's a foot-gun. Use `@neondatabase/serverless` + `drizzle-orm/neon-http`.

</v-clicks>

---

# AI Pitfalls With Databases

<v-clicks>

- **N+1 queries** — AI loves `.map(async ...)` over a result set. Use `inArray` / joins / Drizzle relations
- **Missing indexes** — AI rarely adds them. Add to schema, regenerate migration
- **No transactions** — multi-step mutations need `db.transaction(async tx => ...)` to stay atomic
- **Truncating migrations** — agent edits the schema, you `db:generate` → check the SQL diff before merging
- **Forgetting `.returning()`** — `INSERT` without `RETURNING` means you don't get the new row back
- **Sequential `await`** inside a route — `Promise.all([a(), b()])` when independent.

</v-clicks>

---
layout: center
---

# 1.5 Auth With AI — Better Auth

---

# Auth Landscape In 2026

| Library | Sweet spot | Pain |
|---------|------------|------|
| **Clerk** | fastest setup, hosted UI, native Vercel Marketplace | vendor lock-in, $$ at scale |
| **Auth.js (NextAuth)** | open-source, many providers | API churn, adapter complexity |
| **Better Auth** | TypeScript-first, framework-agnostic, Drizzle adapter, plugin system | newer, smaller community |
| **Lucia** | minimal, full control | manual everything |
| **Custom JWT/session** | full control | full responsibility — easy to get wrong |

<v-click>

In this workshop we use **Better Auth** — it gives us full control, Drizzle integration, and zero vendor lock-in. AI can read every line.

</v-click>

---

# Better Auth + Drizzle In ~20 Lines

```ts
// lib/auth.ts
import { betterAuth } from 'better-auth'
import { drizzleAdapter } from 'better-auth/adapters/drizzle'
import { db } from './db'

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: 'pg' }),
  emailAndPassword: { enabled: true },
  session: { expiresIn: 60 * 60 * 24 * 7 }, // 7 days
})

export async function requireSession(req: Request) {
  const session = await auth.api.getSession({ headers: req.headers })
  if (!session) throw new Response('Unauthorized', { status: 401 })
  return session
}
```

<v-clicks>

- One catch-all route handler at `app/api/auth/[...all]/route.ts` exposes the whole auth surface
- Sessions are cookie-based, stored in the same Postgres DB as your domain data
- `requireSession()` is the **only** auth primitive the rest of the app needs

</v-clicks>

---

# Authorization Patterns — RBAC With Drizzle

<v-clicks>

- Add a `role` column on `user`: `text('role').notNull().default('user')` (values: `'user' | 'admin'`)
- Wrap mutations:

```ts
export async function requireRole(req: Request, role: 'admin') {
  const session = await requireSession(req)
  if (session.user.role !== role) {
    throw new Response('Forbidden', { status: 403 })
  }
  return session
}
```

- **Row-level checks** for "you can only edit your own posts" — apply in the WHERE clause:

```ts
await db.update(post)
  .set(data)
  .where(and(eq(post.id, id), eq(post.authorId, session.user.id)))
```

- **Authorization belongs inside the mutation** — never trust the URL, never trust the body's `userId`.

</v-clicks>

---
layout: center
---

# 1.6 Validation — Zod On Every Edge

---

# Zod Is The Backend's Type Boundary

<v-clicks>

- **Every** input from outside the process (HTTP body, query string, headers, env vars) must pass through Zod
- Zod gives you **runtime safety + TypeScript inference** in one schema
- Same schemas can be reused on the client for form validation — single source of truth

```ts
// lib/validation/posts.ts
import { z } from 'zod'

export const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  body: z.string().min(1).max(50_000),
  published: z.boolean().default(false),
})

export type CreatePostInput = z.infer<typeof createPostSchema>
```

</v-clicks>

---

# Validate Env Vars Too

<v-clicks>

- AI loves writing `process.env.DATABASE_URL!` everywhere — that's how you ship "undefined" to production
- Validate once at module load:

```ts
// lib/env.ts
import { z } from 'zod'

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  BETTER_AUTH_SECRET: z.string().min(32),
  BETTER_AUTH_URL: z.string().url(),
})

export const env = envSchema.parse(process.env)
```

- If the build crashes locally with a clear Zod error, you don't ship the crash to production.

</v-clicks>

---
layout: center
---

# 1.7 Server Actions Are Public Endpoints

---

# The Most Common AI Backend Mistake In 2026

```ts
// ❌ Looks safe. Is not. Anyone can POST to this action.
'use server'

export async function deleteUser(userId: string) {
  await db.delete(user).where(eq(user.id, userId))
  return { success: true }
}
```

<v-clicks>

> Next.js docs explicitly say: "Treat Server Actions with the same security considerations as public-facing API endpoints."

```ts
// ✅ Auth + authorization + validation, all inside.
'use server'

import { requireSession } from '@/lib/auth'
import { deleteUserSchema } from '@/lib/validation/users'

export async function deleteUser(input: unknown) {
  const { userId } = deleteUserSchema.parse(input)
  const session = await requireSession()

  if (session.user.role !== 'admin' && session.user.id !== userId) {
    throw new Error('Forbidden')
  }

  await db.delete(user).where(eq(user.id, userId))
  return { success: true }
}
```

</v-clicks>

---
layout: center
---

# 1.8 Typical AI Backend Mistakes (The Checklist)

---

# The 12 Most Common AI Backend Mistakes

<v-clicks>

1. **Missing auth on a mutation** — Server Action without `requireSession()`
2. **Trusting the client-supplied `userId`** — using `body.userId` instead of `session.user.id`
3. **No input validation** — `await req.json()` straight into DB
4. **Hardcoded secrets** in code or `.env.example` (literal tokens instead of `${env:VAR}` placeholders)
5. **N+1 queries** in list endpoints — fix with joins / `inArray()` / Drizzle relations
6. **No transactions** for multi-step writes — partial state on failure
7. **No idempotency keys** on payment / external calls — retry creates duplicates
8. **Leaking error internals** to the client — full stack traces, SQL, env values
9. **Returning the whole user row** including password hashes / sessions / PII
10. **No rate limiting** on auth endpoints — credential-stuffing target
11. **Sequential `await` chains** that could be `Promise.all`
12. **`console.log(session)`** — secrets in your log aggregator forever.

> Your `.coderabbit.yaml` should encode these as automated pre-merge checks (we will, in practice).

</v-clicks>

---
layout: center
---

# 1.9 Testing AI-Written Backend

---

# Vitest — Unit + Integration In One Tool

<v-clicks>

- **Unit tests** — pure functions, validators, RBAC helpers, response formatters
- **Integration tests** — call route handlers with a fake `Request`, hit a real (or branched) DB, assert response + DB state
- **Contract tests** — pin the JSON shape your API returns; a Zod-derived schema works perfectly

```ts
// tests/api/posts.test.ts
import { describe, it, expect } from 'vitest'
import { POST } from '@/app/api/v1/posts/route'

describe('POST /api/v1/posts', () => {
  it('rejects unauthenticated requests', async () => {
    const res = await POST(new Request('http://x/api/v1/posts', {
      method: 'POST',
      body: JSON.stringify({ title: 't', body: 'b' }),
    }))
    expect(res.status).toBe(401)
  })
})
```

> The agent writes the code, the agent writes the tests, **the human reviews both**.

</v-clicks>

---
layout: center
---

# 1.10 CI/CD With AI

---

# The Minimal Day-6 CI/CD Stack

<v-clicks>

| Layer | Tool | Job |
|-------|------|-----|
| **Static checks** | GitHub Actions | `lint`, `typecheck`, `test`, `build` — parallel matrix |
| **Deploy preview** | Vercel (auto) | Every PR gets a live URL |
| **AI PR review** | CodeRabbit | Reads your `.coderabbit.yaml` rubric (Ukrainian mentor tone), files comments |
| **Migrations** | Drizzle Kit in CI | `drizzle-kit migrate` on push to `main` against the prod DB |
| **Bonus AI layers** | Vercel Agent, Cursor Bugbot | Native AI code-review + incident investigation — add after the basics work |

- The pattern: **fast machine checks gate the merge, AI reviewer gives qualitative feedback, human approves.**

</v-clicks>

---

# What CodeRabbit Catches That `tsc` Doesn't

<v-clicks>

- "This Server Action doesn't call `requireSession()` — does that look right?"
- "This route handler reads `body.userId` instead of `session.user.id` — IDOR risk."
- "This migration drops a column without a backfill — production data will be lost."
- "This `.env.example` contains a literal-looking value — is it a real secret?"
- "These two route handlers duplicate the same pagination logic — extract a helper."

> Treat CodeRabbit as a **diligent junior reviewer who never sleeps and writes comments in Ukrainian** — not as a gatekeeper. The human still approves.

</v-clicks>

---
layout: center
---

# 1.11 Backend Security Checklist (Print This)

---

# Before You Merge Any Backend PR

<v-clicks>

- [ ] Every mutation calls `requireSession()` (or `requireRole()`)
- [ ] Every endpoint validates input with Zod
- [ ] No `body.userId` — use `session.user.id`
- [ ] No `process.env.X!` — use the validated `env` object
- [ ] No `console.log(session)` / `console.log(user)` / `console.log(body)`
- [ ] No literal secrets — only `${env:VAR}` in committed config
- [ ] Errors return safe messages, not stack traces or SQL
- [ ] Sensitive fields (password hashes, tokens) stripped from responses
- [ ] Multi-step writes wrapped in `db.transaction(...)`
- [ ] List endpoints have `limit`/`offset` or cursor pagination — never unbounded
- [ ] At least one test for the happy path **and** one for the unauthorized path
- [ ] CI is green; CodeRabbit has no `❌` checks.

</v-clicks>

---
layout: center
---

# 1.12 Summary — AI As Backend-Junior Under Control

---

# What You Walk Away With

<v-clicks>

- A **canonical backend loop** that mirrors the frontend one — but with `AUTH` and `VAL` as first-class steps
- A reference stack: **Next.js 16 + Vercel + Neon + Drizzle + Better Auth + Zod + Vitest**
- A clear **list of typical AI backend mistakes** to encode as guardrails (skill + CodeRabbit rules)
- A minimal **CI/CD with AI** setup: GitHub Actions for machine truth, CodeRabbit for qualitative review
- A workflow where the agent does the **boilerplate**, you do the **boundary decisions**, and CI catches the rest.

> The job of the human is no longer "write the code" — it is "**design the contract, review the boundaries, own the migration**". The AI fills in the middle.

</v-clicks>
