# Architecture Research

**Domain:** SMM content-factory SaaS (RU market) — Next.js App Router + Supabase + standalone Node worker
**Researched:** 2026-07-27
**Confidence:** MEDIUM (architecture patterns cross-checked against multiple current sources; no project-specific prior art, so judgment calls are flagged explicitly)

## Standard Architecture

### System Overview

```
┌───────────────────────────────────────────────────────────────────────┐
│                          Browser (Next.js UI)                         │
│  /login  /dashboard  /brands  /calendar  /billing                     │
└───────────────┬───────────────────────────────────┬───────────────────┘
                 │ Server Actions                    │ fetch (webhooks only
                 │ (internal, UI-triggered)           │  come the other way)
                 ▼                                   
┌───────────────────────────────────────────────────────────────────────┐
│                     Next.js Server (App Router)                       │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐      │
│  │ AuthService │ │ BrandService│ │ContentService│ │ PlanService │      │
│  │ →Supabase   │ │ →Postgres   │ │→TextProvider │ │→scheduled_  │      │
│  │  Auth       │ │  (RLS, user │ │ +ImageProvider│ │  posts      │      │
│  │             │ │  client)    │ │→credit RPC   │ │             │      │
│  └─────────────┘ └─────────────┘ └──────┬───────┘ └─────────────┘      │
│  ┌─────────────┐ ┌───────────────────┐  │                              │
│  │ChannelService│ │  BillingService   │  │        Server Actions       │
│  │→encrypt/     │ │ →YooKassa SDK     │  │        (all of the above)   │
│  │ decrypt creds│ │ →subscriptions    │  │                              │
│  └─────────────┘ └─────────┬─────────┘  │                              │
│                             │            ▼                              │
│                   ┌─────────▼──────────────────────┐  Route Handler    │
│                   │ app/api/webhooks/yookassa/route │◄──── YooKassa    │
│                   └──────────────────────────────────┘      servers    │
└───────────────┬─────────────────────────┬──────────────────────────────┘
                 │                         │
                 ▼                         ▼
┌───────────────────────────┐   ┌────────────────────────────────────────┐
│   Postgres (Supabase)      │   │   Supabase Storage (post-images)       │
│ profiles, brand_profiles,  │   │   {userId}/{postId}.png                │
│ posts, channels,           │   └────────────────────────────────────────┘
│ scheduled_posts,           │                     ▲
│ usage_logs, subscriptions  │                     │ upload (from ContentService,
│ RLS on all tables          │                     │ post-generation)
└───────────────┬────────────┘
                 │ service-role client (RLS bypassed, trusted process)
                 ▼
┌───────────────────────────────────────────────────────────────────────┐
│                 Worker (worker/scheduler.ts, separate Node process)   │
│  every 60s: atomic claim (UPDATE...FOR UPDATE SKIP LOCKED...RETURNING)│
│  → decrypt channels.credentials → TelegramAdapter.sendPhoto/sendMessage│
│                                  → VkAdapter.wallPost                  │
│  → mark scheduled_posts published/failed                              │
└───────────────────────────────────────────────────────────────────────┘
```

The worker does **not** call TextProvider/ImageProvider — generation happens once, at creation time, inside the Next.js server (ContentService). The worker only re-publishes already-generated `posts.text_content` / `posts.image_url` to the channel APIs. Keep this boundary strict: it means the worker has zero dependency on the model-provider layer and zero AI cost risk from retries.

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|-------------------------|
| AuthService | Sign-up/sign-in, session, seeds `profiles` row on first login | Supabase Auth (`@supabase/ssr`), a Postgres trigger or a server action on first-login that inserts `profiles` with `plan='free'` |
| BrandService | CRUD on `brand_profiles`, scoped to `user_id` | Server actions calling the RLS-enforced Supabase client bound to the user's session |
| ContentService | Orchestrates generation: pre-check credits → call TextProvider/ImageProvider → atomic credit-consume RPC → persist `posts` row / upload to Storage | Server actions + `lib/providers/*` + `lib/credits.ts` |
| PlanService | Content calendar: creates `posts` + `scheduled_posts`, transitions `posts.status` draft→scheduled | Server actions, simple CRUD against RLS'd tables |
| BillingService | Tariffs, YooKassa payment creation, webhook processing, `subscriptions`/`profiles.plan`/credit-limit sync | Server action for checkout creation; Route Handler for webhook |
| ChannelService | Connect TG/VK, encrypt/decrypt `channels.credentials`, verify bot has admin rights before saving | Server actions + `lib/crypto.ts` (AES-256-GCM) |
| Worker | Poll `scheduled_posts`, atomically claim due rows, publish via channel adapters, update status | Standalone Node process, `@supabase/supabase-js` with service-role key, `node-cron`/`setInterval`, kept alive by PM2 |
| TextProvider / ImageProvider adapters | Translate a stack-neutral request into a specific vendor call, return content + actual cost in RUB | `lib/providers/text/{yandexgpt,gigachat,openrouter}.ts`, `lib/providers/image/{kandinsky,yandexart}.ts` |

## Recommended Project Structure

```
smm-fabrika/
├── app/                            # Next.js App Router
│   ├── (auth)/login/page.tsx
│   ├── (dashboard)/dashboard/page.tsx
│   ├── (dashboard)/brands/page.tsx
│   ├── (dashboard)/calendar/page.tsx
│   ├── (dashboard)/billing/page.tsx
│   └── api/
│       └── webhooks/
│           └── yookassa/route.ts   # ONLY externally-callable HTTP surface in MVP
├── actions/                        # Server Actions, one file per service
│   ├── brand.actions.ts
│   ├── content.actions.ts
│   ├── plan.actions.ts
│   ├── billing.actions.ts
│   └── channel.actions.ts
├── lib/
│   ├── supabase/
│   │   ├── server.ts                # RLS-enforced client (user session, used in actions)
│   │   ├── browser.ts                # anon-key client for client components
│   │   └── service-role.ts           # RLS-bypassing client — import ONLY from worker/ and api/webhooks/
│   ├── providers/
│   │   ├── types.ts                  # TextProvider / ImageProvider interfaces
│   │   ├── registry.ts               # env-based factory lookup
│   │   ├── text/{yandexgpt,gigachat,openrouter}.ts
│   │   └── image/{kandinsky,yandexart}.ts
│   ├── channels/
│   │   ├── types.ts                  # ChannelAdapter interface
│   │   ├── telegram.ts
│   │   └── vk.ts
│   ├── crypto.ts                     # AES-256-GCM encrypt/decrypt for channels.credentials
│   └── credits.ts                    # thin wrapper around the consume_credit RPC
├── worker/
│   └── scheduler.ts                  # separate entrypoint, imports lib/channels + lib/crypto + lib/supabase/service-role
├── supabase/
│   └── migrations/                   # SQL migrations incl. RLS policies + consume_credit() function
└── .env.example
```

### Structure Rationale

- **`lib/providers/` and `lib/channels/` are the only places that know a vendor's name.** Everything above them (`actions/`, `worker/`) talks to the interface, not to YandexGPT/Kandinsky/Telegram/VK directly. This is the single most important boundary in the whole system given the "access-to-models is the main business risk" framing in `PROJECT.md`.
- **`lib/supabase/service-role.ts` is deliberately isolated** so it's grep-able — anything importing it is a place where RLS is bypassed and needs manual review. It should only ever be imported by `worker/scheduler.ts` and `app/api/webhooks/yookassa/route.ts` (the two processes with no user session to scope by).
- **`worker/` is a sibling of `app/`, not inside it** — same repo (matches the brief's `worker/scheduler.ts` path and avoids a premature monorepo), but a distinct entrypoint (`tsx worker/scheduler.ts` / compiled to its own PM2 process) so it can be deployed, restarted, and scaled independently of the Next.js server.
- **`actions/` is split by service, not by page**, so a service's authorization/credit/logging rules live in one file regardless of which page calls it.

## Architectural Patterns

### Pattern 1: Provider abstraction (TextProvider / ImageProvider)

**What:** A stack-neutral interface plus an env-selected adapter registry, so business logic never imports a vendor SDK directly.

**When to use:** Every text/image generation call, with zero exceptions — this is a hard constraint from `PROJECT.md`, not a nice-to-have.

**Interface shape:**
```typescript
// lib/providers/types.ts
export interface TextGenerationRequest {
  brandProfile: { niche?: string; product?: string; toneOfVoice?: string; audience?: string; stopWords?: string };
  topic: string;
  variantCount?: number; // default 3
}
export interface TextGenerationResult {
  variants: string[];
  costRub: number;        // adapter computes this from vendor's token usage + a per-provider rate table
  providerName: string;
}
export interface TextProvider {
  readonly name: string;
  generatePosts(req: TextGenerationRequest): Promise<TextGenerationResult>;
}

export interface ImageGenerationRequest {
  prompt: string;
  styleHint?: string;
}
export interface ImageGenerationResult {
  imageBuffer: Buffer;
  mimeType: string;
  costRub: number;
  providerName: string;
}
export interface ImageProvider {
  readonly name: string;
  generateImage(req: ImageGenerationRequest): Promise<ImageGenerationResult>;
}
```

**Adapter registry (env-based selection):**
```typescript
// lib/providers/registry.ts
const textFactories: Record<string, () => TextProvider> = {
  yandexgpt: () => new YandexGptProvider({ apiKey: process.env.YANDEX_API_KEY!, folderId: process.env.YANDEX_FOLDER_ID! }),
  gigachat: () => new GigaChatProvider({ authKey: process.env.GIGACHAT_AUTH_KEY! }),
  openrouter: () => new OpenRouterTextProvider({ apiKey: process.env.OPENROUTER_API_KEY! }),
};
export function getTextProvider(): TextProvider {
  const key = process.env.TEXT_PROVIDER ?? 'yandexgpt';
  const factory = textFactories[key];
  if (!factory) throw new Error(`Unknown TEXT_PROVIDER: ${key}`);
  return factory(); // lazy — only the selected adapter's env vars need to be set
}
```
Same shape for `getImageProvider()` / `imageFactories`. Lazy instantiation matters: an unused adapter's missing env var (e.g. `GIGACHAT_AUTH_KEY` when `TEXT_PROVIDER=yandexgpt`) must not crash app boot.

**Where cost/usage logging hooks in — NOT inside the adapter.** The adapter's only job is "do the vendor call, tell me what it cost." The write to `usage_logs` and the credit decrement happen one layer up, in `ContentService`, after the provider call returns successfully, via a single atomic RPC (see Pattern 3). This keeps adapters swappable without touching the ledger logic, and keeps the ledger logic vendor-agnostic.

**Trade-offs:** Per-provider cost calculation (token count → RUB) has to be hand-maintained per adapter since none of these vendors return a ready-made RUB cost — accept this as ongoing maintenance, not a one-time cost.

### Pattern 2: Worker claiming due rows (no double-publish)

**What:** A single atomic SQL statement claims a batch of due rows so two overlapping worker ticks (slow previous run + new cron tick, or a crash-restart) can never publish the same post twice.

**When to use:** Every worker poll cycle, even with a single worker instance — protects against the *same* instance overlapping with itself, not just multiple instances.

```sql
-- one statement: select + lock + mark 'processing' + return, atomically
with claimed as (
  select id
  from scheduled_posts
  where status = 'pending' and publish_at <= now()
  order by publish_at
  limit 20
  for update skip locked
)
update scheduled_posts sp
set status = 'processing', claimed_at = now()
from claimed
where sp.id = claimed.id
returning sp.*;
```
The worker then publishes each returned row and does a follow-up `UPDATE ... SET status = 'published'` or `'failed', error = ...`. Recommend adding a `processing` status (not in the brief's `pending|due|published|failed` list) plus a `claimed_at` column, with a small reaper query (`processing` for >5 min → back to `pending`) to recover from a worker crash mid-batch. `SELECT...FOR UPDATE SKIP LOCKED` is the production-proven primitive behind libraries like pg-boss and river — safe to hand-roll for this table size (MVP: dozens to low-thousands of due rows per minute, well within a single unindexed-lock scan).

**Trade-off:** For a true single-instance worker this is technically over-engineering the day-one problem (there's no second instance to race with) — but it's cheap to build correctly now, and it's the exact mechanism needed the day the worker is scaled to 2+ instances (e.g. PM2 cluster mode) for throughput. Building the naive `SELECT` then separate `UPDATE` instead is the anti-pattern to avoid (see Anti-Patterns).

**DB access sharing between worker and app:** the worker uses its own `@supabase/supabase-js` client instantiated with `SUPABASE_SERVICE_ROLE_KEY` (never `NEXT_PUBLIC_*`), because it runs with no user session — nobody is "logged in" when a cron tick fires, and it must touch every user's due rows. RLS is intentionally bypassed for this process; correctness instead comes from the query itself only ever selecting rows the worker is meant to touch (`status='pending' AND publish_at<=now()`), not from row-level policy. Both the Next.js app and the worker read the same `SUPABASE_SERVICE_ROLE_KEY` / `ENCRYPTION_KEY` values from their respective `.env` files — these must be identical between the two processes or the worker cannot decrypt what the app encrypted.

### Pattern 3: Credit metering as one atomic operation

**What:** A soft, fast pre-check (UX only) before the paid provider call, followed by a single atomic Postgres function (RPC) that decrements credits and writes `usage_logs` in one transaction after the provider call succeeds.

**When to use:** Every text/image generation.

```sql
create or replace function consume_credit(
  p_user_id uuid, p_kind text, p_provider text, p_cost_rub numeric
) returns boolean
language plpgsql security definer as $$
declare v_updated int;
begin
  if p_kind = 'text' then
    update profiles set credits_text = credits_text - 1 where id = p_user_id and credits_text > 0;
  else
    update profiles set credits_image = credits_image - 1 where id = p_user_id and credits_image > 0;
  end if;
  get diagnostics v_updated = row_count;
  if v_updated = 0 then return false; end if;

  insert into usage_logs (user_id, kind, provider, cost_rub) values (p_user_id, p_kind, p_provider, p_cost_rub);
  return true;
end;
$$;
```
Flow in `ContentService`:
1. Soft pre-check (`SELECT credits_text FROM profiles WHERE id = ...`) — pure UX, avoids paying the vendor for a request that's obviously going to be blocked. Not the enforcement mechanism.
2. Call `TextProvider.generatePosts()` — real vendor cost is incurred here regardless of what happens next.
3. On success, call `consume_credit()` via `supabase.rpc(...)`. This is the actual enforcement + ledger write, atomic by construction (single PL/pgSQL function = single transaction), so there's no window between "check credits" and "decrement credits" for two concurrent requests to both pass.
4. If the RPC returns `false` (lost a race against another concurrent generation), still show the generated content to the user for this MVP's low-concurrency-per-user reality, and log the cost — losing a credit-count edge case once in a while is cheaper than blocking a legitimate generation the user already paid vendor-cost for. Revisit only if usage data shows this race actually happens.

**Trade-off:** This accepts that a vendor call can occasionally happen without a credit being available (rare race, single-user low concurrency). The alternative — reserving a credit *before* calling the provider and refunding on failure — is more correct but adds a second write and a compensating-transaction path for zero real benefit at MVP scale.

### Pattern 4: Webhook boundary — Route Handler, not Server Action

**What:** Server Actions are only callable from the app's own React tree; a webhook is called by YooKassa's servers, which cannot invoke a Server Action. Any externally-addressable HTTP surface must be a Route Handler.

**When to use:** `app/api/webhooks/yookassa/route.ts` — the only externally-callable endpoint this MVP needs (no inbound Telegram/VK webhooks required, since the product only publishes outbound via `sendMessage`/`sendPhoto`/`wall.post`; "автоответы на комментарии" that would need inbound webhooks is explicitly v2/out of scope).

```typescript
// app/api/webhooks/yookassa/route.ts
export async function POST(req: Request) {
  const body = await req.text();
  if (!isTrustedYooKassaSource(req)) return new Response('forbidden', { status: 403 });

  const event = JSON.parse(body);
  // Do NOT trust the payload for money-moving decisions — re-fetch the payment
  // from YooKassa's API by event.object.id and act on that verified response.
  const verifiedPayment = await yooKassaClient.getPayment(event.object.id);

  const already = await billingService.isPaymentProcessed(verifiedPayment.id); // idempotency
  if (already) return new Response('ok', { status: 200 });

  await billingService.applyPayment(verifiedPayment); // updates subscriptions + profiles.plan + credit limits
  return new Response('ok', { status: 200 });
}
```
**Must** respond `200` once processed (any other status makes YooKassa retry for up to 24h); **should** respond non-200 on genuine internal failure so YooKassa retries. Idempotency matters because YooKassa *will* redeliver — check `subscriptions.yookassa_payment_id` before reapplying credits, don't rely on receiving the event exactly once.

**Server Action vs Route Handler split for the rest of billing/generation:** checkout creation ("Оформить подписку" button) is user-triggered from the browser → Server Action, calling the YooKassa SDK server-side and returning a `confirmation_url` to redirect to. Generation (text/image) is user-triggered → Server Action. The only Route Handler in MVP is the webhook.

### Pattern 5: Encryption boundary for `channels.credentials`

**What:** Application-level AES-256-GCM encryption/decryption in a small shared module, driven by the `ENCRYPTION_KEY` env var already declared in the brief's `.env.example` (section 9) — this is a strong signal the brief intends app-level crypto, not a DB extension.

```typescript
// lib/crypto.ts — imported by both actions/channel.actions.ts (encrypt on save) and worker/scheduler.ts (decrypt on publish)
import crypto from 'node:crypto';
const ALGO = 'aes-256-gcm';

export function encryptCredentials(obj: unknown, key: Buffer): string {
  const iv = crypto.randomBytes(12);
  const cipher = crypto.createCipheriv(ALGO, key, iv);
  const ciphertext = Buffer.concat([cipher.update(Buffer.from(JSON.stringify(obj))), cipher.final()]);
  return Buffer.concat([iv, cipher.getAuthTag(), ciphertext]).toString('base64');
}
export function decryptCredentials<T>(payload: string, key: Buffer): T {
  const raw = Buffer.from(payload, 'base64');
  const [iv, tag, ciphertext] = [raw.subarray(0, 12), raw.subarray(12, 28), raw.subarray(28)];
  const decipher = crypto.createDecipheriv(ALGO, key, iv);
  decipher.setAuthTag(tag);
  return JSON.parse(Buffer.concat([decipher.update(ciphertext), decipher.final()]).toString('utf8'));
}
```
Store the encrypted string as a single opaque field inside the `credentials` jsonb column (e.g. `{"enc": "<base64>"}`), satisfying the schema's declared `jsonb not null` type while never persisting a raw bot token or VK token. Build this module in Sprint 0/1 (it's zero-dependency and independently testable) even though it's *used* starting Sprint 5 — don't leave it until the ChannelService sprint, or there's a temptation to ship plaintext tokens "temporarily."

**Alternative considered:** Supabase Vault (built on `pgsodium`) — DB-managed encryption with key rotation and a controlled decrypt view. More robust long-term, but adds a Supabase-specific extension dependency that complicates the later 152-ФЗ self-hosted-Postgres migration path noted in `PROJECT.md`'s constraints. App-level AES-GCM keeps the encryption logic portable if Postgres hosting changes; recommend it for MVP and revisit Vault only if self-hosting Supabase (not swapping to bare RF-Postgres).

## Data Flow

### Generation flow (text or image)

```
User (calendar/post page)
  → Server Action (content.actions.ts)
      → soft credit pre-check (profiles.credits_text/credits_image)
      → getTextProvider() / getImageProvider()   [registry, env-selected]
      → provider.generatePosts() / .generateImage()   [real vendor call, real cost]
      → (image only) upload Buffer to Supabase Storage → get URL
      → supabase.rpc('consume_credit', {...})   [atomic: decrement + usage_logs insert]
      → persist posts.text_content / posts.image_url
  → UI shows variants / image, credit balance updated
```

### Scheduling → publish flow

```
User sets publish_at on calendar
  → Server Action (plan.actions.ts) inserts scheduled_posts(status='pending'), posts.status='scheduled'
  ...
Worker (every 60s, service-role client)
  → atomic claim: UPDATE...FOR UPDATE SKIP LOCKED...RETURNING (status→'processing')
  → for each claimed row:
      → decrypt channels.credentials via lib/crypto.ts
      → TelegramAdapter.sendPhoto/sendMessage OR VkAdapter.wallPost(image_url, text)
      → UPDATE scheduled_posts SET status='published' | 'failed', error=...
      → UPDATE posts.status accordingly
```

### Billing flow

```
User clicks "Оформить подписку"
  → Server Action → YooKassa SDK createPayment() → returns confirmation_url
  → browser redirects to YooKassa-hosted payment page
...
YooKassa server → POST app/api/webhooks/yookassa/route.ts
  → verify source (trusted IP and/or signature)
  → re-fetch payment from YooKassa API (don't trust payload alone)
  → idempotency check against subscriptions.yookassa_payment_id
  → BillingService.applyPayment(): upsert subscriptions, update profiles.plan + credit limits
  → 200 OK
```

### Key Data Flows

1. **Money flows one direction into the ledger:** every provider call that succeeds produces exactly one `usage_logs` row via the atomic RPC — this table is the single source of truth for unit economics, never reconstructed from provider-side billing after the fact.
2. **Credentials never leave encrypted form except inside the worker's memory at publish time** — the Next.js app writes encrypted, reads back encrypted (never decrypts to display), only `worker/scheduler.ts` decrypts, and only immediately before the outbound API call.
3. **The worker never talks to the provider layer** — generation and publishing are fully decoupled processes; a worker outage never blocks generation, a provider outage never blocks scheduled posts that are already generated.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|---------------------------|
| 0–1k users | Current design as-is: single Next.js instance, single worker instance, Supabase (or self-hosted equivalent for 152-ФЗ). `FOR UPDATE SKIP LOCKED` claim query is unnecessary in practice at this volume but costs nothing to have built correctly. |
| 1k–100k users | Index `scheduled_posts(status, publish_at)` if not already implicit; watch Supabase/Postgres connection limits (worker + Next.js server both hold pools) — move off free tier or add PgBouncer before compute becomes the bottleneck. Batch the worker's claim (`LIMIT 20`+) and consider per-channel-type parallelism (TG publishes vs VK publishes) to respect each platform's own rate limits. |
| 100k+ users | Replace the polling table with a real queue (pg-boss on the same Postgres, or Redis/BullMQ) for backpressure and retry/backoff semantics; split the worker into per-channel-type workers for independent scaling; consider read replicas for the dashboard/calendar reads. |

### Scaling Priorities

1. **First bottleneck:** Supabase free-tier connection/row limits, not code — this is also forced early by the 152-ФЗ constraint (RF data residency pushes toward self-hosted Supabase or RF-Postgres before scale would otherwise require it).
2. **Second bottleneck:** vendor rate limits (YandexGPT/GigaChat/Kandinsky and Telegram/VK APIs) under concurrent load — isolated by design inside the adapter layer, so rate-limit handling (backoff, queueing) can be added per-adapter without touching business logic.

## Anti-Patterns

### Anti-Pattern 1: Calling a vendor SDK directly from a Server Action or component

**What people do:** "Just quickly call the YandexGPT REST API inline in the server action, wire up the abstraction later."
**Why it's wrong:** Defeats the entire point of the mandated abstraction (`PROJECT.md` §5: "access to models is the main business risk"); every direct call becomes a migration point later, and cost/usage logging silently diverges from the ledger.
**Do this instead:** Always go through `getTextProvider()`/`getImageProvider()`, even for the very first adapter.

### Anti-Pattern 2: SELECT-then-UPDATE for worker claiming

**What people do:** `SELECT * FROM scheduled_posts WHERE status='pending' AND publish_at<=now()` followed by a separate `UPDATE ... SET status='processing'` per row.
**Why it's wrong:** Leaves a race window between the SELECT and the UPDATE where an overlapping worker tick (or a second instance) can select the same rows — double-publish to Telegram/VK, which is user-visible and embarrassing.
**Do this instead:** One atomic statement (`UPDATE ... FROM (SELECT ... FOR UPDATE SKIP LOCKED) ... RETURNING`), as in Pattern 2.

### Anti-Pattern 3: Trusting the webhook payload for money decisions

**What people do:** Read `event.object.status` from the YooKassa POST body and immediately grant credits.
**Why it's wrong:** A forged or replayed POST to a guessable webhook URL becomes a free-credits vector; webhook retries can also double-apply a payment if the handler isn't idempotent.
**Do this instead:** Verify source (IP/signature), re-fetch the payment from YooKassa's API by ID, and gate on an idempotency check against `subscriptions.yookassa_payment_id` before applying.

### Anti-Pattern 4: Checking then decrementing credits as two separate statements

**What people do:** `SELECT credits_text FROM profiles`, check `> 0` in application code, then a separate `UPDATE profiles SET credits_text = credits_text - 1`.
**Why it's wrong:** TOCTOU race — two concurrent generation requests can both pass the check before either decrements, letting a user go negative or get a free generation.
**Do this instead:** The guarded `UPDATE ... WHERE credits_text > 0` inside a single RPC (Pattern 3), which either decrements or affects zero rows atomically.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|----------------------|-------|
| YandexGPT / YandexART | `TextProvider`/`ImageProvider` adapter, IAM token / API key auth, RUB billing | Adapter owns token refresh; keep folder ID + key in env, never in code |
| GigaChat (Sber) | `TextProvider` adapter, OAuth + Mintsifry certificates | Certificate handling is a deploy-time concern (self-hosted RF server), isolate in adapter's auth module |
| Kandinsky / FusionBrain | `ImageProvider` adapter, API key + secret key | Async generation API in practice (poll for result) — hide polling inside the adapter, return a resolved `Buffer` to `ContentService` |
| OpenRouter (optional) | `TextProvider`/`ImageProvider` adapter, API key | Explicitly opt-in via env, not default — ToS/access-risk noted in `PROJECT.md` |
| Telegram Bot API | `ChannelAdapter`, bot token per channel, `sendMessage`/`sendPhoto` | Outbound-only for MVP — no inbound webhook needed since no comment auto-replies in scope |
| VK API | `ChannelAdapter`, community token with `wall`/`photos` scopes, `wall.post` | VK changes posting rules periodically — isolate entirely in `lib/channels/vk.ts` so breakage is a one-file fix |
| YooKassa | Server Action for checkout creation, Route Handler for webhook, re-fetch-to-verify pattern | `Idempotence-Key` header (UUIDv4) on payment creation calls; 24h webhook retry window if you don't return 200 |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|----------------|-------|
| UI ↔ ContentService/BrandService/PlanService/ChannelService | Server Actions (direct function call, no HTTP) | Internal-only, RLS-enforced Supabase client bound to user session |
| UI ↔ BillingService (checkout) | Server Action | Same as above; webhook is the only exception |
| YooKassa ↔ BillingService | Route Handler (`app/api/webhooks/yookassa`) | Only externally-addressable endpoint in MVP |
| Worker ↔ Postgres | Service-role Supabase client, no RLS | Correctness enforced by query scoping (`status='pending' AND publish_at<=now()`), not by RLS |
| ContentService ↔ Providers | `lib/providers` interfaces via registry | Never a direct vendor import outside `lib/providers/*` |
| ChannelService/Worker ↔ `channels.credentials` | `lib/crypto.ts` (shared module, same `ENCRYPTION_KEY` in both app and worker `.env`) | Key mismatch between app and worker envs = worker can't decrypt = silent publish failures; treat as a deploy checklist item |

## Suggested Build Order (aligned to the brief's 8 sprints)

1. **Sprint 0 (scaffold):** Next.js/Tailwind scaffold, three Supabase client factories (`browser.ts`, `server.ts` RLS-bound, `service-role.ts` isolated), `.env.example`. Also build `lib/crypto.ts` here — it's zero-dependency, independently testable, and needed by Sprint 5; building it late invites a plaintext-token shortcut.
2. **Sprint 1 (data + auth):** Migrations for every table in §7 with RLS from day one — this blocks every later service, since BrandService/ContentService/etc. all assume RLS is correct. Auth wiring, `profiles` row creation on signup.
3. **Sprint 2 (text generation — architectural keystone):** `lib/providers/types.ts` + registry + `yandexgpt` adapter; **also build the `consume_credit()` RPC here**, parametrized by `kind`, even though only `'text'` is exercised yet — Sprint 3 reuses it unchanged for `'image'`, avoiding rework.
4. **Sprint 3 (image generation):** `ImageProvider` interface + `kandinsky` adapter, Storage upload, `posts.image_url` wiring. Reuses Sprint 2's credit RPC and registry pattern exactly — should be fast if Sprint 2's abstraction is clean.
5. **Sprint 4 (calendar/plan):** `PlanService`, `scheduled_posts` creation. No new architectural surface — validates the schema before the worker needs to consume it.
6. **Sprint 5 (channels + worker — second keystone):** `ChannelService` using `lib/crypto.ts` from Sprint 0; `lib/channels/{telegram,vk}.ts` adapters; `worker/scheduler.ts` with the atomic claim query (Pattern 2). This is where double-publish risk and credential-leak risk both live — budget the most review time here.
7. **Sprint 6 (billing):** `BillingService`, YooKassa Server Action (checkout) + Route Handler (webhook), idempotency against `subscriptions.yookassa_payment_id`, plan/credit-limit sync.
8. **Sprint 7 (polish/batch):** Batch generation, light analytics — pure reuse of Sprints 2–6's services, no new boundaries.

**Dependency notes for the roadmap:**
- Sprint 1's RLS correctness gates everything after it — do not let it slip to "add RLS later."
- The `consume_credit()` RPC shape decided in Sprint 2 is load-bearing for Sprint 3; get its signature right before generalizing.
- `lib/crypto.ts` (Sprint 0) and the worker's claim query (Sprint 5) are the two places most likely to need deeper phase-specific research/review — flag both for extra scrutiny in the roadmap rather than treating Sprint 5 as "just wire up two REST APIs."

## Sources

- [Why FOR UPDATE SKIP LOCKED Isn't Enough](https://terrislinenbach.medium.com/why-for-update-skip-locked-isnt-enough-using-pg-advisory-xact-lock-to-build-a-correct-postgresql-d3eb9db46473) — MEDIUM (web, cross-checked against multiple independent sources on the same pattern)
- [Use SKIP LOCKED for Non-Blocking Queue Processing — SupaExplorer](https://supaexplorer.com/best-practices/supabase-postgres/lock-skip-locked/) — MEDIUM
- [YooKassa — Входящие уведомления (official docs)](https://yookassa.ru/developers/using-api/webhooks) — MEDIUM (official vendor doc, single-source but authoritative)
- [YooKassa Go SDK — webhooks](https://github.com/rvinnie/yookassa-sdk-go/blob/main/docs/examples/04-webhooks.en.md) — MEDIUM
- [Server Actions vs Route Handlers — makerkit.dev](https://makerkit.dev/blog/tutorials/server-actions-vs-route-handlers) — MEDIUM
- [Server Actions vs API Routes — pean.dev](https://www.pean.dev/blog/server-actions-vs-api-routes-in-nextjs-rules-i-use) — MEDIUM
- [Supabase Docs — service role key RLS troubleshooting](https://supabase.com/docs/guides/troubleshooting/why-is-my-service-role-key-client-getting-rls-errors-or-not-returning-data-7_1K9z) — MEDIUM (official docs)
- [Supabase RLS Best Practices — makerkit.dev](https://makerkit.dev/blog/tutorials/supabase-rls-best-practices) — MEDIUM
- [Storage tradeoffs: public bucket vs signedURL — supabase/supabase GitHub Discussion #6458](https://github.com/supabase/supabase/discussions/6458) — MEDIUM
- [Supabase Vault (official blog)](https://supabase.com/blog/supabase-vault) — MEDIUM
- [pgsodium — Supabase Docs](https://supabase.com/docs/guides/database/extensions/pgsodium) — MEDIUM

All findings above are MEDIUM confidence (web sources cross-checked against 2+ independent results per topic, several backed by official vendor documentation). No project-specific case studies exist for this exact stack combination (RF-market SMM SaaS on Next.js/Supabase) — component boundaries and build-order recommendations in this document are original synthesis against `PROJECT.md`'s stated constraints, not lifted from a single reference architecture; treat them as an opinionated starting point to validate during Sprint 0–2, not settled fact.

---
*Architecture research for: SMM content-factory SaaS (RU market)*
*Researched: 2026-07-27*
