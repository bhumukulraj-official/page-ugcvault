# 55 — Test evidence register · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`54`, `56`, `57` for as many as are done; staging items after `70` and `71`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (cases and evidence register format), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, §S9, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** UV-08 (named signatory and representative fixtures) for client-approved fixture IDs; without it, label fixtures `synthetic, not client-approved`
**Human inputs needed:** reviewer names, fixture IDs, which provider mode each run used
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file; the existing `TESTING_STRATEGY.md` is not edited) and `_state/PROGRESS.md` updates

## Role
A careful QA lead recording what UGC Vault's tests actually proved.

## Context
- `docs/engineering/TESTING_STRATEGY.md` says all current results are **NOT RUN** and requires, per case: test ID, fixture ID, environment, provider mode, result, timestamp and reviewer, with sanitised evidence.
- Evidence items to record: test execution; catalog and license evidence (submission and review status, license version, visibility result); payment and delivery evidence (provider reference, verification, grant scope and expiry, dispute or refund outcome); handover (accepted limitations, retention owner, client signatory).
- Cases: UV-F1-P/F … UV-F4-P/F and UV-X1…UV-X7 (`00-PLAYBOOK.md` §3).
- `docs/handover/HANDOVER.md` says evidence is kept in `TESTING_STRATEGY.md`. This stage writes a separate file and proposes the copy; it never edits that doc.
- Release gate: no unresolved critical or high security, unpaid-file-access or data-loss defect is accepted.
- Provider mode must be labelled: fake, provider test mode, or live. Live is not used in this stage.

## Task
1. Run the full suite (unit, integration, e2e, security, concurrency) with the repo's commands and capture the real output and exit codes.
2. Create `docs/engineering/TEST_EVIDENCE.md` with one row per case: ID, test names that prove it, fixture, environment (local, CI, staging), provider mode, result (`PASS`, `FAIL`, `NOT RUN`), timestamp (UTC), reviewer (human fills), sanitised evidence reference.
3. Anything not executed in this run, including staging smoke and the restore drill (UV-X7), stays `NOT RUN`.
4. Record the evidence-item sections above with only facts from the run, ids pseudonymised.
5. List open defects by severity and whether each blocks the release gate.
6. Update `_state/PROGRESS.md` case statuses to match, never ahead of the register.
7. Produce a short proposal (in the register file's last section) of what a human should copy into `TESTING_STRATEGY.md` and `internal-files/delivery.md`. Do not edit those.

## Process
1. **Explore (read-only):** read the case table, previous reports, CI output.
2. **Plan:** at most 6 bullets (runs, file layout, risks).
3. **Tests first:** not applicable (no new product code). First verify that every case ID appears in at least one test name by searching the test tree; list any missing.
4. **Implement:** run commands, record results.
5. **Verify:** the register matches the recorded output line by line; no `PASS` without a captured run.
6. **Self-review:** only `docs/engineering/TEST_EVIDENCE.md` and `_state/PROGRESS.md` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no adjectives, no claims beyond the run.
- Standards for this stage: `§S7` (evidence fields, `NOT RUN` rule), `§S9` (definition of done), `§S1` logging (evidence is sanitised).
- Do not build: tests or fixes (report gaps), summaries that overstate ("fully secure", "compliant"), signatory fields filled by the agent.
- No new dependency.
- Never edit, skip or loosen an existing test to produce a green run.
- No tokens, signed URLs, secrets, source keys or personal data in evidence. Synthetic data only.
- Protected files changed: none; `docs/engineering/TEST_EVIDENCE.md` is a new file and must be human-reviewed.

## Acceptance (done means)
- [ ] One row for each of the 15 cases with recorded result or `NOT RUN`
- [ ] Every `PASS` points to a captured command output
- [ ] Staging, restore and acceptance items marked `NOT RUN` unless actually run
- [ ] Open defects listed with release-gate impact
- [ ] Reviewer column left for the human
- [ ] `_state/PROGRESS.md` matches the register

## Failure budget
If a suite fails to run after 3 focused attempts, record `FAIL` or `NOT RUN` with the error and stop. Never paste a green result you did not see.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs now `PASS`, new dependencies (none), assumptions, open questions, human review focus (every `PASS` row against raw output). Propose `docs(engineering): record test evidence` and a PR description.

## Stop and ask if
A case ID has no test; a test passes only when run in a particular order; the only way to produce evidence is a live provider or real data.
