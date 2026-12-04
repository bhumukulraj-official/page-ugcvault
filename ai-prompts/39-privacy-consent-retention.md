# 39 — Privacy, consent and retention · UGC Vault

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2-submissions.md`, `23-feature-F4-delivery-disputes.md`, `35-background-work.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model, entities), `docs/operations/DEPLOYMENT.md` (backups, retention variables), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S3, §S1, §S5, `_state/SPEC-LOCK.md`
**Anchor:** the F2 ownership-confirmation and license acceptance code
**Gate:** UV-02 (ownership confirmation, license, retention), UV-04, UV-05 (dispute and refund retention) closed or approved assumption. Minors (open): if creators or depicted persons may be minors, stop and ask.
**Human inputs needed:** approved retention periods; counsel-reviewed notice and consent wording; the grievance contact
**Produces:** data inventory input for `72`, consent and license-acceptance records, notice screen, rights handling (access, correction, erasure), retention job, tests

## Role
A senior engineer adding the technical privacy hooks for UGC Vault. You build measures and flag items for the client's counsel. You never claim compliance.

## Context
- Personal data in this product: agency operator and user accounts, creator names and status, brand names and accounts, purchase history and buyer reference, dispute reasons and resolutions, audit entries. Creator payout details are **not** held (payouts happen outside the app, UV-05). Data-subject kinds: creators, brands, agency staff.
- Source media may depict people. Whether it may depict minors is a UV-02 license question for counsel; the docs are silent. Treat as an owner gate.
- DPDP baseline (`02-STANDARDS.md §S3`): clear notice, affirmative consent with no pre-ticked boxes, consent record (who, purpose, notice version, timestamp, channel), withdrawal as easy as giving, access, correction and erasure, grievance contact, retention schedule, security logs retained as the rules require with no personal data in them.
- `RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` exist as env names; proposed backups are seven daily copies; submission, license, purchase, delivery, dispute and refund retention need written agreement (`DEPLOYMENT.md`).
- Logs, exports and audit entries redact tokens and buyer or creator fields (`ARCHITECTURE.md`).

## Task
- Consent and acceptance records: creator ownership confirmation and license acceptance stored with creator, purpose, license version, notice version, timestamp, channel. Brand acceptance of license terms at checkout stored the same way.
- Notice page and acceptance screens in plain language: data collected, purpose, withdrawal, rights, grievance contact. No pre-ticked boxes. Text comes from the owner or counsel; use clearly marked placeholders where it is missing.
- Rights handling: agency-operated access, correction and erasure workflow for creator and brand records. Erasure removes or anonymises personal fields but keeps purchase, dispute and audit evidence that the approved retention rule requires, with a recorded reason.
- Withdrawal: a creator withdrawing consent for a submission delists it and stops further processing the consent covered, per the approved rule; purchased licenses already granted follow the approved rule.
- Retention job (built on the `35` runner): deletes or anonymises records past `RETENTION_DAYS` per entity as approved, deletes the matching private objects through `ObjectStore`, writes `AuditEntry`. Dry-run mode by default.
- Data inventory export (internal document generator or a doc stub) listing fields, purposes, processors, retention; fed to `72`.
- Verify logs and audit entries contain no personal fields (extend the `16` redaction test).

## Process
1. **Explore (read-only):** read the data model, F2 consent code, the `35` runner.
2. **Plan:** at most 6 bullets (records, jobs, rights flow, risks). Ask if a gate is open.
3. **Tests first:** consent record created with every field; no pre-ticked box; withdrawal stops processing; erasure anonymises personal fields but keeps evidence; retention job dry-run lists, real run deletes; objects removed; logs and audit entries free of personal fields (UV-X6); another creator or brand cannot read or erase someone else's data. Show them failing.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, domain names, minimal fields.
- Standards for this stage: `§S3` (all items above), `§S1` data protection and logging, `§S5` backups and retention.
- Do not build: analytics or tracking, behavioural profiling, a cookie banner beyond essential cookies (unless the owner asks), marketing consent, automated legal text generation, automated breach notification.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Synthetic personal data only. No claim that the product "is compliant". Wording needing review is marked `[FOR COUNSEL REVIEW]`.
- Protected files: none.

## Acceptance (done means)
- [ ] Consent and acceptance records exist for creator and brand actions; tests pass
- [ ] Rights workflow works for access, correction, erasure with evidence retained
- [ ] Retention job has dry-run and tests; objects deleted with records
- [ ] Logs and audit entries contain no personal fields (UV-X6)
- [ ] Items for counsel are listed in `_state/PROGRESS.md` decisions
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts, stop and report. Do not weaken erasure or retention to pass a test.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered (UV-X6, UV-F2-P consent part), new dependencies, assumptions (retention periods), open questions, human review focus (erasure and retention logic, notice text placeholders). Propose `feat(privacy): add consent records, rights and retention job` and a PR description.

## Stop and ask if
Retention periods are unapproved; minors may be involved; counsel text is missing for a notice; erasure would destroy purchase or dispute evidence without an approved rule.
