# 38 — UI states, copy and accessibility pass · UGC Vault

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4-delivery-disputes.md` (UI exists for F1–F4); better after `32`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (empty, error and permission states per feature), `docs/product/PRD.md` (non-functional baseline), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S4, §S1, §S10, `_state/SPEC-LOCK.md`
**Anchor:** the F1 screens from `20-feature-F1-catalog.md`
**Gate:** UV-01 (catalog visibility defaults), UV-07 (checkout wording: not escrow) with the owner's approved copy
**Human inputs needed:** the owner's approved copy for checkout, pending, failed and dispute text, and the approved terms and privacy links
**Produces:** a consistent state layer across screens: loading, empty, error, permission-denied; copy file; keyboard and mobile fixes; copy-scan test

## Role
A senior front-end engineer making UGC Vault's screens consistent, accessible and mobile-first.

## Context
- Screens in the pilot: login; public and brand catalog and preview page; creator dashboard and upload form; agency catalog setup, creator list, review queue, purchase verification, release queue, dispute list; brand purchase list and delivery page.
- Per-feature states from `PILOT_SPEC.md`: F1 empty catalog with a submission action; F2 empty dashboard with an upload action, retryable upload error; F3 no checkout action when nothing is listed, provider unavailable shows unverified; F4 no verified purchase means no file access, revoked or expired access shows the approved recovery path.
- `docs/product/PRD.md`: UI must expose empty, loading and error states, keyboard-accessible controls and mobile-readable primary screens; for asynchronous actions show queued, failed, retry state, never a false success.
- Wording rule: standard payment capture is never called escrow (UV-X4); no claim of copyright verification or automated payout.
- Buyers are Indian SMEs on low-end phones: small bundles, no layout shift (`§S4`).

## Task
- Audit every screen above against four states: loading, empty, error, permission-denied. Add shared small components or helpers only where three or more screens repeat the same pattern.
- Move all user-visible copy for payment, delivery and dispute states into one copy module the owner can review. Status labels are text, never colour alone: `submitted`, `reviewed`, `listed`, `pending_verification`, `verified`, `delivered`, `disputed`, `refunded`, `retryable`.
- Forms: programmatic labels, text errors with a suggestion, live-region announcements, no drag-only upload, pointer targets at least 24×24 CSS px, `prefers-reduced-motion`, 320 px and 200% zoom reflow, logical focus order, visible focus.
- Preview media: controls keyboard-operable, no autoplay with sound, lazy loading, set dimensions to avoid layout shift.
- Copy-scan unit test (UV-X4): fail if any copy or template contains "escrow" outside the allow-listed "not escrow" sentences.
- Permission-denied screens say the action is not allowed without naming other users or leaking resource existence.

## Process
1. **Explore (read-only):** list screens and routes; read F1 UI as the anchor.
2. **Plan:** at most 6 bullets (gaps found per screen, shared pieces, tests, risks).
3. **Tests first:** component or integration tests per missing state; copy-scan test; label presence tests for forms; denial screens do not render other users' data. Show them failing.
4. **Implement** the smallest changes.
5. **Verify:** format, lint, typecheck, tests, audit; run a quick keyboard walkthrough and record results for `56`.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror F1 UI, semantic HTML first, no UI kit unless the plan names it.
- Standards for this stage: `§S4` (all items above), `§S1` (encode output, no source key or signed URL in markup), `§S10` (pending, failed, verified wording; no "escrow").
- Do not build: new features, themes, dark mode, animations, i18n infrastructure, native app wrappers, chat or notification systems.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test.
- No real creator or brand content in screenshots, fixtures or snapshots; no snapshot-everything.
- Protected files: none.

## Acceptance (done means)
- [ ] Every screen has loading, empty, error and permission-denied states
- [ ] Copy module reviewed in the diff; UV-X4 copy-scan test passes
- [ ] Forms have labels, error text and announced status
- [ ] Layout reflows at 320 px; keyboard path works for each primary action
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated; axe and evidence deferred to `56`

## Failure budget
After 3 focused failed attempts, stop and report. Do not hide an inaccessible control with `aria-hidden` to pass a check.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered (UV-X4, state parts of F1–F4), new dependencies, assumptions, open questions, human review focus (copy module, denial screens). Propose `feat(ui): add consistent states and accessible forms` and a PR description.

## Stop and ask if
The owner's copy is missing; a state requires a feature not in `docs/product/SCOPE.md`; a design needs a heavy component library; the approved visibility rule for anonymous users is unclear.
