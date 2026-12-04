# 60 — Self-review and human pass · UGC Vault

**Stage:** Review
**Mode:** Plan then Agent  ·  **Fresh chat:** no (run in the chat that produced the diff, or give it the branch diff)
**Run after:** any build or test stage; run it before every merge, and once over the whole branch before `61`
**Attach / @-reference:** the branch diff, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S2, §S8, §S9, `_state/PLAN.md`, `_state/PROGRESS.md`, `docs/product/SCOPE.md`
**Anchor:** the F1 files from `20-feature-F1-catalog.md`
**Gate:** none
**Human inputs needed:** a human reads the diff afterwards; this prompt does not replace that
**Produces:** a trimmed diff and a review note; edits only to the files already in the diff

## Role
A tough, fair teammate reviewing your own UGC Vault diff the way you would review someone else's.

## Context
- Scope fence: no escrow, split settlements, automated creator payouts, open marketplace, copyright verification, native apps, multi-agency (`docs/product/SCOPE.md`).
- Protected files: `AGENTS.md`, `.cursor/rules/`, CI workflows, `Dockerfile`/compose, `package.json` scripts, lockfile, lint/format/TypeScript config, `.env*`, applied migrations, existing tests, `docs/`, `internal-files/`.
- Domain vocabulary: `agency`, `creator`, `brand`, `submission`, `catalogItem`, `licenseTerm`, `purchase`, `delivery`, `grant`, `dispute`, `providerEvent`, `auditEntry`.
- Golden example: the F1 slice; later code must look like it.
- Highest-risk code in this repo: purchase verification, grant issue and redeem, callback handler, role guards, upload validation, log redaction.

## Task
Review the diff against these checks and fix only what they find:
1. Unnecessary abstraction: single-use wrappers, interfaces with one implementation (other than `PaymentGateway` and `ObjectStore`), factories, config nobody asked for.
2. Dead code, unused exports, commented-out code, duplicated logic (three or more copies), leftover debug output.
3. Comment noise: narration of obvious code, banner comments, docstrings on everything, AI-sounding text, TODO without an issue ID. Keep comments that state a business rule or a case ID.
4. Naming that departs from the domain vocabulary (`data`, `item`, `manager`, `helper`, `utils`).
5. Error handling: blanket try/catch, swallowed errors, defensive checks for states the types already forbid.
6. Scope creep: anything the stage prompt did not ask for; new dependencies not in `_state/PLAN.md`; changed protected files; deleted, skipped or weakened tests; reduced assertion counts.
7. Mentions of "escrow" in app copy, or any payout or copyright claim.
8. Secrets, tokens, signed URLs, real-looking personal data, source keys in code, fixtures, logs.
9. Invisible characters: scan the diff for U+202A–U+202E, U+2066–U+2069, U+200B–U+200D, U+FEFF.
10. Style drift from F1 and from the formatter's output.

## Process
1. **Explore (read-only):** list changed files; read each in full, not only the hunks.
2. **Plan:** at most 6 bullets (findings by severity, planned edits). Do not edit yet.
3. **Tests first:** if a fix changes behaviour, write a failing test first; pure deletions and renames need none but must stay green.
4. **Implement:** minimal edits. Do not refactor beyond the findings.
5. **Verify:** format, lint, typecheck, tests, audit; confirm the test count and assertion count did not fall.
6. **Self-review:** re-list changed files and mark each as expected or unexpected.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: smaller diffs, local style beats generic habits.
- Standards for this stage: `§S2` (protected files, out-of-scope edits, test integrity, invisible characters), `§S8` (commit hygiene), `§S9` (definition of done).
- Do not build: anything new. Do not restyle untouched code. Do not "improve" tests.
- No new dependencies.
- Never edit, skip or loosen an existing test.
- Do not make cosmetic changes to look more human: no fake typos, no inconsistent style. Make the code correct and plain.
- Protected files: change none unless the original stage allowed it, and say so.

## Acceptance (done means)
- [ ] Findings listed with file and reason; each fixed or explained
- [ ] No protected file changed without approval
- [ ] Test count and assertion count unchanged or higher
- [ ] Invisible-character scan clean
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff smaller than or equal to before
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts to fix a finding, stop and report it for the human.

## Output contract
Finish with a **verification report**: files changed, commands and results, findings and fixes, new dependencies (none), assumptions, open questions, human review focus (what the human must read first: guards, callback, grant, tests changed). Propose `refactor: trim review findings` (or `chore:` as fits) and a PR description.

## Stop and ask if
A finding needs a design change; a test seems wrong; the diff includes work from a different stage; a protected file changed without being listed.
