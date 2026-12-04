# 72 — Handover documentation · UGC Vault

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `61`, `62`, `63`, `70`, `71`; final code on the release branch
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ADR.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S3, §S13, `_state/SPEC-LOCK.md`, `_state/DEPENDENCY-AUDIT.md`, `docs/engineering/TEST_EVIDENCE.md`, `docs/operations/RUNBOOK.md`
**Anchor:** none
**Gate:** UV-09 (tax, revisions, warranty and support, IP terms) is commercial and open: leave those fields as `[OWNER TO FILL]`. Do not invent them.
**Human inputs needed:** support contact, production URL, acceptance signatory, retention owner, licence decisions from `63`
**Produces:** `docs/handover/AS-BUILT.md`, `CHANGELOG.md`, updated README, and a proposal (not an edit) for changes to `docs/handover/HANDOVER.md` and `internal-files/delivery.md`

## Role
A technical writer-engineer documenting what UGC Vault actually is, from the final code, for transfer to the client.

## Context
- `docs/handover/HANDOVER.md` is a checklist and says nothing is built or accepted. Deliverables it expects: source repository and licence or IP terms, F1–F4 demonstration evidence, staging or live application, database migrations and a tested restore, payment provider and rotated credentials, private storage and delivery evidence, escrow re-scope sign-off, operational transfer, final acceptance.
- Product-specific artifacts to verify (HANDOVER): agency-moderated catalog; creator submission with ownership confirmation and license terms; hosted checkout with verified amount, currency and license and duplicate-callback protection; private storage with purchase-scoped expiring delivery; manual dispute and refund record; permission evidence.
- Transfer procedure: the actual source, lockfile, commands, redacted `.env.example`, migrations, license, payment, storage and dispute rule versions, synthetic fixtures, known limitations; invite the client to its own accounts rather than emailing passwords; rotate temporary secrets; remove developer access only after the client verifies catalog, submission, checkout, private delivery, dispute handling and restore.
- Truthful description: **proposed UGC Vault agency-moderated creator-content pilot with ordinary hosted checkout**; never "escrow", "open marketplace" or "delivered" without real evidence and acceptance.
- Data inventory and processors (`02-STANDARDS.md §S3`): hosting, PostgreSQL host, object storage, payment provider.

## Task
Write, from the code and the evidence files only:
1. `docs/handover/AS-BUILT.md`: architecture as built (modules, routes, data model with actual constraints, state machines with the approved status values), env and secret list with rotation steps and owner, data inventory and processors, dependency and licence list (from `63`), retention and backup facts, known limitations, deviations from the docs with ADR references, rule versions (license, payment, storage, dispute), what was not done and why (malware scanning, payouts, escrow, copyright verification).
2. `CHANGELOG.md` in Keep a Changelog 1.1.0 format; version `0.x` (no `1.0.0` until the named signatory accepts at M3, a human decision).
3. README: only real commands, verified by running them.
4. A proposal section in `AS-BUILT.md` listing the exact lines a human could change in `docs/handover/HANDOVER.md` and `internal-files/delivery.md`; do not edit either file.
5. A "state of evidence" table pointing to `docs/engineering/TEST_EVIDENCE.md` rows. Anything `NOT RUN` stays `NOT RUN`.
6. ADRs (new files, same format as the repo's ADRs: Status, Context, Decision, Consequences) for each approved deviation recorded in `_state/PROGRESS.md`.

## Process
1. **Explore (read-only):** read code, schema, config, CI, evidence, runbook.
2. **Plan:** at most 6 bullets (documents, sources, gaps).
3. **Tests first:** not applicable except commands: run each documented command and keep the output.
4. **Implement:** write the docs; delete anything you cannot verify.
5. **Verify:** every statement in `AS-BUILT.md` has a code path or evidence reference; every command ran.
6. **Self-review:** only listed files changed; no secret, signed URL or real data.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no marketing words, no "secure" or "compliant" claims.
- Standards for this stage: `§S13` (as-built, ADRs for deviations, handover pack contents), `§S3` (inventory, processors), `§S8` (SemVer, changelog), `§S9`.
- Do not build: features or fixes. Do not mark anything accepted, delivered or paid. Do not fill signatory, dates, payment received.
- No new dependency.
- Never edit `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md`, or `internal-files/`.
- Never edit, skip or loosen an existing test.
- No real data or secrets. Provider test versus live labels are mandatory.
- Protected files: none; new docs and `CHANGELOG.md` are human-reviewed.

## Acceptance (done means)
- [ ] `AS-BUILT.md` covers the six content areas with sources
- [ ] Dependency and licence list included; counsel questions listed
- [ ] `CHANGELOG.md` and README verified by running commands
- [ ] ADRs exist for each approved deviation
- [ ] Proposal for `HANDOVER.md` and `delivery.md` is a proposal only
- [ ] UV-09 fields are `[OWNER TO FILL]`
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts to verify a statement, remove it and list it as unverified.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs referenced, new dependencies (none), assumptions, open questions, human review focus (limitations section, data inventory, proposal list). Propose `docs(handover): add as-built documentation and changelog` and a PR description.

## Stop and ask if
A fact cannot be verified; evidence is `NOT RUN` but a document wants to say it passed; someone asks to describe the product as escrow, delivered or accepted.
