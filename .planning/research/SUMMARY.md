# Project Research Summary

**Project:** SMM Контент-Фабрика (AI)
**Domain:** RU-market SMM content-factory SaaS — Next.js/Supabase brand-brief-driven AI text+image generation, content calendar, scheduled multi-channel auto-posting (Telegram+VK), recurring subscription billing
**Researched:** 2026-07-27
**Confidence:** MEDIUM

## Executive Summary

This is a Next.js (App Router) + Supabase + standalone Node-worker SaaS whose entire architecture pivots on one fact: Anthropic/OpenAI do not officially serve Russia. Every credible source — stack, architecture, features, and pitfalls research alike — converges on the same conclusion: the TextProvider/ImageProvider abstraction is not a nice-to-have interface, it is the load-bearing wall of the business. No official Node SDKs exist for YandexGPT, YandexART, Kandinsky/FusionBrain, or YooKassa — all require hand-rolled REST adapters (only GigaChat ships an official TS SDK), so budget real adapter-development time in the sprints that touch them, not just wire up an SDK time. RU-native providers must work end-to-end, in pairs, before any sprint that claims a provider layer is done — a single-provider shortcut silently produces an untested abstraction that becomes an emergency rewrite the day that provider is cut off.

The recommended approach follows the briefs own 8-sprint structure (0-7) almost unchanged, but research pulls two things forward that the brief leaves implicit: lib/crypto.ts (AES-256-GCM for channels.credentials) should be built in Sprint 0, not Sprint 5, because it is zero-dependency and cheap to build correctly early, and building it late invites a ship plaintext tokens temporarily shortcut; and the 152-FZ hosting decision (self-hosted Supabase on an RF VPS, or RF-managed Postgres) must be made and recorded in Sprint 0, not revisited for prod - Supabase Cloud free tier is explicitly fine for dev/demo data only, never for a real users PII, and the briefs own Revisit framing is the single highest-risk phrase in the project because prod always arrives sooner than planned.

The three highest-risk implementation surfaces, all converged on by architecture and pitfalls research, are: (1) the scheduled-posting worker, where a naive SELECT-then-UPDATE claim query causes silent double-publishing the moment a redeploy overlaps - the atomic FOR UPDATE SKIP LOCKED claim pattern must be used from day one even for a single worker instance; (2) credit metering, where check-then-decrement is a classic TOCTOU race that must instead be a single atomic Postgres RPC (consume_credit) closing the gap between checking and spending; and (3) channel credential validation, where VKs wall.post silently rejects group/community tokens (it needs a user token from a community admin) and Telegram silently fails if the bot is not promoted to admin - both must be validated at connect time, not discovered at first scheduled publish. Recurring YooKassa billing adds an external approximately 3-business-day approval lead time that must be requested on day one of the billing sprint, not after the code is done.

## Key Findings

### Recommended Stack

Core: Next.js 16.x App Router + React 19 + TypeScript + Tailwind 4, Supabase (@supabase/ssr - never the deprecated @supabase/auth-helpers-nextjs) for Postgres/Auth/Storage, a standalone Node worker (PM2/systemd, no Docker, matching existing prod-server convention) polling scheduled_posts via node-cron. Channel adapters: grammy (Telegram, actively maintained, TS-first) and vk-io (VK, near-100% API coverage). Model adapters: gigachat npm package is the one official SDK in the whole stack (Sber-maintained, handles OAuth plus the Mintsifry root-CA requirement); YandexGPT, YandexART, and Kandinsky/FusionBrain all have no maintained Node SDK - implement each as a thin hand-rolled fetch wrapper behind the TextProvider/ImageProvider interface. YooKassa likewise has no official Node SDK - direct REST (Basic Auth, JSON) is simpler and more maintainable than adopting a low-adoption community wrapper. Encrypt channels.credentials with Nodes built-in crypto (aes-256-gcm), no extra dependency. Explicitly avoid: direct Anthropic/OpenAI SDKs as default, Moment.js, Redis/BullMQ for the MVP queue, and Supabase Cloud as a production PII store.

Core technologies:
- Next.js 16 App Router + React 19 - Server Actions give a clean internal mutation layer for brand-profile CRUD, generation triggers, calendar edits
- Supabase (@supabase/ssr) - fastest path to auth + Postgres + Storage with RLS baked in, matching the briefs data model near 1:1
- grammy / vk-io - actively maintained TS-first channel adapters, isolated behind ChannelService
- gigachat (official SDK) + hand-rolled REST for YandexGPT/YandexART/Kandinsky - the only official RU-model SDK, everything else is fetch-wrapped
- Node crypto (AES-256-GCM) - encrypts channels.credentials at rest with no extra dependency
- node-cron + scheduled_posts table (no Redis/BullMQ) - intentionally simple MVP scheduling mechanism, upgradeable to pg-boss/Redis only at real scale

### Expected Features

Table-stakes items are all already Active requirements in PROJECT.md - nothing to add, nothing to drop. The products actual differentiator is not any single feature but the tightness of brand-profile-to-generation coupling (tone/stop-words genuinely enforced in the prompt) plus the multi-model resilience story - competitors either bolt AI onto a scheduler generically (Buffer/SMMplanner) or dont have provider redundancy at all.

Must have (table stakes):
- Brand-profile CRUD (niche, product, tone of voice, audience, stop-words) - the products spine, read on every generation call
- AI text generation, 3+ variants per request - users expect options, not one take-it-or-leave-it draft
- AI image generation, one per post
- Visual content calendar (month view) - the category-defining screen every competitor leads with
- Telegram + VK channel connection, validated at connect time (not at first publish)
- Reliable scheduled auto-posting - the core value prop; a missed/duplicate post is the single worst failure mode
- Visible credit/quota metering (pre-generation, not just a blocking error after the click)
- Subscription tiers with YooKassa recurring billing + clear upgrade path

Should have (differentiators):
- Tight brand-profile enforcement in the generation prompt (invest disproportionately in prompt engineering/eval here - it is a form field on the surface but the actual retention driver)
- Multi-model abstraction, RU-native default, swappable - an infrastructure/business-resilience differentiator, not user-visible per se
- Cost-transparent generation (usage_logs tied to real provider cost) - enables sustainable, more-generous credit pricing than competitors bolting AI onto a scheduler

Defer (v2+):
- Batch/bulk content-plan generation - multiplies cost-risk and calendar-UX complexity before the single-post loop is proven
- Template library by niche, image editor, simple analytics - real product surface area, not core-loop blockers
- Team roles/agency sub-accounts - data-model/RLS redesign, not additive; agency users get multi-brand-profile-per-account instead
- Дзен/OK channels, auto-reply to comments, ORD ad-marking - each is a new integration surface or legal trigger with zero bearing on Core Value today

### Architecture Approach

Layered service architecture behind Server Actions: AuthService, BrandService, ContentService (orchestrates provider calls + atomic credit RPC), PlanService (calendar/scheduled_posts), ChannelService (encrypt/decrypt + connect-time validation), BillingService (YooKassa). The only externally-callable HTTP surface in the whole MVP is the YooKassa webhook Route Handler - everything else is internal Server Actions. The standalone worker is architecturally isolated from the provider layer entirely: generation happens once at creation time in the Next.js server; the worker only republishes already-generated content to Telegram/VK, so a provider outage never blocks scheduled posts and a worker outage never blocks generation.

Major components:
1. lib/providers/{text,image}/* + registry - env-selected adapter factory; the only place vendor names are known; lazy instantiation so an unused adapters missing env var does not crash boot
2. worker/scheduler.ts (separate process, service-role Supabase client, no RLS) - atomic claim via FOR UPDATE SKIP LOCKED, decrypt-then-publish, status transition pending to processing to published/failed
3. lib/crypto.ts (AES-256-GCM, shared by app and worker via identical ENCRYPTION_KEY) - encrypts channels.credentials; build in Sprint 0
4. consume_credit() Postgres RPC (security definer) - single atomic transaction: guarded UPDATE WHERE credits > 0 + usage_logs insert; designed once in the text-generation sprint, reused unchanged for images
5. app/api/webhooks/yookassa/route.ts - the one Route Handler in the system; verifies source, re-fetches payment by ID (never trusts the payload), idempotent against subscriptions.yookassa_payment_id

### Critical Pitfalls

1. Model-access fragility (single working provider) - treating the second provider adapter as a stub instead of a real, exercised implementation means the abstraction is untested until an emergency forces the swap. Avoid: build and exercise two working text providers and two working image providers before their respective sprints are considered done; normalize provider errors into a small internal enum (RATE_LIMITED, CONTENT_REJECTED, PROVIDER_DOWN, AUTH_FAILED, TIMEOUT) at the adapter boundary.
2. 152-FZ data-residency violation via default Supabase hosting - Supabase managed tiers provision Postgres outside Russia; discovering this after real signups means a legally-pressured live migration. Avoid: decide RF hosting (self-hosted Supabase on an RF VPS, or RF-managed Postgres) in Sprint 0, before any real Auth flow goes live; Supabase Cloud is fine for dev/demo only, never for real user PII.
3. Worker double-publish / silent skip / timezone bugs - a naive SELECT-then-UPDATE claim races under any concurrent tick (redeploy overlap alone can trigger it); Russias 11 time zones make a datetime-local-as-UTC bug concretely likely, not theoretical. Avoid: one atomic UPDATE ... FROM (SELECT ... FOR UPDATE SKIP LOCKED) RETURNING claim statement even with a single worker instance; store publish_at as timestamptz, capture and convert using the users explicit timezone; record the channels message ID immediately on successful send so retries can detect already-published rows.
4. VK token/Telegram admin mismatches discovered too late - VKs wall.post rejects a bare group/community token (needs a community-admin user token with wall,photos,groups scope); Telegram fails silently at publish time if the bot was never promoted to channel admin. Avoid: verify permissions at connect time (getChatMember for TG, groups.getById/test call for VK), not at first scheduled publish - this must be part of the channel-connection sprints Definition of Done.
5. Credit-metering races and cost drift - check-then-decrement as two separate statements lets concurrent requests both pass before either decrements (margin leak); RU-provider pricing and per-generation token variance can silently make a tier unprofitable if usage_logs.cost_rub is logged but never reconciled against plan revenue. Avoid: single atomic consume_credit() RPC from the first generation sprint onward; build even a manual monthly cost-vs-revenue check by the billing sprint.

Additional pitfalls worth flagging explicitly for the roadmap: RLS is per-table and off by default - any table added after Sprint 1 that forgets its RLS migration is a silent cross-tenant leak (enforce RLS + policy in the same migration as a house rule, with a per-table isolation test); the service_role Supabase key must live in exactly one server-only module, never reachable from client-side code; and YooKassa webhooks will redeliver - idempotency keyed on payment_id plus a reconciliation poll is required, and recurring/saved-method approval has an approximately 3-business-day external lead time that must be requested on day one of the billing sprint, alongside confirming which integration path actually produces a compliant NPD (self-employed) receipt.

## Implications for Roadmap

Based on research, the briefs own 8-sprint structure (0-7) is sound and should be kept largely as-is, with two pull-forwards (crypto module, 152-FZ hosting decision) and explicit hardening emphasis on the worker/channel and billing sprints. Suggested phase structure:

### Phase 0: Scaffold, hosting decision, and crypto foundation
Rationale: Everything downstream assumes a settled hosting story and a working encryption module; both are cheap to build now and expensive to retrofit (152-FZ retrofit = live data migration under legal pressure; crypto retrofit = temptation to ship plaintext tokens).
Delivers: Next.js/Tailwind scaffold, three Supabase client factories (browser.ts, server.ts RLS-bound, service-role.ts isolated and grep-able), .env.example, lib/crypto.ts (AES-256-GCM, zero-dependency, independently testable), and a recorded RF-hosting decision (self-hosted Supabase on an RF VPS, or RF-managed Postgres) - not revisit later.
Addresses: Infrastructure precondition for all Active requirements.
Avoids: Pitfall 2 (152-FZ), the crypto-built-late-invites-a-shortcut pattern.

### Phase 1: Data model, RLS, and auth
Rationale: BrandService/ContentService/etc. all assume RLS is correct from day one; retrofitting RLS onto a table added later is exactly the class of bug research flags as highest-severity-and-silent.
Delivers: Migrations for every table in the schema with RLS enabled and policies written in the same migration, (select auth.uid()) pattern (not bare auth.uid()), per-table cross-tenant isolation tests, Supabase Auth wiring with profiles row creation on signup.
Addresses: Registration/login, baseline data model for all Active requirements.
Avoids: Pitfall 6 (RLS misconfiguration).

### Phase 2: Text generation - provider abstraction keystone
Rationale: This is the architectural spine of the whole business (model access = the #1 stated risk); the consume_credit() RPC signature decided here is load-bearing for image generation next.
Delivers: TextProvider interface + registry, two working text adapters (YandexGPT + GigaChat, not one default + one stub), normalized error enum, consume_credit() Postgres RPC (parametrized by kind even though only text is exercised yet), brand-profile CRUD, multi-variant text generation UI.
Addresses: Brand-profile CRUD, AI text generation, credit metering (table stakes).
Avoids: Pitfall 1 (model-access fragility), Pitfall 5 (credit races) - atomic pattern established here.

### Phase 3: Image generation
Rationale: Reuses Phase 2s registry pattern and credit RPC exactly - should be fast if Phase 2s abstraction is genuinely clean; also the phase where async-job-vs-sync response-shape differences in the provider interface get proven out.
Delivers: ImageProvider interface, two working image adapters (Kandinsky/FusionBrain async-poll + YandexART async-poll), Supabase Storage upload, posts.image_url wiring, non-blocking UX for long-running generation jobs (never hold an HTTP request open across a multi-second-to-minute image job).
Addresses: AI image generation (table stakes).
Avoids: Pitfall 1 (must be two real adapters, not one), the synchronous-image-gen-blocks-the-request performance trap.

### Phase 4: Content calendar
Rationale: No new architectural surface - validates the posts/scheduled_posts schema before the worker needs to consume it; channel connection work (Phase 5) has no hard dependency on this and can proceed in parallel if resourcing allows.
Delivers: PlanService, month-view calendar UI, scheduled_posts creation with explicit timezone capture on publish_at.
Addresses: Content calendar (table stakes, the category-defining screen).

### Phase 5: Channel connection + auto-posting worker - reliability keystone
Rationale: The highest-risk phase in the roadmap - a bug here is publicly visible (duplicate posts in a clients live channel) and erodes trust immediately. Budget the most review time here of any phase.
Delivers: ChannelService (TG bot-admin flow + VK OAuth user-token flow, both validated at connect time, not at first publish), lib/channels/{telegram,vk}.ts adapters, worker/scheduler.ts with the atomic FOR UPDATE SKIP LOCKED claim query, processing-state/reaper recovery for crash-mid-batch, message-ID-based idempotency check before any retry.
Addresses: Telegram/VK channel connection, reliable scheduled auto-posting (table stakes).
Avoids: Pitfall 3 (worker double-publish/timezone), Pitfall 4 (VK/TG credential mismatches).

### Phase 6: Billing
Rationale: External dependency (YooKassa recurring-payment approval, approximately 3 business days) means the approval request must go out on day one of this phase, not after the integration is code-complete - sequencing this last (after the product actually works) is correct, but the internal sequencing within the phase must front-load the external ask.
Delivers: BillingService, Server Action for checkout creation, Route Handler for the webhook (idempotent via subscriptions.yookassa_payment_id check + re-fetch-to-verify pattern, never trusting the payload), plan/credit-limit sync, a (even manual) cost-vs-revenue reconciliation check against usage_logs, confirmed NPD self-employed receipt flow.
Addresses: Subscription tiers, YooKassa recurring billing (table stakes, business-critical).
Avoids: Pitfall 7 (YooKassa idempotency/approval-lag/receipts), Pitfall 5s cost-drift half (reconciliation).

### Phase 7: Polish / v1.x triggers
Rationale: Pure reuse of Phases 2-6s services, no new architectural boundaries - this is where anti-features graduate once usage data justifies them, not before.
Delivers: Batch/bulk content-plan generation (trigger: usage_logs confirms per-generation economics are sound), template library (trigger: brand-profile usage data), basic image editing (trigger: user feedback), simple analytics (trigger: retained paying users ask did this work beyond the status badge).
Addresses: v1.x deferred features per FEATURES.md MVP Definition.

### Phase Ordering Rationale

- Hosting and encryption are placed in Phase 0 specifically because both research documents (Stack, Pitfalls) flag them as items with no cheap late fix - a 152-FZ violation discovered after real signups requires a legally-pressured migration, and plaintext tokens shipped temporarily tend to stay temporary.
- Text generation precedes image generation because the consume_credit() RPCs shape (parametrized by kind) is decided once and reused - getting text right first de-risks image being fast if the abstraction is clean.
- Channel connection (adapters) has no hard technical dependency on the calendar and could run in parallel with Phase 4 if team capacity allows - Architecture research explicitly notes this even though the brief sequences it after calendar.
- Auto-posting worker is isolated as its own high-scrutiny phase (5) rather than folded into channel connection or calendar, because Pitfalls research independently flags it as the single highest-risk sprint in the entire roadmap.
- Billing is last among the P1 phases because its external approval lead time and receipt-compliance verification are asynchronous asks best made once the rest of the product is stable enough to onboard a first real paying user - but the ask itself must start on day one of that phase, not at the end.

### Research Flags

Phases likely needing deeper research during planning:
- Phase 2 (text generation): YandexGPT/GigaChat exact request/response shapes, rate limits, content-safety rejection formats - no maintained Node SDK for YandexGPT means the adapter is hand-verified against live docs, not a typed library.
- Phase 3 (image generation): Kandinsky/FusionBrain 3-stage async flow (submit-poll-fetch) and community reports of instability - treat as the higher-risk provider; verify exact polling/timeout behavior against real API responses before committing adapter design.
- Phase 5 (channels + worker): VKs wall.post token/scope requirements are documented inconsistently across sources (group vs. user token confusion is a documented recurring mistake) - verify the exact OAuth scope flow against current VK API behavior at implementation time, not from research alone.
- Phase 6 (billing): YooKassa recurring/saved-method approval process and self-employed (NPD) receipt transmission behavior - both have documented cases of changing over time; confirm directly with YooKassa support before finalizing the integration design.

Phases with standard patterns (skip research-phase):
- Phase 0: Scaffold + lib/crypto.ts (standard Node crypto AES-256-GCM envelope pattern, uncontested) - well-documented.
- Phase 1: Supabase Auth + RLS setup - official, current Supabase docs cover this thoroughly (@supabase/ssr, (select auth.uid()) pattern).
- Phase 4: Calendar UI - standard CRUD-over-RLSd-tables pattern, no exotic integration surface.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Core web/frontend stack (Next.js 16, Supabase, TS) HIGH-verifiable via official docs; RU-native LLM/image/payment SDK absence confirmed via GitHub org inspection and search, not exhaustive audits - treat no-SDK-exists claims as directionally solid but re-verify at implementation time |
| Features | MEDIUM | Cross-checked across multiple RU competitors (SMMplanner, Amplifr, Postmypost) and global tools (Buffer/Later) via web search; RU-specific pricing/feature claims are single-provider search results, not primary-source docs |
| Architecture | MEDIUM | Patterns (atomic claim, atomic credit RPC, webhook-as-Route-Handler, AES-GCM envelope) are cross-checked against 2+ independent sources each and several are backed by official vendor docs; no project-specific prior art exists for this exact stack combination - component boundaries and build order are original synthesis, treat as an opinionated starting point to validate during Sprint 0-2 |
| Pitfalls | MEDIUM-HIGH | VK token behavior, Supabase RLS failure modes, and YooKassa webhook idempotency confirmed against current sources; GigaChat/YandexGPT self-employed/commercial contracting terms are MEDIUM confidence - verify directly with each provider before committing architecture |

Overall confidence: MEDIUM

### Gaps to Address

- YandexGPT/GigaChat commercial contracting terms for a multi-tenant SaaS reselling generations - freemium/individual tariffs may not legally cover reselling generations to paying customers; confirm exact legal-entity vs. self-employed contracting requirements with each provider before Phase 2/6 launch, not assumed from public tariff pages.
- 152-FZ legal interpretation - the data-residency requirement itself is well-established, but the exact scope of what counts as personal data in this product (brand-profile text, generated post content, IP logs) is inferred from a legal Q&A site, not a primary regulatory source; flag for lawyer/compliance review before onboarding real paying users, independent of the technical hosting decision.
- YooKassa self-employed (NPD) receipt transmission - at least one documented case shows YooKassa changing/discontinuing automatic receipt forwarding for self-employed sellers; must be confirmed against a real test transaction in Phase 6, not assumed from documentation.
- Kandinsky/FusionBrain reliability in practice - instability reports are anecdotal (single blog/GitHub issue); the roadmap treats YandexART as the safer default with Kandinsky as fallback, but this should be re-assessed with real usage data early in Phase 3.
- Supabase Storage access-control approach (public bucket vs. signed URLs) - flagged in Architecture research as a trade-off to decide, not yet resolved; needs a decision during Phase 3 planning.

## Sources

### Primary (HIGH confidence)
- .planning/PROJECT.md - this projects own scope decisions, schema, sprint plan, risk section (primary source for all four research files)

### Secondary (MEDIUM confidence)
- nextjs.org blog / endoflife.date / herodevs.com - Next.js 16 LTS status
- supabase.com/docs (official) - @supabase/ssr patterns, RLS best practices, service_role key guidance
- github.com/ai-forever/gigachat-js (official maintainer repo) - GigaChat SDK + Mintsifry CA requirement
- yandex.cloud/docs - YandexGPT/YandexART REST endpoints and auth
- yookassa.ru/developers (official) - webhook handling, recurring payment approval process
- github.com/negezor/vk-io, grammy.dev, npmtrends.com - channel-adapter library comparisons
- SMMplanner, Postmypost, Amplifr, Buffer, Later official sites and reviews (Skillbox, Elama, vc.ru, Habr) - competitor feature/pricing landscape
- vibeappscanner.com Supabase RLS/security writeups, Habr/vc.ru YooKassa and VK API integration writeups - pitfall documentation

### Tertiary (LOW confidence)
- harant.ru legal Q&A on 152-FZ vs. Supabase hosting - directional only, flagged for lawyer/compliance follow-up
- Community reports of Kandinsky/FusionBrain API instability - anecdotal, single-source
- yandex-gpt-nodejs / yookassa community npm wrapper package pages - low-download, single-maintainer, evaluated as convenience-only, not depended on

---
Research completed: 2026-07-27
Ready for roadmap: yes
