# 51 — Integration tests · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, both `docs/architecture/INTEGRATION_CONTRACT_*.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, §S6, §S10
**Anchor:** the F3 integration tests from `22-feature-F3-checkout.md`
**Gate:** none (UV-03 and UV-04 shape the fakes, already built)
**Human inputs needed:** none
**Produces:** integration tests, disposable-database test helper if missing, synthetic provider fixtures

## Role
A senior test engineer proving UGC Vault's services and route handlers against a real PostgreSQL.

## Context
- Real database in a disposable container or schema, with services and route handlers exercised together. Fakes only at the boundaries: payment provider HTTP, object storage, clock, randomness, ID source (`02-STANDARDS.md §S7`).
- Synthetic payloads modelled on the chosen provider's documented shapes (`30`) and storage shapes (`31`).
- Cases to prove here, at this level: UV-F1-P/F (queries by role), UV-F2-P/F (submission flow), UV-F3-P/F (callback to purchase), UV-F4-P/F (grant and denial), UV-X2 (duplicate callback, delivery retry), UV-X3 (mismatch, token scope), UV-X5 (role denials through handlers), UV-X6 (no source key or signed URL in responses and logs).
- DB constraints (`14`): unique provider reference, unique provider event, one grant per purchase and file, foreign keys that block cross-agency links.
- Retention of evidence: do not repeat cases that unit tests prove; cover the wiring.

## Task
- Test helper: spin up a clean database per test file (or transaction rollback per test), run migrations, load a minimal fixture builder (two agencies, creators, items, purchases).
- Journey-level integration tests per feature through the real handlers with a signed-in session per role.
- Callback tests: correctly signed raw body creates a verified purchase; flipped byte, missing header, wrong amount, wrong currency, wrong license version, unknown reference and duplicate event each leave the purchase unverified or unchanged and create no delivery.
- Concurrency at the DB level: two simultaneous identical callbacks (run in parallel) produce one purchase and one `ProviderEvent` row; two simultaneous grant issues produce one logical grant.
- Logs: capture logger output during the tests and assert no source key, signed URL, token, secret or payload body appears.
- Provider and storage faults: inject timeouts and 5xx at the fake boundary; assert unverified or retryable state, never success.

## Process
1. **Explore (read-only):** read existing tests, the DB helper and handlers.
2. **Plan:** at most 6 bullets (helpers, cases per feature, risks).
3. **Tests first:** this stage is tests only; run each and show it passes for the right reason. For each security-relevant test, break the code locally once to confirm it fails, then revert.
4. **Implement:** helpers only.
5. **Verify:** format, lint, typecheck, integration suite, audit; run the suite twice in a different order to check for order dependence.
6. **Self-review:** all changes are in test code and helpers.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names state behaviour and embed case IDs, small builders, no shared mutable state.
- Standards for this stage: `§S7` (real DB, fakes at boundaries, deterministic, no sleeps), `§S6` (constraint behaviour), `§S10` (callback rules), `§S1` (logs).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts.
- Do not build: new features, load tests (see `57`), end-to-end browser tests (see `52`).
- No new dependency unless the plan names it (a container helper needs verification).
- Never edit, skip or loosen an existing test; add only.
- Disposable databases only. Never point tests at a shared or real database. Synthetic data only.

## Acceptance (done means)
- [ ] Integration tests cover the cases above with IDs in their names
- [ ] Parallel callback and grant tests prove single-row outcomes (UV-X2)
- [ ] No source key, token, secret or signed URL in captured logs (UV-X6)
- [ ] Tests pass in random order, twice
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated per case

## Failure budget
After 3 focused failed attempts, stop and report. A flaky test is quarantined only with an issue ID and owner, never silently skipped.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions, suspected bugs found (as failing tests, not fixes), human review focus (callback and concurrency tests). Propose `test: add integration suites for purchase and delivery flows` and a PR description.

## Stop and ask if
The disposable database cannot be created in the sandbox; a test needs a live provider; the real handler behaves differently from the docs.
