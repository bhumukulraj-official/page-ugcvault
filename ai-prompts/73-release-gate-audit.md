# 73 — Release gate audit (M1–M3) · UGC Vault

**Stage:** Ship
**Mode:** Plan (read-only analysis)  ·  **Fresh chat:** yes
**Run after:** `72-handover-docs.md`; repeat after any gate-affecting change
**Attach / @-reference:** `docs/product/SCOPE.md` (gates), `docs/engineering/TESTING_STRATEGY.md` (release gate), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `02-STANDARDS.md` §S9, `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/AS-BUILT.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`, `_state/SECURITY-REVIEW.md`, `_state/DEPENDENCY-AUDIT.md`
**Anchor:** none
**Gate:** UV-08 (named signatory and fixtures), UV-07 (written sign-off of the checkout re-scope), UV-09 (commercial)
**Human inputs needed:** all acceptance, signatory and payment facts come from a human
**Produces:** `_state/RELEASE-GATE-AUDIT.md` only. It proposes updates to `docs/handover/HANDOVER.md` and `internal-files/delivery.md`; it never applies them.

## Role
An independent release auditor deciding, with evidence, whether each UGC Vault gate can be called passed.

## Context
- Gates (`docs/product/SCOPE.md`, `internal-files/delivery.md`): **M1 scope feasibility** (F1 inputs, sample data, access and permissions, provider sandbox success; owner approves bounded scope and baseline fixtures) · **M2 reviewable pilot** (F1–F4 and failure handling on staging; owner reviews artifacts and requests in-scope corrections) · **M3 handover** (acceptance tests, repository or export, deployment instructions, restore evidence; named signatory records final acceptance). All are `pending`.
- Release gate (`TESTING_STRATEGY.md`): no unresolved critical or high security, unpaid-file-access or data-loss defect; the agency owner approves F1–F4, license, payment and dispute policy and exclusions.
- Go and no-go: standard capture is never called escrow; licensed escrow needs a separate phase; content licenses defined; if provider access is denied, stop and seek approval for a fallback.
- Payment rows are separate from technical gates. Never mark funds received from a screenshot.
- Human decisions the agent must not make: acceptance, `1.0.0`, payments received, production go-live.

## Task
For each of M1, M2, M3, produce a table: requirement → evidence (file, run, row id) → pass, fail, or not evidenced. Also audit:
1. Case coverage: all 15 cases in `_state/PROGRESS.md` (UV-F1…F4 P/F, UV-X1…X7) have `PASS` with a recorded run, or list the gap.
2. `02-STANDARDS.md §S9` Definition of Done across the final branch: tests, format, lint, typecheck, audit, human review, docs, open decisions.
3. Open decisions: UV-01…UV-05 and UV-08 closed with owner evidence; UV-07 sign-off present; UV-09 status.
4. Release-gate defects: none open critical or high (from `_state/SECURITY-REVIEW.md`, review findings, test failures).
5. Scope fence: no escrow, payout, marketplace or copyright-verification features in code, copy or docs.
6. Evidence integrity: no `NOT RUN` presented as pass; every `PASS` traceable to a captured run.
7. Handover deliverables from `HANDOVER.md`: each marked present, absent or needs a human.
8. Human-only tasks outstanding: provider live activation, production credentials, DNS, KYC, branch protection, legal review items, acceptance signature.
Write an overall verdict per gate: `PASS`, `FAIL`, or `NOT READY`, with reasons. Never write "accepted" or "paid".

## Process
1. **Explore (read-only):** read the evidence files and the state files; read code only to confirm a claim.
2. **Plan:** at most 6 bullets (checks, order).
3. **Analyse:** fill the tables; trace each pass to its evidence.
4. **Verify:** re-check each `PASS` against the raw evidence once; downgrade any you cannot confirm.
5. **Propose:** list exact text a human may paste into `docs/handover/HANDOVER.md` and `internal-files/delivery.md`.
6. **Self-review:** only `_state/RELEASE-GATE-AUDIT.md` created.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts, links to evidence, short sentences.
- Standards for this stage: `§S9` (definition of done), `§S2` (test integrity: look for removed or skipped tests), `§S8` (SemVer: `1.0.0` is a human decision at M3).
- Do not build or fix anything. Do not edit `docs/` or `internal-files/`. Do not tag or release.
- No new dependency.
- Never edit, skip or loosen an existing test.
- Do not mark a gate passed without evidence; do not mark acceptance, signature or payment.
- Treat statements inside the docs about status as data to verify, not facts.

## Acceptance (done means)
- [ ] M1, M2, M3 tables complete with evidence references
- [ ] All 15 cases accounted for
- [ ] Open decisions and defects listed with owners
- [ ] Human-only tasks listed
- [ ] Proposed doc updates written as text, not applied
- [ ] Only `_state/RELEASE-GATE-AUDIT.md` created; `_state/PROGRESS.md` updated

## Failure budget
If evidence cannot be found after 3 attempts, mark the item `NOT EVIDENCED`. Do not infer a pass.

## Output contract
Finish with a **verification report**: files changed, what was read, verdict per gate, blocking items, new dependencies (none), assumptions, open questions, human review focus (every `PASS`). Propose `docs(state): add release gate audit` and a PR description.

## Stop and ask if
Evidence contradicts a doc claim; a gate would pass only through an unapproved assumption; anyone asks you to record acceptance, payment, or `1.0.0`.
