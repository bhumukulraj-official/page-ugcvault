# 56 — Accessibility and responsive checks · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`, `52-e2e-acceptance.md`
**Attach / @-reference:** `docs/product/PRD.md` (non-functional baseline), `docs/product/PILOT_SPEC.md` (empty, error states), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S4, §S12
**Anchor:** the e2e specs from `52-e2e-acceptance.md`
**Gate:** none
**Human inputs needed:** a human performs the manual keyboard and screen-reader spot check and signs the result
**Produces:** automated axe checks per key screen, recorded manual-pass notes, fixes limited to accessibility defects, evidence in `docs/engineering/TEST_EVIDENCE.md` (via `55`)

## Role
A senior accessibility engineer verifying UGC Vault against WCAG 2.2 Level AA.

## Context
- Key screens: login; public catalog and preview; brand catalog, checkout hand-off, purchase list and delivery page; creator dashboard and upload form; agency catalog setup, creator list, review queue, purchase verification, release queue, dispute screen.
- `docs/product/PRD.md`: keyboard-accessible controls, mobile-readable primary screens, empty, loading and error states.
- Video previews are served on listed items; uploads are a main form; status words (`pending_verification`, `listed`, `disputed`) appear across tables.
- Audience: Indian SMEs on low-end Android and slow networks.
- Verification per standards: automated axe-core run on every key screen plus a manual keyboard-only pass, recorded as evidence.

## Task
1. Add an automated accessibility check to the e2e or component layer: for each key screen in loading, empty, error and populated states, run axe-core and fail on serious or critical violations; record minor ones.
2. Manual keyboard-only pass, in writing, for these journeys: login, create catalog, approve creator, upload submission, review and list, brand checkout start, view purchase, redeem delivery, record dispute. Note focus order, visible focus, traps, and whether errors are announced.
3. Responsive: check 320 px width, 200% zoom, and a throttled mobile profile for no two-dimensional scrolling or clipped controls. Targets at least 24×24 CSS px. Colour contrast 4.5:1 (3:1 large text and UI components); status never colour-only.
4. Check `prefers-reduced-motion`, no autoplay with sound, labelled video controls, text alternatives for non-decorative images.
5. Fix only accessibility defects, in the smallest way, with a test for each fix.

## Process
1. **Explore (read-only):** list screens and routes; read existing e2e helpers.
2. **Plan:** at most 6 bullets (tooling, screens, states, risks).
3. **Tests first:** add the axe checks and run them; show failing ones for real defects, with the rule ID and element.
4. **Implement:** fix defects one at a time.
5. **Verify:** re-run axe, format, lint, typecheck, tests, audit.
6. **Self-review:** every file changed is either a test or an accessibility fix.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only when needed.
- Standards for this stage: `§S4` (all items), `§S12` (web vitals targets noted for `57`).
- Anti-cheating: do not disable axe rules, add `aria-hidden` to hide defects, lower thresholds, `skip` screens, or snapshot markup as proof. No hard-coded expected values lifted from the implementation.
- Do not build: new features, redesigns, themes, a design system.
- No new dependency unless the plan names it (axe integration must be verified under `02-STANDARDS.md §S2`).
- Never edit, skip or loosen an existing test.
- Synthetic data only. Evidence screenshots contain no real data.

## Acceptance (done means)
- [ ] axe run on every key screen in all four states with zero serious or critical violations
- [ ] Manual keyboard pass written up per journey, with defects fixed or listed
- [ ] 320 px and 200% zoom pass recorded
- [ ] Contrast and non-colour-only status verified
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Results handed to `55` as evidence rows with command and date; `_state/PROGRESS.md` updated

## Failure budget
After 3 focused failed attempts on one violation, stop and report. Do not suppress the rule.

## Output contract
Finish with a **verification report**: files changed, commands and results (axe counts per screen), case IDs supported, new dependencies, assumptions, open questions, human review focus (manual-pass notes and any suppressed minor rule). Propose `fix(a11y): resolve axe findings and keyboard gaps` and a PR description.

## Stop and ask if
A fix needs a visual redesign; a required control cannot be made keyboard-operable without a library; an axe rule must be disabled to pass.
