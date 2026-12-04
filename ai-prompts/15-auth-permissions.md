# 15 — Authentication and permissions · UGC Vault

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `14-data-model.md`; schema and seed exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (roles), `docs/architecture/ADR.md` ADR-003, `docs/architecture/ARCHITECTURE.md` (security model), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S4, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** UV-01 closed or approved assumption (roles, creator approval, account provisioning)
**Human inputs needed:** approval of the auth library and the invitation flow assumption
**Produces:** auth module, session handling, role and scope guards, login screen, denial-path tests

## Role
A senior security-minded engineer implementing agency, creator and brand authorization for UGC Vault.

## Context
- Roles (`PILOT_SPEC.md` §2): **agency** approves creators and content, manages catalog and license terms, reviews purchases and disputes, releases and revokes files. **Creator** submits previews, files and license terms, views own submissions; cannot publish, access others' files or release paid content. **Brand** browses listed previews, buys, accesses own purchased files only. **Worker** processes approved payment callbacks and generates private access; cannot approve content, verify its own payment or resolve disputes. **Anonymous** sees only explicitly public listed previews.
- "One maintained auth mechanism with secure sessions and agency-scoped authorization" (ADR-003). No public signup by default (`docs/product/PRD.md`).
- Every creator, submission, catalog, purchase, delivery and dispute query checks agency and role scope (`ARCHITECTURE.md`).
- The worker is a service identity, not a person with a password.
- Denied attempts are audited (`AuditEntry`).

## Task
- Choose and wire the maintained auth library recorded in `_state/SPEC-LOCK.md`. Passwords with Argon2id (bcrypt only if the stack lacks it). Session cookies `HttpOnly`, `Secure`, `SameSite`, rotate on login, server-side logout. CSRF protection for cookie-authenticated mutations. Rate limit login and other abusable endpoints.
- Account provisioning per the approved assumption (agency invites creators and brands; no open signup).
- A single authorisation module: `can(actor, action, resource)` style plain functions plus a thin guard used by every route handler and server action. The default is deny. Scope by agency id on every query helper.
- A worker identity for callbacks and grant generation with only the capabilities listed above.
- Login screen and error states following `§S4`: labelled fields, paste allowed, text errors.
- Audit entries for login failure and access denied (no credentials or tokens in them).

## Process
1. **Explore (read-only):** read the attached docs and the schema. Find the closest existing code to imitate.
2. **Plan:** at most 6 bullets (library, guard shape, rate limit store, risks). Ask if a gate is open.
3. **Tests first (from the docs, not the implementation):** a role × action matrix: creator cannot approve or list, cannot read another creator's source; brand cannot read another brand's purchase, cannot mark paid; worker cannot approve content or resolve disputes; anonymous cannot reach agency, creator or brand routes; cross-agency access denied using the two seeded agencies; missing session returns 401, wrong role 403. Add login rate-limit and CSRF tests. Show them failing.
4. **Implement** the minimum that passes.
5. **Verify:** run format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*; check no secret or session value is logged.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, no class-based policy framework, domain names.
- Standards for this stage: `§S1` access control (deny by default, server-side), authentication and sessions (L2), abuse limits; `§S4` login form; `§S9`.
- Do not build: public signup, social login, password-less magic links, multi-agency admin, role editing UI, SSO.
- No new dependency beyond the auth library and rate-limit helper named in `_state/PLAN.md`; verify name, age, licence first.
- Never edit, skip or loosen an existing test.
- Never log passwords, session IDs, tokens or full emails.
- Seed users are synthetic; passwords come from `.env.example`-style fake values.
- Protected files: no change to CI or lint config.

## Acceptance (done means)
- [ ] Role × action denial matrix passes for every role against every forbidden action in `PILOT_SPEC.md` (supports UV-X5, UV-F1-F … UV-F4-F)
- [ ] Cross-agency access is denied in tests with two agencies
- [ ] Sessions rotate on login and logout invalidates server-side
- [ ] CSRF and login rate limit tests pass
- [ ] Denied attempts create `AuditEntry` rows without secrets
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check fails after 3 focused attempts, stop and report. Do not weaken a guard to pass a test.

## Output contract
Finish with a **verification report**: files changed, exact commands and results, case IDs covered, new dependencies (library name, age, licence), assumptions, open questions, human review focus (guards, session config, tests added). Propose `feat(auth): add session auth and role guards` and a PR description.

## Stop and ask if
UV-01 is unapproved; the library is not maintained or is under 30 days old; account provisioning would require public signup; any role needs a permission the docs do not give it.
