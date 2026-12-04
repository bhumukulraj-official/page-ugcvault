# 57 — Performance smoke · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`, `38-ui-states-and-a11y.md`
**Attach / @-reference:** `docs/product/PRD.md` (baseline workload, no SLA), `docs/operations/DEPLOYMENT.md` (monitoring and cost control), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S12, §S6, §S5
**Anchor:** none
**Gate:** none
**Human inputs needed:** none (staging numbers are collected later in `70`)
**Produces:** query-plan notes, index fixes (new migrations only), a small load-smoke script, web-vitals measurements, results handed to `55`

## Role
A senior engineer checking that UGC Vault's pilot-sized workload is comfortable, without building for scale the docs exclude.

## Context
- Workload is one agency and its approved creators and brands, "not an unlimited multi-tenant SaaS". Availability, response-time and recovery SLAs are **not sold** (`docs/product/PRD.md`). Targets below are verification aims, not promises.
- Hot paths: catalog list for brands and public; creator submissions list; agency review queue; purchase lookup by provider reference on every callback; delivery lookup by grant token hash on every redeem; purchases by brand.
- Targets (`02-STANDARDS.md §S12`): LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mid-range mobile profile; typical API p95 under 500 ms on staging for pilot-sized data.
- Preview media dominates page weight; upload and download of source files go direct to storage URLs, not through the app, where the adapter allows it.
- Cost control: track payment and storage usage against the approved cap (`DEPLOYMENT.md`).

## Task
1. Seed a pilot-sized dataset in a disposable database (for example hundreds of creators and thousands of catalog items and purchases, synthetic), then run `EXPLAIN` (analyse) on the hot queries listed above. Record plans; confirm index use; add missing indexes through **new** migrations.
2. N+1 check: for catalog list, review queue and purchase list, assert the number of queries per request is constant (a test that counts queries).
3. Pagination: every list has a hard maximum; test the cap.
4. Small load smoke: a short script (the repo's chosen tool, or the standard library) that issues a modest mix of catalog reads, purchase creation, callbacks and redeems against a local instance with fakes, then reports p50 and p95. Size it to one agency, not beyond.
5. Web vitals on key screens (catalog, preview, creator upload, purchase list) on a throttled mobile profile; record LCP, INP, CLS and bundle size. Fix only cheap wins (image or video lazy loading, dimensions, removing unused client code).
6. Report numbers with the command and environment; flag misses against targets without claiming an SLA.

## Process
1. **Explore (read-only):** read the queries, the schema, the pages.
2. **Plan:** at most 6 bullets (queries to plan, dataset size, tool, risks).
3. **Tests first:** write the query-count and pagination-cap tests; show them failing where a defect exists.
4. **Implement:** index migrations and cheap front-end fixes only.
5. **Verify:** format, lint, typecheck, tests, audit; re-run the plans and the smoke.
6. **Self-review:** every file changed; a new migration is the only schema change.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: measure first, fix only what the numbers show.
- Standards for this stage: `§S12` (targets and sizing), `§S6` (indexes, no N+1, pagination), `§S5` (timeouts).
- Anti-cheating: no hard-coded timing assertions lifted from one lucky run; no skipping slow queries; no lowering the dataset to pass; report real numbers.
- Do not build: caches, queues, read replicas, CDN setup, autoscaling, anything for scale the docs exclude, load tests against a shared or live provider.
- No new dependency unless the plan names it (a load tool must be verified).
- Never edit, skip or loosen an existing test; never edit an applied migration (add new ones).
- Disposable database; fakes for provider and storage; synthetic data only.

## Acceptance (done means)
- [ ] `EXPLAIN` recorded for each hot query, index use confirmed or fixed by a new migration
- [ ] Query-count tests show no N+1 on three list views
- [ ] Pagination caps tested
- [ ] Smoke script run with p50 and p95 recorded for the pilot-sized mix
- [ ] Web vitals recorded for four screens with the throttling settings
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Numbers handed to `55`; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts to explain a slow query, stop and report with the plan output. Do not add a cache to hide it.

## Output contract
Finish with a **verification report**: files changed, commands and results with numbers, case IDs supported (none specific), new dependencies, assumptions (dataset size), open questions, human review focus (new migrations, plan outputs). Propose `perf: add indexes and query-count tests` and a PR description.

## Stop and ask if
A fix needs a cache or queue; targets are missed with no cheap fix; a change would alter an applied migration.
