# 22 — Feature F3: brand selection and provider-hosted payment · UGC Vault

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2-submissions.md`; listed `CatalogItem` and `LicenseTerm` exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F3), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/INTEGRATION_CONTRACT_PAYMENT.md`, `docs/engineering/TESTING_STRATEGY.md` (UV-F3, state and payment checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1, §S6, §S10, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 files from `20-feature-F1-catalog.md`, then F2 for state-machine style
**Gate:** UV-02 (license and price), UV-03 (provider, callback, refund handling) closed or approved assumption. Without UV-03 closed, build only against the `PaymentGateway` port with a fake.
**Human inputs needed:** none for the fake. A provider test account is needed later for `30`.
**Produces:** purchase domain module and state machine, `PaymentGateway` port plus test fake, checkout creation, verification function, callback route handler (thin), operator manual verification, brand purchase screens, tests

## Role
A senior full-stack engineer building the purchase and verification flow for UGC Vault, imitating the F1 golden example.

## Context
- **F3** (`PILOT_SPEC.md`): brand selects listed content, pays through provider-hosted checkout. Output a `Purchase` in `pending_verification`, then verified through an approved provider callback or operator check.
- Validation: amount, currency and license must match; callback signature verified; duplicate provider references rejected; no card data touches the app.
- Empty: no listed content means no checkout action. Error: provider unavailable, mismatched amount or failed callback leaves the purchase unverified and no file is released.
- Permission: a brand cannot mark paid or access another brand's purchase; worker cannot approve content; anonymous denied.
- State: `listed → purchased` only on verified payment (`ARCHITECTURE.md`). Duplicate callbacks cannot create duplicate purchases.
- `Purchase(catalogItemId, brandId, providerReference, amountMinor, currency, status, verifiedAt)`, unique provider reference; `ProviderEvent` unique per provider event.
- Manual operator verification is allowed and must be recorded (`INTEGRATION_CONTRACT_PAYMENT.md`). Standard capture is never called escrow.

## Task
Build vertically:
- `PaymentGateway` port: `createCheckout(purchase) → hosted checkout URL and provider reference`, plus a signature-verification function that takes the **raw body** and headers. Provide an in-memory fake that can simulate success, failure, duplicate, bad signature and amount mismatch. The real adapter arrives in `30`.
- Purchase creation: the server reads `amountMinor` and `currency` from the `LicenseTerm` of the `CatalogItem`. The client sends only the catalog item id. Purchase starts `pending_verification` with an idempotency key (a repeated checkout request returns the same purchase).
- `verifyPurchase(callbackEvent)`: checks signature (via port), stores `ProviderEvent` first, matches provider reference, amount, currency and license version; on match sets `Purchase` verified with a version guard; otherwise leaves it unverified with a stored sanitised reason. Replay of the same event is a no-op returning success.
- Callback route handler: raw body in, port verification, domain function, 2xx quickly.
- Agency operator manual verification action, audited with actor and reason.
- Brand screens: catalog item → checkout → purchase list with status text (pending, verified, failed). Never shows "paid" before verification. Never says "escrow".
- Item sale rule (exclusive or not) exactly as approved in `_state/SPEC-LOCK.md`.

## Process
1. **Explore (read-only):** read the attached docs and the F1 and F2 anchors.
2. **Plan:** at most 6 bullets (modules, files, tests, risks). Ask if a gate is open.
3. **Tests first** (from the docs):
   - UV-F3-P: brand starts checkout for a listed item; a correctly signed callback with matching amount, currency and license records a verified purchase.
   - UV-F3-F: provider down, invalid signature, amount or currency mismatch, wrong license version, duplicate reference each leave the purchase unverified and no delivery created; brand cannot mark paid or read another brand's purchase; no field named like a card number exists in any payload.
   - UV-X1 (purchase part): every legal and illegal purchase transition.
   - UV-X2: the same callback twice yields one purchase and one `ProviderEvent`.
   - UV-X3: client-supplied price is ignored; license or price mismatch rejected.
   Show them failing for the right reason first.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1 and F2, plain functions, domain names.
- Standards for this stage:
  - `§S10`: server computes amount and currency; hosted checkout only; callback signature over the raw body, constant-time compare; persist event before acknowledging; test mode only.
  - `§S1` access control and abuse limits (rate limit checkout creation and the callback route).
  - `§S6`: idempotency key on checkout, unique provider reference, version guard, paise integers.
  - `§S1` logging: no provider secrets or payload bodies in logs.
- Do not build: escrow, split settlement, automated payouts, refunds beyond the manual record (F4), multi-item carts, discount codes, invoices, taxes (UV-09 open), card forms.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- Never use real keys; fake secrets only. Never call a live provider.
- Protected files: none.

## Acceptance (done means)
- [ ] UV-F3-P and UV-F3-F pass at unit and integration level with IDs in test names
- [ ] UV-X1 purchase transitions, UV-X2 replay and UV-X3 mismatch cases pass
- [ ] Amount and currency are only ever read from the database
- [ ] Callback handler processes the raw body and acknowledges only after persisting
- [ ] No UI string calls the flow "escrow" (only the allow-listed "this is not escrow" sentence may use the word)
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only F3 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on the same check, stop and report. Do not skip signature tests.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions, open questions, human review focus (verification function, route handler, mismatch tests). Propose `feat(purchases): add checkout and payment verification` and a PR description.

## Stop and ask if
UV-03 is unclosed and a decision about signatures or retries is needed beyond the fake; the doc gives no exclusive-sale rule; a shortcut would trust the browser for payment state; a real credential is requested.
