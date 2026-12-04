# 20 — Feature F1: single-agency creator content catalog · UGC Vault

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `16-cross-cutting-foundations.md` (and `14`, `15`); auth, schema and helpers exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F1, roles), `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (UV-F1), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S4, §S6, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. Your result becomes the golden example, so keep it clean, idiomatic and typical of how this codebase should look.
**Gate:** UV-01 closed or approved assumption (roles, creator approval, catalog visibility)
**Human inputs needed:** none beyond the approved UV-01 assumption
**Produces:** catalog domain module, creator approval management, catalog setup screens and routes, public/brand catalog view, tests for UV-F1-P and UV-F1-F

## Role
A senior full-stack engineer building the agency catalog and creator approval list for UGC Vault.

## Context
- **F1** (`PILOT_SPEC.md`): actor agency operator; input catalog title/description, categories, visibility and approved creator list; output an agency-scoped catalog with listed/approved content only.
- Validation: required fields and lengths, agency scope, visibility; only approved submissions can be listed.
- Empty state: no approved content shows an empty catalog and a creator-submission action.
- Error state: invalid config preserves safe values and shows field errors; unapproved content is not listed.
- Permission failure: creator, brand and anonymous cannot manage the catalog or see unlisted content; cross-agency access is denied.
- Creator records carry `status` and `approvedBy`; only approved creators may submit (F2 depends on this). `CREATOR_APPROVAL_REQUIRED=true`.
- Public routes show only explicitly public, listed previews; never a source key.
- This slice runs before submissions exist, so it builds the listing *query* and the visibility rule. The `reviewed → listed` action that creates a `CatalogItem` belongs to F2 (`21`).

## Task
Build, vertically (data → logic → API → UI → tests):
- Catalog configuration: title, description, categories, visibility (per the approved UV-01 assumption), agency scope.
- Creator approval list: agency invites, approves and revokes creators; status recorded with `approvedBy`; audited.
- A pure function `visibleCatalogItems(viewer, items)` (or equivalent) that returns only `listed` items the viewer's role may see; the single place the rule lives. Used by every catalog read.
- Agency screens: catalog setup form, approved creator list. Brand and public screens: catalog list with empty state. Mobile-first, keyboard-accessible.
- Route handlers or server actions are thin: validate → authorize → call the domain function → return the envelope.

## Process
1. **Explore (read-only):** read the attached docs, auth module, helpers from `16`. Find the closest existing code to imitate (none for the first feature: choose clean, minimal patterns).
2. **Plan:** at most 6 bullets (modules, files, tests, risks). Ask if a gate is open.
3. **Tests first:** write failing tests, one per rule:
   - UV-F1-P: agency creates a catalog; only approved, listed items appear for brand and public viewers (unit for the visibility function; integration for the query and routes).
   - UV-F1-F: invalid title or description length shows field errors and keeps safe values; unapproved or rejected item not listed; creator, brand, anonymous cannot create or edit the catalog; cross-agency item and cross-agency access denied; empty catalog shows empty state.
   - Creator approval and revocation are audited; an unapproved creator cannot be selected as submitter (assert at domain level).
   Show them failing for the right reason before any implementation.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff:** remove anything unrequested. List every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, plain functions, thin handlers, comments only for case IDs and non-obvious rules (`// UV-F1: only listed items reach brands and public`).
- Standards for this stage:
  - `§S1` access control: deny by default, agency scope on every query; creators, brands and anonymous never reach catalog management.
  - `§S1` input: schema validation on every field; output encoded; no source key in any catalog payload.
  - `§S4`: labelled fields, text errors with suggestion, keyboard operation, empty state announced.
  - `§S6`: envelope, pagination cap on the catalog list, paise only if prices are displayed (read from `LicenseTerm`).
- Do not build: submissions or listing action (F2), purchases (F3), search engines, recommendation, multi-agency, public creator signup, creator payouts.
- No new dependencies unless the plan names them.
- Never edit, skip or loosen an existing test.
- Do not expose creator personal fields on public pages beyond approved public profile name.
- Protected files: none.

## Acceptance (done means)
- [ ] UV-F1-P and UV-F1-F pass at unit and integration level, test names embed the IDs
- [ ] The visibility rule exists in one function and every catalog read uses it
- [ ] Denials for creator, brand, anonymous, cross-agency tested and audited
- [ ] Empty and error states render with accessible labels (axe run deferred to `56`)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only F1 work
- [ ] No source key or personal field in responses or logs
- [ ] `_state/PROGRESS.md` updated (prompt status, case IDs)

## Failure budget
If the same check fails after 3 focused attempts, or progress stalls, stop. Report what you tried and your hypothesis. Do not weaken a test or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: visibility function, guards, tests added. Mark this slice as the **golden example** in `_state/PROGRESS.md`. Propose `feat(catalog): add agency catalog and creator approval` and a PR description.

## Stop and ask if
UV-01 is not closed or approved; the doc does not say who sees `listed` items by default; implementing F1 needs a submission or purchase feature; any need to expose a source file.
