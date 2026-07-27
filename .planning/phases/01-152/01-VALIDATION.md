---
phase: 1
slug: 152
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-07-27
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | vitest (Wave 0 installs — no framework yet in fresh scaffold) |
| **Config file** | none — Wave 0 installs |
| **Quick run command** | `npm test` |
| **Full suite command** | `npm test -- --run` |
| **Estimated runtime** | ~5 seconds |

---

## Sampling Rate

- **After every task commit:** Run `npm test`
- **After every plan wave:** Run `npm test -- --run`
- **Before `/gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 10 seconds

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| 01-01 T1 supply-chain gate | 01 | 1 | FND-01/02 | T-01-SC | Blocking-human confirm package names before first install | checkpoint | (human gate) | n/a | ⬜ pending |
| 01-01 T2 tracer scaffold+connectivity | 01 | 1 | FND-01, FND-02 | T-01-05 | Table-free connectivity probe; graceful error render | build+smoke | `npm run build && npm run smoke -- /dashboard` | ⬜ created here | ⬜ pending |
| 01-01 T3 five placeholder routes | 01 | 1 | FND-01 | — | — | build+smoke | `npm run build && npm run smoke -- /login /dashboard /brands /calendar /billing` | ⬜ created here | ⬜ pending |
| 01-02 T1 browser client + middleware + tests | 02 | 2 | FND-02 | — | Refresh-only middleware (no auth redirects) | unit+build | `npx vitest run lib/supabase/browser.test.ts lib/supabase/server.test.ts && npm run build` | ⬜ created here | ⬜ pending |
| 01-02 T2 service-role isolation + bundle grep | 02 | 2 | FND-02 (SEC-04 groundwork) | T-01-01 | `import 'server-only'` guard + key value absent from .next/static | unit+build+grep | `npx vitest run lib/supabase/service-role.test.ts && npm run build && npm run verify:no-service-key-leak` | ⬜ created here | ⬜ pending |
| 01-03 T1 envelope-format decision | 03 | 2 | FND-04 | — | One-way-door confirmation before Phase-6 lock-in | checkpoint | (human decision) | n/a | ⬜ pending |
| 01-03 T2 lib/crypto.ts (TDD) | 03 | 2 | FND-04 | T-01-03, T-01-04 | Round-trip; tamper-throws (authTag); 32-byte key validation; no next/* imports | unit | `npx vitest run lib/crypto.test.ts` | ⬜ created here | ⬜ pending |
| 01-04 T1 .env.example + .gitignore + check | 04 | 2 | FND-05 | T-01-02 | .env gitignored; only .env.example committed | script+cli | `npm run check:env && git check-ignore .env.local && ! git check-ignore .env.example` | ⬜ created here | ⬜ pending |
| 01-04 T2 152-ФЗ hosting decision | 04 | 2 | FND-03 | T-01-07 | Written residency decision; PII question flagged for counsel | grep+manual | `test -f docs/hosting-decision.md && grep -qi "dev/test" docs/hosting-decision.md && grep -qi "self-hosted" docs/hosting-decision.md` | ⬜ created here | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

Wave 0 is absorbed into Plan 01 Task 2 (fresh scaffold cannot have a test framework before it exists):

- [ ] Vitest installed + `vitest.config.ts` created (Plan 01 T2) — every later automated verify depends on it
- [ ] `scripts/smoke-routes.mjs` (Plan 01 T2/T3) — boots `next start`, asserts routes return 200
- [ ] `scripts/verify-no-service-key-leak.mjs` (Plan 02 T2) — service-role key absent from `.next/static`
- [ ] `scripts/check-env-example.mjs` (Plan 04 T1) — .env.example variable-completeness assertion
- [ ] `lib/crypto.test.ts` (Plan 03 T2, TDD RED first) — round-trip + tamper + key-length

Because Plan 01 must create the scaffold before any test can exist, its tracer verify uses `npm run build` + the route smoke script (framework-independent). Plans 02–04 then have Vitest available.

---

## Manual-Only Verifications

Under `human_verify_mode: end-of-phase`, these are confirmed once at the end of the phase (no mid-phase checkpoint tasks — the two blocking checkpoints in this phase are the supply-chain gate 01-01 T1 and the reversibility decision 01-03 T1, which are pre-action gates, not post-hoc verifications).

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| 152-ФЗ hosting decision recorded | FND-03 | Documentation/decision artifact, not code | Confirm docs/hosting-decision.md states Supabase Cloud = dev/test only + a named RU prod option + the open PII/lawyer question |
| Live Supabase connectivity on /dashboard | FND-02 | Requires a real Supabase project (URL+anon key in .env.local) | With env filled, `npm run dev` → open /dashboard → status reads "Supabase: connected" |
| All five routes render live | FND-01 | Visual confirmation the pages open without runtime error | `npm run dev` → visit /login /dashboard /brands /calendar /billing |
| App boots from .env.example with only Supabase+ENCRYPTION_KEY filled | FND-05 | End-to-end boot-from-scratch check | Copy .env.example → .env.local, fill Supabase + a generated ENCRYPTION_KEY only, `npm run dev` boots without a missing-env crash (provider vars unset is OK — lazy validation) |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 10s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
