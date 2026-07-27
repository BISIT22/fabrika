# Feature Research

**Domain:** SMM content-automation SaaS (RU market) — brand-brief-driven AI text+image generation, content calendar, scheduled auto-posting to Telegram/VK, subscription billing
**Researched:** 2026-07-27
**Confidence:** MEDIUM (cross-checked across RU competitors SMMplanner, Amplifr, Postmypost, and global Buffer/Later; RU-specific pricing/feature claims from single-provider web search, not primary-source docs)

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist in any scheduling/AI-content tool. Missing these = product feels broken or incomplete, and users will bounce to SMMplanner/Postmypost which already have them.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Brand-profile storage (niche, product, tone of voice, audience, stop-words) | Every AI-content tool (Postmypost, Copy.ai, Jasper) lets you save a "brand voice" so you don't retype context each time. Buffer's AI explicitly lacks this and reviewers call it out as a gap — RU competitors close it. | LOW | Simple CRUD form + text fields. This is the product's spine — `ContentService` reads it on every generation call. |
| AI text generation with multiple variants per request | Later/Buffer/Postmypost all generate 3+ caption options, not one; users compare and pick. Users burned by ChatGPT expect "give me options," not a single take-it-or-leave-it draft. | MEDIUM | `TextProvider.generatePosts(brief): Promise<string[]>` — already specified in PROJECT.md §5/Sprint 2. Return 3 variants per credit-charged call. |
| AI image generation matched to the post | Postmypost, SMMplanner (via nейросеть) both bundle image gen; users expect a picture, not just text, for a "ready post." | MEDIUM | Single image per generation call in MVP (no multi-variant image gen — cost control, see Anti-Features). |
| Visual content calendar (month view, posts on dates) | Every competitor (SMMplanner, Amplifr, Postmypost, Buffer, Later) leads with a calendar as the primary UI metaphor — it's the category-defining screen. | MEDIUM | Read-heavy view over `posts` + `scheduled_posts`. Needs day/date rendering, click-to-create. |
| Telegram channel connection via bot admin flow | Standard flow across all RU tools that support Telegram (SMMplanner, Postmypost): user creates bot via @BotFather, adds it as channel admin, pastes token + @username. Users already know this pattern from other tools. | LOW-MEDIUM | Must validate the bot is actually an admin of the channel at connect time (call `getChatMember`) — silent failure at publish time is a trust-killer. |
| VK community connection via community access token | Same category standard — `wall.post` requires a token scoped to `wall`,`photos` on the group. Users doing SMM already have VK community admin access. | MEDIUM | VK API is stricter/changier than Telegram's — isolate behind adapter per PROJECT.md decision. Token validation at connect time (test call) is table stakes, not optional. |
| Reliable scheduled auto-posting | This *is* the core value prop ("включил автопостинг"). A missed or duplicate scheduled post is the single worst failure mode — directly breaks Core Value from PROJECT.md. | HIGH | Worker polling `scheduled_posts` every minute; needs idempotency (row-level lock/status transition `pending→due→published|failed`), retry-once-then-fail, and visible error surfaced to user. This is the highest-risk table-stakes item — treat as its own hardening phase, not a footnote of the calendar phase. |
| Post status visibility (draft/scheduled/published/failed) | Users need to know a post didn't go out without checking the channel manually. Every scheduler tool surfaces this. | LOW | Already modeled in PROJECT.md `posts.status` / `scheduled_posts.status`. Needs a UI treatment (badge/color), not just a DB column. |
| Credit/quota metering visible to the user | Later's credit system (5/50/100 per plan) is the direct RU-adjacent precedent — and its own reviewers flag that opaque low caps ("one caption a week") feel punitive. Users must see "N text credits / N image credits left" before they hit a wall. | LOW-MEDIUM | Ties to `profiles.credits_text/credits_image` and `usage_logs`. Must be visible pre-generation (not just a blocking error after the click) — surfacing the count itself is table stakes, the exact metering unit is a differentiator (below). |
| Subscription tiers with clear limits + upgrade path | Users expect a pricing page and an in-app nudge ("out of credits → upgrade") — every competitor (SMMplanner from 399₽, Postmypost "Продвинутый" from 1490₽/mo) has this pattern. | MEDIUM | ЮKassa recurring + webhook-driven plan/limit updates (PROJECT.md Sprint 6). |
| Registration / login | Baseline SaaS requirement, no competitor lacks it. | LOW | Supabase Auth, already decided. |

### Differentiators (Competitive Advantage)

Features that set this product apart from generic RU schedulers (SMMplanner/Amplifr are scheduling-first with AI bolted on; Postmypost is the closest direct competitor). Differentiate on the *combination*, not on any single exotic feature — don't try to out-feature Postmypost across the board.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Tight brand-profile → generation coupling (tone/stop-words actually enforced in the prompt) | Buffer's AI is explicitly criticized for not learning/holding brand voice; Postmypost and SMMplanner's AI is more generic "write me a post." A brief that reliably produces on-brand, on-tone copy across TG and VK is the product's stated Core Value — this is where retention is won or lost. | MEDIUM | Prompt-engineering + eval work, not a UI feature — invest disproportionately here relative to its "one form field" appearance. |
| Multi-model abstraction (RU-native by default, swappable) | No RU competitor advertises multi-provider resilience; this is an infrastructure differentiator that protects the business (not user-visible per se) but enables faster iteration on quality/cost than competitors locked to one vendor. | MEDIUM (already scoped as `TextProvider`/`ImageProvider`) | Indirect differentiator: shows up as "generation still works" when a provider has an outage or price hike — competitors singly-tied to GigaChat/YandexGPT don't have this insurance. |
| Unified TG+VK posting from one brief with per-channel adaptation | Amplifr does cross-posting with per-network formatting; doing this well specifically for the TG+VK combo (the two channels that actually matter in RU, per PROJECT.md) rather than spreading thin across 13 networks (SMMplanner) is a focus advantage — simpler, more reliable for the target niche. | MEDIUM | Depends on Channel Connection + Calendar + Auto-posting (table stakes) being solid first. |
| Cost-transparent generation (usage_logs tied to real provider cost) | Not user-facing in MVP, but enables sustainable pricing/credit-tuning that competitors bolting AI onto a scheduler haven't optimized for RU-model economics. Positions the product to price credits more generously than Later's widely-criticized low caps once cost data is real. | LOW (already scoped) | Business-facing differentiator now; becomes user-facing later (e.g., "unused credits roll over") if data supports it — do not promise that in MVP. |

### Anti-Features (Deliberately NOT Building in MVP)

These are legitimate v1/v2 features other tools have — explicitly excluded per PROJECT.md §Out of Scope / §3. Listed here so the roadmap doesn't accidentally reintroduce them mid-MVP.

| Feature | Why It Seems Good | Why Excluded from MVP | Alternative for MVP |
|---------|--------------------|------------------------|----------------------|
| Batch/bulk generation ("30-day content plan from 5 topics") | This is literally Postmypost's and SMMplanner's headline AI pitch — feels like the "real" product. | Multiplies generation-cost risk before unit economics are proven (`usage_logs` not yet validated in production); also multiplies calendar-UX complexity (bulk-scheduling conflicts, review-before-publish flows) before the single-post path is proven end-to-end. | One-post-at-a-time generation → calendar placement. Validate the thin slice (PROJECT.md §10 DoD) before batching. |
| Template library by niche | Reduces blank-page friction, seems low-effort to add. | Requires curating/maintaining niche-specific content — real content-ops work, not a technical shortcut; also competes for attention with brand-profile quality, which is the actual differentiator. | Brand-profile + tone-of-voice fields do the "reduce blank page" job for MVP. |
| Image editor (text overlay, logo, presets) | Users like Later/SMMplanner offer light editing; feels essential for "professional" output. | Full editor surface area (canvas, drag-drop, asset management) is its own multi-week feature, orthogonal to proving the generate→schedule→publish loop. | Ship the AI-generated image as-is; let users download and edit externally if needed (documented limitation, not blocked). |
| Analytics (posts published, engagement stats) | Amplifr's core value prop is analytics; feels necessary to prove ROI to a paying user. | Needs both TG and VK read-side API integration beyond `wall.post`/`sendMessage` (stats endpoints, engagement polling) — new integration surface with no bearing on Core Value ("plan → generate → autopost"). | `scheduled_posts.status` (published/failed) is the only "did it work" signal MVP promises. |
| Team roles / client sub-accounts (agency multi-seat) | Target audience explicitly includes agencies (3–15 accounts) and freelancers — feels aligned with ICP. | RLS model, billing model, and brand-profile ownership all assume single-user-per-account; multi-seat is a data-model change, not additive. Doing it half-way (e.g., shared login) creates security debt (violates RLS requirement). | Agency users manage multiple brand-profiles under one paid account (already supported: Agency tier = 30 profiles) instead of multiple logins. |
| Дзен / Одноклассники channels | "More channels = more reach" is an intuitive pitch, and SMMplanner supports 13 networks. | Each additional network is a new adapter with its own auth model, API quirks, and posting-rules churn (VK already flagged in PROJECT.md as needing isolation) — directly dilutes reliability effort on TG+VK, which is where 100% of MVP users' actual use lives. | TG + VK only; PROJECT.md constraint (Instagram/Meta excluded entirely — RF-blocked). |
| ОРД ad-marking (маркировка рекламы) | RF legal requirement for ad content — looks like compliance debt if ignored. | MVP publishes only organic content (no paid placements/promoted posts flow exists yet), so the legal trigger for ОРД doesn't apply. Building the marking pipeline now is speculative compliance work with no user-facing feature attached. | Documented as a v2 trigger: "add ОРД marking when/if paid ad formats ship." Not a gap today. |
| Simple in-app analytics dashboard | Listed adjacent to "analytics" above but worth calling out separately: even a *minimal* stats widget is tempting to bolt onto the calendar screen. | Same API-surface argument as full analytics — even "minimal" requires a stats-fetch integration per channel that doesn't exist yet, and any dashboard built now will likely be thrown away once real analytics is scoped in v1. | None — post status (draft/scheduled/published/failed) is the whole "is it working" signal for MVP. |

## Feature Dependencies

```
[Registration/Login] (Supabase Auth)
    └──requires──> [profiles row created with default plan+credits]

[Brand Profile CRUD]
    └──requires──> [Registration/Login]

[AI Text Generation (multi-variant)]
    └──requires──> [Brand Profile CRUD]          (needs tone/audience/stop-words as prompt input)
    └──requires──> [Credit/Quota Metering]        (must check + decrement credits_text)
    └──requires──> [TextProvider abstraction]     (infra, precedes all generation UI)

[AI Image Generation]
    └──requires──> [AI Text Generation]            (generation happens per-post, post exists first in the modeled flow)
    └──requires──> [Credit/Quota Metering]         (must check + decrement credits_image)
    └──requires──> [ImageProvider abstraction]

[Content Calendar]
    └──requires──> [AI Text Generation + AI Image Generation]   (calendar displays generated posts)

[Channel Connection: Telegram]
    └──requires──> [Registration/Login]
    (independent of generation — can be built in parallel)

[Channel Connection: VK]
    └──requires──> [Registration/Login]
    (independent of generation — can be built in parallel)

[Scheduled Auto-Posting]
    └──requires──> [Content Calendar]              (needs scheduled_posts rows with publish_at)
    └──requires──> [Channel Connection: TG or VK]   (needs a validated destination + credentials)

[Subscription Tiers / Billing]
    └──enhances──> [Credit/Quota Metering]          (plan determines credit ceiling; upgrade resets/raises it)
    (independently buildable, but MUST land before/alongside metering enforcement being real —
     otherwise Free-tier users hit hard caps with no upgrade path yet, which is a dead end, not a nudge)

[Batch Generation] (anti-feature, v1)
    └──conflicts with MVP──> [thin end-to-end slice priority]
        building this before single-post generate→schedule→publish is proven
        multiplies both cost-risk and calendar-UX complexity simultaneously

[Analytics] (anti-feature, v1)
    └──conflicts with──> [MVP integration surface]
        requires new TG/VK read-side API integration with zero bearing on Core Value
```

### Dependency Notes

- **AI Text/Image Generation requires Brand Profile CRUD:** the brief (tone of voice, audience, stop-words) is the actual differentiator input to the prompt — generation without a brand profile degrades to "generic ChatGPT," which is explicitly the thing this product is not (per PROJECT.md Core Value: "не чат с ИИ").
- **Generation requires Credit/Quota Metering to exist first (even minimally):** PROJECT.md Sprint 2 explicitly ties credit deduction + `usage_logs` write to the very first generation call — don't sequence generation UI ahead of the metering check, or you ship an uncapped-cost surface even temporarily.
- **Scheduled Auto-Posting requires both Content Calendar and Channel Connection, but Channel Connection does NOT require the Calendar** — the two channel adapters (TG, VK) can and should be built in parallel with calendar work since they're independent surfaces (PROJECT.md Sprint 5 already sequences this after calendar, but there's no hard technical dependency forcing that order; the token-validation logic can be built and tested standalone).
- **Subscription Tiers enhances rather than blocks Credit Metering:** metering must work against the Free tier's default limits before billing exists (Sprint 1–2 already gives every new user free credits). Billing (Sprint 6) then becomes "swap the ceiling," not "invent the mechanism."
- **Batch Generation and Analytics both conflict with the MVP's single stated goal** (thin end-to-end slice, PROJECT.md §10 DoD) — they don't block anything technically, but pulling either forward risks the "not tasting real dependency risk before scaling" trap: batch generation multiplies untested cost/UX surface, analytics opens a whole new integration surface neither TG nor VK adapters currently touch (read-side stats vs. write-side `sendMessage`/`wall.post`).

## MVP Definition

### Launch With (v1 = this MVP, PROJECT.md Sprints 0–6)

Minimum viable product — the thin end-to-end slice from PROJECT.md §10 DoD. Every item below is already an Active requirement in `.planning/PROJECT.md`; nothing added, nothing dropped.

- [ ] Registration/login (email+password or magic link, Supabase Auth) — entry point, everything else requires an authenticated user
- [ ] Brand-profile CRUD (name, niche, product, tone of voice, audience, stop-words) — the input that makes generation "on-brand" instead of generic
- [ ] AI text generation, multiple variants per request, tied to a brand profile — the core "get content" moment
- [ ] AI image generation, one image per post — completes "get content" as text+image, matching table-stakes expectation
- [ ] Content calendar (month view, posts by date) — the category-defining screen; where the user *feels* organized
- [ ] Telegram channel connection (bot admin flow, validated at connect time) — first of two required destinations
- [ ] VK community connection (community token, validated at connect time) — second of two required destinations
- [ ] Scheduled auto-posting (worker polls `scheduled_posts`, publishes, updates status) — the payoff of the whole pipeline; highest reliability bar in the product
- [ ] Credit/quota metering (visible pre-generation, enforced at generation time, logged to `usage_logs`) — protects unit economics from day one
- [ ] Subscription tiers + ЮKassa recurring billing + webhook-driven limit updates — makes the business real
- [ ] Multi-model `TextProvider`/`ImageProvider` abstraction, RU-native default — infrastructure precondition for all generation features, and the product's core resilience bet
- [ ] RLS on all tables + encrypted `channels.credentials` — non-negotiable given stored channel tokens and payment linkage

### Add After Validation (v1.x — PROJECT.md's "v1", Sprint 7+)

Features to add once the thin slice has real paying users completing the full loop unassisted.

- [ ] Batch/bulk content-plan generation ("N days from M topics") — trigger: cost data from `usage_logs` confirms per-generation economics are sound at current credit pricing
- [ ] Template library by niche — trigger: enough brand-profile usage data to know which niches actually need starter templates
- [ ] Basic image editing (text overlay, logo, style presets) — trigger: user feedback that raw AI images aren't "publish-ready" often enough
- [ ] Simple analytics (published/scheduled counts, maybe per-channel breakdown) — trigger: retained paying users start asking "did this work" beyond the status badge

### Future Consideration (v2+ — PROJECT.md's "v2")

Features to defer until product-market fit is established and the thin slice's reliability is proven at scale.

- [ ] Team roles / agency client sub-accounts — defer: requires a data-model and RLS redesign; premature before knowing if agency users actually want shared logins vs. multi-profile-per-account (current model)
- [ ] Дзен / Одноклассники channel support — defer: each network is a new adapter with its own churn risk; add only if TG+VK retention data shows users are asking for reach beyond the two core RU channels
- [ ] Auto-reply to comments — defer: entirely different product surface (inbound, not outbound) — not a natural extension of the posting pipeline
- [ ] ОРД ad-marking — defer: only becomes a legal requirement once paid/promoted post formats exist; no such format is planned pre-v2

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Registration/login | HIGH | LOW | P1 |
| Brand-profile CRUD | HIGH | LOW | P1 |
| AI text generation (multi-variant, on-brand) | HIGH | MEDIUM | P1 |
| AI image generation | HIGH | MEDIUM | P1 |
| Content calendar | HIGH | MEDIUM | P1 |
| Telegram connection | HIGH | LOW-MEDIUM | P1 |
| VK connection | HIGH | MEDIUM | P1 |
| Scheduled auto-posting (reliable) | HIGH | HIGH | P1 |
| Credit/quota metering (visible) | MEDIUM-HIGH | LOW-MEDIUM | P1 |
| Subscription tiers + ЮKassa | HIGH (business-critical) | MEDIUM | P1 |
| Multi-model provider abstraction | MEDIUM (invisible to user, critical to business) | MEDIUM | P1 |
| Batch content-plan generation | HIGH | HIGH | P2 |
| Template library | MEDIUM | MEDIUM | P2 |
| Image editor | MEDIUM | HIGH | P2 |
| Simple analytics | MEDIUM | MEDIUM | P2 |
| Team roles / agency accounts | MEDIUM (niche audience) | HIGH | P3 |
| Дзен / ОК channels | LOW-MEDIUM | MEDIUM (per channel) | P3 |
| Auto-reply to comments | LOW | HIGH | P3 |
| ОРД ad-marking | LOW (not yet legally triggered) | MEDIUM | P3 |

**Priority key:**
- P1: Must have for launch (this MVP, PROJECT.md Sprints 0–6)
- P2: Should have, add when validated (PROJECT.md's "v1")
- P3: Nice to have, future consideration (PROJECT.md's "v2")

## Competitor Feature Analysis

| Feature | SMMplanner (RU) | Postmypost (RU) | Amplifr (RU) | Buffer/Later (global) | Our Approach |
|---------|------------------|------------------|----------------|--------------------------|--------------|
| Channels supported | 13 networks (TG, VK, OK, TenChat, Max, Instagram, FB, Twitter, Discord, Viber, LinkedIn, Pinterest, YouTube) | TG, VK + others, AI-first framing | FB, VK, OK + others, cross-posting focus | Global networks, no VK/TG-Russia focus | TG + VK only — depth over breadth, matches actual RU SMM usage per PROJECT.md |
| AI text generation | Yes, ChatGPT-based assistant bolted onto scheduler | Yes, positioned as "first AI-native RU SMM tool"; auto-builds content plan | No dedicated AI-gen focus; scheduling-first | Buffer: caption drafts/tone rewrite, free on all plans but no brand-voice memory. Later: credit-metered (5/50/100 per plan), capped hard on low tiers | Multi-variant, brand-profile-coupled generation via RU-native models by default — closer to Postmypost's AI-first framing than Buffer/Later's bolt-on |
| AI image generation | Present via nейросеть add-on | Yes, "images and creatives in seconds" | Not a focus | Not native to Buffer/Later; competitors fill the gap | Native, one image per post, same brief-driven approach as text |
| Brand voice / profile memory | Not a headline feature | Implied via AI content-plan builder, not explicit "brief" model | Not present | Explicitly absent — noted as a Buffer gap by reviewers | Explicit, structured brand-profile object (tone, audience, stop-words) reused across every generation — this is our stated differentiator |
| Content calendar | Yes, standard | Yes, standard | Yes, "very comfortable planning," best-time-to-post recommendations | Yes, Kanban-style Ideas board (Buffer) | Standard month-view calendar; no best-time recommendations in MVP (data-dependent feature, defer) |
| Analytics | Yes, automatic reports + analytics tools | Yes, detailed post analytics | Yes, core value prop — likes/reposts/clicks/views aggregated across networks | Yes, standard | Explicitly excluded from MVP (anti-feature) — post status only |
| Team/collaboration | Not highlighted | Yes, draft/discussion/approval workflow | Yes, shared access without direct network credentials | Yes, both have team plans | Excluded from MVP — agency users get multi-profile single account instead |
| Credit/quota system | Plan-based post/account limits (10 posts/5 accounts free) | Plan-based, tiers from 1490₽/mo | Not credit-metered per se | Later: explicit AI-generation credits (5/50/100/month) — direct precedent for our text/image credit split | Plan-based text+image credit split (PROJECT.md tariffs), visible pre-generation — closer to Later's model than to flat-fee competitors |
| Pricing entry point | From 399₽/mo (free tier: 10 posts/5 accounts) | From 1490₽/mo ("Продвинутый") | Not disclosed in search | Buffer free tier includes limited AI; Later scales 3 paid tiers | Free/Start(990₽)/Pro(2490₽)/Agency(5900₽) — positioned between SMMplanner's low entry and Postmypost's AI-first pricing |

## Sources

- [SMMplanner official site](https://smmplanner.com/) — MEDIUM confidence (cross-checked via websearch across multiple independent RU sources)
- [SMMplanner autoposting page](https://smmplanner.com/l/ru/autoposting/) — MEDIUM confidence
- [SMMplanner Telegram scheduler landing](https://page.smmplanner.com/telegram-sheduler) — MEDIUM confidence
- [Skillbox review of SMMplanner](https://skillbox.ru/media/marketing/obzor-smmplanner-servisa-dlya-otlozhennogo-postinga-v-sotsialnykh-setyakh/) — MEDIUM confidence
- [Elama — top-10 RU scheduling services comparison, 2026](https://elama.ru/blog/zamechatelno-vyhodit-8-servisov-dlya-otlozhennogo-postinga/) — MEDIUM confidence
- [Amplifr official site](https://amplifr.com/) — MEDIUM confidence
- [a2is.ru Amplifr overview](https://a2is.ru/catalog/zakrytye-servisy/amplifr) — MEDIUM confidence
- [Quokka Media — Amplifr guide](https://quokka.media/shpargalka/rukovodstvo-po-amplifr/) — MEDIUM confidence
- [Postmypost pricing](https://postmypost.io/ru/prices/) — MEDIUM confidence
- [Click.ru — Postmypost review](https://blog.click.ru/growthhacking/obzor-servisa-postmypost/) — MEDIUM confidence
- [vc.ru — top-11 RU autoposting services 2026](https://vc.ru/social/2939156-avtoposting-v-sotsialnye-seti-luchshie-servisy-dlya-avtomatizatsii-publikatsiy) — MEDIUM confidence
- [Max Productive — Buffer 2026 review](https://max-productive.ai/ai-tools/buffer/) — MEDIUM confidence
- [Aibrify — Buffer AI alternatives with AI content, 2026](https://aibrify.com/blog/best-buffer-alternative-with-ai-2026) — MEDIUM confidence
- [PostEverywhere — Later vs Buffer 2026](https://posteverywhere.ai/blog/later-vs-buffer) — MEDIUM confidence
- Project brief: `.planning/PROJECT.md` and `PROJECT.md` (root) — HIGH confidence (primary source, this project's own scope decisions)

---
*Feature research for: SMM content-automation SaaS (RU market), Telegram+VK, AI text+image generation*
*Researched: 2026-07-27*
