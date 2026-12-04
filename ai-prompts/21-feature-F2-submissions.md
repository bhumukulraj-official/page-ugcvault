# 21 — Feature F2: approved creator preview submission · UGC Vault

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1-catalog.md`; F1 merged and green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F2, state rules), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT_STORAGE.md`, `docs/engineering/TESTING_STRATEGY.md` (UV-F2), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S3, §S4, §S6, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20-feature-F1-catalog.md` (imitate their structure, naming, tests, handlers)
**Gate:** UV-01 (creator approval), UV-02 (license terms, file limits, ownership confirmation) closed or approved assumption
**Human inputs needed:** the approved file type and size limits and license field list from UV-02
**Produces:** submission domain module and state machine, `ObjectStore` port plus in-memory test fake, creator dashboard and upload form, agency review queue, `reviewed → listed` action, tests

## Role
A senior full-stack engineer building creator submissions and agency review for UGC Vault, imitating the F1 golden example.

## Context
- **F2** (`PILOT_SPEC.md`): creator submits; agency reviews. Input preview file, source file, title/description, license/usage terms and creator confirmation. Output a `Submission` in `submitted`, then `reviewed`/`listed` or rejected with reason.
- Validation: preview and source type and size limits, required license terms, private source storage, safe text; agency approval before listing.
- Empty: creator dashboard with upload action. Error: invalid or oversize file, or missing license, leaves the submission unlisted with a retryable error.
- Permission: creator cannot approve or list, or access another creator's source; brand and anonymous cannot access source.
- State rules: `submitted → reviewed`; approval lists `reviewed → listed`; rejection returns to the creator with a reason and no public visibility.
- `LicenseTerm(version, usageText, priceMinor, currency, approvedBy)` is versioned; content license terms are explicit (`ARCHITECTURE.md`). Copyright verification is not claimed.
- Storage contract: private objects, idempotent upload keys scoped to submission and file, checksum evidence, bounded retries, no false "available" state (`INTEGRATION_CONTRACT_STORAGE.md`).

## Task
Build vertically:
- `Submission` domain module with an explicit transition function: legal transitions `submitted → reviewed`, `reviewed → listed`, rejection from `submitted` (and `reviewed` if the approved state table allows) with a required reason; every other transition returns a typed error.
- Creator flow: upload preview and source through the `ObjectStore` port (put by opaque key, return checksum), enter title, description, license text and price, tick the ownership confirmation (stored with timestamp and license version, no pre-ticked box). Only creators with `approved` status may submit.
- Agency review queue: approve to `reviewed`, list (creates the `CatalogItem` and links the `LicenseTerm`), or reject with reason. Audit every action.
- Creator dashboard shows own submissions and statuses. Rejected submissions show the reason.
- `ObjectStore` port with an in-memory fake used in tests. The real adapter arrives in `31`; stricter content sniffing arrives in `33`.
- Preview URLs are exposed only after listing and only through the visibility function from F1.

## Process
1. **Explore (read-only):** read the attached docs, the F1 anchor, the auth guards. Imitate F1.
2. **Plan:** at most 6 bullets (modules, files, tests, risks). Ask if a gate is open.
3. **Tests first:** failing tests per rule:
   - UV-F2-P: approved creator uploads valid preview, source and license; agency reviews and lists it; the item appears in the catalog; rejection returns the reason and no public visibility.
   - UV-F2-F: oversize or wrong-type file leaves the submission unlisted with a retryable error; missing license or missing ownership confirmation is rejected; a creator cannot approve, list, or read another creator's source; brand and anonymous cannot read source keys; an unapproved creator cannot submit.
   - UV-X1 (submission part): every legal and illegal transition (property-style over all state pairs).
   - Upload retry with the same key returns the same object and creates no second submission.
   Show them failing for the right reason first.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1, plain functions, domain names (`submission`, `licenseTerm`, `catalogItem`).
- Standards for this stage:
  - `§S1` file handling: opaque keys, private source, size and type checks, never trust client MIME; access control per role.
  - `§S1` input: all text validated and rendered as text.
  - `§S3`: ownership confirmation is an explicit affirmative action stored with the license version; collect only fields in the data inventory.
  - `§S4`: upload form labelled, errors announced, button alternative to drag and drop.
  - `§S6`: idempotent upload keys, version on review actions.
- Do not build: purchases, payments, delivery, copyright or content-ID checks, video transcoding, malware scanning (owner decision), public creator signup, creator payout details.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- No real media in fixtures; use tiny synthetic bytes.
- Protected files: none.

## Acceptance (done means)
- [ ] UV-F2-P and UV-F2-F pass; UV-X1 submission transitions exhaustively tested
- [ ] Source keys never appear in responses to creators other than the owner, brands, anonymous, or in logs
- [ ] Ownership confirmation and license version stored for each submission
- [ ] Test names embed case IDs; levels are unit and integration
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only F2 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on one check, stop and report. Do not loosen a limit or a test.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions (limits from UV-02), open questions, human review focus (state machine, permission tests, upload handling). Propose `feat(submissions): add creator submissions and agency review` and a PR description.

## Stop and ask if
UV-02 limits or license fields are unapproved; the doc is silent on whether a creator can edit after rejection (propose the conservative default: create a new version, ask); implementation would require real storage credentials; a change would list an unreviewed submission.
