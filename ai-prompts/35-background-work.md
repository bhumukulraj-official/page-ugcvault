# 35 — Background work, retries and worker · UGC Vault

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4-delivery-disputes.md`, `30-integration-payment.md`, `31-integration-storage.md`, `32-payments.md`, `33-files-and-storage.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (data flow, worker role), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md` and `_STORAGE.md` (retry rows), `docs/operations/DEPLOYMENT.md` (monitoring, incidents), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S5, §S6, §S1, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F4 grant and F3 verification functions
**Gate:** UV-03 (retry and refund handling), UV-04 (delivery retry behaviour) closed or approved assumption. The worker shape is `OPEN`: the docs do not say whether it is a separate process.
**Human inputs needed:** approval of the worker shape (simplest default: scheduled one-off scripts or Next.js route-triggered jobs run by the host's scheduler, no queue service)
**Produces:** retry executor, job definitions, a runner script, tests, monitoring events

## Role
A senior backend engineer building the smallest reliable background mechanism for UGC Vault's retryable work.

## Context
- The **worker/service** processes approved payment callbacks and generates private file access after verification; it cannot approve content, verify its own payment or resolve disputes (`PILOT_SPEC.md` §2, ADR-003).
- Retryable work named in the docs: transient callback verification failures (bounded backoff, permanent failures stop for agency review), failed file grants (purchase stays verified, delivery retryable), upload and grant retries reusing the same keys.
- "Duplicate provider callbacks and delivery retries cannot create duplicate purchases or grants" (`ARCHITECTURE.md`). Retries must be idempotent.
- Provider outage runbook: stop release, preserve pending purchases, replay verification idempotently (`DEPLOYMENT.md`).
- Cost control: pause delivery on repeated permanent failure or budget exhaustion; alert via one client-approved channel with no source media, signed URLs, buyer data or secrets.
- Admin tasks are scripts, not hidden endpoints (`02-STANDARDS.md §S5`).
- Prefer the simplest mechanism that meets the need (`§S12`): one process before a queue.

## Task
- Decide, from the approved worker shape, how jobs run. Default: a job table in PostgreSQL (`pending`, `attempts`, `nextRunAt`, `lastError` sanitised) claimed with `FOR UPDATE SKIP LOCKED`, executed by a runner script invoked by the host scheduler. No new queue service.
- Job types: `retry_verification` (reuses the F3 verification function), `retry_grant` (reuses the F4 `issueGrant`), `reconcile_pending_purchases` (from `32`), `cleanup_orphan_uploads` (list from `33`).
- Retry policy: exponential backoff with jitter, cap from `PAYMENT_MAX_ATTEMPTS` for payment work and a documented cap for storage; after the cap the job is `dead` and the item shows "needs agency review". Dead jobs are visible to the agency, never silently dropped.
- Worker identity uses only its allowed capabilities; tests assert it cannot approve content or resolve a dispute.
- Inject clock and ID source; no sleeps in tests.
- Emit monitoring events: verification failures, grant failures, dead jobs, backup age is out of scope here.
- A circuit rule: after N consecutive permanent failures, delivery pauses until an agency member resumes it (N documented, from approval).

## Process
1. **Explore (read-only):** read the F3, F4, `30`, `31`, `32`, `33` code and tests.
2. **Plan:** at most 6 bullets (job table, runner invocation, retry numbers, risks). Ask if the worker shape is unapproved.
3. **Tests first:** failing tests: a transient failure schedules a retry with backoff using the fake clock; success on retry yields one purchase or grant (UV-X2); two runners cannot claim the same job; cap reached marks the job dead and the item shows review state (UV-F3-F, UV-F4-F); the worker cannot approve or resolve; a retried grant reuses the same key. Show them failing.
4. **Implement** the smallest design.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, a small runner, no framework.
- Standards for this stage: `§S5` (timeouts, backoff with jitter and cap, graceful degradation, no false success, scripts not hidden endpoints), `§S6` (idempotency, version guards), `§S1` (no secrets or payloads in job rows or logs).
- Do not build: a queue service, a distributed scheduler, a dashboard, automated payouts, automatic refunds, email or chat alert delivery beyond the approved channel hook.
- No new dependency unless the plan names it (a job library would need verification under `02-STANDARDS.md §S2`).
- Never edit, skip or loosen an existing test.
- Job rows store identifiers and sanitised error codes only.
- Protected files: none (a scheduler config is documented, not committed with real values).

## Acceptance (done means)
- [ ] Retry, cap and dead-job tests pass (supports UV-X2, UV-F3-F, UV-F4-F)
- [ ] Concurrent runners cannot double-process a job
- [ ] Dead jobs surface for agency review
- [ ] Worker capability tests pass
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts, stop and report. Do not add sleeps to stabilise a test.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions (worker shape, caps), open questions, human review focus (claim query, retry caps, worker permissions). Propose `feat(jobs): add retryable verification and grant jobs` and a PR description.

## Stop and ask if
The worker shape is unapproved; the host cannot run a scheduler; retry caps contradict UV-03 or UV-04; a job would need to resolve a dispute or approve content.
