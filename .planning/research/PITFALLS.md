# Pitfalls Research

**Domain:** RU-market SMM content-factory SaaS (AI text/image generation, scheduled multi-channel autoposting, recurring subscription billing)
**Researched:** 2026-07-27
**Confidence:** MEDIUM-HIGH (VK token behavior, Supabase RLS failure modes, and YooKassa webhook idempotency confirmed against current sources; GigaChat/YandexGPT self-employed contracting terms are MEDIUM confidence — verify directly with each provider before committing architecture)

## Critical Pitfalls

### Pitfall 1: Model-access fragility — building the product around an aggregator or non-RU provider

**What goes wrong:**
Team defaults to OpenRouter/ProxyAPI (or a direct Anthropic/OpenAI key via a foreign card) because quality is better and integration is faster, then either (a) the aggregator gets blocked/degrades RU routing, (b) the foreign card/payment rail stops working, or (c) ToS enforcement cuts access with no notice — and the whole product goes dark because `TextProvider`/`ImageProvider` was only nominally an abstraction (business logic still assumes one specific response shape, one specific error taxonomy, one specific rate-limit behavior).

**Why it happens:**
Aggregators are genuinely easier to integrate first (OpenAI-compatible schema, better docs, better output quality), so "we'll swap to YandexGPT later" becomes permanent. The abstraction layer gets built but never actually exercised with a second provider until it's needed in an emergency — at which point subtle contract mismatches (token limits, refusal formats, image return format: URL vs base64 vs async job) surface as production bugs, not design decisions.

**How to avoid:**
- Implement **two working text providers and two working image providers before Sprint 2/3 is considered done** — not one default + one stub. YandexGPT + GigaChat for text; Kandinsky/FusionBrain + YandexART for image. This forces the interface to actually be provider-agnostic (async job polling for Kandinsky vs sync for others, different content-safety rejection formats, different token/character limits).
- Normalize provider errors into a small internal enum (`RATE_LIMITED`, `CONTENT_REJECTED`, `PROVIDER_DOWN`, `AUTH_FAILED`, `TIMEOUT`) at the adapter boundary so `ContentService` never branches on provider-specific error shapes.
- Treat OpenRouter/ProxyAPI adapters as strictly optional/off-by-default (`TEXT_PROVIDER=openrouter` requires explicit opt-in), never the shipped default — matches the decision already in PROJECT.md, but the risk is scope creep during development where it's easier to test against.
- Log provider identity on every `usage_logs` row (already planned) and build a manual "kill switch" — an env var / admin toggle to force-fail over to the secondary provider — before launch, not after an outage.

**Warning signs:**
- Only one provider adapter has ever been exercised against a real API key.
- `ContentService` code contains `if (provider === 'yandexgpt')` branches outside the adapter layer.
- Image generation assumes synchronous response (breaks immediately on Kandinsky, which is async job+poll).
- No documented fallback procedure if the default provider's account gets suspended.

**Phase to address:** Sprint 2 (text) and Sprint 3 (image) — build both RU-native adapters together, not sequentially with the second deferred.

---

### Pitfall 2: 152-FZ data-residency violation via Supabase's default (foreign) hosting

**What goes wrong:**
Supabase's managed free/pro tiers provision Postgres in AWS regions outside Russia (typically EU/US). Team ships MVP on default Supabase, personal data (email, brand profile content, possibly PII in generated posts) ends up stored on servers outside RF — a 152-FZ violation the moment there are real paying users with real personal data, not a "fix later" item. Discovering this after users have signed up means a live migration under legal pressure, not a planned one.

**Why it happens:**
Supabase's DX is optimized for "just start a project," and the region picker is easy to skip past or interpret as merely a latency setting rather than a legal-compliance setting. The team correctly identifies the constraint in the project brief but treats it as a "revisit for prod" item — and "prod" arrives faster than planned once real users sign up on what was meant to be a demo deployment.

**How to avoid:**
- Decide the hosting story **before Sprint 0**, not during a later "revisit": either (a) self-hosted Supabase (Docker stack: Postgres+GoTrue+PostgREST+Storage) on an RF VPS (Timeweb Cloud/Yandex Cloud), or (b) RF-hosted managed Postgres (Yandex Managed PostgreSQL) + a separately hosted Auth/Storage solution, dropping Supabase's managed convenience.
- If using Supabase managed for early dev/demo convenience, treat it as **strictly non-production** and never store real user PII in it — enforce this with a distinct `.env` per environment and a checklist gate before onboarding the first real paying user.
- Document explicitly which fields count as personal data under 152-FZ (email, any user-identifying text in brand profiles, IP logs) — this scopes what actually needs RF residency vs. what's incidental.
- Self-hosted Supabase means you also own backups, TLS, and upgrade cadence — budget real ops time for this in the phase that migrates to it, don't treat it as a config flag flip.

**Warning signs:**
- `.env.example` points at a `*.supabase.co` URL with no documented plan to migrate before real signups.
- No decision recorded on which RF hosting option (self-hosted Supabase vs Yandex Managed PG) will be used at launch.
- Team member says "we'll deal with 152-FZ compliance later" — this is the single highest-severity legal risk in the project and has no cheap late fix (requires re-platforming + potentially notifying users / regulator exposure).

**Phase to address:** Sprint 0 (hosting decision, before any real user data is created) — the PROJECT.md correctly flags this as "⚠️ Revisit" but it should be resolved, not revisited, before Sprint 1's Auth work goes live with real accounts.

---

### Pitfall 3: Worker double-publishing or silently skipping posts (claim races, timezone/DST, no idempotency)

**What goes wrong:**
The scheduler worker polls `scheduled_posts` where `status = 'pending' AND publish_at <= now()`, then publishes and updates status. Three distinct failure modes commonly appear:
1. **Race on claim**: if the worker is ever run as more than one instance (deploy overlap, manual restart while old process is still finishing, horizontal scaling later), two processes `SELECT` the same due row before either writes back `status = 'due'/'published'` — the post gets sent to Telegram/VK twice.
2. **Crash between publish and status update**: worker calls `sendMessage`/`wall.post` successfully, then crashes or the DB write fails before `status` is set to `published` — next poll cycle picks the same row up again (still `pending`) and re-publishes.
3. **Timezone bugs**: `publish_at` stored as `timestamptz` is correct in principle, but if the calendar UI writes local wall-clock time without proper offset conversion (common bug: treating a `datetime-local` input as UTC, or hardcoding Moscow time while users span Kaliningrad UTC+2 to Kamchatka UTC+12), posts fire hours off from what the user intended — Russia's 11 time zones make this concretely likely to be hit early, not a theoretical edge case.

**Why it happens:**
The "queue = table + poll" design (correctly chosen over Redis/BullMQ for MVP simplicity per PROJECT.md) has no built-in claim exclusivity — that has to be added deliberately with `SELECT ... FOR UPDATE SKIP LOCKED` or a compare-and-swap update, and it's easy to write a naive `SELECT` then `UPDATE` that "works" in single-worker local testing but races in any concurrent scenario. Timezone bugs happen because JS `Date`/HTML `datetime-local` silently assume local browser/server timezone unless explicitly handled.

**How to avoid:**
- Claim rows atomically in one statement: `UPDATE scheduled_posts SET status='due' WHERE id IN (SELECT id FROM scheduled_posts WHERE status='pending' AND publish_at <= now() FOR UPDATE SKIP LOCKED LIMIT N) RETURNING *` — this makes claiming safe even if two worker instances run concurrently.
- Separate "claimed" from "published": `due` (claimed, about to publish) → `published`/`failed` only after the channel API call returns. If the worker crashes mid-`due`, a recovery pass (rows stuck in `due` for >2 minutes) re-attempts — but only after checking idempotency (see next point), not blindly re-sending.
- Make publish calls idempotent where the channel allows it, and where it doesn't (Telegram/VK have no idempotency key), **record the channel's message ID immediately after a successful send, before any other write**, so a retry can check "did this post_id+channel_id already get a message_id?" and skip re-sending instead of re-posting.
- Store `publish_at` as `timestamptz`, always convert client-side using the user's selected timezone (capture it explicitly on the brand profile or account — don't infer from server locale), and write an automated test that schedules a post for a non-Moscow, non-UTC offset and asserts the stored UTC instant is correct.
- Run only a single worker instance for MVP (documented constraint) but still write the claim query as if concurrent, since deploy restarts alone can cause brief overlap.

**Warning signs:**
- Worker code does `SELECT` then a separate `UPDATE ... WHERE id = $1` without a status-guard (`WHERE status='pending'`) in the `WHERE` clause — this is not atomic and is the #1 double-publish bug.
- No column/field records the channel's returned message ID.
- Calendar date/time picker has no visible timezone indicator.
- No test covers "worker restarted mid-cycle" or "two posts due at the exact same `publish_at`."

**Phase to address:** Sprint 5 (worker + channel connection) — this is the highest-risk sprint in the whole roadmap because a bug here is publicly visible (duplicate posts in a client's live channel) and erodes trust immediately.

---

### Pitfall 4: VK token/permission mismatches and Telegram bot-not-admin failures

**What goes wrong:**
Two related but distinct integration failures:
- **VK**: `wall.post` on a community wall with `from_group=1` requires a **user access token** with `wall`/`photos`/`groups` scopes belonging to a community admin/editor — a bare **group/community token** (the credential type teams instinctively reach for, since it looks like the "service account" equivalent) is rejected for posting in current VK API behavior. Teams that provision a group token first (natural choice, looks parallel to Telegram bot token) hit a wall in testing and have to redo the whole channel-connection flow with OAuth user-token capture instead.
- **Telegram**: bot posts fail with `Forbidden: bot is not a member of the channel chat` or `Forbidden: bot was blocked` if the user forgets to actually add the bot as **administrator** (not just member) of the channel, or `Bad Request: chat not found` if `chat_id`/`@username` is mistyped or the channel is private without a public username (requires the numeric `-100...` chat ID instead).
- VK, separately, has a history of tightening `wall.post`/app-type rules (standalone vs. web app distinctions affecting which scopes/flows are permitted) — an integration that works today can be broken by a VK policy change with no advance notice to third-party integrators.

**Why it happens:**
Both platforms' auth models are non-obvious from the outside: Telegram's "bot must be *admin*, not just member" requirement isn't enforced until the actual `sendMessage` call fails; VK's user-token-for-wall.post requirement is easy to miss because VK's own docs and various tutorials are inconsistent/outdated about group vs. user tokens, and a group token *does* work for other VK API methods, so teams learn the hard way that posting specifically needs the stronger credential.

**How to avoid:**
- Build the channel-connect flow to **verify permissions at connect time, not at first scheduled publish**: for Telegram, call `getChatMember(chat_id, bot_id)` right after the user submits the bot token + channel, and reject with a clear error ("Добавьте бота @yourbot администратором канала") if status isn't `administrator`. For VK, run the OAuth flow that requests a **user token** with `wall,photos,groups,offline` scope (not a group token), then do a test `wall.post` with a throwaway/preview call or at minimum validate `groups.getById` with the resulting token to confirm the user has admin/editor rights on the target community.
- Store which credential type is present (`user_token` vs `group_token`) and hard-fail early/clearly if a group token somehow gets stored — don't let it reach the worker where the failure is silent/deferred.
- Isolate VK-specific logic behind the `ChannelService`/adapter boundary (already planned in PROJECT.md architecture) specifically so a VK policy change is a one-file fix, not a scattered one.
- Handle Telegram's private-channel case (`chat_id` as `-100...` numeric ID, not username) as a first-class input option in the connect UI, not an afterthought.
- Surface publish failures (`failed` status + `error` text on `scheduled_posts`) directly in the calendar UI with actionable text, not a generic "failed" badge — users need to know *why* (bot not admin vs. token expired vs. rate limited) to self-serve the fix.

**Warning signs:**
- Channel-connect form only asks for a VK "community token" with no OAuth user-login step.
- No verification call happens between "user submits token" and "worker tries to publish weeks later."
- `scheduled_posts.error` is populated with raw API error JSON instead of a user-facing message.

**Phase to address:** Sprint 5 (channel connection + autoposting) — verification-at-connect-time should be part of the Definition of Done for this sprint, not deferred to "polish."

---

### Pitfall 5: Credit-metering races allow overspend; generation cost drift makes a tier unprofitable

**What goes wrong:**
Two related economic failure modes:
- **Race condition overspend**: if credit deduction is "check balance → call provider → decrement balance" as separate steps (or even as a single non-atomic read-then-write), concurrent requests (double-click, multiple browser tabs, retried request after a slow response) can both pass the balance check before either decrements — user generates more content than their credits allow. At scale this is a direct margin leak, not just a UX bug.
- **Cost drift**: the tariff's credit allotments (`credits_text`/`credits_image` per plan) are set once against current provider pricing, but RU-native providers (YandexGPT, Kandinsky/FusionBrain) can and do change token/generation pricing, and actual per-generation cost varies with prompt/output length (a "text credit" is not a fixed cost if users write longer topics or the model returns longer completions). Without reconciling `usage_logs.cost_rub` against subscription revenue regularly, a tier can quietly become unprofitable (e.g., Pro tier's 500 text + 300 image generations costing more in provider fees than the ₽2,490 subscription covers) and nobody notices until a margin review months later.

**Why it happens:**
Credit deduction is usually built as an afterthought bolted onto the generation endpoint ("generate, then decrement") rather than designed as a guarded transaction from day one. Cost-per-generation is treated as a fixed abstraction ("1 generation = 1 credit") when the underlying provider bills per-token/per-image with real variance, and nobody wires up a recurring cost-vs-revenue check because it's not a user-facing feature.

**How to avoid:**
- Implement credit deduction as a single atomic SQL operation: `UPDATE profiles SET credits_text = credits_text - 1 WHERE id = $1 AND credits_text > 0 RETURNING credits_text` — if this returns zero rows, the user is out of credits; reject *before* calling the provider. This closes the race at the database level regardless of application concurrency.
- Order operations as **reserve credit → call provider → on provider failure, refund the credit** (not "call provider → then decrement"), so a failed/timed-out generation never silently drains a user's balance, and a successful one can never be double-counted.
- Log `cost_rub` per generation in `usage_logs` from Sprint 2 onward (already planned) — but also build a small recurring job/report (even manual at MVP: a SQL query or admin page) that sums `cost_rub` by plan and compares to the plan's subscription price, so cost drift is visible before it's a crisis, not discovered in a postmortem.
- Price credits with margin headroom from provider pricing, not at cost — providers changing prices should erode margin, not flip it negative outright.
- Treat "1 credit = fixed cost" as an MVP simplification explicitly, and revisit if actual usage_logs data shows high variance between cheap and expensive generations within the same credit type (e.g., cap max output tokens per generation so cost variance stays bounded).

**Warning signs:**
- Credit check and credit decrement are two separate DB calls with application-level logic in between.
- No refund path exists for a provider call that fails after a credit was reserved.
- `usage_logs.cost_rub` is populated but nothing ever reads/aggregates it.
- Tariff limits were set once during initial planning and never revisited against real provider invoices.

**Phase to address:** Sprint 2 (text credits — get the atomic pattern right here since it's the first credit-consuming feature; Sprint 3 image credits then reuse the same pattern) and Sprint 6 (billing) for the cost-vs-revenue reconciliation reporting.

---

### Pitfall 6: RLS misconfiguration leaks cross-tenant data; unencrypted channel/payment secrets

**What goes wrong:**
Two related but distinct security failures common to Supabase multi-tenant apps:
- **RLS gaps**: a newly created table has RLS *disabled by default* in Postgres/Supabase — if a migration creates a table and the RLS-enable + policy step is forgotten (easy to miss when adding a table mid-sprint, e.g., a later `notifications` or `templates` table not in the original schema), every row is readable/writable via the API with just the anon key, meaning any authenticated (or even anonymous, depending on policy) user can read other tenants' brand profiles, posts, or channel credentials. A second common variant: RLS is enabled but a policy is too permissive (`USING (true)`) or uses a subtly wrong comparison (e.g., comparing `user_id` to `auth.uid()` without the `(select auth.uid())` wrapper, which under RLS can behave differently under certain query plans) — this is a real, documented class of RLS bugs, not a hypothetical.
- **Secrets at rest**: `channels.credentials` (Telegram bot tokens, VK user tokens) and YooKassa shop secret/webhook signing material are stored in plaintext JSONB if the encryption step (explicitly required in PROJECT.md) is skipped or deferred "for now" during Sprint 5 development — a single DB dump, backup leak, or `service_role`-key exposure then hands out every connected user's channel access and payment integration keys in one shot. Separately, the Supabase `service_role` key (which *bypasses RLS entirely*) is easy to accidentally leak into client-bundled code if an env var is prefixed `NEXT_PUBLIC_` or is referenced from a client component instead of a server-only module.

**Why it happens:**
RLS is per-table and off by default — it's a checklist item, not something the framework forces, so it's easy for a table added in a later sprint to slip through without policies while the original schema (correctly RLS'd in Sprint 1) looks safe. Encryption is "extra work now for a benefit that isn't visible in the demo," so it's a classic candidate for being deferred and then forgotten once the feature "works." The `service_role` key is necessary for the worker (which must read across all users' `scheduled_posts`, bypassing RLS by design) — this legitimate need creates exactly the pattern (a service-role client) that's dangerous if accidentally reused in a user-facing code path.

**How to avoid:**
- Add RLS-enablement + policy creation to the **same migration** that creates any new table, as a non-negotiable house rule — never a follow-up migration "later." Write one integration test per table that asserts: user A cannot read/write user B's rows via the anon/authenticated client.
- Use `(select auth.uid())` (not bare `auth.uid()`) in RLS policy `USING`/`WITH CHECK` clauses per current Supabase guidance, and prefer restrictive default-deny policies over `USING (true)` anywhere.
- Keep exactly one, clearly named server-only module (e.g., `lib/supabaseAdmin.ts`) that instantiates the `service_role` client, imported only from the worker process and specific trusted server actions (never from anything reachable by a client component) — grep the codebase for `service_role`/`SUPABASE_SERVICE_ROLE_KEY` usage as part of code review.
- Encrypt `channels.credentials` (and any YooKassa secrets stored beyond env vars, e.g., saved payment-method IDs) using a server-side symmetric key (`ENCRYPTION_KEY`, already in `.env` plan) via `pgcrypto` or application-layer AES-GCM **before** the first real token is stored — not retrofitted after Sprint 5 ships. Never log decrypted tokens.
- Rotate `service_role` and `ENCRYPTION_KEY` immediately if any exposure is suspected (accidental commit, log leak), and keep both out of any client-reachable bundle — verify with a build-time grep for the key value in `.next/` output.

**Warning signs:**
- A table exists with no corresponding RLS policy in the migrations directory.
- `channels.credentials` or payment fields are readable as plaintext in a `psql`/table-editor view.
- `SUPABASE_SERVICE_ROLE_KEY` (or any key) is referenced in a file under `app/` that renders client-side, or is prefixed with `NEXT_PUBLIC_`.
- No automated test exists for cross-tenant data isolation.

**Phase to address:** Sprint 1 (RLS on all tables — make cross-tenant isolation tests part of DoD) and Sprint 5 (encryption of `channels.credentials`, must ship encrypted from the first token stored, not retrofitted).

---

### Pitfall 7: YooKassa recurring-payment and webhook pitfalls (idempotency, saved-method reuse, self-employed receipts)

**What goes wrong:**
Several distinct failure modes cluster around billing:
- **Webhook idempotency**: YooKassa can and does redeliver the same webhook event (e.g., `payment.succeeded` sent more than once, or delivered out of order relative to `payment.waiting_for_capture`), and network blips between "webhook received" and "local `subscriptions` row updated" can leave state inconsistent. A handler that isn't idempotent (doesn't check "have I already processed this `payment_id`/event") can double-grant credits or double-extend a subscription period on a redelivered webhook.
- **Saved-method reuse for recurrent charges**: enabling recurring/autopayment on a saved card requires explicit approval from YooKassa support (documented onboarding step, ~3 business days lead time) — a team that discovers this mid-Sprint-6 loses days waiting on a manual approval they didn't know was needed, and testing recurring charges against a still-unapproved account produces confusing failures that look like integration bugs but are actually an account-status gate.
- **Self-employed (НПД) receipt requirements**: as a self-employed payee, receipt generation/transmission to the tax authority happens through the separate "Мой налог" app/flow, not automatically inside every YooKassa integration path — some integration methods handle this transparently, others don't, and at least one documented case shows YooKassa having changed/discontinued automatic receipt forwarding for self-employed sellers under certain configurations. Shipping billing without confirming which integration path actually produces a compliant НПД receipt per transaction is a tax-compliance gap, not just a UX nicety.
- **Un-fiscalized failure states**: a payment that succeeds on YooKassa's side but fails to update the local `subscriptions`/`profiles.plan` (due to a webhook processing bug) leaves a customer who paid but didn't get access — a support/trust problem that compounds if it happens silently at scale.

**Why it happens:**
Payment webhook handling is usually built against the "happy path" during development (one webhook, one clean update) and never load-tested against duplicate/out-of-order delivery, which YooKassa's own model explicitly allows for. The self-employed NPD receipt requirement is a business/legal detail easy to lose track of while focused on the technical integration, and it isn't caught by any type-checker or test — it surfaces only when a real transaction happens and a customer (or the tax office) notices no receipt arrived.

**How to avoid:**
- Make the webhook handler idempotent by construction: before applying any state change, check whether `yookassa_payment_id` (or the webhook's event ID) has already been processed (a small `processed_webhook_events` table or a unique constraint + `ON CONFLICT DO NOTHING` on the payment update) — apply updates only once regardless of redelivery count.
- Treat webhook processing as the source of truth for subscription state, but also implement a reconciliation job (poll YooKassa's payment status API periodically for any `subscriptions` row that hasn't received a confirming webhook within N minutes) so a lost webhook doesn't permanently strand a paying customer.
- Contact YooKassa support to enable recurring/saved-method charges **at the start of Sprint 6**, not when the feature is otherwise code-complete — budget the ~3 business day approval lag into the sprint timeline explicitly.
- Confirm, in writing, which YooKassa integration path (widget/API + receipt settings) actually generates and transmits the НПД receipt automatically for a self-employed shop account, and test it against a real (even minimal) transaction before launch — do not assume "receipts just work" from documentation alone, since this has reportedly changed behavior over time.
- Log every webhook payload received (even if not immediately actionable) for audit/debugging — payment disputes are easier to resolve with a full event log than with only the final derived state.
- Handle `waiting_for_capture` state explicitly if using two-step (auth + capture) payments, and don't treat any non-`succeeded` webhook as terminal/ignorable.

**Warning signs:**
- Webhook handler updates `subscriptions`/`profiles` without first checking whether that payment/event was already processed.
- No plan or ticket exists for requesting recurring-payment approval from YooKassa support before Sprint 6 development starts.
- No one has verified, against a real self-employed YooKassa account, that a customer receipt is actually generated and sent for a test transaction.
- `subscriptions.status` can only be set by the webhook path, with no reconciliation fallback if a webhook is ever missed.

**Phase to address:** Sprint 6 (billing) — request YooKassa recurring-payment approval and confirm the НПД receipt flow in the *first days* of the sprint (external dependency with lead time), build idempotent webhook handling as the core design from the start rather than a later hardening pass.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|-----------------|------------------|
| Ship on managed Supabase (foreign region) for local dev/demo | Zero infra setup time | 152-FZ violation if real user PII ever lands there | Only for local/dev environments that never hold real user data; never for the environment onboarding paying users |
| One `TextProvider` implementation "for now," second one stubbed | Faster to a working demo | Abstraction untested, emergency provider swap becomes a rewrite, not a config change | Never past Sprint 2 — build both RU-native adapters together |
| Single worker instance, naive `SELECT`-then-`UPDATE` claim | Simpler code, works fine in solo testing | Silent double-publish the moment a redeploy overlaps or worker is ever scaled | Acceptable only if the atomic claim query (`FOR UPDATE SKIP LOCKED`) is used regardless — the "shortcut" of skipping atomicity is never acceptable, even for a single instance |
| Fixed "1 credit = 1 generation" without cost variance tracking | Simple billing model | Cost drift invisible until a tier is unprofitable | Acceptable for MVP if `usage_logs.cost_rub` is tracked from day one and reviewed monthly — never acceptable to skip logging |
| Storing `channels.credentials` unencrypted "to move faster" | Saves a day of crypto plumbing | Full credential leak on any DB exposure; violates explicit project constraint | Never acceptable — this is an explicit MVP requirement, not a v1 nicety |
| Manual/no reconciliation between YooKassa payment state and local `subscriptions` | Less code in Sprint 6 | Silent "paid but no access" support incidents | Acceptable to start manual (admin checks a dashboard) but must exist in some form before real paying users |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|-----------------|-------------------|
| VK API (`wall.post`) | Storing a group/community access token, expecting it to work for posting | Run OAuth as the community admin user, request `wall,photos,groups,offline` scope, store the **user token**; validate admin rights on connect |
| Telegram Bot API | Bot added as regular member, or `chat_id` given as a private channel's `@username` (doesn't resolve) | Require admin status (verify via `getChatMember`), support numeric `-100...` chat IDs for private channels, verify at connect time |
| YandexGPT / GigaChat | Assuming personal/freemium API access scales to a commercial multi-tenant SaaS without a business contract | Confirm the exact contracting requirements (legal entity vs. self-employed) for commercial resale with each provider before launch — do not assume freemium terms cover reselling generations to paying customers |
| Kandinsky/FusionBrain (image) | Treating the API as synchronous like a typical text completion call | Implement async job submission + polling correctly in the `ImageProvider` adapter; don't block a request thread waiting on a long-running image job |
| YooKassa webhooks | Handling `payment.succeeded` once, ignoring redelivery/out-of-order risk | Idempotent processing keyed on payment/event ID; reconciliation poll as a fallback |
| Supabase Storage (images) | Public bucket by default, or signed URLs never expiring | Scope bucket access per-user via storage RLS policies mirroring table RLS; use time-limited signed URLs if content shouldn't be indefinitely public |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|-----------------|
| Worker polls `scheduled_posts` with an unindexed scan on `publish_at`/`status` | Poll query gets slower as row count grows; posts start firing late | Composite index on `(status, publish_at)` from Sprint 5, not added reactively | Noticeable once `scheduled_posts` exceeds tens of thousands of rows (plausible within a year at Agency-tier volume) |
| Every worker cycle re-checks every `channels` row for credential validity via a live API call | Slows down publish loop, risks rate-limiting the worker's own calls to Telegram/VK | Validate credentials at connect time and on failure, not on every publish cycle | Breaks first at moderate channel counts (dozens of active channels polled every minute) |
| Synchronous image generation blocking a Next.js server action/API route until the provider job finishes | Request timeouts on slow generations, poor UX, potential platform (hosting) request-duration limits hit | Return immediately with a pending state, poll/webhook-update the UI, don't hold an HTTP request open across a multi-second-to-minute image job | Breaks as soon as Kandinsky-style async generation takes longer than the platform's request timeout — likely from day one, not a scale issue |
| `usage_logs` unbounded growth with no archival/rollup strategy | Slower cost-reconciliation queries, larger backups | Partition or periodically summarize `usage_logs` into monthly aggregates once volume grows | Becomes noticeable after months of steady multi-tenant usage, not at MVP launch |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| `service_role` Supabase key used or reachable from client-side code | Full database read/write bypassing all RLS for any user who extracts the key | Single server-only module, grep build output for the key value, code review checklist item |
| Channel tokens (Telegram bot token, VK user token) stored in plaintext JSONB | Full hijack of a user's Telegram channel / VK community if DB is ever exposed | Encrypt at write time with `ENCRYPTION_KEY`; never log decrypted values |
| YooKassa secret key / webhook signature not verified on incoming webhook requests | Forged webhook calls could fake `payment.succeeded` and grant free access | Verify YooKassa webhook authenticity (IP allowlist and/or signature check per YooKassa's documented method) before trusting any webhook payload |
| RLS policy added but never tested against a second tenant account | Cross-tenant data leak shipped silently | Automated integration test per table: user A cannot see user B's rows |
| Credit balance mutated via non-atomic read-modify-write | Overspend past paid limits, direct margin loss | Atomic `UPDATE ... WHERE credits > 0 RETURNING` pattern |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-------------------|
| Calendar shows/accepts publish time with no explicit timezone context | User in a non-Moscow timezone schedules a post for the wrong actual local time | Show timezone explicitly in the scheduling UI, default to the user's captured timezone, never assume server/browser locale silently |
| Generic "failed" status on a scheduled post with no reason shown | User doesn't know if it's a token problem, rate limit, or content rejection — support burden | Surface the normalized error category (bot not admin, token expired, content rejected, rate limited) directly in the calendar/post detail view |
| No confirmation/verification step when connecting a channel | User discovers the connection is broken only when a scheduled post silently fails days later | Validate permissions immediately on connect (see Pitfall 4) and show a clear "connected & verified" state |
| Credits silently hit zero mid-generation-flow with no warning before the user starts | User completes a multi-step content brief only to be blocked at the last step | Check and display remaining credits before starting a generation flow, not only at the point of consumption |

## "Looks Done But Isn't" Checklist

- [ ] **RLS on tables**: Enabled on the original schema but verify every table added *after* Sprint 1 (any new feature table) also has RLS + policies — check migrations, don't assume.
- [ ] **Channel connection**: "Connect Telegram/VK" flow accepts a token and shows success, but verify it actually confirms bot-admin status / user-token wall access before declaring the channel usable.
- [ ] **Autoposting**: A single successful test post in a demo channel is not proof the system is safe — verify the atomic claim query, verify a stuck-`due`-row recovery path exists, verify duplicate publish is actually impossible under a simulated worker restart.
- [ ] **Credit metering**: Balance decrements correctly in manual single-request testing, but verify concurrent/rapid-fire requests can't push a balance negative (test with parallel requests, not just sequential).
- [ ] **Billing webhook**: Payment flow works in the happy-path test, but verify a manually-redelivered/duplicated webhook event doesn't double-grant credits or double-extend a subscription.
- [ ] **Encryption**: `channels.credentials` "supports encryption" in code, but verify by querying the raw table directly (`psql`/Supabase table editor) that stored values are actually ciphertext, not plaintext that merely passes through an unused encrypt function.
- [ ] **152-FZ hosting**: "We'll self-host later" is not done — verify the actual production database is running on RF infrastructure before the first real user signs up, not before demo day.
- [ ] **Provider abstraction**: `TextProvider`/`ImageProvider` interfaces exist, but verify by actually running a second provider end-to-end (not just compiling against the interface) that no business logic silently assumes the first provider's response shape.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|-----------------|
| Double-published post discovered in production | LOW | Delete/edit the duplicate via the platform API where possible (Telegram allows message deletion by the bot), notify affected user, then fix the atomic-claim query before next cycle |
| 152-FZ hosting violation discovered after real users onboarded | HIGH | Halt new signups, plan a data migration to RF-hosted infrastructure, assess legal exposure, migrate with minimal downtime, notify affected users if required |
| Cross-tenant RLS leak found in production | HIGH | Immediately patch the missing/broken policy, audit access logs for actual unauthorized reads if available, assess breach-notification obligations, add the missing regression test |
| Credit overspend from a race condition | MEDIUM | Identify affected accounts via `usage_logs` vs. plan limits, true up balances (may go negative until next billing cycle or absorb the cost), fix the atomic decrement pattern, backfill a test |
| Duplicate credit grant from a redelivered YooKassa webhook | MEDIUM | Reconcile `subscriptions`/credit balance against actual YooKassa payment records, correct the balance, add idempotency guard, consider refunding lost trust with a goodwill credit if user-visible |
| Provider (e.g., aggregator) access cut off with no warning | MEDIUM | Flip the `TEXT_PROVIDER`/`IMAGE_PROVIDER` env to the secondary RU-native adapter (why this must already work, not be theoretical), communicate any temporary quality change to affected users if needed |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|--------------------|----------------|
| Model-access fragility (single working provider) | Sprint 2 (text), Sprint 3 (image) | Both RU-native adapters demonstrably working end-to-end, not just the default one; error normalization tested against both |
| 152-FZ data residency | Sprint 0 | Production hosting decision (self-hosted Supabase or RF-managed Postgres) recorded and implemented before Sprint 1's real Auth flow goes live |
| Worker double-publish / missed posts / timezone bugs | Sprint 5 | Atomic claim query in code review; simulated worker-restart test; scheduling test across non-Moscow timezone asserts correct UTC storage |
| VK token/Telegram admin mismatches | Sprint 5 | Connect-time permission verification is part of Definition of Done, not deferred; test with a group-token-only VK attempt to confirm it's rejected at connect, not at publish |
| Credit-metering races / cost drift | Sprint 2 (atomic pattern established), Sprint 6 (cost-vs-revenue reconciliation) | Parallel-request test proves balance can't go negative; monthly `usage_logs` cost-vs-plan-price check exists (even manual) |
| RLS misconfiguration / unencrypted secrets | Sprint 1 (RLS), Sprint 5 (encryption) | Per-table cross-tenant isolation test in CI; raw DB inspection confirms `channels.credentials` values are ciphertext |
| YooKassa recurring/webhook pitfalls | Sprint 6 | Recurring-payment approval requested on day 1 of the sprint (lead time); webhook handler idempotency proven via manually redelivering a test event; self-employed receipt flow confirmed against a real test transaction |

## Sources

- [ЮKassa: Автоплатежи по выставленному счету](https://yookassa.ru/developers/payment-acceptance/scenario-extensions/invoices/recurring-payments) — recurring payment approval process
- [Вебхуки оплаты ЮKassa, IP-check, event log, idempotency и аварийный capture (Habr)](https://habr.com/ru/articles/1044796/) — webhook idempotency/edge cases
- [ЮKassa для самозанятых: как подключить, тарифы, отзывы в 2026 году (vc.ru)](https://vc.ru/services/2652074-ukassa-dlya-samozanyatyh-podklyucheniye-tarify-otzyvy) — self-employed receipt handling via "Мой налог"
- [yookassa отменила автоотправку чеков для самозанятых в налоговую (vc.ru)](https://vc.ru/id671420/2687901-yukassa-otmenila-avtootpravku-chekov-dlya-samozanyatyh) — documented case of changed self-employed receipt behavior; verify current state before launch
- [Метод wall.post недоступен с токеном сообщества (Habr Q&A)](https://qna.habr.com/user/denq04) — VK group-token vs user-token posting requirement
- [VK API wall.post community/user token discussion aggregate search, 2025-2026] — confirms `wall.post` requires user token, not community token, in current VK API behavior
- [Supabase RLS: Common Mistakes, the (select auth.uid()) Trap & CVE-2025-48757 Breakdown](https://vibeappscanner.com/supabase-row-level-security) — RLS default-off behavior, permissive-policy mistakes, auth.uid() wrapping pattern
- [Is the Supabase service role key public? (PTKD Journal)](https://ptkd.com/journal/is-supabase-service-role-key-public) — service_role leak patterns via NEXT_PUBLIC_/client bundling
- [Supabase Security (2026): RLS, service_role & CVE-2025-48757 Patterns](https://vibeappscanner.com/supabase-security) — service_role rotation and exposure guidance
- [Тарифы GigaChat API для физлиц](https://developers.sber.ru/docs/ru/gigachat/tariffs/individual-tariffs) — individual/freemium vs. legal-entity tariff distinction
- [Тарифы GigaChat API для юрлиц](https://developers.sber.ru/docs/ru/gigachat/tariffs/legal-tariffs) — legal entity/ИП commercial contracting terms
- [YandexGPT для бизнеса в 2026: API, тарифы, примеры](https://geoscout.pro/ru/blog/yandexgpt-dlya-biznesa) — 152-FZ compliance claim, token-based pricing model
- Project source documents: `.planning/PROJECT.md`, `PROJECT.md` (sections 5, 7, 9, 11, 12) — architecture, schema, sprint plan, and risk section referenced throughout

---
*Pitfalls research for: RU SMM content-factory SaaS (AI generation + scheduled autoposting + subscription billing)*
*Researched: 2026-07-27*
