# Walking Skeleton — SMM Контент-Фабрика (AI)

**Phase:** 1
**Generated:** 2026-07-27

## Capability Proven End-to-End

> One sentence: the smallest user-visible capability that exercises the full stack.

A developer running `npm run dev` sees all five placeholder routes (`/login`, `/dashboard`, `/brands`, `/calendar`, `/billing`) render, the `/dashboard` server component reports a **live Supabase connectivity status** (via anonymous `auth.getSession()` — no app table touched), and `npx vitest run` proves the AES-256-GCM crypto round-trip — the full Next.js ↔ Supabase ↔ Node-crypto stack is wired end-to-end.

## Architectural Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Framework | Next.js 16.2.x, App Router, Turbopack default | Declared stack (PROJECT.md §4); App Router is the only actively-developed router; Server Actions/Route Handlers give the mutation + webhook surface later phases need |
| Language / compiler | TypeScript pinned `^5.9.0` (NOT `latest`/7.x) | `typescript@7.x` (Go-native) has no programmatic JS API → breaks `eslint-config-next`'s `typescript-eslint` peer range (ERESOLVE). Verified live 2026-07-27 (01-RESEARCH.md Pitfall 1) |
| Styling | Tailwind CSS 4.3.x, CSS-first (no `tailwind.config.js`) | Declared stack; `create-next-app --tailwind` generates v4 config automatically |
| Data layer | Supabase (`@supabase/supabase-js` 2.110.x + `@supabase/ssr` 0.12.x) | Postgres + Auth + Storage in one; `@supabase/ssr` is the current App-Router-correct cookie package (`auth-helpers-nextjs` is deprecated) |
| Supabase client trust boundaries | Three isolated factories: browser (anon), server (RLS/cookie-bound, `await cookies()`), service-role (`import 'server-only'`) | Each factory maps to exactly one trust boundary; service-role bypasses RLS so it must never reach the client bundle |
| Supabase key naming | Legacy `anon` / `service_role` names | Matches PROJECT.md §9 / ТЗ; new `sb_publishable_`/`sb_secret_` format coexists but legacy not deprecated until end-2026 (01-RESEARCH.md Pitfall 5) |
| Secret encryption | AES-256-GCM via built-in `node:crypto`, envelope `iv(12) ‖ authTag(16) ‖ ciphertext` base64, key from base64 `ENCRYPTION_KEY` | Zero-dependency authenticated encryption; `lib/crypto.ts` has NO `next/*` imports so the Phase-6 standalone worker imports it unmodified under `tsx` |
| Test runner | Vitest 4.1.x | ESM-native, reused for Phase 2+ component/integration tests (avoids a mid-project framework swap) |
| Hosting (152-ФЗ) | Supabase Cloud = dev/test ONLY; production PII → self-hosted Supabase on RU-VPS or RU-Postgres + RU object store | Written decision record (`docs/hosting-decision.md`), not infra provisioning; 152-ФЗ Art. 18 §5 data-residency (LOW-confidence legal read — flagged for lawyer review, matches STATE.md blocker) |
| Deployment target | `npm run dev` local full-stack run = the "deployment" for Phase 1 | No prod host provisioned this phase by design (deferred to first-paying-user onboarding) |
| Directory layout | `app/` (routes, no `src/`), `lib/supabase/*`, `lib/crypto.ts`, `docs/`, `scripts/`, `middleware.ts` at root | Matches 01-RESEARCH.md "Recommended Project Structure"; `@/*` import alias |

## Stack Touched in Phase 1

- [x] Project scaffold (framework, build, lint, test runner) — `create-next-app` + pinned TS + Vitest
- [x] Routing — five real App Router routes render (`/login /dashboard /brands /calendar /billing`)
- [x] Database/Auth connectivity — one real read-only Supabase call (`auth.getSession()`) from a server component (connectivity only; **no app tables** — those are Phase 2)
- [x] UI wired to the data layer — `/dashboard` server component renders live connectivity status
- [x] Crypto backbone — `lib/crypto.ts` round-trip unit-tested, worker-importable
- [x] Deployment — documented local full-stack run (`npm run dev`) + build (`npm run build`)

## Out of Scope (Deferred to Later Slices)

> Explicit so future phases do not re-litigate Phase 1's minimalism.

- Any application/domain tables (`profiles`, `brand_profiles`, `posts`, `channels`, `scheduled_posts`, `usage_logs`, `subscriptions`) — Phase 2 (SEC-01)
- RLS policies — Phase 2 (SEC-02)
- Supabase Auth flows: register / login / logout / session-based route protection & redirects — Phase 2 (AUTH-01..04). Phase 1 middleware does **token refresh only**, no auth redirects.
- Actual encryption of `channels.credentials` with `lib/crypto.ts` — Phase 6 (SEC-03); the module is built and tested now, consumed later
- The standalone worker (`worker/scheduler.ts`) — Phase 6; `lib/crypto.ts` is merely built to be importable by it
- Provisioning the RU production host / self-hosted Supabase — deferred to first-paying-user onboarding (only the *decision* is recorded now)
- Any provider (YandexGPT/GigaChat/YandexART/Kandinsky) or ЮKassa code — Phases 3/4/7; their env vars are listed in `.env.example` but not read at Phase-1 boot (lazy validation)

## Subsequent Slice Plan

Each later phase adds one vertical slice on top of this skeleton without altering its architectural decisions:

- **Phase 2:** Data model + RLS + auth — user registers, logs in, sees an isolated `profiles` row
- **Phase 3:** Text generation keystone — brand profile → 3 text variants via `TextProvider` (YandexGPT+GigaChat), atomic `consume_credit()`
- **Phase 4:** Image generation — `ImageProvider` (YandexART+Kandinsky) reusing the Phase-3 registry/RPC
- **Phase 5:** Content calendar — month view, schedule posts into `scheduled_posts`
- **Phase 6:** Channels + auto-posting worker — connect TG/VK, encrypt tokens with `lib/crypto.ts`, worker publishes atomically
- **Phase 7:** Billing — ЮKassa recurring subscriptions, idempotent webhook, НПД receipt
