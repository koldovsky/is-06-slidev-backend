---
theme: default
background: https://cover.sli.dev
title: "AI Backend Workflow 2026 — Next.js, Vercel, Neon, Drizzle, Better Auth"
info: |
  ## AI Backend Workflow 2026
  Ship a real backend with AI as a junior engineer under control — Next.js 16 Route Handlers, Server Actions, Neon Postgres, Drizzle ORM, Better Auth, Zod, Vitest, GitHub Actions + CodeRabbit on Vercel.
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
overviewSnapshots: true
---

# AI Backend Workflow 2026

From "AI writes a route" to **agent ships a backend module** — Next.js, Vercel, Neon, Drizzle, Better Auth, Zod, Vitest

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    <carbon:arrow-right class="inline"/>
  </span>
</div>

---
layout: image-left
image: /vyacheslav-koldovskyy.png
---

# Vyacheslav Koldovskyy

- Ph.D, Associate Professor, 20+ years in IT
- Competence Manager, SoftServe
- Certified Google Cloud Professional Architect
- Certified NVIDIA Generative AI with LLMs
- Head of Generative AI Center at IT STEP University
- YouTube: [programmingmentorua](https://www.youtube.com/@programmingmentorua)
- LinkedIn: [koldovsky](https://www.linkedin.com/in/koldovsky/)

---

# Workshop Goals

<v-clicks>

- Understand **why backend is harder for AI** than frontend — state, side effects, security, idempotency
- Learn the **canonical agentic backend loop** — intent → schema → API → auth → tests → CI → preview → review
- Build a real backend module on **Next.js 16 / Vercel / Neon Postgres / Drizzle ORM / Better Auth / Zod**
- Use **AI as a junior backend engineer under tight control** — auth inside every mutation, Zod on every input, tests on every endpoint
- Wire **CI/CD with AI**: GitHub Actions + CodeRabbit, with Vercel Agent / Cursor Bugbot as the natural next step
- **Result: you can ship a real, secure backend module from a brief end-to-end with one autonomous agent + CI review.**

</v-clicks>

---

# Agenda

| Block | Duration | Description |
|-------|----------|-------------|
| Theory | ~60 min | Backend specifics for AI: Next.js 16 surface, DB with AI, auth/authz, validation, Server Actions security, typical AI backend mistakes, testing, CI/CD with AI |
| Workshop | ~90 min | Walk through `is-06-backend-project`: Neon + Drizzle + Better Auth, build CRUD with Zod, add RBAC, write tests, wire GitHub Actions + CodeRabbit, deploy preview |
| Assignment | ~15 min | Build your own backend module in `is-06-backend-project-task-starter` and open a PR |

---
src: ./pages/01-theory.md
---

---
src: ./pages/02-practice.md
---

---
src: ./pages/03-assignment.md
---

---
layout: end
---

# Thank you!

Questions? Let's discuss.
