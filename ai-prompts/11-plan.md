# 11 — Build plan · UGC Vault

**Stage:** Start
**Mode:** Plan  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `_state/SPEC-LOCK.md` exists with owner answers or approved assumptions
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, both `INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none yet
**Gate:** UV-01…UV-05 closed or with an approved assumption in `_state/SPEC-LOCK.md`; if not, stop
**Human inputs needed:** approval of this plan before any code is written
**Produces:** only `_state/PLAN.md`

## Role
A staff engineer planning thin vertical slices for UGC Vault's four features on Next.js + PostgreSQL.

## Context
- Feature order in the suite: foundations `12`–`16`, then F1 catalog (`20`), F2 submissions (`21`), F3 checkout (`22`), F4 delivery and disputes (`23`), then real adapters `30`/`31`, payment and file hardening `32`/`33`, background work `35`, UI pass `38`, privacy `39`.
- F1's result becomes the golden example (`PILOT_SPEC.md` §2, `01-AGENT-RULES.md`).
- Two ports are built with test fakes first: `PaymentGateway` and `ObjectStore`. Real adapters follow in `30` and `31`.
- Integrity rules to plan around: duplicate callbacks and grant retries cannot create duplicates (`ARCHITECTURE.md` state flow); version or transaction guards on purchase, delivery and dispute mutations.
- Case IDs: UV-F1…UV-F4 (P/F) and UV-X1…UV-X7 (`00-PLAYBOOK.md` §3).
- Budget and gates: ₹35,000; M1 scope feasibility, M2 reviewable pilot, M3 handover (`docs/product/SCOPE.md`).

## Task
Write `_state/PLAN.md` with:
1. **Slices.** For each of F1–F4 and each later prompt: data → logic → API → UI → tests, with files or modules, the case IDs it must prove, and a "done" check. Each slice is independently shippable. Slice order matches the suite. Sub-split any slice that would touch more than about 15 files.
2. **Module layout** decided from the approved stack assumptions: where domain logic (plain functions), route handlers, server actions, ports, fakes, schema and tests live. Keep framework glue thin.
3. **Dependency list.** Each package named with its purpose. Everything not listed needs approval later (`02-STANDARDS.md §S2`). Prefer the standard library. Do not list versions.
4. **Gate map.** For each slice, which UV decisions it needs and whether they are closed or assumed.
5. **Milestone mapping.** Which slices complete M1, M2, M3 evidence.
6. **Risks and unknowns** and which prompt resolves each.
7. **Conventions** the scaffold must fix: test runner, naming of tests with case IDs, branch naming `feat/<case-or-feature>-<slug>`.

## Process
1. **Explore (read-only):** read the attached docs and `_state/SPEC-LOCK.md`. No repository exists yet beyond docs.
2. **Plan:** reply with at most 6 bullets (slice order, layout, dependency list, risks).
3. **Draft** `_state/PLAN.md`.
4. **Verify:** each case ID appears in at least one slice. Each approved assumption is reflected.
5. **Self-review:** only `_state/PLAN.md` changed. Then stop and wait for human approval.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small slices, plain modules, domain vocabulary.
- Standards for this stage: `§S2` (every dependency named), `§S6` (idempotency and version guards planned), `§S9`.
- Do not build: escrow, payouts, marketplace features, copyright verification, native apps, multi-agency, public creator signup.
- No dependency may be added by the plan without a one-line reason and licence check noted as to-do for `63`.
- Do not write code, configs or tests. Do not edit `docs/`.
- Do not resolve a UV decision silently; carry it as an assumption.
- Do not change protected files.

## Acceptance (done means)
- [ ] Every F1–F4 slice lists data, logic, API, UI and tests with case IDs
- [ ] UV-X1…UV-X7 each have an owning slice
- [ ] Dependency list is short and justified
- [ ] Gate map matches `_state/SPEC-LOCK.md`
- [ ] Only `_state/PLAN.md` changed
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the layout cannot be decided after 3 attempts because of an open stack choice, stop and ask the owner. Do not default silently.

## Output contract
Finish with a **verification report** (files changed, commands run, case IDs mapped, new dependencies planned, assumptions, open questions, human review focus: dependency list and slice order). Propose a Conventional Commit message (`docs(state): add build plan`) and a PR description.

## Stop and ask if
UV-01…UV-05 have neither closure nor an approved assumption; the stack assumptions are unapproved; a slice would need a feature outside `docs/product/SCOPE.md`.
