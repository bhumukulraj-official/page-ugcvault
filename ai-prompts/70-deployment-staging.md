# 70 — Deployment to staging · UGC Vault

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `55-test-evidence-register.md`, `61-security-review.md`, `63-supply-chain-and-license-audit.md`; the branch is green
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, both `docs/architecture/INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S5, §S10, `_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** UV-03 (provider) and UV-04 (storage access) closed; accounts exist. **Production is out of scope for this prompt.**
**Human inputs needed:** a staging host with HTTPS, a staging PostgreSQL database, a private staging bucket with public access blocked, provider **test** keys and webhook secret placed by you in the host's secret store; the staging callback URL registered at the provider
**Produces:** deployment notes and scripts, staging smoke script, rollback step, filled staging section of the evidence (via `55`)

## Role
A senior release engineer deploying UGC Vault to a staging environment that mirrors production.

## Context
- Runbook (`DEPLOYMENT.md`) proposes: pin Node.js and dependencies; `npm ci`; `npm test`; `npm run build`; provision PostgreSQL and a private bucket with public access blocked; back up before migration; apply `npx prisma migrate deploy` (proposed); deploy staging with `npm run start` behind HTTPS; configure the payment test webhook; run F1–F4 smoke and failure cases. Use the real commands from `AGENTS.md`.
- Staging smoke list: unapproved creator or content, invalid file or license, unverified or mismatched payment, duplicate callback, cross-brand purchase, expired or revoked grant, dispute or refund.
- Then verify: one agency-approved catalog entry, one creator submission, one provider-hosted test purchase, one private file delivery; replay callbacks and grants and confirm no duplicate purchase or delivery; confirm an unverified purchase gets no file and no source URL is public.
- Separate synthetic development, staging and production agencies, databases, payment accounts and private buckets.
- Rollback: keep the previous release; schema rollback may need a forward fix or restore.
- Production deployment needs client approval and the written escrow-to-checkout re-scope (UV-07): that is a human task.

## Task
1. Document and script the staging deploy using the commands in `AGENTS.md` and the env list in `.env.example`; secrets are set by the human in the host's store, never in the repo.
2. Order: back up, migrate (separate step, backward-compatible), deploy, health and readiness check, smoke.
3. Write a smoke script that runs the staging smoke list and the four verification steps above with test-mode credentials, producing sanitised output (provider reference ids, grant scope and expiry, outcomes).
4. Check the bucket is not publicly readable and an unauthenticated request for a source key fails.
5. Check monitoring signals exist and appear in staging logs: payment verification failures, unverified releases, duplicate callback attempts, storage grant failures, backup age (set up in `71`).
6. Write the rollback procedure with the migration caveat.
7. Record versions: app version, migration id, license, payment, storage and dispute rule values (not secrets).
8. Hand outputs to `55` for staging evidence (UV-X7 part).

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, `AGENTS.md`, `.env.example`, CI.
2. **Plan:** at most 6 bullets (steps, scripts, risks). Ask if a gate or an account is missing.
3. **Tests first:** write the smoke script's checks first and run them against local fakes to see them fail where behaviour is missing.
4. **Implement:** the scripts and notes; the human performs the actual host steps if the sandbox cannot.
5. **Verify:** run the smoke on staging with test mode; record outputs.
6. **Self-review:** confirm no secret or signed URL is in outputs.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts plain and readable; no hidden admin endpoints.
- Standards for this stage: `§S5` (twelve-factor config, migrations as a separate step, rollback, graceful shutdown, JSON logs), `§S10` (test mode only), `§S1` secrets.
- Do not build: production deployment, DNS changes, live provider activation, auto-scaling, extra environments.
- Agents may deploy to staging with test credentials only. Humans do: production credentials, DNS, provider live switch, KYC.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Never run destructive commands against a database that is not a disposable or staging one you were told to use. Never print secrets.
- Protected files: Dockerfile or compose and workflows only if the plan names them; flag them.

## Acceptance (done means)
- [ ] Staging deploy steps are scripted and documented using real commands
- [ ] Migration ran as its own step with a pre-migration backup recorded
- [ ] Smoke script run on staging: all listed failure cases and the four verification steps recorded
- [ ] Source key is not publicly readable
- [ ] Replayed callback and grant produce no duplicates
- [ ] Rollback procedure written
- [ ] No secrets in repo or output; `_state/PROGRESS.md` updated; UV-X7 staging smoke data handed to `55`

## Failure budget
After 3 focused failed attempts at a step, stop and report. Do not mark a smoke item passed that did not run.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered (UV-X7 part, UV-F3, UV-F4 on staging), new dependencies, assumptions, open questions, human review focus (deploy scripts, bucket policy, secret handling). Propose `ci(deploy): add staging deploy and smoke steps` and a PR description.

## Stop and ask if
A production credential or live key is mentioned; staging lacks HTTPS or a private bucket; a migration is not backward-compatible; any step would touch production or real creator or brand data.
