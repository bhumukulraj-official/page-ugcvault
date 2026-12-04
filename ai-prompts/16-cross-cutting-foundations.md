# 16 — Cross-cutting foundations · UGC Vault

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `14-data-model.md`, `15-auth-permissions.md`. This must be complete before any `20+` prompt.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S5, §S6, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** none
**Produces:** logger with redaction, request ID, error envelope, health endpoints, security headers, validation helpers, idempotency and version-guard helpers, injectable clock and ID source, audit writer

## Role
A senior engineer building the shared plumbing that F1–F4 will reuse, for a Next.js and PostgreSQL app.

## Context
- Logs must never contain secrets, tokens, source keys, signed URLs, provider payloads, buyer or creator personal fields (`docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`).
- `AuditEntry(actor,action,resource,timestamp,outcome)` is appended for review, payment, delivery, dispute and denied attempts (`ARCHITECTURE.md`).
- Duplicate provider callbacks and delivery retries must not create duplicates, and mutations on purchase, delivery and dispute use version or transaction guards.
- Monitoring signals named in `DEPLOYMENT.md`: payment verification failures, unverified releases, duplicate callback attempts, storage grant failures, public-access policy changes.
- The docs give no health path: the baseline requires liveness and readiness.
- Tests need a fake clock, fake ID source and fake randomness (`02-STANDARDS.md §S7`).

## Task
Create once, so features do not reinvent:
1. Env access wrapper using the validated schema from `12`.
2. Structured JSON logger to stdout with level, timestamp, request ID and a redaction list (secrets, authorization headers, cookies, grant tokens, signed URLs, storage keys, provider payload bodies, email and phone fields).
3. Request ID creation and propagation.
4. Error envelope (`code`, `message`, optional `details`) and status mapping: 400/422, 401, 403, 404, 409 (stale version or invalid transition), 429. Generic message to the user, detail in logs only.
5. Liveness and readiness endpoints (readiness checks the database; it must not expose versions or secrets).
6. Security headers: HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions; explicit CORS allow-list.
7. Validation helper wrapping the schema library chosen in the plan; shared by client and server where possible.
8. Idempotency helper (unique-key insert that returns the existing row) and a version-guard helper (update where version matches, otherwise 409).
9. Injectable clock and ID/token generator; tests use fakes. Token generator uses a CSPRNG and returns a hash for storage.
10. `writeAudit` function used by later prompts. Redacts fields before insert.
11. Pagination helper with a hard maximum.

## Process
1. **Explore (read-only):** read the scaffold, env schema, auth module.
2. **Plan:** at most 6 bullets (modules, redaction list, risks).
3. **Tests first:** logger redacts each listed field (UV-X6); error envelope hides internals; version guard returns 409 on stale write; idempotency helper returns the same row for a repeated key; health endpoints respond and leak nothing; headers present; clock and ID fakes deterministic. Show them failing.
4. **Implement** the smallest versions.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** every file not in *Produces*; unused exports removed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small plain functions, no logging framework wrappers beyond what is needed, no dependency-injection container.
- Standards for this stage: `§S1` headers, errors, logging, cryptography; `§S5` logs, health, timeouts; `§S6` envelope, idempotency, version guards; `§S7` determinism.
- Do not build: feature endpoints, metrics backends, alert delivery, tracing platforms, admin UIs.
- No new dependency unless named in `_state/PLAN.md` (a logger is allowed only if planned).
- Never edit, skip or loosen an existing test.
- Do not log full request bodies. Do not write any real data to fixtures.
- Protected files: none changed unless the plan names one.
- Every outbound call helper added here sets a timeout.

## Acceptance (done means)
- [ ] Redaction tests cover each field in task item 2 (supports UV-X6)
- [ ] Version guard and idempotency tests pass (supports UV-X2)
- [ ] Health endpoints work and leak nothing
- [ ] Security headers present on responses
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No unused helpers; each is used or named by a later prompt
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on the same check, stop and report. Do not skip a redaction case.

## Output contract
Finish with a **verification report**: files changed, exact commands and results, case IDs supported (UV-X6, UV-X2), new dependencies, assumptions, open questions, human review focus (logger redaction list, header config, guards). Propose `feat: add logging, errors, health and guards` and a PR description.

## Stop and ask if
A helper would need a dependency outside the plan; the redaction list conflicts with a doc; any shared helper would change an applied migration.
