# 14 — Data model and migrations · UGC Vault

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; `_state/PLAN.md` approved
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (conceptual data model, state flow), `docs/architecture/ADR.md` ADR-002, both `INTEGRATION_CONTRACT_*.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S5, §S6, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** UV-01 (roles, scope), UV-02 (license fields), UV-04 (grant fields), UV-05 (dispute states) closed or approved assumption in `_state/SPEC-LOCK.md`. ADR-002 says exact constraints wait for UV-01 to UV-05.
**Human inputs needed:** approval of the entity assumptions (`User`, `Brand`, `Catalog`) and of status value lists
**Produces:** schema, first migration(s), synthetic seed script, schema tests. Applied migrations become protected afterwards.

## Role
A senior backend engineer modelling UGC Vault's catalog, purchase and delivery data in PostgreSQL.

## Context
- Entities from `ARCHITECTURE.md`: `Creator(id,businessId,name,status,approvedBy)`, `Submission(id,creatorId,title,description,previewKey,sourceKey,status,reviewReason,createdAt)`, `LicenseTerm(id,submissionId,version,usageText,priceMinor,currency,approvedBy)`, `CatalogItem(id,businessId,submissionId,licenseTermId,status,listedAt)`, `Purchase(id,catalogItemId,brandId,providerReference,amountMinor,currency,status,verifiedAt)`, `Delivery(id,purchaseId,grantTokenHash,expiresAt,status,issuedBy,revokedAt)`, `Dispute(id,purchaseId,status,reason,resolution,resolvedBy,createdAt)`, `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)`, `AuditEntry(actor,action,resource,timestamp,outcome)`.
- Not in the docs but required: an account/user table for sessions, a brand record, and catalog configuration (title, categories, visibility) for F1. Model them minimally as the approved assumptions say.
- All entities carry stable IDs, business scope and created/updated timestamps. Money is integer paise plus currency. Foreign keys prevent cross-agency, cross-creator, cross-brand and cross-purchase links.
- Unique provider purchase reference; unique provider event; one logical grant per purchase and file; idempotent delivery (`INTEGRATION_CONTRACT_STORAGE.md`).
- Version guards on purchase, delivery and dispute mutations (`ARCHITECTURE.md` state flow).
- Source keys and grant token hashes are private. No raw token column. No card data column of any kind.

## Task
Create the schema, reversible migrations and a synthetic seed:
- Tables and enums for the entities above plus the assumed account/brand/catalog configuration. Statuses from the approved state table in `_state/SPEC-LOCK.md` (submission, catalog item, purchase, delivery, dispute).
- DB constraints: unique `providerReference`, unique `(businessId, providerEventId)`, unique grant per `(purchaseId, fileKey)`, check constraints for positive `priceMinor` and `amountMinor`, currency from a closed set, status values from enums, foreign keys with sensible delete rules (no cascade delete of purchase evidence).
- A `version` integer on `Purchase`, `Delivery` and `Dispute`.
- Indexes on every foreign key and hot lookups: catalog list by `businessId` and status, purchases by `brandId`, deliveries by `purchaseId` and by `grantTokenHash`, disputes by `purchaseId`, submissions by `creatorId`.
- Timestamps `timestamptz` UTC.
- Seed: two synthetic agencies (to test cross-agency denial), approved and unapproved creators, listed and unlisted items, one pending and one verified purchase. Names and media keys obviously fake. No real data.

## Process
1. **Explore (read-only):** read the attached docs and the scaffold's DB setup.
2. **Plan:** at most 6 bullets (entity list incl. assumed ones, enums, constraints, risks). Ask if a gate is open.
3. **Tests first:** schema tests against a real disposable PostgreSQL: duplicate provider reference rejected, duplicate `ProviderEvent` rejected, cross-agency foreign key rejected, negative price rejected, second grant for the same purchase and file rejected, migration up and down. Show them failing.
4. **Implement** the schema, migrations and seed.
5. **Verify:** run migrate, down, migrate again; run format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no generic `data` or `item` columns, no unused columns.
- Standards for this stage: `§S6` (constraints mirror code, paise, UTC, opaque public IDs, indexes), `§S5` (migrations reversible and backward-compatible), `§S1` (no secrets, no raw tokens), `§S3` (store only fields in the data inventory; no creator payout or bank fields).
- Do not build: payout tables, escrow or ledger tables, split settlements, copyright-verification fields, multi-agency features, card or bank data.
- No new dependency beyond the ORM named in `_state/PLAN.md`.
- Never edit, skip or loosen an existing test.
- Seed and fixtures are synthetic only; never import a real export.
- Applied migrations are protected after this stage; later changes are new migrations.
- Disposable test databases only. Never run destructive SQL against anything else.

## Acceptance (done means)
- [ ] Every entity in `ARCHITECTURE.md` exists with its constraints; assumed entities are labelled in `_state/SPEC-LOCK.md`
- [ ] Schema tests above pass; migration down then up passes
- [ ] Indexes exist for every foreign key and listed hot lookup
- [ ] Seed runs on a fresh database and contains two agencies
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or real data in migrations or seed
- [ ] `_state/PROGRESS.md` updated; supports UV-X2 and UV-X1 later

## Failure budget
If a constraint test still fails after 3 focused attempts, stop and report. Do not drop the constraint.

## Output contract
Finish with a **verification report**: files changed, exact commands and results, case IDs supported (UV-F3-F duplicate reference, UV-X2), new dependencies (none expected), assumptions (enum values), open questions, human review focus (migrations, constraints, delete rules). Propose `feat(db): add schema and constraints` and a PR description.

## Stop and ask if
UV-01, UV-02, UV-04 or UV-05 have no approval; the owner has not approved the account/brand/catalog assumptions; a doc and the approved state table disagree; a field would store card or payout data.
