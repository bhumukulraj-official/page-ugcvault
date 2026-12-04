# 54 — Concurrency, idempotency and resilience tests · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `35-background-work.md`, `51-integration-tests.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (state flow, invariants), both `docs/architecture/INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md` (state, payment and access checks), `docs/operations/DEPLOYMENT.md` (incident runbook), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S6, §S7, §S5
**Anchor:** the UV-X2 tests from `22-feature-F3-checkout.md`
**Gate:** UV-03 and UV-04 (retry behaviour) closed or approved assumption
**Human inputs needed:** none
**Produces:** race, replay and fault-injection tests; defect reports as failing tests

## Role
A senior reliability-minded test engineer proving UGC Vault never double-sells, double-grants or falsely reports success.

## Context
- The docs define these rules: "duplicate provider callbacks and delivery retries cannot create duplicate purchases or grants"; "use version/transaction guards on purchase/delivery/dispute mutations"; "a failed provider action preserves retryable state and visible evidence"; "no preview or catalog view releases a file" (`ARCHITECTURE.md`).
- Idempotency keys: unique provider payment reference; upload and grant keys scoped to submission, purchase and file (`INTEGRATION_CONTRACT_*.md`).
- Failures: provider unavailable, signature failure, mismatch leave the purchase unverified; upload denial, checksum mismatch, timeout or grant failure leave the submission unlisted or delivery retryable.
- Incidents (`DEPLOYMENT.md`): provider outage then replay verification idempotently; dispute and refund mismatch freezes delivery.
- Clock, randomness and IDs are injected (`02-STANDARDS.md §S7`).

## Task
Write deterministic tests, at integration level with a real database and fakes at the boundary, for:
1. **Callback replay:** the same signed callback delivered 2 and 20 times, sequentially and in parallel, yields one purchase, one `ProviderEvent`, one verified transition (UV-X2, UV-F3-F).
2. **Grant retry:** concurrent `issueGrant` for the same purchase and file yields one logical grant; retry after a storage timeout reuses the key (UV-X2).
3. **Stale write:** two operators acting on the same purchase, delivery or dispute; the second gets 409 and nothing is overwritten (UV-X1).
4. **Refund versus redeem race:** a refund recorded while a redeem is in flight; afterwards no new access is possible (UV-F4-F, UV-X3).
5. **Double submit:** repeating checkout creation, upload, submission or dispute opening with the same key returns the same record.
6. **Dispute freeze:** an open dispute suspends new grants per the approved rule; resolution with refund revokes, without refund restores (UV-F4-P).
7. **Provider timeout and 5xx:** purchase stays unverified; the retry job runs with backoff and then stops at the cap with a visible review state (UV-F3-F).
8. **Storage faults:** grant failure leaves delivery `retryable`, never `available`; checksum mismatch keeps the submission unlisted (UV-F2-F, UV-F4-F).
9. **Out-of-order events:** a late callback for an already refunded or failed purchase does not resurrect access.
10. **Clock edges:** grant exactly at expiry, one second either side, with the fake clock.

## Process
1. **Explore (read-only):** read the F3, F4 and `35` code and tests.
2. **Plan:** at most 6 bullets (cases, how parallelism is produced deterministically, risks).
3. **Tests first:** write each test and run it. For parallel cases use barriers or controlled promises, not sleeps. Prove each can fail by temporarily removing the guard, then revert.
4. **Implement:** none except test helpers. A failing test is a defect report, not a fix here.
5. **Verify:** format, lint, typecheck, run the suite ten times to expose flakiness.
6. **Self-review:** only test files changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs, deterministic fakes.
- Standards for this stage: `§S6` (idempotency, version guards, constraints), `§S7` (determinism, no sleeps, flaky tests are bugs), `§S5` (timeouts, backoff, no false success).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts.
- Do not build: new retry logic, a queue, load generators (see `57`).
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test; add only.
- Disposable database and test mode only.

## Acceptance (done means)
- [ ] Cases 1–10 present, IDs in names
- [ ] Parallel tests are deterministic over ten runs
- [ ] Each guard shown able to fail
- [ ] Defects reported as failing tests with a one-line cause hypothesis
- [ ] Format, lint, typecheck, tests and audit pass for the passing set
- [ ] `_state/PROGRESS.md` updated (UV-X1, UV-X2, UV-X3 status)

## Failure budget
After 3 focused failed attempts to make a race deterministic, stop and report. Do not add sleeps.

## Output contract
Finish with a **verification report**: files changed, commands and results (including the ten-run result), case IDs covered, new dependencies, assumptions, defects found, human review focus (parallelism helpers, freeze rule tests). Propose `test: add concurrency and replay suites` and a PR description.

## Stop and ask if
The approved dispute freeze rule is ambiguous; a race cannot be made deterministic without production changes; a defect would require a schema change.
