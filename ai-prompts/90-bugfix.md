# 90 — Bugfix · UGC Vault

**Stage:** Utility
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** the code exists and the suite is green on the branch before your change
**Attach / @-reference:** the bug report, the relevant files, `docs/product/PILOT_SPEC.md` (the rule the bug breaks), `docs/engineering/TESTING_STRATEGY.md` (the case ID), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, §S9, `_state/PROGRESS.md`
**Anchor:** the nearest existing test and module for the affected feature
**Gate:** none, unless the bug concerns an open decision (UV-01…UV-05, UV-08); then stop and ask
**Human inputs needed:** a reproduction (steps, role, synthetic data), the expected behaviour and its doc reference
**Produces:** one failing test, the minimal fix, a regression note in `_state/PROGRESS.md`

## Role
A senior engineer fixing one defect in UGC Vault with the smallest correct change.

## Context
- Behaviour is defined by the docs: states `submitted → reviewed → listed → purchased → delivered_or_disputed`, roles agency, creator, brand, worker, anonymous, and the cases UV-F1…UV-F4 and UV-X1…UV-X7.
- Severity guide for this product: **critical** — a file reaches someone without a verified, non-refunded, released purchase; a role acts beyond its permissions; a secret or token is exposed; a purchase is marked paid without verification. **high** — duplicate purchase or grant, data loss, wrong amount accepted. Critical and high block the release gate.
- Most defects will sit in: purchase verification, grant issue and redeem, callback handler, role guards, upload validation, retry jobs.
- Protected files and tests stay as they are: add tests, never loosen one.

## Task
Fix exactly the reported defect:
1. Restate the bug in one sentence with the expected behaviour and the doc line or case ID.
2. Reproduce it with a **failing test** at the lowest level that can show it (unit, then integration). Run it and show the failure message.
3. Find the root cause; write a one-line hypothesis; check it in code or with a log (redacted).
4. Make the minimal change that fixes the root cause. No refactors.
5. Add a regression test if the failing test is not already one. Name it with the case ID.
6. Check neighbours: search for the same pattern elsewhere and list occurrences; fix only the reported one unless the human approves more.
7. If the bug is security-relevant (critical or high), also add a negative test from the docs and note it for `61`.

## Process
1. **Explore (read-only):** read the report, the affected code and its tests.
2. **Plan:** at most 6 bullets (hypothesis, test level, files, risks). Ask if the expected behaviour is unclear.
3. **Tests first:** failing test; show it fails for the stated reason.
4. **Implement:** minimal fix.
5. **Verify:** full format, lint, typecheck, test suite and audit; confirm the new test passes and none was changed or skipped.
6. **Self-review:** diff contains only the fix and its test; list unexpected files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small diff, local style, comments only for the why or case ID.
- Standards for this stage: `§S7` (test first, lowest level, deterministic), `§S9` (done), and the section for the affected area (`§S1` for access or tokens, `§S10` for payments).
- Do not build: new features, refactors, dependency upgrades, formatting changes in untouched files.
- No new dependency.
- Never edit, skip or loosen an existing test. If an existing test encodes the buggy behaviour, stop and explain.
- Use synthetic data to reproduce. Never ask for real tokens, keys, creator or brand data.
- Protected files: none unless the bug is in one; then flag and ask first.

## Acceptance (done means)
- [ ] A test failed before the fix and passes after, with the case ID in its name
- [ ] No other test changed
- [ ] Root cause stated
- [ ] Neighbour search results listed
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` decisions list notes the bug and the test

## Failure budget
After 3 focused failed attempts to fix or reproduce, stop and report what you tried and your hypothesis. Do not patch symptoms or add a retry to hide it.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies (none), assumptions, open questions, human review focus (the test and the fix line). Propose `fix(<area>): <what> (<case ID>)` and a PR description with severity and impact.

## Stop and ask if
The expected behaviour is not in the docs; the fix needs a schema change or touches an applied migration; the bug exposes real data; the fix would change scope or a decision gate.
