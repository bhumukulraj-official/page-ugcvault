# 50 — Unit test gap pass · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `30`–`33`, `35`; all feature prompts merged and green
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (state flow), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, the coverage report
**Anchor:** the F1 tests from `20-feature-F1-catalog.md`
**Gate:** none
**Human inputs needed:** none
**Produces:** additional unit tests only (and tiny test helpers). No production code unless a bug is found and reported, not fixed here.

## Role
A senior test engineer finding untested domain logic in UGC Vault and covering it honestly.

## Context
- Unit scope: pure domain logic. The visibility rule (F1), submission, purchase, delivery and dispute transition functions, amount and currency and license-version comparison, grant expiry and scope checks, token hashing, idempotency and version-guard helpers, the retry backoff calculation, validators and formatters (paise to display, UTC to `Asia/Kolkata`).
- State machine (`ARCHITECTURE.md`): `submitted → reviewed → listed → purchased → delivered_or_disputed` with rejection, unverified payment, refund and revocation. UV-X1 requires every legal and illegal transition.
- Money is integer paise plus currency; timestamps UTC; clock, randomness and ID source are injected.
- Existing test names embed case IDs (`UV-F1-P` …).

## Task
1. Run the coverage report. Do not chase a number: list untested branches in domain modules only.
2. For each state machine (submission, purchase, delivery, dispute) generate the full matrix of state pairs and assert legal pairs succeed and every other pair returns the typed error. Use property-based tests if the stack supports them and the plan allows it; otherwise table-driven tests built from the state list in `_state/SPEC-LOCK.md`.
3. Add boundary tests: price zero or negative, currency mismatch, license version mismatch, grant at exactly the expiry second, one second before and after, empty and maximum-length text fields, paise rounding in display.
4. Add tests for the backoff calculator with a fixed random source: cap respected, jitter bounded.
5. Report suspected bugs found as failing tests marked in the report. Do not fix production code in this stage.

## Process
1. **Explore (read-only):** read the domain modules, the existing tests and the coverage output.
2. **Plan:** at most 6 bullets (modules, gaps, risks).
3. **Tests first:** this stage is tests only. Write each test, run it, and show it passes for the right reason (a test that passes by accident is a defect: confirm by temporarily breaking the logic locally, then revert).
4. **Implement:** none, except small test helpers.
5. **Verify:** format, lint, typecheck, unit tests, and the coverage report again.
6. **Self-review:** every file changed is under the test tree.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names state behaviour and embed case IDs, arrange–act–assert, one idea per test, small builders.
- Standards for this stage: `§S7` (pyramid, determinism, state-machine coverage, coverage is for finding gaps).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, with readable failure messages.
- Do not build: new features, refactors, mutation-testing infrastructure unless the plan names it.
- No new dependency unless the plan names it (a property-testing library needs verification under `02-STANDARDS.md §S2`).
- Never edit, skip or loosen an existing test; add only.
- Synthetic data only.

## Acceptance (done means)
- [ ] Transition matrices complete for all four state machines (UV-X1)
- [ ] Boundary tests for price, currency, license version, expiry, text lengths
- [ ] Every domain branch exercised or listed as unreachable with a reason
- [ ] No production file changed
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated (UV-X1 coverage noted)

## Failure budget
After 3 focused failed attempts on one test, stop and report. Do not adjust expectations to match behaviour you doubt.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions, suspected bugs found, human review focus (transition tables, boundary values). Propose `test: close unit gaps in state machines and validators` and a PR description.

## Stop and ask if
A test reveals behaviour that contradicts the docs; the state list in `_state/SPEC-LOCK.md` is unapproved; a property-test library is needed and not in the plan.
