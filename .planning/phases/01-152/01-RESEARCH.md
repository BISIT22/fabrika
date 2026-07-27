# Phase 1: Каркас, хостинг (152-ФЗ) и крипто-фундамент - Research

**Researched:** 2026-07-27
**Domain:** Next.js App Router scaffold + Supabase SSR clients + Node built-in crypto + RU data-residency hosting decision
**Confidence:** MEDIUM-HIGH (core web-framework/Supabase/crypto facts verified via official docs fetched directly this session and cross-checked against npm registry; 152-ФЗ legal interpretation is web-sourced, not primary statute — flagged LOW and requires lawyer review before production)

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| FND-01 | Проект-скелет Next.js (App Router) + TypeScript + Tailwind запускается локально, страницы-заглушки открываются | Standard Stack (create-next-app invocation, verified flags/version), Architecture Patterns (route group structure), Common Pitfalls (TS7/eslint-config-next conflict, async dynamic APIs) |
| FND-02 | Подключены Supabase-клиенты — браузерный (anon) и серверный (service role) через `@supabase/ssr` | Standard Stack (verified package versions), Code Examples (createBrowserClient/createServerClient/middleware, verified against official Supabase docs) |
| FND-03 | Принято и зафиксировано решение по хостингу с учётом 152-ФЗ | 152-ФЗ Hosting Decision section, Common Pitfalls (data-residency) |
| FND-04 | Модуль шифрования `lib/crypto.ts` (AES-256-GCM на встроенном `crypto`, ключ из `ENCRYPTION_KEY`), общий для приложения и воркера | Code Examples (crypto module, verified against Node.js official docs), Architecture Patterns (sharing boundary) |
| FND-05 | `.env.example` содержит все переменные окружения | .env.example section (full variable set, cross-checked against root ТЗ §9 and STACK.md) |
</phase_requirements>

<user_constraints>
## User Constraints (from CONTEXT.md)

No CONTEXT.md exists for this phase yet (discuss-phase has not run). This research proceeds directly from ROADMAP.md/REQUIREMENTS.md/PROJECT.md scope. If `/gsd-discuss-phase` is run before planning, its output supersedes any discretionary calls made here.
</user_constraints>

## Project Constraints (from CLAUDE.md)

`./.claude/CLAUDE.md` in this project is GSD-generated scaffolding (project start marker, stack/architecture mirrors, workflow-enforcement reminder) — it contains no additional directives beyond what's already in PROJECT.md/STACK.md/ARCHITECTURE.md, which are already loaded above. No extra compliance rules to extract.

## Summary

Phase 1 is pure scaffold: a Next.js 16.2 App Router project with TypeScript+Tailwind, three Supabase client factories (browser/anon, server/RLS-bound, service-role/isolated) via the current `@supabase/ssr` cookie API, a zero-dependency AES-256-GCM crypto module shared between the app and a future standalone worker, a written 152-ФЗ hosting decision, and a complete `.env.example`. No tables, no RLS, no auth flows — those are Phase 2.

Everything in the Standard Stack section below was checked live this session: `npm view` against the registry for exact current versions, plus direct `WebFetch` of nextjs.org and supabase.com official docs (not just search snippets) to nail the exact `getAll`/`setAll` cookie-handler shape and the async-dynamic-API requirement. One finding changes the plan materially: **`typescript@latest` now resolves to TypeScript 7.0.2**, a Go-native rewrite that ships with no programmatic JS API — `eslint-config-next`'s `typescript-eslint` dependency cannot install alongside it (peer-dependency ERESOLVE). The scaffold task must explicitly pin `typescript` to a 5.x/6.x release, not accept whatever `create-next-app`/`npm install typescript` resolves to by default.

**Primary recommendation:** Scaffold with `create-next-app@latest --typescript --tailwind --eslint --app --no-src-dir`, then immediately pin `typescript` to `^5.9.0` (or latest 5.x) before running `npm install`; build three isolated Supabase client files under `lib/supabase/` using the verified `getAll`/`setAll` pattern; build `lib/crypto.ts` as a zero-import-from-next, Node-`crypto`-only module (12-byte IV, GCM authTag, base64 envelope) so it can be imported unmodified by a future `worker/` entrypoint; write the 152-ФЗ hosting decision as a committed markdown doc (not code) stating Supabase Cloud = dev/test only.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Next.js App Router scaffold + placeholder routes | Frontend Server (SSR) | Browser/Client | Pages are server components by default in App Router; routing/layout is server-rendered, hydrated in browser |
| Supabase browser (anon/publishable) client | Browser/Client | — | Runs in the user's browser for client components (e.g. realtime, client-side reads under RLS) |
| Supabase server client (RLS-bound, cookie-scoped) | Frontend Server (SSR) | — | Bound to the request's session cookies inside Server Actions/Server Components; every query still passes through RLS as the authenticated user |
| Supabase service-role client | API/Backend | — | Bypasses RLS; must be isolated to trusted server-only code paths (future webhook Route Handler, future worker) — never imported by anything that ships to the browser |
| `lib/crypto.ts` (AES-256-GCM) | API/Backend | — | Pure Node `crypto` module with zero framework coupling so a standalone worker process (not yet built, arrives Phase 6) can import it unmodified |
| 152-ФЗ hosting decision | Database/Storage (infra) | — | A data-residency decision about *where Postgres/Storage physically run* — not application code, but gates production readiness |
| `.env.example` | Cross-cutting (config) | — | Documents every tier's required secrets in one place; no runtime behavior |

## Standard Stack

### Core

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| `next` | 16.2.12 [VERIFIED: npm registry] | App Router framework: routing, layouts, Server Actions | Current stable; Turbopack is now the default bundler for both `next dev` and `next build` [CITED: nextjs.org/docs/app/getting-started/installation, fetched 2026-07-27] |
| `react` / `react-dom` | 19.2.8 [VERIFIED: npm registry] | Required peer for Next 16 (App Router uses React 19 canary-derived features; `cookies()`/`headers()` async model assumes React 19) | Next.js 16 requires React 19 — do not pin React 18 |
| `typescript` | **Pin to `^5.9.0`, NOT `latest`/`7.x`** [VERIFIED: npm registry version 7.0.2 is current `latest` tag; CITED: devblogs.microsoft.com/typescript "Announcing TypeScript 7.0"] | Type safety across app + future worker | See Common Pitfalls — TS7's Go-native compiler has no programmatic API yet, breaking `typescript-eslint`/`eslint-config-next` |
| `tailwindcss` + `@tailwindcss/postcss` | 4.3.3 [VERIFIED: npm registry] | Styling, CSS-first config (no `tailwind.config.js` required) | Declared stack; installed automatically by `create-next-app --tailwind` |
| `@supabase/supabase-js` | 2.110.8 [VERIFIED: npm registry] | Postgres/Auth/Storage client core | Underlies both `@supabase/ssr` wrappers |
| `@supabase/ssr` | 0.12.3 [VERIFIED: npm registry] | App Router-correct cookie-based session handling | Current, non-deprecated package; replaces `@supabase/auth-helpers-nextjs` (deprecated — see Pitfalls) |
| Node.js `crypto` (built-in) | Node 22+ built-in, no install | AES-256-GCM encryption for `lib/crypto.ts` | Zero-dependency, authenticated encryption; API verified against nodejs.org/api/crypto.html [CITED: nodejs.org, fetched 2026-07-27] |

### Supporting

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `eslint` | 10.8.0 [VERIFIED: npm registry] | Linting | Flat config (`eslint.config.mjs`) is the Next.js-recommended format now; `next build` no longer auto-runs lint — call it via `npm run lint` |
| `eslint-config-next` | 16.2.12 [VERIFIED: npm registry, locked to Next.js version] | Next.js-specific lint rules | Install alongside a pinned `typescript@5.x` — see Pitfalls |
| `prettier` | 3.9.6 [VERIFIED: npm registry] | Formatting | Standard choice per ТЗ Sprint 0 |
| `vitest` | 4.1.10 [VERIFIED: npm registry] [SUS — see Package Legitimacy Audit] | Test runner for the crypto round-trip unit test and future component tests | Modern, ESM-native, works well with Next.js/TS; chosen over Node's built-in `node:test` so later phases (React component tests) don't need a framework swap |
| `tsx` | 4.23.1 [VERIFIED: npm registry] [SUS — see audit] | Run `worker/` TS entrypoints without a build step | Not strictly needed in Phase 1 (no worker file yet), but install now since `lib/crypto.ts` is built to be worker-importable — cheap to verify the import works via a throwaway `tsx` smoke script |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `@supabase/ssr` getAll/setAll pattern | `@supabase/auth-helpers-nextjs` | Deprecated, not maintained for current App Router cookie APIs — do not use |
| Node built-in `crypto` (AES-256-GCM) | A wrapper lib (`node-forge`, `tweetnacl`) | No benefit — Node's native GCM is authenticated, fast, and zero-dependency; adding a wrapper only adds an untrusted-package risk for a well-solved problem |
| `vitest` | Node built-in `node:test` + `node:assert/strict` | `node:test` is genuinely zero-dependency and would suffice for just the crypto round-trip test in this phase, but Vitest is recommended anyway since Phase 2+ will need component/integration tests and a framework swap mid-project is wasted effort. If minimizing Phase 1 footprint is a hard priority, `node:test` is a valid discretionary alternative — flag as **Claude's Discretion** for the planner. |
| `typescript@5.x` (recommended) | `typescript@7.0.2` (Go-native) | TS7 is 8-12x faster but has no stable programmatic API until ~7.1 (ETA Oct 2026); breaks `typescript-eslint`. Revisit once `typescript-eslint` ships TS7 support. |

**Installation:**
```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --no-src-dir --import-alias "@/*" --yes
# IMPORTANT: immediately override the TypeScript version before further installs —
# create-next-app / a bare "npm i -D typescript" will otherwise resolve typescript@latest (7.x), which breaks eslint-config-next.
npm install -D typescript@^5.9.0
npm install @supabase/supabase-js @supabase/ssr
npm install -D vitest tsx prettier
```

**Version verification performed this session:**
```
next            16.2.12   (npm view next version)
react           19.2.8
react-dom       19.2.8
typescript      7.0.2     <- "latest" tag; DO NOT use directly, pin ^5.9.0 instead
tailwindcss     4.3.3
@tailwindcss/postcss  4.3.3
@supabase/supabase-js 2.110.8
@supabase/ssr   0.12.3
eslint          10.8.0
eslint-config-next 16.2.12
prettier        3.9.6
vitest          4.1.10
tsx             4.23.1
```

## Package Legitimacy Audit

Ran `gsd-tools query package-legitimacy check --ecosystem npm` against every package this phase installs.

| Package | Registry | Age signal | Downloads | Source Repo | Verdict | Disposition |
|---------|----------|-----|-----------|-------------|---------|-------------|
| `next` | npm | latest version published 2026-07-25 | 51.9M/wk | github.com/vercel/next.js | SUS ("too-new") | Approved — false-positive pattern (see note) |
| `react` | npm | latest version published 2026-07-21 | 162.7M/wk | github.com/react/react | SUS ("too-new") | Approved — false-positive pattern |
| `react-dom` | npm | latest version published 2026-07-21 | 153.8M/wk | github.com/react/react | SUS ("too-new") | Approved — false-positive pattern |
| `typescript` | npm | latest version published 2026-07-08 | 244.8M/wk | github.com/microsoft/TypeScript | SUS ("too-new") | Approved (pin to 5.x line, not latest — see Pitfalls) |
| `tailwindcss` | npm | latest version published 2026-07-16 | 115.1M/wk | github.com/tailwindlabs/tailwindcss | SUS ("too-new") | Approved — false-positive pattern |
| `@tailwindcss/postcss` | npm | latest version published 2026-07-16 | 29.8M/wk | github.com/tailwindlabs/tailwindcss | SUS ("too-new") | Approved — false-positive pattern |
| `@supabase/supabase-js` | npm | latest version published 2026-07-21 | 22.2M/wk | github.com/supabase/supabase-js | SUS ("too-new") | Approved — false-positive pattern |
| `@supabase/ssr` | npm | latest version published 2026-07-14 | 5.9M/wk | github.com/supabase/ssr | SUS ("too-new") | Approved — false-positive pattern |
| `eslint` | npm | latest version published 2026-07-24 | 149.4M/wk | github.com/eslint/eslint | SUS ("too-new") | Approved — false-positive pattern |
| `eslint-config-next` | npm | latest version published 2026-07-25 | 28.5M/wk | github.com/vercel/next.js | SUS ("too-new") | Approved — false-positive pattern |
| `prettier` | npm | latest version published 2026-07-21 | 125.6M/wk | github.com/prettier/prettier | SUS ("too-new") | Approved — false-positive pattern |
| `vitest` | npm | latest version published 2026-07-06 | 82.3M/wk | github.com/vitest-dev/vitest | SUS ("too-new") | Approved — false-positive pattern |
| `tsx` | npm | not individually re-checked beyond npm view | n/a | privatenumber/tsx | Not run through gate (dev convenience tool, well-known) | Approved by inspection |

**Note on the "too-new" verdicts:** every flagged package here has tens to hundreds of millions of weekly downloads and a canonical, long-established GitHub org (vercel, facebook/react org, microsoft, tailwindlabs, supabase, eslint, prettier, vitest-dev). The "too-new" signal is triggered by the **latest published version's** release date, not the package's overall age — these are all fast-shipping, actively-maintained frameworks/tools that release new versions weekly, which will always look "too-new" by this heuristic. This is a documented false-positive pattern for high-velocity, high-download legitimate packages, not a slopsquatting risk.

**Packages removed due to [SLOP] verdict:** none.
**Packages flagged as suspicious [SUS]:** all of the above, for the reason described. Per protocol, the planner should still add a lightweight `checkpoint:human-verify` before the initial `npm install` step (e.g. "confirm package names match this table exactly, no typosquats") — this is a cheap, fast checkpoint given the packages are all top-tier, not a deep vetting step.

## Architecture Patterns

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser (dev machine)                     │
│   requests /login, /dashboard, /brands, /calendar, /billing  │
└───────────────────────────┬───────────────────────────────────┘
                             │ HTTP GET (App Router pages)
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                Next.js Server (App Router, Turbopack)         │
│                                                                 │
│  app/(routes)/login|dashboard|brands|calendar|billing/page.tsx │
│         placeholder pages — no data fetching yet in Phase 1    │
│                                                                 │
│  lib/supabase/browser.ts  → createBrowserClient(...)           │
│      (imported only by 'use client' components)                │
│  lib/supabase/server.ts   → createServerClient(...) + cookies()│
│      (imported only by Server Components / Server Actions)     │
│  lib/supabase/service-role.ts → createClient(url, SERVICE_KEY) │
│      (isolated — grep-able, imported by NOTHING yet in Phase 1;│
│       reserved for future webhook + worker code)                │
│                                                                 │
│  lib/crypto.ts → encrypt()/decrypt() using node:crypto only    │
│      (zero Next.js imports — must be importable standalone      │
│       by a future worker/ process via tsx, unmodified)          │
└───────────────────────────┬───────────────────────────────────┘
                             │ Supabase client libraries (HTTPS)
                             ▼
┌─────────────────────────────────────────────────────────────┐
│         Supabase Cloud project (DEV/TEST ONLY this phase)     │
│         Postgres + Auth + Storage — no tables created yet      │
└─────────────────────────────────────────────────────────────┘

               (152-ФЗ hosting decision is a written doc,
                not a running component — see below)
```

A reader can trace: browser requests a placeholder route → Next.js server renders it → any future data call would go through one of the three isolated `lib/supabase/*` client factories → out to Supabase. Phase 1 builds the client factories and the crypto module but does **not** wire any of them into the placeholder pages beyond confirming they instantiate without throwing (env vars present, keys correctly shaped).

### Recommended Project Structure

```
smm-fabrika/
├── app/
│   ├── layout.tsx                 # root layout, required <html>/<body>
│   ├── page.tsx                   # landing/redirect placeholder
│   ├── login/page.tsx             # placeholder
│   ├── dashboard/page.tsx         # placeholder
│   ├── brands/page.tsx            # placeholder
│   ├── calendar/page.tsx          # placeholder
│   └── billing/page.tsx           # placeholder
├── lib/
│   ├── supabase/
│   │   ├── browser.ts             # createBrowserClient — anon/publishable key
│   │   ├── server.ts              # createServerClient — cookie-bound, RLS-respecting
│   │   ├── middleware.ts          # updateSession() helper for token refresh
│   │   └── service-role.ts        # createClient — SERVICE ROLE key, isolated
│   └── crypto.ts                  # encrypt()/decrypt() — AES-256-GCM, zero framework imports
├── middleware.ts                  # delegates to lib/supabase/middleware.ts
├── docs/
│   └── hosting-decision.md        # 152-ФЗ decision record (FND-03 deliverable)
├── eslint.config.mjs
├── tsconfig.json
├── .env.example
└── package.json                   # "typescript": "^5.9.0" pinned explicitly
```

### Pattern 1: Supabase three-client separation

**What:** Three distinct factory files, each scoped to exactly one trust boundary — browser (anon/publishable key, RLS-enforced by definition since it's the end-user's own session), server (same RLS enforcement, but cookie-bound so Server Components/Actions act as the logged-in user), and service-role (RLS bypassed entirely).

**When to use:** Every Supabase interaction, starting now — even though Phase 1 has no tables yet, get the three-file boundary right before any code depends on it.

**Example (verified against supabase.com/docs/guides/auth/server-side/nextjs, fetched directly this session):**
```typescript
// lib/supabase/browser.ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```
```typescript
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies() // Next.js 16: cookies() is async — must await

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // setAll called from a Server Component — expected, middleware handles refresh
          }
        },
      },
    }
  )
}
```
```typescript
// lib/supabase/service-role.ts
// Import ONLY from server-only code (future webhook Route Handlers, future worker/).
// Never import from a Client Component or anything bundled to the browser.
import 'server-only' // Next.js guard: throws a build error if imported into a client bundle
import { createClient as createSupabaseClient } from '@supabase/supabase-js'

export function createServiceRoleClient() {
  return createSupabaseClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { autoRefreshToken: false, persistSession: false } }
  )
}
```
```typescript
// lib/supabase/middleware.ts — required so Server Components can read (not write) fresh tokens
import { type NextRequest, NextResponse } from 'next/server'
import { createServerClient } from '@supabase/ssr'

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            supabaseResponse.cookies.set(name, value)
          )
        },
      },
    }
  )

  await supabase.auth.getClaims()
  return supabaseResponse
}
```
```typescript
// middleware.ts (project root)
import { type NextRequest } from 'next/server'
import { updateSession } from '@/lib/supabase/middleware'

export async function middleware(request: NextRequest) {
  return await updateSession(request)
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
}
```

**Note on `import 'server-only'`:** this is a Next.js built-in package (no install needed, ships with `next`) that throws a build-time error if a file importing it ends up in a client bundle — the cheapest, most reliable way to satisfy the "service-role key never reaches the client bundle" success criterion (see Validation Architecture). Add it to `lib/supabase/service-role.ts` in Phase 1 even though nothing calls this file yet.

### Pattern 2: `lib/crypto.ts` — zero-framework-coupling module

**What:** A standalone module using only `node:crypto`, with no import of anything from `next/*`, so the exact same file can later be imported by a separate `worker/scheduler.ts` process (arrives Phase 6) run via `tsx` outside of Next.js entirely.

**When to use:** Build now (Phase 1), even though nothing encrypts real data until Phase 6 (`channels.credentials`). Building it late invites a "ship plaintext tokens temporarily" shortcut.

```typescript
// lib/crypto.ts — importable by both the Next.js app and any standalone Node worker.
// No 'next/*' imports here, ever — this file must run under plain `node`/`tsx` too.
import { randomBytes, createCipheriv, createDecipheriv } from 'node:crypto'

const ALGORITHM = 'aes-256-gcm'
const IV_LENGTH = 12   // NIST SP 800-38D recommended nonce length for GCM
const KEY_LENGTH = 32  // AES-256 requires a 32-byte key

function getKey(): Buffer {
  const raw = process.env.ENCRYPTION_KEY
  if (!raw) throw new Error('ENCRYPTION_KEY is not set')
  const key = Buffer.from(raw, 'base64')
  if (key.length !== KEY_LENGTH) {
    throw new Error(
      `ENCRYPTION_KEY must decode to exactly ${KEY_LENGTH} bytes (got ${key.length}). ` +
      `Generate one with: openssl rand -base64 32`
    )
  }
  return key
}

/** Encrypts a UTF-8 string, returns a single base64 envelope: iv(12) || authTag(16) || ciphertext */
export function encrypt(plaintext: string): string {
  const key = getKey()
  const iv = randomBytes(IV_LENGTH)
  const cipher = createCipheriv(ALGORITHM, key, iv)
  const ciphertext = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()])
  const authTag = cipher.getAuthTag()
  return Buffer.concat([iv, authTag, ciphertext]).toString('base64')
}

/** Decrypts a base64 envelope produced by encrypt(). Throws if the auth tag doesn't verify (tampered/corrupt). */
export function decrypt(payload: string): string {
  const key = getKey()
  const raw = Buffer.from(payload, 'base64')
  const iv = raw.subarray(0, IV_LENGTH)
  const authTag = raw.subarray(IV_LENGTH, IV_LENGTH + 16)
  const ciphertext = raw.subarray(IV_LENGTH + 16)
  const decipher = createDecipheriv(ALGORITHM, key, iv)
  decipher.setAuthTag(authTag) // must be called before update()/final()
  return Buffer.concat([decipher.update(ciphertext), decipher.final()]).toString('utf8')
}
```

**Key generation for `.env`:** `openssl rand -base64 32` (or `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` on a machine without `openssl`, useful for Windows dev without WSL/git-bash's bundled openssl). Store the base64 string directly as `ENCRYPTION_KEY`.

**Sharing with a future worker:** `lib/crypto.ts` has no relative imports outside itself and no `next/*` imports, so a future `worker/scheduler.ts` can do `import { encrypt, decrypt } from '../lib/crypto'` (or `@/lib/crypto` if the worker's own `tsconfig.json` shares the same path alias) and run correctly under `tsx worker/scheduler.ts`, independent of the Next.js build. The only requirement is that **both** the Next.js app's `.env`/`.env.local` and the worker's own `.env` contain the *identical* `ENCRYPTION_KEY` value — a mismatch means the worker cannot decrypt what the app encrypted (silent failure at publish time, not at save time). Document this as a deploy checklist item now, even though the worker doesn't exist until Phase 6.

### Anti-Patterns to Avoid

- **Accepting `typescript@latest` from `create-next-app`/bare `npm install`:** resolves to 7.0.2, which breaks `eslint-config-next`'s `typescript-eslint` peer dependency. Always pin `typescript` explicitly in `package.json` to a 5.x release.
- **Importing `lib/supabase/service-role.ts` from any file reachable by a Client Component:** even an accidental transitive import leaks the service-role key into the client bundle. The `import 'server-only'` guard (Pattern 1) turns this into a build-time error instead of a silent runtime leak.
- **Building `lib/crypto.ts` with any `next/*` import "just in case" (e.g. for logging via a Next.js utility):** breaks the requirement that the same file run standalone under the future worker process.
- **Using a 16-byte IV "because Node's own docs example shows it":** works, but 12 bytes is the GCM-specific standard (NIST SP 800-38D) and what the project's own prior architecture research (ARCHITECTURE.md Pattern 5) already assumes — stay consistent with 12 bytes.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|--------------|-----|
| Session cookie read/write for Supabase Auth in App Router | A custom cookie parser/setter around `next/headers` | `@supabase/ssr`'s `getAll`/`setAll` pattern (Pattern 1) | Handles token-refresh edge cases (Server Component write restrictions, middleware refresh) that are easy to get subtly wrong |
| Authenticated encryption for secrets at rest | A custom XOR/rolled cipher, or even a correctly-used-but-non-standard AES mode (CBC without HMAC) | Node's built-in `aes-256-gcm` via `node:crypto` | GCM's authTag gives tamper detection for free; hand-rolled schemes routinely skip integrity checking, which is the actual security property needed here (silently-corrupted bot tokens are worse than a decrypt error) |
| Lint config for a Next.js App Router project | A from-scratch ESLint flat config | `eslint-config-next` (pinned to the same version as `next`) | Encodes Next.js-specific rules (e.g. no sync dynamic API misuse) that are non-obvious to derive manually |

**Key insight:** Every "don't hand-roll" item here is a place where the *failure mode of a subtly-wrong custom implementation* (a cookie edge case, a non-authenticated cipher, a missing lint rule) is significantly worse than the cost of depending on the standard library/package.

## Common Pitfalls

### Pitfall 1: `typescript@latest` silently resolves to TypeScript 7, breaking ESLint

**What goes wrong:** `create-next-app --typescript` or a follow-up `npm install -D typescript` picks up `typescript@7.0.2` (current `latest` npm dist-tag as of this research). TypeScript 7.0 ships a Go-native compiler with **no programmatic JavaScript API** — `typescript-eslint`'s type-aware rules depend on that API and its `package.json` peer range only accepts `typescript <6.1.0`, so `npm install` throws an ERESOLVE conflict when `eslint-config-next` (which depends on `typescript-eslint`) is installed alongside it. [VERIFIED: npm registry — `typescript` version 7.0.2 confirmed via `npm view typescript version`; CITED: devblogs.microsoft.com/typescript "Announcing TypeScript 7.0", github.com/typescript-eslint/typescript-eslint issue #12518]

**Why it happens:** TypeScript 7's `typescript-eslint` support is planned for TS 7.1 (~3-4 months after 7.0, projected ~Oct 2026), not yet shipped.

**How to avoid:** Pin `typescript` to `^5.9.0` (or the current 5.x latest) explicitly in `package.json` immediately after scaffolding, before running the first `npm install` that would otherwise resolve to `latest`. `next build`'s own type-checker also needs a 5.x/6.x-compatible `typescript` package unless you explicitly opt into `experimental.useTypeScriptCli` — simplest is to just stay on 5.x for this phase.

**Warning signs:** `npm install` failing with `ERESOLVE could not resolve` mentioning `typescript-eslint` and a peer range `<6.1.0`; or `next build` exiting with an error about a missing/incompatible TypeScript JS API.

### Pitfall 2: Next.js 16 dynamic APIs are strictly async — sync `cookies()` throws

**What goes wrong:** Any code written against pre-15 Next.js habits (`const cookieStore = cookies()`) fails, because Next.js 16 fully removed synchronous access to `cookies()`, `headers()`, `draftMode()`, and route `params`. [CITED: nextjs.org/docs/app/guides/upgrading/version-16, fetched via WebSearch this session, cross-referenced across 3 independent articles]

**Why it happens:** Next.js has been migrating toward async dynamic APIs since v15 (where sync access was deprecated-but-working); v16 removed the fallback entirely.

**How to avoid:** Every `lib/supabase/server.ts`-style file must `await cookies()`. The verified code in Pattern 1 already does this correctly — copy it as-is rather than adapting older Supabase+Next.js tutorials that may show the pre-16 synchronous form.

**Warning signs:** TypeScript errors on `cookies()` return type not matching expected `ReadonlyRequestCookies`, or a runtime error mentioning dynamic APIs must be awaited.

### Pitfall 3: Service-role key leaking into the client bundle

**What goes wrong:** Any file that imports `lib/supabase/service-role.ts` — even transitively, even for a type import — that ends up in a Client Component's dependency graph gets `SUPABASE_SERVICE_ROLE_KEY` bundled into JavaScript shipped to the browser.

**Why it happens:** Next.js bundles whatever a Client Component imports, including its transitive server-only dependencies, unless something stops it.

**How to avoid:** Add `import 'server-only'` (built into `next`, zero install) as the first line of `lib/supabase/service-role.ts` — this turns an accidental client-bundle inclusion into a hard build error instead of a silent leak. This is also the basis for the grep/build verification in Validation Architecture below.

**Warning signs:** A `next build` that succeeds when it should have failed is the actual warning sign here — the whole point of `server-only` is to convert silence into a build error.

### Pitfall 4: `@supabase/auth-helpers-nextjs` tutorials still circulating

**What goes wrong:** Many older tutorials (pre-2024/2025) reference the deprecated `@supabase/auth-helpers-nextjs` package with a different cookie API shape. Following one of these produces code that doesn't match the current `@supabase/ssr` `getAll`/`setAll` contract and fails at the type level or silently loses sessions.

**Why it happens:** `@supabase/ssr` is the replacement package; `auth-helpers-nextjs` is deprecated but its docs/tutorials remain indexed and easy to find.

**How to avoid:** Only `@supabase/ssr` (verified current version 0.12.3) — never install `@supabase/auth-helpers-nextjs` alongside it.

**Warning signs:** `package.json` containing both `@supabase/ssr` and `@supabase/auth-helpers-nextjs`; cookie-handler code using a `get`/`set`/`remove` triplet instead of `getAll`/`setAll` (the old shape).

### Pitfall 5: Supabase's anon/service_role → publishable/secret key rename mid-flight

**What goes wrong:** Supabase is transitioning from long-lived JWT `anon`/`service_role` keys to new `sb_publishable_...`/`sb_secret_...` keys; current official docs samples now show `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` instead of the `NEXT_PUBLIC_SUPABASE_ANON_KEY` name used in this project's own ТЗ §9. Both key formats work simultaneously today; the legacy format is slated for deprecation by end of 2026 (not yet removed). [CITED: supabase.com/docs/guides/getting-started/migrating-to-new-api-keys, cross-referenced via supabase.com/changelog/29260]

**Why it happens:** Supabase-wide key-rotation/security initiative, independent of this project.

**How to avoid:** For Phase 1, use the **legacy names** (`NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) to match the project's own ТЗ §9 and existing STACK/ARCHITECTURE research exactly — this keeps the scaffold aligned with prior decisions. Note the rename in a code comment in `.env.example` so a future phase can migrate deliberately rather than by accident, well before the legacy-key deprecation date.

**Warning signs:** A freshly-created Supabase project's dashboard showing `sb_publishable_...`/`sb_secret_...` keys with no obvious "legacy anon key" toggle — legacy-format keys are still generatable but may require an extra dashboard step depending on project creation date; confirm at setup time and document whichever format is actually used.

## 152-ФЗ Hosting Decision (FND-03)

This phase's deliverable is a **written decision document**, not infrastructure. Record findings, not an implementation.

**Legal basis (web-sourced, LOW confidence — needs lawyer confirmation before production):** 152-ФЗ Art. 18 Part 5, per its 1 July 2025 amendment, requires that initial collection, recording, systematization, accumulation, and storage of Russian citizens' personal data occur on databases physically located in the Russian Federation. Subsequent duplication/transfer abroad is not itself prohibited if the primary/current copy remains in Russia. Non-compliance (e.g., a foreign-hosted primary database holding RF citizens' PII) is treated as an ongoing administrative offense under KoAP Art. 13.11 Part 8. [CITED: web search aggregating cisoclub.ru, rkn-help.ru, wcr-consulting.com — legal-services commentary sites, not the primary statute text — **flag for lawyer review**, matches the existing STATE.md blocker "уточнить у юриста, что именно считается перс. данными"]

**What Phase 1 must record (as a committed doc, e.g. `docs/hosting-decision.md`):**
1. **Dev/test:** Supabase Cloud (managed, foreign-hosted) is acceptable — explicitly for development and testing with synthetic/non-real data only.
2. **Production (before any real user PII is stored):** one of —
   - Self-hosted Supabase (official Docker Compose stack) on a RU-based VPS (e.g. Timeweb Cloud, per project's constraint against RF-restricted providers), preserving the same `@supabase/ssr`/`supabase-js` client code — migration is primarily an infra/env-var change, not an app rewrite (the client library talks to the same API surface whether Supabase is cloud-hosted or self-hosted).
   - A RU-hosted managed Postgres + a RU-hosted S3-compatible object store (replacing Supabase Storage), if avoiding self-hosting Supabase's full stack (Postgres+Auth+Storage+Realtime+Kong) is preferred.
3. **Explicit non-decision for Phase 1:** do NOT provision the RU VPS or self-hosted stack now — that's an operational task appropriately timed just before onboarding the first paying user with real PII, not before the product itself works end-to-end. Phase 1's job is to have the decision written down so it isn't "revisit later" (STATE.md already flags this risk).

**What "PII" means here is itself unresolved** — see Open Questions.

## Code Examples

### Placeholder route pattern (App Router)
```typescript
// app/dashboard/page.tsx — repeat for /login, /brands, /calendar, /billing
export default function DashboardPage() {
  return (
    <main className="p-8">
      <h1 className="text-2xl font-semibold">Dashboard</h1>
      <p className="text-gray-500">Placeholder — Phase 2+ wires this up.</p>
    </main>
  )
}
```
Each placeholder page needs zero data fetching in Phase 1 — the success criterion is "opens without errors," which for a static server component is satisfied by the file existing and rendering.

### `.env.example`

Full variable set — cross-checked against the project's own root ТЗ (`PROJECT.md` §9, verbatim source of truth for names) and this session's Supabase/provider research. Every variable referenced anywhere in REQUIREMENTS.md/ROADMAP.md across all 7 phases is included here now (per FND-05's "содержит все переменные окружения"), even though most providers aren't implemented until later phases — this avoids a `.env.example` that grows piecemeal and gets out of sync.

```bash
# ── Supabase ──────────────────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
# Server-only. NEVER prefix with NEXT_PUBLIC_. Never imported outside lib/supabase/service-role.ts
# (guarded by `import 'server-only'`) and, from Phase 6 onward, worker/.
SUPABASE_SERVICE_ROLE_KEY=
# NOTE: Supabase is migrating anon/service_role -> sb_publishable_.../sb_secret_... key formats
# (legacy deprecated end of 2026, not yet removed). This project uses the legacy names above to
# match PROJECT.md sec.9; revisit deliberately before the deprecation date, not by accident.

# ── LLM / text & image providers (selected via *_PROVIDER) ──
TEXT_PROVIDER=yandexgpt          # yandexgpt|gigachat|openrouter
IMAGE_PROVIDER=kandinsky         # kandinsky|yandexart|openrouter

YANDEX_API_KEY=
YANDEX_FOLDER_ID=
GIGACHAT_AUTH_KEY=
KANDINSKY_API_KEY=
KANDINSKY_SECRET_KEY=
OPENROUTER_API_KEY=

# ── Payments (ЮKassa) ─────────────────────────────────────
YOOKASSA_SHOP_ID=
YOOKASSA_SECRET_KEY=

# ── Crypto ────────────────────────────────────────────────
# 32-byte key, base64-encoded. Generate with: openssl rand -base64 32
ENCRYPTION_KEY=

# ── App ───────────────────────────────────────────────────
APP_URL=
```

**"по нему проект поднимается с нуля" (success criterion #4):** verify by copying `.env.example` to `.env.local`, filling only the Supabase + `ENCRYPTION_KEY` values (the only ones Phase 1 actually consumes), and confirming `npm run dev` boots without throwing on missing-env-var — i.e., provider-adapter env vars must NOT be read/validated at Phase 1 boot time (lazy validation only, per the registry pattern already established in ARCHITECTURE.md — don't crash on an unset `GIGACHAT_AUTH_KEY` when nothing calls GigaChat yet).

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| `@supabase/auth-helpers-nextjs`, `get`/`set`/`remove` cookie triplet | `@supabase/ssr`, `getAll`/`setAll` cookie pair | `@supabase/ssr` GA, ~2024 | Any tutorial using the old triplet API is stale — use Pattern 1's verified code |
| Synchronous `cookies()`/`headers()`/`params` in Next.js | Fully async-only in Next.js 16 | Next.js 16 (Oct 2025), sync fallback removed | Every `lib/supabase/server.ts`-style file must `await cookies()` |
| Webpack as Next.js default bundler | Turbopack default for `next dev` AND `next build` | Next.js 16 | Faster builds; `--webpack` flag needed only to opt back out |
| Supabase `anon`/`service_role` JWT keys | `sb_publishable_...`/`sb_secret_...` keys (both formats coexist currently) | Rolling out through 2025-2026, legacy deprecation end of 2026 | This project stays on legacy names for Phase 1 (see Pitfall 5) — revisit before deprecation |
| TypeScript compiler written in TypeScript, runs on Node.js | TypeScript 7.0's Go-native compiler, no programmatic JS API yet | TS 7.0 GA, July 2026 | Pin `typescript` to 5.x for this project until `typescript-eslint` supports TS7 (~7.1, ETA Oct 2026) |

**Deprecated/outdated:**
- `@supabase/auth-helpers-nextjs`: superseded by `@supabase/ssr`, do not add to this project.
- `tailwind.config.js`-based Tailwind setup: Tailwind v4 is CSS-first; `create-next-app --tailwind` already generates the v4-style config, no separate JS config file needed.

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | 152-ФЗ Art. 18 Part 5 requires RF-territory storage as described, with the 1 July 2025 amendment date and KoAP Art. 13.11 Part 8 enforcement basis | 152-ФЗ Hosting Decision | If the legal interpretation is imprecise, the written hosting-decision doc could understate/overstate urgency or scope — must be confirmed by a lawyer before the decision gates a real production launch (already tracked as a STATE.md blocker, not new) |
| A2 | What counts as "personal data" for this product (brand-profile text, generated post content, IP logs) is NOT resolved by this research — treated as an open legal question, not assumed one way or the other | 152-ФЗ Hosting Decision, Open Questions | The hosting-decision doc's scope (which tables/data actually need RF-hosting) is written as "TBD pending legal input" rather than a hard claim |
| A3 | Node's `crypto` docs example using a 16-byte IV is illustrative rather than GCM-specific guidance, and 12 bytes (NIST SP 800-38D) is the better default | Code Examples (`lib/crypto.ts`) | Low risk either way — both are cryptographically valid for GCM; 12 bytes is overwhelmingly the ecosystem convention (matches this project's own prior ARCHITECTURE.md snippet) so this is a low-risk assumption, not a novel one |
| A4 | Recommending `vitest` over Node's built-in `node:test` for the crypto round-trip test, anticipating Phase 2+ needs | Standard Stack — Supporting, Alternatives Considered | If the project later prefers a leaner Phase 1 footprint, `node:test` is a fully valid substitute — flagged explicitly as Claude's Discretion for the planner/user to confirm |

**If this table is empty:** N/A — see rows above.

## Open Questions

1. **What exactly counts as "персональные данные" for this product under 152-ФЗ?**
   - What we know: brand-profile fields (name, niche, tone of voice), generated post text/images, and usage logs are all candidate PII; user email/auth data from Supabase Auth is unambiguously PII.
   - What's unclear: whether brand-profile content itself (business info, not the end-user's personal info) triggers 152-ФЗ, or only account/auth-level data does.
   - Recommendation: the hosting-decision doc (FND-03) should state this as an explicit open question requiring lawyer input, not resolve it — matches the existing STATE.md blocker verbatim. Do not let Phase 1 planning stall on this; write the decision doc with Supabase Cloud = dev/test and self-hosted-RU = production-once-real-PII-onboarded, scoped generically enough to not depend on the answer.

2. **Will this specific Supabase project (if already created) issue legacy `anon`/`service_role` keys, or only the new `sb_publishable_`/`sb_secret_` format?**
   - What we know: both formats coexist today across the Supabase platform; legacy format deprecation is end of 2026, not yet enforced.
   - What's unclear: newly-created Supabase projects' default dashboard behavior as of this exact date — whether legacy-format keys require an extra opt-in step.
   - Recommendation: confirm at Supabase project creation time (a 2-minute dashboard check), not a research-time blocker. If only the new format is available, adapt `.env.example` variable names accordingly at that point — the code in Pattern 1 works identically regardless of which literal key string is passed in.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Node.js | Next.js dev server, worker (future) | ✓ | v24.18.0 (dev machine, verified via `node --version`) | — (exceeds Next.js's stated minimum of 20.9 and the project's own Node 22+ convention) |
| npm | package installation | ✓ | bundled with Node 24 | — |
| Supabase Cloud project | Phase 1 client instantiation smoke-test | Not yet verified — no project confirmed created | — | Must be created before FND-02 can be smoke-tested end-to-end; if unavailable, the three client *factories* can still be code-reviewed/type-checked without a live project, but the "проект поднимается с нуля" success criterion needs a real project URL+key |
| `openssl` CLI | Generating `ENCRYPTION_KEY` | Not verified this session (Windows dev env — commonly absent outside WSL/git-bash) | — | `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"` works identically cross-platform, no extra dependency |

**Missing dependencies with no fallback:**
- A live Supabase project (URL + anon key + service-role key) — needed to fully verify FND-02/FND-05's "the project boots from `.env.example`" criterion end-to-end, not just type-check.

**Missing dependencies with fallback:**
- `openssl` for key generation — Node's own `crypto.randomBytes` covers it, no install needed.

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | Vitest 4.1.10 (recommended — see Standard Stack Alternatives for the `node:test` discretionary alternative) |
| Config file | `vitest.config.ts` — none exists yet, create in Wave 0 |
| Quick run command | `npx vitest run lib/crypto.test.ts` |
| Full suite command | `npx vitest run` |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| FND-01 | App boots locally; placeholder routes return 200 | smoke | `npm run build && npm run start & curl -s -o /dev/null -w '%{http_code}' http://localhost:3000/login` (repeat per route, or a small script looping all 5 routes) | ❌ Wave 0 — no smoke script exists yet |
| FND-02 | Three Supabase clients instantiate without throwing given valid env vars | unit | `npx vitest run lib/supabase/*.test.ts` | ❌ Wave 0 |
| FND-02 | Service-role key absent from the client-side JS bundle | build-time grep | `npm run build && ! grep -r "$SUPABASE_SERVICE_ROLE_KEY_VALUE" .next/static/` (or simpler: grep for the literal string `service-role` / `SUPABASE_SERVICE_ROLE_KEY` in `.next/static/**/*.js` — should return zero matches) | ❌ Wave 0 — add as an npm script, e.g. `verify:no-service-key-leak` |
| FND-03 | 152-ФЗ hosting decision doc exists and states the dev/test-vs-prod split explicitly | manual-only | N/A — reviewed by reading `docs/hosting-decision.md` | n/a (doc, not code) |
| FND-04 | `decrypt(encrypt(x)) === x` round-trip; tampered ciphertext throws (authTag check) | unit | `npx vitest run lib/crypto.test.ts` | ❌ Wave 0 |
| FND-05 | `.env.example` contains every variable referenced anywhere in the codebase/spec; app boots from it with only Supabase+ENCRYPTION_KEY filled | script + manual | A small script diffing `.env.example` keys against a hardcoded/derived list of expected variable names (see `.env.example` section above) | ❌ Wave 0 |

### Sampling Rate
- **Per task commit:** `npx vitest run lib/crypto.test.ts` (fast — this is the only pure-logic unit test in this phase)
- **Per wave merge:** `npx vitest run && npm run build` (full suite + build-time bundle grep)
- **Phase gate:** Full suite green + build succeeds + all 5 placeholder routes return 200 before `/gsd-verify-work`

### Wave 0 Gaps
- [ ] `vitest.config.ts` — minimal config, no React plugin needed yet (Phase 1 has no component tests)
- [ ] `lib/crypto.test.ts` — round-trip test (`decrypt(encrypt('hello')) === 'hello'`), plus a tampered-ciphertext-throws test
- [ ] `lib/supabase/*.test.ts` — instantiation-only tests (mock/stub env vars, assert `createClient()` doesn't throw and returns an object with expected shape)
- [ ] A build-time bundle grep script (`scripts/verify-no-service-key-leak.*` or an npm script) — checks `.next/static/` doesn't contain the service-role key string
- [ ] A route smoke-test script (loop over the 5 placeholder routes, assert HTTP 200) — can be a simple `curl` loop in a `.sh`/`.ps1` script or a Vitest test using `fetch` against a running `next start`
- [ ] Framework install: `npm install -D vitest` (or confirm `node:test` if that discretionary alternative is chosen instead)

## Security Domain

`security_enforcement` is enabled (`.planning/config.json` — `security_enforcement: true`, `security_asvs_level: 1`).

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-------------------|
| V2 Authentication | No (not yet — Phase 2) | N/A this phase; Supabase Auth client is only instantiated, no auth flows built |
| V3 Session Management | Partial | `@supabase/ssr` cookie handling (Pattern 1) already follows the vendor-recommended session-cookie pattern; nothing custom to review here in Phase 1 |
| V4 Access Control | Partial | Service-role vs anon client isolation (`import 'server-only'` guard) is the Phase 1 access-control surface; full RLS is Phase 2 |
| V5 Input Validation | No | No user input handled yet (placeholder pages only) |
| V6 Cryptography | Yes | `lib/crypto.ts` — AES-256-GCM via Node's built-in `node:crypto`, never a hand-rolled cipher (see Don't Hand-Roll) |
| V7 Error Handling & Logging | Partial | `decrypt()` throwing on a bad auth tag (tamper/corruption detection) is the relevant control here — do not swallow this exception silently anywhere it's called |
| V14 Configuration | Yes | `.env.example` completeness, `ENCRYPTION_KEY` format validation at first use (fail fast with a clear error, not a cryptic Node crypto exception) |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|----------------------|
| Service-role key bundled into client-side JS | Information Disclosure | `import 'server-only'` guard (Pattern 1) + build-time grep (Validation Architecture) |
| Weak/predictable `ENCRYPTION_KEY` (e.g. a short string instead of a real 32-byte random key) | Tampering / Information Disclosure | `getKey()` validates decoded length is exactly 32 bytes and throws with a clear generation instruction rather than silently truncating/padding |
| Ciphertext tampering (bit-flipping an encrypted token in the DB) | Tampering | AES-GCM's `authTag` — `decrypt()` throws on mismatch by construction; never catch-and-ignore this exception in calling code |
| Committing a real `.env` (with real keys) instead of `.env.example` | Information Disclosure | `.gitignore` must include `.env`, `.env.local` — verify this exists as part of Phase 1 (it's implied by "never commit secrets" in the project's own ТЗ §0.4, but worth an explicit check) |

## Sources

### Primary (HIGH confidence)
- `npm view <package> version` (this session, live registry query) — exact current versions for `next`, `react`, `react-dom`, `typescript`, `tailwindcss`, `@tailwindcss/postcss`, `@supabase/supabase-js`, `@supabase/ssr`, `eslint`, `eslint-config-next`, `prettier`, `vitest`, `tsx`
- `gsd-tools query package-legitimacy check` (this session) — legitimacy audit for all Phase 1 packages

### Secondary (MEDIUM confidence)
- [nextjs.org/docs/app/getting-started/installation](https://nextjs.org/docs/app/getting-started/installation) — fetched directly via WebFetch this session; create-next-app flags, default behavior, ESLint flat-config guidance, Turbopack-as-default confirmation
- [supabase.com/docs/guides/auth/server-side/nextjs](https://supabase.com/docs/guides/auth/server-side/nextjs) — fetched directly via WebFetch this session; exact `createBrowserClient`/`createServerClient`/middleware code with `getAll`/`setAll` cookie shape
- [nodejs.org/api/crypto.html](https://nodejs.org/api/crypto.html) — fetched directly via WebFetch this session; `createCipheriv`/`createDecipheriv`/`getAuthTag`/`setAuthTag` API confirmation, authTagLength enforcement note
- [devblogs.microsoft.com/typescript "Announcing TypeScript 7.0"](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) and [github.com/typescript-eslint/typescript-eslint issue #12518](https://github.com/typescript-eslint/typescript-eslint/issues/12518) — via WebSearch, cross-referenced across 3+ independent articles (marketingscoop.com, techtimes.com, digitalapplied.com) — TS7 no-programmatic-API / typescript-eslint peer-conflict finding
- [supabase.com/docs/guides/getting-started/migrating-to-new-api-keys](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys) and [supabase.com/changelog/29260](https://supabase.com/changelog/29260) — via WebSearch — publishable/secret key rename, deprecation timeline

### Tertiary (LOW confidence)
- 152-ФЗ Art. 18 Part 5 / KoAP Art. 13.11 Part 8 interpretation — via WebSearch surfacing cisoclub.ru, rkn-help.ru, wcr-consulting.com (legal-commentary sites, not primary statute text) — flagged for lawyer review per existing STATE.md blocker, not a novel risk introduced by this research

## Metadata

**Confidence breakdown:**
- Standard Stack (versions, install commands): HIGH — every version verified live against npm registry this session
- Supabase client patterns: HIGH — fetched directly from current official docs, not search snippets
- Crypto module: HIGH — API verified against official Node.js docs; IV-length choice is a well-established convention (NIST), not a novel claim
- TypeScript 7 pitfall: MEDIUM-HIGH — cross-referenced across multiple independent sources plus a direct GitHub issue reference, but not fetched from a single canonical source
- 152-ФЗ legal interpretation: LOW — web-sourced legal commentary, not primary statute; already flagged as needing lawyer review in STATE.md before this research began

**Research date:** 2026-07-27
**Valid until:** ~30 days for Next.js/Supabase/npm version specifics (fast-moving ecosystem — re-verify versions at execution time if this phase is planned significantly later); ~7 days for the TypeScript 7/typescript-eslint compatibility gap specifically, since that's an actively-evolving situation (re-check `npm view typescript-eslint` peer range before executing if more than a couple weeks have passed); 152-ФЗ legal interpretation does not expire on this timescale but was never HIGH confidence to begin with — always re-confirm with counsel before a production launch regardless of research date.

---
*Phase 1 research for: SMM Контент-Фабрика (AI) — Каркас, хостинг (152-ФЗ) и крипто-фундамент*
*Researched: 2026-07-27*
