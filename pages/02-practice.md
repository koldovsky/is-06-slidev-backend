---
layout: section
---

# Part 2: Workshop

Walk through the **`is-06-backend-project`** reference step-by-step — Neon + Drizzle + Better Auth + Zod + Vitest + CI

---

# What We're Building (Reference Implementation)

The reference project lives at **[koldovsky/is-06-backend-project](https://github.com/koldovsky/is-06-backend-project)** — a small `Posts` REST API with auth, RBAC, validation, tests, and CI.

<v-clicks>

```
is-06-backend-project/
├── .agents/skills/                     ← Vercel skills (backend-relevant)
│   ├── vercel-react-best-practices/
│   └── reviewing-backend-changes/      ← custom workshop skill
├── app/
│   ├── api/
│   │   ├── auth/[...all]/route.ts      ← Better Auth catch-all
│   │   ├── health/route.ts             ← liveness probe
│   │   └── v1/posts/
│   │       ├── route.ts                ← GET (list) + POST (create)
│   │       └── [id]/route.ts           ← GET / PATCH / DELETE
│   ├── layout.tsx
│   └── page.tsx                        ← API docs landing
├── lib/
│   ├── db/{schema,index,seed}.ts       ← Drizzle: user / session / post
│   ├── auth.ts                         ← Better Auth + requireSession()
│   ├── validation/posts.ts             ← Zod schemas
│   ├── rbac.ts                         ← requireRole('admin')
│   ├── errors.ts                       ← unauthorized / forbidden / badRequest
│   └── env.ts                          ← Zod-validated process.env
├── tests/                              ← Vitest unit + integration
├── drizzle/                            ← generated migrations
├── docs/                               ← prd / ARCHITECTURE / ENV / SECURITY
├── .github/workflows/ci.yml            ← lint + typecheck + test + build
└── .coderabbit.yaml                    ← AI PR reviewer (Ukrainian mentor)
```

</v-clicks>

---
layout: center
---

# Setup Phase

Install and link everything **before** the agent reads `prd.md`

<v-clicks>

- Bootstrap Next.js, link to Vercel, provision Neon — **then** open Cursor / Claude Code
- Install the backend skills, wire MCPs, sanity-check the dev server
- Only after the agent has fresh docs (context7), filesystem scope, and a real DB do we hand it `docs/prd.md`.

</v-clicks>

---
layout: center
---

# Step 1: Bootstrap Next.js + Link Vercel (~5 min)

---

# 1.1 Create the Next.js app

```bash
npx create-next-app@latest is-06-backend-project
cd is-06-backend-project
```

```text
✔ Would you like to use TypeScript?            Yes
✔ Would you like to use ESLint?                Yes
✔ Would you like to use Tailwind CSS?          Yes
✔ Would you like your code inside a `src/`?    No
✔ Would you like to use App Router?            Yes
✔ Would you like to use Turbopack for `next dev`?  Yes
✔ Would you like to customize the import alias? `@/*`
```

---

# 1.2 Link to Vercel

```bash
npm install -g vercel       # if you don't have it
vercel link                  # link this folder to a Vercel project
vercel env pull .env.local   # pull env vars from Vercel (empty for now)
```

> From here on, every `git push` to a PR branch gets a live preview URL automatically.

---
layout: center
---

# Step 2: Provision Neon via Vercel Marketplace (~5 min)

---

# 2.1 Install Neon from Marketplace

- Vercel Dashboard → your project → **Storage** → **Marketplace** → search "Neon"
- Click **Install** → pick a free plan → **Connect to project**
- Vercel auto-populates these env vars on **all environments** (Production / Preview / Development):
  - `DATABASE_URL`
  - `DATABASE_URL_UNPOOLED`
  - `POSTGRES_HOST`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DATABASE`

```bash
vercel env pull .env.local   # now you have DATABASE_URL locally
```

<v-click>

> Per-PR DB branches are created automatically. Your preview deploy talks to its own branch — you can't break production from a PR.

</v-click>

---

# 2.2 Install Drizzle + Better Auth + Zod

```bash
npm install drizzle-orm @neondatabase/serverless better-auth zod
npm install -D drizzle-kit tsx vitest @types/node
```

`package.json` scripts:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:seed": "tsx lib/db/seed.ts"
  }
}
```

---
layout: center
---

# Step 3: Author Context Files (~10 min)

---

# 3.1 `AGENTS.md` — short

```md
# AGENTS.md

## Project Overview
`is-06-backend-project` — Day 6 reference backend on Next.js 16 / Vercel / Neon / Drizzle / Better Auth.

Reference @docs/prd.md
Reference @docs/ARCHITECTURE.md
```

> The reference repo keeps `AGENTS.md` minimal — full conventions live in `docs/ARCHITECTURE.md` and the pinned skills. The starter repo ships a comprehensive `AGENTS.md` that students can shrink with `caveman`.

---

# 3.2 `docs/prd.md` — what we're shipping

```md
# Product Requirements

## What
A versioned REST API for "Posts": authenticated users create / list / update / delete
their own posts; admins can publish any post.

## Endpoints
| Method | Path                  | Auth          | Body           | Returns |
|--------|-----------------------|---------------|----------------|---------|
| GET    | /api/v1/posts         | optional      | —              | Post[]  |
| POST   | /api/v1/posts         | session       | CreatePostBody | Post    |
| GET    | /api/v1/posts/:id     | optional      | —              | Post    |
| PATCH  | /api/v1/posts/:id     | session+owner | UpdatePostBody | Post    |
| DELETE | /api/v1/posts/:id     | session+admin | —              | 204     |

## Constraints
- Zod validation on every input
- Auth inside every mutation
- Pagination on list endpoints (limit/offset, max 100)
```

---

# 3.3 `docs/ARCHITECTURE.md` — how it fits together

```md
## Layers
1. `app/api/**/route.ts`   ← HTTP boundary, Zod parsing, auth checks, response shape
2. `lib/db/schema.ts`      ← Drizzle source of truth
3. `lib/auth.ts`           ← Better Auth + requireSession()
4. `lib/validation/*.ts`   ← Zod schemas, reusable client + server
5. `lib/errors.ts`         ← typed helpers (unauthorized, forbidden, ...)

## Data model
- user(id, email, role)  ← Better Auth + `role: 'user'|'admin'`
- session(id, userId, expiresAt) ← Better Auth managed
- post(id, authorId, title, body, published, createdAt)

## Auth
- email/password (Better Auth)
- session cookies, 7-day expiry
- RBAC: 'user' (default) / 'admin' (can publish/delete any post)
```

---
layout: center
---

# Step 4: Drizzle Schema + First Migration (~10 min)

---

# 4.1 `drizzle.config.ts`

```ts
import type { Config } from 'drizzle-kit'

export default {
  schema: './lib/db/schema.ts',
  out: './drizzle',
  dialect: 'postgresql',
  dbCredentials: { url: process.env.DATABASE_URL! },
} satisfies Config
```

---

# 4.2 `lib/db/schema.ts`

```ts
import { pgTable, text, timestamp, boolean } from 'drizzle-orm/pg-core'

export const user = pgTable('user', {
  id: text('id').primaryKey(),
  email: text('email').notNull().unique(),
  emailVerified: boolean('email_verified').notNull().default(false),
  name: text('name'),
  image: text('image'),
  role: text('role').notNull().default('user'),
  createdAt: timestamp('created_at').notNull().defaultNow(),
  updatedAt: timestamp('updated_at').notNull().defaultNow(),
})

export const post = pgTable('post', {
  id: text('id').primaryKey(),
  authorId: text('author_id').notNull().references(() => user.id, { onDelete: 'cascade' }),
  title: text('title').notNull(),
  body: text('body').notNull(),
  published: boolean('published').notNull().default(false),
  createdAt: timestamp('created_at').notNull().defaultNow(),
})

// session, account, verification tables: see Better Auth Drizzle adapter docs
```

---

# 4.3 Generate + apply

```bash
npm run db:generate     # drizzle-kit reads schema.ts → writes drizzle/0000_init.sql
npm run db:migrate      # applies to your Neon DB branch
```

> Open `drizzle/0000_init.sql` and **read it**. If the agent generated something wrong, this is where you catch it.

---
layout: center
---

# Step 5: First API Route — Health + Posts (~15 min)

---

# 5.1 `app/api/health/route.ts`

```ts
import { db } from '@/lib/db'
import { sql } from 'drizzle-orm'

export async function GET() {
  const start = Date.now()
  await db.execute(sql`select 1`)
  return Response.json({
    status: 'ok',
    db: 'ok',
    latencyMs: Date.now() - start,
  })
}
```

---

# 5.2 `lib/validation/posts.ts` + `lib/errors.ts`

```ts
// lib/validation/posts.ts
import { z } from 'zod'

export const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  body: z.string().min(1).max(50_000),
  published: z.boolean().default(false),
})

export const listPostsQuerySchema = z.object({
  limit: z.coerce.number().int().min(1).max(100).default(20),
  offset: z.coerce.number().int().min(0).default(0),
})
```

```ts
// lib/errors.ts
export const unauthorized = () => new Response('Unauthorized', { status: 401 })
export const forbidden   = () => new Response('Forbidden', { status: 403 })
export const notFound    = () => new Response('Not Found', { status: 404 })
export const badRequest  = (detail: unknown) =>
  Response.json({ error: 'BadRequest', detail }, { status: 400 })
```

---

# 5.3 `app/api/v1/posts/route.ts` — list + create

```ts
import { auth } from '@/lib/auth'
import { db } from '@/lib/db'
import { post } from '@/lib/db/schema'
import { createPostSchema, listPostsQuerySchema } from '@/lib/validation/posts'
import { unauthorized, badRequest } from '@/lib/errors'
import { desc } from 'drizzle-orm'
import { nanoid } from 'nanoid'

export async function GET(req: Request) {
  const url = new URL(req.url)
  const q = listPostsQuerySchema.safeParse(Object.fromEntries(url.searchParams))
  if (!q.success) return badRequest(q.error.format())

  const items = await db.select().from(post)
    .orderBy(desc(post.createdAt))
    .limit(q.data.limit).offset(q.data.offset)

  return Response.json({ items, ...q.data })
}

export async function POST(req: Request) {
  const session = await auth.api.getSession({ headers: req.headers })
  if (!session) return unauthorized()

  const parsed = createPostSchema.safeParse(await req.json())
  if (!parsed.success) return badRequest(parsed.error.format())

  const [created] = await db.insert(post).values({
    id: nanoid(), authorId: session.user.id, ...parsed.data,
  }).returning()

  return Response.json(created, { status: 201 })
}
```

---
layout: center
---

# Step 6: Better Auth Setup (~15 min)

---

# 6.1 `lib/auth.ts`

```ts
import { betterAuth } from 'better-auth'
import { drizzleAdapter } from 'better-auth/adapters/drizzle'
import { db } from './db'
import { env } from './env'

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: 'pg' }),
  emailAndPassword: { enabled: true, autoSignIn: true },
  session: { expiresIn: 60 * 60 * 24 * 7 },
  secret: env.BETTER_AUTH_SECRET,
  baseURL: env.BETTER_AUTH_URL,
})
```

# 6.2 `app/api/auth/[...all]/route.ts`

```ts
import { auth } from '@/lib/auth'
import { toNextJsHandler } from 'better-auth/next-js'

export const { GET, POST } = toNextJsHandler(auth)
```

# 6.3 Required env vars

```bash
# .env.local
DATABASE_URL=postgres://...     # from Vercel/Neon
BETTER_AUTH_SECRET=$(openssl rand -base64 32)
BETTER_AUTH_URL=http://localhost:3000
```

---
layout: center
---

# Step 7: RBAC On Mutations (~10 min)

---

# 7.1 `lib/rbac.ts`

```ts
import { auth } from './auth'
import { unauthorized, forbidden } from './errors'

export async function requireSession(req: Request) {
  const session = await auth.api.getSession({ headers: req.headers })
  if (!session) throw unauthorized()
  return session
}

export async function requireRole(req: Request, role: 'admin') {
  const session = await requireSession(req)
  if (session.user.role !== role) throw forbidden()
  return session
}
```

# 7.2 `app/api/v1/posts/[id]/route.ts` — owner-only PATCH, admin-only DELETE

```ts
export async function DELETE(req: Request, { params }: { params: Promise<{ id: string }> }) {
  try {
    await requireRole(req, 'admin')          // ← admin-only
    const { id } = await params
    await db.delete(post).where(eq(post.id, id))
    return new Response(null, { status: 204 })
  } catch (e) {
    if (e instanceof Response) return e
    throw e
  }
}
```

---
layout: center
---

# Step 8: Vitest Tests (~10 min)

---

# 8.1 `vitest.config.ts`

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    environment: 'node',
    include: ['tests/**/*.test.ts'],
  },
  resolve: { alias: { '@': new URL('./', import.meta.url).pathname } },
})
```

# 8.2 Three baseline tests

```ts
// tests/api/posts.unauth.test.ts
import { describe, it, expect } from 'vitest'
import { POST } from '@/app/api/v1/posts/route'

describe('POST /api/v1/posts', () => {
  it('returns 401 without a session', async () => {
    const res = await POST(new Request('http://x/api/v1/posts', {
      method: 'POST',
      body: JSON.stringify({ title: 't', body: 'b' }),
      headers: { 'content-type': 'application/json' },
    }))
    expect(res.status).toBe(401)
  })
})
```

Run: `npm run test` — green.

---
layout: center
---

# Step 9: GitHub Actions CI (~5 min)

---

# `.github/workflows/ci.yml`

```yaml
name: CI
on: [pull_request, push]

jobs:
  verify:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        task: [lint, typecheck, test]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run ${{ matrix.task }}

  build:
    needs: verify
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run build
        env:
          DATABASE_URL: postgres://placeholder
          BETTER_AUTH_SECRET: ci-placeholder-ci-placeholder-ci-placeholder
          BETTER_AUTH_URL: http://localhost:3000
```

---
layout: center
---

# Step 10: CodeRabbit AI Review (~5 min)

---

# `.coderabbit.yaml` — backend rubric (Ukrainian mentor tone)

```yaml
language: "uk-UA"
tone_instructions: "Ментор Day 6 (Backend) воркшопу. Українською: добрий тон, вимогливо. Перевір auth, Zod, RBAC, тести, секрети. Статуси: ✅ ⚠️ ❌"

reviews:
  profile: "assertive"
  auto_review: { enabled: true, drafts: true }
  path_instructions:
    - path: "app/api/**/route.ts"
      instructions: |
        Кожна мутація (POST/PATCH/PUT/DELETE) повинна:
        1) перевіряти auth через requireSession() або requireRole()
        2) валідовувати тіло запиту через Zod
        3) НЕ використовувати body.userId — тільки session.user.id
        4) повертати typed errors з lib/errors.ts
  pre_merge_checks:
    custom_checks:
      - name: "Auth inside every mutation"
        instructions: >
          Усі route handlers для POST/PATCH/PUT/DELETE мають викликати
          requireSession() або requireRole() ДО запиту в DB.
```

> The full file in the reference repo encodes all 12 typical AI mistakes from theory §1.8.

---
layout: center
---

# Step 11: Push → Preview → Verify (~5 min)

---

# Push, wait, click

```bash
git checkout -b backend/demo
git add . && git commit -m "feat: posts CRUD with auth + tests"
git push -u origin backend/demo
```

<v-clicks>

1. **GitHub Actions** runs lint / typecheck / test / build in parallel → wait for green
2. **Vercel** comments on the PR with a **Preview URL** — your code is live with a Neon **branch DB**
3. **CodeRabbit** posts a high-level summary + per-file comments + pre-merge checklist
4. You sign up, sign in, create a post via `curl` against the preview URL — verify the happy path
5. Merge once everything is `✅`.

</v-clicks>

> That is the **complete agentic backend loop** for Day 6. Now repeat it for your own assignment.
