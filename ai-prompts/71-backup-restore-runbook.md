# 71 — Backup, restore drill and incident runbook · UGC Vault

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`; a staging database and private bucket with synthetic data exist
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` (backups, monitoring, incident runbook), `docs/handover/HANDOVER.md`, `docs/engineering/TESTING_STRATEGY.md` (staging smoke, restore), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S3, §S5, `_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** UV-02, UV-04, UV-05 (retention and dispute rules) closed or approved assumption for the retention numbers
**Human inputs needed:** the named backup and recovery owner on the client side; the approved retention periods; the approved alert channel; the Data Protection Board and affected-person notification contacts are the client's and counsel's to confirm
**Produces:** `docs/operations/RUNBOOK.md` (new file), backup and restore scripts, a recorded restore drill (staging), monitoring and alert configuration notes

## Role
A senior operations engineer writing and proving the backup, restore and incident procedures for UGC Vault.

## Context
- Ownership: the client agency owner or technical contact owns database and storage backups, payment-provider recovery and creator and brand retention (`DEPLOYMENT.md`).
- Proposed baseline until UV-02/04/05 close: daily encrypted PostgreSQL and private-bucket backups, seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. RPO/RTO are not sold as an SLA.
- Monitoring signals: payment verification failures, unverified releases, duplicate callback attempts, storage grant failures, public-access policy changes, database health, backup age; alerts go to one client-approved channel with no source media, signed URLs, buyer data or secrets.
- Incident cases in `DEPLOYMENT.md`: payment provider outage or expired credential; incorrect file release or public source exposure; dispute or refund mismatch; bad deploy or migration.
- Privacy baseline (`02-STANDARDS.md §S3`): the client must inform each affected person and the Data Protection Board without delay, detailed report within 72 hours; audit logs must answer what, when, how many, which data. Counsel confirms applicability.
- M3 needs "restore evidence" (`docs/product/SCOPE.md`).

## Task
1. Backup: scripts or host settings for daily encrypted database and bucket backups, seven daily copies, kept separately from production credentials. Document who owns them and where they live.
2. Restore drill on **staging only**: restore a backup into an isolated database and bucket copy, verify one representative record chain (submission, catalog item, purchase, delivery, dispute), verify grants are denied for revoked purchases, record start and end times and results. Run again after a schema change.
3. Runbook with a section per incident case in `DEPLOYMENT.md`, each with detection signal, immediate action, evidence to preserve (sanitised), who decides, how to resume, and the check that no duplicate purchase or grant occurred.
4. Breach section: steps to scope a personal-data incident from `AuditEntry` and logs (what, when, how many, which data), revoke grants and public access, preserve evidence, and the client's notification steps for counsel to confirm. State that nothing here is legal advice.
5. Monitoring: define each signal and where it is observed; document alert thresholds as proposals for the client to approve.
6. Record the secret rotation steps for `PAYMENT_SECRET_KEY`, `PAYMENT_WEBHOOK_SECRET`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`, `SESSION_SECRET`.
7. Hand the drill record to `55` (UV-X7).

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, the schema, `70` outputs.
2. **Plan:** at most 6 bullets (scripts, drill steps, risks). Ask if a gate or a contact is missing.
3. **Tests first:** write the drill checklist as executable checks (record counts, one chain integrity query, grant denial) and run them before the restore to see them fail on an empty target.
4. **Implement:** scripts and runbook text.
5. **Verify:** run the drill on staging, record results; run format, lint, tests for any code changes.
6. **Self-review:** no secret, signed URL or real personal data in the runbook or drill output.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: numbered steps a tired operator can follow; facts, not prose.
- Standards for this stage: `§S5` (backups drilled and recorded, rollback, alerting), `§S3` (breach readiness, retention, backups), `§S1` logging.
- Do not build: a managed disaster-recovery setup, multi-region replication, an SLA, automated breach notification.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Restore into isolated targets only. Never restore over staging data you were not told to replace, never touch production data or credentials.
- Do not claim an RPO or RTO; record measured drill times as observations.
- Protected files: none unless a scheduler or workflow is added and flagged.

## Acceptance (done means)
- [ ] Backup configuration documented with owner and seven-copy retention
- [ ] Restore drill executed on staging with recorded times and integrity checks
- [ ] Runbook covers all four incident cases and the breach section
- [ ] Monitoring signals and alert proposals listed
- [ ] Secret rotation steps listed
- [ ] No secrets or real data in outputs
- [ ] `_state/PROGRESS.md` updated; evidence handed to `55`

## Failure budget
After 3 focused failed attempts at the restore, stop and report. Do not mark the drill passed without a verified restore.

## Output contract
Finish with a **verification report**: files changed, commands and results with drill times, case IDs covered (UV-X7 restore), new dependencies, assumptions, open questions, human review focus (breach section, restore integrity check). Propose `docs(operations): add runbook and restore drill record` and a PR description.

## Stop and ask if
The backup owner is unnamed; retention is unapproved; a drill would need production data; any step could overwrite a live database.
