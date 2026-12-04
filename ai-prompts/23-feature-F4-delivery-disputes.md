# 23 — Feature F4: file release and manual disputes · UGC Vault

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3-checkout.md`; verified purchases exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F4, state rules), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT_STORAGE.md`, `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md` (refund/dispute row), `docs/engineering/TESTING_STRATEGY.md` (UV-F4), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S6, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** F1 files from `20-feature-F1-catalog.md`, F3 for state-machine and idempotency style
**Gate:** UV-03 (refund/chargeback handling), UV-04 (access, expiry, revocation, retry), UV-05 (dispute states, resolver, payout outside app) closed or approved assumption
**Human inputs needed:** approved TTL, refund access rule and dispute states from `_state/SPEC-LOCK.md`
**Produces:** delivery and dispute domain modules, grant issue and redeem functions, agency release/revoke/dispute screens, brand delivery screen, tests

## Role
A senior full-stack engineer building controlled file release and manual disputes for UGC Vault, imitating the F1 golden example.

## Context
- **F4** (`PILOT_SPEC.md`): agency operator approves release; worker generates private access; operator records dispute or refund outcome. Output a `Delivery` with private expiring access and a `Dispute` record when applicable.
- Validation: only verified, non-refunded purchases receive access; token scoped to purchase and file and expires; dispute or refund revokes or preserves access per the approved rule.
- Empty: no verified purchase means no access. Error: failed grant leaves the purchase verified but delivery retryable; revoked or expired access shows the approved recovery path.
- Permission: brand cannot access another purchase or source; creator cannot release paid content; worker cannot resolve disputes.
- State: `purchased → delivered_or_disputed` with delivered status or dispute status (`ARCHITECTURE.md`). Use the separate statuses approved in `_state/SPEC-LOCK.md`.
- `Delivery(purchaseId, grantTokenHash, expiresAt, status, issuedBy, revokedAt)`. Store token hashes only. Grants and retries are idempotent: one logical grant per purchase and file (`INTEGRATION_CONTRACT_STORAGE.md`).
- Disputes are manual, audited and never automatic escrow logic (`ADR-004`). Creator payouts happen outside the app.

## Task
Build vertically:
- Agency release approval for a verified purchase. After approval the worker function `issueGrant(purchase, file)` creates a `Delivery`: random token from the CSPRNG, store only its hash, TTL from `FILE_ACCESS_TTL_SECONDS`, scope to one purchase and one file. Retry with the same key returns the existing grant.
- `redeemGrant(token)`: hash and look up; check status, expiry, purchase verified and not refunded and not frozen by a dispute; return a short-lived storage URL from the `ObjectStore` port (fake in tests). Expired, revoked, wrong-scope and unknown tokens return the same denial; each denial is audited.
- Grant failure keeps the purchase verified and the delivery `retryable`; agency or worker retries. Never show "available" when the grant failed.
- Dispute: brand or agency opens, agency records resolution and outcome (refund or no refund) with reason; refund revokes grants; per the approved rule an open dispute suspends new grants. Resolver is the agency only; the worker cannot resolve.
- Brand screens: purchases with delivery status and download action. Agency screens: release queue, revoke, dispute list and resolution form. Creator sees disputes only if the approved rule permits.
- Every action uses version guards and writes `AuditEntry`.

## Process
1. **Explore (read-only):** read the attached docs, F1 and F3 anchors, auth guards, helpers.
2. **Plan:** at most 6 bullets (modules, files, tests, risks). Ask if a gate is open.
3. **Tests first** (from the docs):
   - UV-F4-P: verified, non-refunded purchase receives private expiring access to the approved file; delivery audited; dispute with refund revokes access; dispute with no refund restores it per rule.
   - UV-F4-F: unverified, refunded, other-brand purchases get no access; expired and revoked tokens denied; wrong purchase or file scope denied; failed grant is retryable; worker cannot resolve a dispute; creator cannot release paid content.
   - UV-X1 (delivery and dispute part): every legal and illegal transition.
   - UV-X2: delivery retry yields one logical grant. UV-X3: token expiry and scope; refund revocation.
   - Token is stored only as hash: assert no raw token in DB rows, logs or audit entries (UV-X6).
   Show them failing for the right reason first.
4. **Implement** the smallest change that passes. Inject clock and token source.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1 and F3, plain functions, domain names (`delivery`, `grant`, `dispute`).
- Standards for this stage:
  - `§S1` access control: deny by default, purchase and file scope, same denial for every failure reason; rate limit grant redemption.
  - `§S1` cryptography: CSPRNG token, hash only; no raw token ever logged or audited.
  - `§S1` file handling: private storage, short-lived URL, no source key to the client.
  - `§S6`: version guards, idempotent grant, UTC timestamps.
- Do not build: automated refunds through the provider, automated creator payouts, escrow release logic, chargeback webhooks beyond what UV-03 approves, watermarking, DRM, download analytics.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Real signed URLs never appear in fixtures or logs.
- Protected files: none.

## Acceptance (done means)
- [ ] UV-F4-P and UV-F4-F pass at unit and integration level; IDs in test names
- [ ] UV-X1 delivery/dispute transitions, UV-X2 and UV-X3 pass
- [ ] Raw tokens never persisted, logged or audited
- [ ] Every denial returns the same response shape and is audited
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only F4 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on one check, stop and report. Do not relax a denial.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions (TTL, dispute rule), open questions, human review focus (grant, redeem, revocation, dispute authorisation tests). Propose `feat(delivery): add expiring file grants and manual disputes` and a PR description.

## Stop and ask if
UV-04 or UV-05 is unapproved; the rule for open disputes is ambiguous; an implementation would give the worker or creator a power the docs deny; a real storage credential is required.
