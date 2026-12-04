# 32 — Payments end-to-end hardening · UGC Vault

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3-checkout.md`, `23-feature-F4-delivery-disputes.md`, `30-integration-payment.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F3, F4, UV-06, UV-07), `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/engineering/TESTING_STRATEGY.md` (payment and access checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S10, §S1, §S6, `_state/SPEC-LOCK.md`
**Anchor:** the F3 files from `22-feature-F3-checkout.md`
**Gate:** UV-03 closed; UV-05 (payout outside app, dispute rule) closed or approved assumption; UV-07 written client sign-off noted in `_state/SPEC-LOCK.md` (needed before any production use)
**Human inputs needed:** provider test account (same as `30`); the owner's approved wording for checkout and receipt text
**Produces:** a payment sweep: remaining S10 gaps closed, manual verification and reconciliation paths, wording checks, extra tests. No new feature.

## Role
A senior payments-aware engineer closing the gaps between F3, the provider adapter and the S10 baseline for UGC Vault.

## Context
- This is a sweep over what `22` and `30` built. It does not rebuild F3. Boundary: F3 owns the purchase flow with a fake; `30` owns the real adapter; this prompt proves they are safe together.
- Standard provider-hosted capture is **not escrow**; there is no custodial escrow, split settlement or automated creator payout (`PILOT_SPEC.md` UV-06; ADR-001, ADR-004).
- Amount and currency come from the database (`LicenseTerm.priceMinor`, currency from `PAYMENT_CURRENCY`); `PAYMENT_AMOUNT_CHECK_RULE` governs comparison.
- A brand can never mark paid. Operator manual verification is allowed and recorded. Provider unavailable, signature failure or mismatch leaves the purchase unverified and no file is released.
- Monitoring signals: payment verification failures, unverified releases, duplicate callback attempts (`DEPLOYMENT.md`).
- Incident: provider outage or expired credential means stop release, preserve pending purchases, replay verification idempotently (`DEPLOYMENT.md`).

## Task
1. Audit and fix: every code path that sets a purchase to verified goes through one function. Search for any other writer.
2. Add a reconciliation script or admin action that re-checks `pending_verification` purchases against the provider in test mode, idempotently. It reuses the verification function and never creates a second purchase or grant.
3. Add structured log events and counters for the three monitoring signals, without personal data or payload bodies.
4. Wording check (UV-X4): a unit test scans UI copy, email or receipt templates and API messages for the word "escrow" (the guard from `13` also runs in CI) and for any "payout", "settled to creator" or similar claim. Add a test that no code path writes a payout record.
5. Confirm no field, log or fixture can contain card data: add a test that rejects payloads with card-number-like fields at the callback boundary.
6. Add rate limits to checkout creation and the callback route if missing.
7. Write the owner-facing note of what the system says to a brand when payment is pending, failed or verified.

## Process
1. **Explore (read-only):** read the F3 and `30` code and tests, the contract, the monitoring section.
2. **Plan:** at most 6 bullets (gaps found, files, tests, risks). Ask if a gate is open.
3. **Tests first:** failing tests for each gap found (for example: a second code path that marks verified; reconciliation replay creating a duplicate; amount mismatch; UI string containing the forbidden term). Show them failing.
4. **Implement** the smallest fixes.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: fix, do not refactor; mirror F3 style.
- Standards for this stage: `§S10` (hosted checkout, server amounts, signature, unique event, test mode, no escrow or payout), `§S1` abuse limits and logging, `§S6` idempotency.
- Do not build: escrow, split settlement, automated payouts, refund automation, invoices or tax handling (UV-09), card forms, multiple providers.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test. Add only.
- Test mode only. Never use real money or a live key. Never mark anything paid from a screenshot or a client request.
- Protected files: none.

## Acceptance (done means)
- [ ] Single verified-writer function confirmed by test or static check
- [ ] Reconciliation replay is idempotent (UV-X2) and never releases a file by itself
- [ ] UV-F3-F cases pass end to end with the real adapter in test mode (or its HTTP fake in CI)
- [ ] UV-X4: no "escrow" in app copy except the allow-listed "not escrow" sentence; no automated payout path
- [ ] Monitoring events exist for the three signals, without secrets
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts, stop and report. Do not special-case a test.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions, open questions, human review focus (single verified-writer, reconciliation, wording tests). Propose `fix(payments): close S10 gaps and add reconciliation` and a PR description.

## Stop and ask if
A second writer of purchase status is found in generated code; UV-07 sign-off is not recorded and the work moves toward production; a payout or escrow wording request appears; the provider cannot be queried for reconciliation in test mode.
