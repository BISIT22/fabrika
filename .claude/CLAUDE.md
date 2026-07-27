<!-- GSD:project-start source:PROJECT.md -->

## Project

**SMM Контент-Фабрика (AI)**

Веб-сервис, который по короткому брифу генерирует пакет контента для соцсетей (тексты постов + изображения), раскладывает его в контент-план (календарь) и автоматически публикует в Telegram-каналы и сообщества VK по расписанию. Аудитория — SMM-фрилансеры, малый бизнес и небольшие агентства, которым нужно регулярно постить без ручной рутины.

**Core Value:** Конвейер «задал тему → получил готовый контент-план → включил автопостинг»: пользователь платит за экономию времени и автоматизацию, а не за доступ к модели. Если всё остальное отвалится — этот сквозной путь должен работать.

### Constraints

- **Tech stack**: Next.js (App Router) + TypeScript + Tailwind; Supabase (Postgres/Auth/Storage); отдельный Node-воркер-планировщик (cron, опрос раз в минуту); ЮKassa SDK. — Заявлено в ТЗ.
- **Доступ к моделям**: только провайдеры, работающие из РФ за рубли, по умолчанию РФ-нативные. — Устойчивость бизнеса, независимость от посредников.
- **152-ФЗ (перс. данные)**: данные пользователей хранить на серверах в РФ. Supabase free-тир зарубежный → для прода рассмотреть self-hosted Supabase на РФ-сервере либо РФ-Postgres. — Юридическое требование.
- **Хостинг**: не завязываться на сервисы с ограничениями для РФ (Timeweb Cloud / Yandex Cloud / VPS).
- **Безопасность**: RLS обязателен на всех таблицах (пользователь видит только свои строки); токены каналов и ключи ЮKassa — шифрование + отдельные права.
- **Scope-дисциплина**: не тащить v1/v2 в MVP. Сначала тонкий рабочий сквозной срез (раздел 10 ТЗ).

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Next.js | 16.2.x (App Router) | Full-stack framework: UI, server actions, route handlers, middleware | Current Active LTS as of July 2026 (16 released Oct 2025, supported through Oct 2027). App Router is the only actively-developed router; Pages Router is legacy. Server Actions give a clean mutation layer for brand-profile CRUD, generation triggers, calendar edits without hand-rolling API routes for every internal action. |
| TypeScript | 5.7+ | Type safety across app + worker | Already the declared stack; shares types between Next.js app and the standalone Node worker via a shared `packages/types` (or a `lib/` folder) if you set up a monorepo, or duplicated minimal types if not. Non-negotiable for a multi-provider abstraction (`TextProvider`/`ImageProvider`) where interface drift is the main source of bugs. |
| Tailwind CSS | 4.x | Styling | Declared stack; v4's CSS-first config (no `tailwind.config.js` needed) is simpler for a solo/small-team MVP. |
| Supabase (`@supabase/supabase-js` + `@supabase/ssr`) | supabase-js 2.x, ssr 0.6.x | Postgres, Auth, Storage | Fastest path to auth + relational DB + file storage with RLS baked in, matching the declared data model (section 7 of PROJECT.md) almost 1:1. `@supabase/ssr` is the current (non-deprecated) package for App Router — it replaces the old `@supabase/auth-helpers-nextjs`, which is deprecated and should not be used. |
| Node.js | 22 LTS (or 24 if available on host) | Runtime for Next.js server + standalone worker | LTS with native `fetch`, native `crypto` (needed for token encryption), stable `node:sqlite`-adjacent tooling not needed here. Matches your other project's convention (bottgTS already targets Node ≥22.6). |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `grammy` | ^1.44.x | Telegram Bot API client | Default choice for the Telegram channel adapter (`sendMessage`/`sendPhoto`, bot-admin-in-channel flow). Actively maintained (~2-week release cadence, ~1.26M weekly downloads vs telegraf's ~857k and node-telegram-bot-api's ~230k), TypeScript-first, small dependency footprint — good fit for a worker that just needs to fire off two API calls per scheduled post. |
| `vk-io` | ^4.x | VK API client (`wall.post`, photo upload) | Default choice for the VK channel adapter. Actively maintained TypeScript SDK by negezor, claims 100% VK API coverage, has first-class support for community (group) tokens and the wall/photo upload flow (`upload.wallPhoto` + `wall.post` with `attachments`). Isolate all VK calls behind your `ChannelService`/adapter — VK periodically changes posting rules and API versions, and 100%-coverage SDKs absorb some of that churn for you. |
| `gigachat` (npm, `@ai-forever/gigachat-js` upstream) | latest (check `npm view gigachat version` at implementation time) | GigaChat text provider adapter | **Official** Sber-maintained TypeScript/JS SDK — use this instead of hand-rolling GigaChat OAuth. Handles the `POST /api/v2/oauth` client-credentials exchange (30-min token, auto-refresh) and exposes an `httpsAgent` option for the Mintsifry root CA requirement (see Pitfalls-adjacent note below). |
| — (no SDK; direct `fetch`) | REST | YandexGPT text provider adapter | No official or well-maintained Node SDK exists for YandexGPT. Call `https://llm.api.cloud.yandex.net/foundationModels/v1/completion` directly with `fetch`, `Authorization: Bearer <API_KEY or IAM_TOKEN>`, and `modelUri: gpt://<folder_id>/yandexgpt`. Wrap this in your own `YandexGptProvider implements TextProvider` — a thin fetch wrapper is more maintainable here than depending on a low-download community package (`yandex-gpt-nodejs`, `yandex-gpt-rest-api`) that could go stale. |
| — (no SDK; direct `fetch`) | REST, async | YandexART image provider adapter | `ImageGenerationAsync.generate` at `https://llm.api.cloud.yandex.net/foundationModels/v1/imageGenerationAsync`, Bearer auth, returns an operation ID you poll for the result (base64 image). No Node SDK to speak of — same "thin fetch wrapper behind your `ImageProvider` interface" approach as YandexGPT. |
| — (no SDK; direct `fetch`) | REST, async, 3-stage | Kandinsky / FusionBrain image provider adapter | fusionbrain.ai API needs both an API key and a secret key (`X-Key`/`X-Secret` headers), generation is a 3-stage async flow (submit → poll status → fetch result). No maintained Node SDK; several community n8n nodes for it have been abandoned/flagged unstable — treat FusionBrain as the higher-risk provider in your `ImageProvider` waterfall and keep YandexART as the safer default, with Kandinsky as an alternate/fallback behind the same interface. |
| YooKassa — no official Node SDK | REST | Payments/subscriptions | YooKassa (ЮKassa/YooMoney) publishes official SDKs for Python, PHP, Java, .NET, Ruby (all under `github.com/yoomoney/*`) but **not** Node.js. Community packages exist (`@appigram/yookassa-node`, `yookassa`) but are thin, low-adoption wrappers around the same REST API — evaluate them only as a convenience layer, not a dependency you can't easily replace with direct `fetch` calls (Basic Auth with `shopId:secretKey`, JSON bodies). Given the small surface area needed (create payment, capture, webhook parsing), direct REST integration is arguably simpler than adding a third-party dependency of unknown longevity. |
| `node-cron` | ^3.x/^4.x | Worker scheduling (drives the "poll every minute" loop) | Use for the *tick* that triggers your `scheduled_posts` poll (e.g. `cron.schedule('* * * * *', pollDuePosts)`) inside the standalone Node worker process. Actively maintained, simple cron-string API, optional seconds-precision if you ever need sub-minute granularity. `node-schedule` is a reasonable alternative (see Alternatives) but `node-cron`'s plain cron-syntax matches the "poll every minute" mental model most directly. |
| Node `crypto` (built-in, `aes-256-gcm`) | Node 22 built-in | Encrypting `channels.credentials` (Telegram bot tokens, VK group tokens) before writing to Postgres jsonb | No extra dependency needed — Node's native `crypto.createCipheriv('aes-256-gcm', key, iv)` gives authenticated encryption (ciphertext + IV + authTag) which is the standard pattern for encrypting-at-rest a small JSON blob in a jsonb column. Store `{ iv, authTag, ciphertext }` (base64) as the encrypted envelope; derive the 32-byte key from `ENCRYPTION_KEY` (already in your declared `.env`, section 9) via a KDF or just require it pre-generated as raw 32-byte base64. Avoid inventing your own scheme beyond this — GCM's built-in tamper-detection (authTag) is exactly what you need for tokens that must not be silently corrupted. |
| `zod` | ^3.x/^4.x | Runtime validation | Validate brand-profile forms, generation request payloads, and — critically — all inbound webhook bodies (YooKassa, Telegram if you ever add webhook mode) before touching the DB. Pairs naturally with Server Actions' need for server-side re-validation (client validation is not a trust boundary). |
| `date-fns` or `Temporal`-polyfill-free native `Date`/`Intl` | latest | Calendar/timezone handling for `scheduled_posts.publish_at` | Content-plan scheduling is timezone-sensitive (user picks "9:00 MSK", worker compares to UTC `now()`); `date-fns` (or `date-fns-tz`) keeps this predictable without pulling in Moment.js (legacy, avoid). |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| ESLint + Prettier | Lint/format | Already called out in Sprint 0 of the ТЗ; use `eslint-config-next` for Next.js-specific rules plus a standard Prettier config shared between the Next.js app and the worker. |
| `tsx` (or `ts-node` — prefer `tsx`) | Run the standalone worker (`worker/scheduler.ts`) in dev without a build step | `tsx` is faster and has fewer ESM/CJS interop headaches than `ts-node` in 2025/2026; for production, compile the worker with `tsc` (or bundle with `esbuild`) and run the emitted JS under PM2/systemd (matches your existing prod-server pattern per memory — no Docker on that host). |
| Supabase CLI | Local dev DB, migrations, type generation (`supabase gen types typescript`) | Generates typed row shapes for `profiles`, `brand_profiles`, `posts`, `channels`, `scheduled_posts`, `usage_logs`, `subscriptions` directly from your schema — keeps the TS types honest as you iterate on migrations. |
| PM2 or systemd | Process management for the Next.js server + the separate worker process | Matches your documented prod pattern (systemd+PM2+nginx, no Docker) on `185.9.25.177`-style RU VPS hosting — two long-running processes (`next start` and `node worker/scheduler.js`), no container orchestration needed for MVP scale. |

## Installation

# Core

# Social channel adapters

# RU-native model adapters

# (YandexGPT / YandexART / Kandinsky-FusionBrain: no SDK — plain fetch, no install)

# Payments

# (YooKassa: no official Node SDK — plain fetch/axios, no install required beyond an HTTP client)

# Scheduling worker

# Validation & utilities

# Dev

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Next.js App Router | Remix / SvelteKit / plain Express+React | Never for this project — App Router is the declared stack (PROJECT.md §4) and is the standard choice for a Vercel-style full-stack TS SaaS; switching frameworks buys nothing here. |
| `grammy` | `telegraf` | Telegraf is a fine, actively-maintained alternative if the team already has Telegraf experience; its middleware/scene model is heavier than needed for "just send scheduled posts," which is why grammY (simpler core, lean send-API surface) is preferred by default. |
| `grammy` | `node-telegram-bot-api` | Only if you want the absolute simplest callback-based API and don't care about TypeScript ergonomics — lower download count and slower release cadence make it the weaker long-term bet. |
| `vk-io` | Raw `fetch` to `api.vk.com/method/wall.post` | If you truly need zero dependencies for VK (e.g. minimizing worker bundle size), raw REST is viable since `wall.post` is a single documented endpoint — but you lose vk-io's automatic API-version handling and typed method coverage, which matters given VK's history of changing posting rules. |
| `node-cron` | `node-schedule` | Use `node-schedule` if you need date-object-based one-off triggers (e.g., "run once at this exact Date") rather than repeating cron patterns — for the MVP's "poll every 60s" loop, `node-cron`'s cron-string model is the more direct fit. |
| `node-cron` (in-process worker) | Supabase `pg_cron` + Edge Functions | ТЗ explicitly flags this as an option (§4) but recommends the separate Node worker "for MVP простоты" — stick with that: `pg_cron`/Edge Functions couples your scheduling logic to Supabase's serverless runtime (harder to debug, colder starts, less control over retry/backoff logic for failed TG/VK posts) and would need re-plumbing anyway if you later self-host Postgres for 152-ФЗ compliance. |
| Direct `fetch` for YandexGPT/YandexART/Kandinsky/YooKassa | Community npm wrappers (`yandex-gpt-nodejs`, `@appigram/yookassa-node`, etc.) | Consider a wrapper only if it meaningfully reduces boilerplate you'd otherwise write once behind your `TextProvider`/`ImageProvider` interfaces anyway — since you're already forced to write an adapter layer per the ТЗ's multi-model abstraction, the wrapper adds a dependency-freshness risk (low download counts, single maintainer, RU-specific APIs that change) without saving much code. |
| Supabase Cloud (free tier) for MVP dev | Self-hosted Supabase (Docker) on a RU VPS (Timeweb Cloud) from day one | Start on Supabase Cloud for velocity during Sprints 0–6 (auth/DB/storage "out of the box"), but treat this as **explicitly not production-ready for real user PII under 152-ФЗ** — see Pitfalls. Migrate to self-hosted Supabase (official `docker-compose` stack) on a RU-based VPS before onboarding real paying users' personal data, or swap Storage for a RU-hosted S3-compatible bucket + RU Postgres. |
| GigaChat/YandexGPT/YandexART/Kandinsky as default text/image providers | OpenRouter (proxy to Claude/GPT/etc.) | Use OpenRouter only as an optional, clearly-labeled adapter behind the same `TextProvider`/`ImageProvider` interfaces for users who explicitly opt in — per ТЗ §5 this is a "grey zone by ToS" fallback, not the default, and should never be the only implemented provider. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Direct Anthropic/OpenAI SDKs (`@anthropic-ai/sdk`, `openai`) as the *default* provider | Anthropic and OpenAI do not officially serve Russia; billing, ToS, and payment-method availability all break for RU-based businesses. This is the project's stated #1 architectural risk. | RU-native defaults: `gigachat` (npm) for text, direct-REST YandexGPT as a second text option; direct-REST YandexART/Kandinsky for images. Keep an OpenRouter adapter available but opt-in only. |
| `@supabase/auth-helpers-nextjs` | Deprecated by Supabase in favor of `@supabase/ssr`; App Router cookie handling changed and the old helpers package is not maintained for current Next.js cookie APIs. | `@supabase/ssr` (`createBrowserClient` / `createServerClient`). |
| Moment.js | Long-declared legacy/maintenance-mode by its own maintainers; large bundle, mutable-date foot-guns that are especially painful for a scheduling feature (`scheduled_posts.publish_at`) where timezone bugs directly cause missed/duplicate posts. | `date-fns` (+ `date-fns-tz` if timezone math gets heavier) or native `Intl`/`Date`. |
| Redis/BullMQ for the MVP queue | Explicitly out of scope per ТЗ §4/§13 — the `scheduled_posts` table + `node-cron` polling loop is intentionally the simpler MVP mechanism; introducing Redis now adds an infra dependency (and another RU-hosting decision) before there's load that justifies it. | `scheduled_posts` table with `status` column + `node-cron` polling worker; use `SELECT ... FOR UPDATE SKIP LOCKED` if you ever run more than one worker instance, to avoid double-publishing a post. |
| Supabase Cloud free tier as the **production** data store for real user PII | Supabase Cloud is hosted outside Russia; Part 5, Art. 18 of 152-ФЗ requires that Russian citizens' personal data first be recorded/stored in a database physically located in Russia. Using foreign-hosted Supabase for production user data is a compliance violation with real penalty exposure (fines scaling to a % of annual revenue for repeat violations). | Self-hosted Supabase (official Docker stack) on a RU VPS (Timeweb Cloud / Yandex Cloud / other RU provider), or a RU-hosted managed Postgres + a RU-hosted S3-compatible object store for images, before onboarding paying users' real data. Fine to use Supabase Cloud during early dev/prototyping with test data only. |
| Instagram/Meta Graph API integration | Meta platforms are restricted/blocked in Russia; ТЗ explicitly excludes this from MVP and v1. | Telegram (`grammy`) + VK (`vk-io`) only, as scoped. |
| Storing `channels.credentials` (bot tokens, VK group tokens) as plaintext jsonb | Direct violation of the ТЗ's explicit security requirement (§7, §Constraints) and a serious breach vector — anyone with read access to the `channels` table (including a leaked service-role key or SQL injection) gets live posting access to every connected customer channel. | Application-level AES-256-GCM encryption (Node `crypto`) before insert, keyed by `ENCRYPTION_KEY` from a secrets-managed env var, decrypt only inside the worker/server at time of use. |
| Hand-rolled cron loop with `setInterval` | No built-in cron-syntax parsing, easy to drift/misfire across process restarts, no standard idempotency guarantees compared to a maintained scheduler. | `node-cron` (or `node-schedule` for date-based one-offs). |

## Stack Patterns by Variant

- Use Supabase Cloud free tier for speed (Auth + Postgres + Storage out of the box).
- Because the ТЗ itself flags this as `⚠️ Revisit` — acceptable for validating the product, not for scaling with real paying users' PII.
- Migrate to self-hosted Supabase on a RU VPS (or RU-Postgres + RU object storage), keep the same `@supabase/ssr`/`supabase-js` client code (self-hosted Supabase exposes the same API surface) so the migration is mostly an infra/env-var change, not an app rewrite.
- Because self-hosting behind the same client library preserves the RLS-based security model the app already depends on, while moving physical data storage into Russia.
- Fall back to YandexGPT (API-key auth, no special CA trust chain needed) as the default `TEXT_PROVIDER`, keep GigaChat as the secondary adapter.
- Because YandexGPT's auth model (Bearer API key or IAM token) has no extra CA-trust operational burden, making it the lower-friction default for hosts where installing/trusting the Минцифры root CA is inconvenient (e.g., certain managed Node hosting) — GigaChat remains valuable as a second RU-native option for redundancy/cost comparison.
- Default `IMAGE_PROVIDER` to `yandexart`, keep `kandinsky` as the secondary/fallback adapter behind the same `ImageProvider` interface, matching the ТЗ's own env default suggestion flexibility (§9 shows `kandinsky` as the sample default, but this can be swapped without code changes since it's just an env var).
- Because the abstraction is designed precisely so this kind of provider-reliability swap is a config change, not a code change.
- Add `SELECT ... FOR UPDATE SKIP LOCKED` (or a `claimed_by`/`claimed_at` column) when the worker selects due rows from `scheduled_posts`.
- Because a naive `SELECT ... WHERE status='pending' AND publish_at <= now()` polled by two workers concurrently will double-publish the same post to Telegram/VK — this only matters once you scale beyond a single worker process, which is not the MVP's starting point, but is worth flagging before Sprint 7+ scaling work.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `next@^16` | `react@^19`, `react-dom@^19` | Next.js 16 requires React 19; do not mix with React 18 — Server Actions and the current `cookies()`/`headers()` async APIs assume React 19's server-component model. |
| `@supabase/ssr` | `next@^14` through `next@^16` (App Router) | Designed specifically for App Router's cookie/session model; do not combine with the deprecated `@supabase/auth-helpers-nextjs` in the same project — pick one. |
| `gigachat` (npm) | Node ≥18 (built-in `fetch`), TLS trust store must include Минцифры root CA for cert-based validation | If deploying to a managed platform where you cannot add a custom CA to the OS trust store, use the SDK's `httpsAgent` override to inject the CA directly rather than relying on system trust. |
| `vk-io` | Node ≥18, ESM-first package | If your worker is still CommonJS, either switch the worker to ESM (`"type": "module"` in its own `package.json`) or use dynamic `import()` — vk-io's newer major versions ship ESM by default. |
| `node-cron` | Node ≥18 | No conflicts; runs fine inside the same process as your worker's TG/VK publish logic — no need for a separate process manager beyond PM2/systemd for restart-on-crash. |

## Sources

- Next.js version/LTS status — web search across nextjs.org blog, endoflife.date, herodevs.com (MEDIUM: cross-referenced across 3+ independent sources agreeing on 16.2.x Active LTS / 15.5.x maintenance as of July 2026)
- Supabase `@supabase/ssr` client patterns — web search surfacing supabase.com/docs/guides/auth/server-side/nextjs (official docs) and supabase.com/ui/docs/nextjs/client (LOW-MEDIUM: not fetched via context7 in this session, relying on search-result summaries of official docs pages — recommend a follow-up context7/direct-doc pull before finalizing exact API signatures at implementation time)
- YooKassa recurring payments / webhook handling — web search surfacing official yookassa.ru/developers pages (`save-payment-method`, `pay-with-saved`, `webhooks` docs) (MEDIUM: official domain, but summarized via search snippets, not full page fetch)
- YooKassa official SDK language coverage (no Node) — web search surfacing github.com/yoomoney/yookassa-sdk-{python,php} repos (LOW-MEDIUM: inferred absence of a Node SDK from the yoomoney GitHub org's visible repo list, not an exhaustive audit)
- YandexGPT REST endpoint/auth — web search surfacing yandex.cloud/docs (foundation-models, IAM) official pages (MEDIUM)
- YandexART async image generation API — web search surfacing yandex.cloud/en/docs/ai-studio and aistudio.yandex.ru/docs official pages (MEDIUM)
- GigaChat official JS SDK + OAuth + Mintsifry CA — WebFetch of github.com/ai-forever/gigachat-js README (MEDIUM-HIGH: fetched directly from the official maintainer's repo)
- Kandinsky/FusionBrain API shape — web search surfacing fusionbrain.ai/docs official pages plus community reports of instability (LOW-MEDIUM: official docs exist but Node integration details are thin; instability reports are anecdotal from a single blog/GitHub issue)
- grammY vs telegraf vs node-telegram-bot-api download/maintenance comparison — web search surfacing npmtrends.com and grammy.dev comparison page (MEDIUM)
- vk-io feature set — WebFetch of github.com/negezor/vk-io README (MEDIUM: official repo, but wall.post-with-photo example not directly confirmed in the fetched excerpt — verify exact API at implementation time)
- node-cron overview — WebFetch of github.com/kelektiv/node-cron (MEDIUM)
- Node `crypto` AES-256-GCM patterns for encrypting stored tokens — web search aggregating multiple community guides + Node docs conventions (LOW-MEDIUM: general best-practice consensus, not a single authoritative source, but the pattern — IV+ciphertext+authTag envelope — is standard/uncontested)
- 152-ФЗ data-residency requirement vs Supabase Cloud hosting — web search surfacing harant.ru legal Q&A and RU cloud providers' (cloud.ru, timeweb.cloud) compliance-offering pages (LOW-MEDIUM: legal interpretation from a Q&A site, not a primary legal/regulatory source — **flag for a lawyer/compliance follow-up before production launch**, this research is directional, not legal advice)

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
