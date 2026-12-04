# 52 — End-to-end acceptance journeys · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`; seed fixtures and test-mode fakes available
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` §2, `docs/product/PRD.md` (main user journey), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S7, §S4
**Anchor:** the F1 tests from `20-feature-F1-catalog.md` for naming
**Gate:** UV-08 (representative fixtures, named signatory) for the fixtures. Until closed, use synthetic fixtures and mark them `not client-approved`.
**Human inputs needed:** client-approved fixture list when UV-08 is closed
**Produces:** a small browser e2e suite for four journeys

## Role
A senior QA engineer writing the minimum e2e suite that proves UGC Vault's critical journeys.

## Context
- E2E is for **critical journeys only**, with names embedding case IDs. Anything a lower level proves stays there (`02-STANDARDS.md §S7`).
- Journeys:
  - **J1** agency lists a creator's approved submission: agency approves creator, creator submits preview, source and license, agency reviews and lists, the catalog shows it to a brand (UV-F1-P, UV-F2-P).
  - **J2** brand buys and downloads: brand selects a listed item, pays through the provider's test checkout (or the fake provider in CI), the callback verifies, the agency approves release, the brand receives expiring access (UV-F3-P, UV-F4-P).
  - **J3** payment fails or is unverified: provider unavailable or bad signature leaves the purchase unverified and the brand sees no file (UV-F3-F, UV-F4-F).
  - **J4** dispute and refund: agency records a dispute and refund, the brand's grant is revoked, access is denied afterwards (UV-F4-P rule, UV-F4-F).
- PRD acceptance: one normal case, one invalid input, one permission failure and one provider failure. J1–J4 plus one permission step inside J1 and J2 meet that.
- Fixtures: synthetic creators, brands, content and a payment-provider test account or the fake (`docs/engineering/TESTING_STRATEGY.md`).

## Task
- Four e2e specs, each ≤ one screen of steps, using stable role-based selectors (labels, roles), not CSS classes.
- Seed per test through the API or a seed helper, never through other tests.
- Fake clock or controllable grant TTL so expiry in J4 is not time-based sleep.
- Provider: use the fake at the HTTP boundary in CI; a manual flag runs J2 against the provider's test mode locally.
- Capture a screenshot at each journey's final state and no network payloads containing keys or tokens; screenshots use synthetic data only.
- Include one permission step per journey (for example a creator opening another creator's source URL, a brand opening another brand's purchase) and assert the denial screen.

## Process
1. **Explore (read-only):** read the TESTING_STRATEGY cases, the app routes, the fake provider and storage.
2. **Plan:** at most 6 bullets (journey steps, seeds, selectors, risks).
3. **Tests first:** write each journey, run it, show it fails if the corresponding feature is broken (verify by temporarily breaking one step locally, then revert).
4. **Implement:** only test helpers; report app defects as failing tests.
5. **Verify:** format, lint, typecheck, run the e2e suite twice.
6. **Self-review:** changes only under the e2e tree and helpers.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: names like `UV-F3-F: unverified payment shows no file`, one journey per file.
- Standards for this stage: `§S7` (small e2e set, deterministic, no sleeps), `§S4` (use roles and labels, which also catches missing labels), `§S1` (no secrets in traces).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts. Do not intercept and fake the app's own API routes in e2e.
- Do not build: more than the four journeys; load tests; visual regression suites; real-money payments.
- No new dependency unless the plan names it (the browser runner).
- Never edit, skip or loosen an existing test; add only.
- Test mode only. No live provider keys. Synthetic media only.

## Acceptance (done means)
- [ ] J1–J4 pass twice in a row; names embed UV-F1-P, UV-F2-P, UV-F3-P, UV-F4-P, UV-F3-F, UV-F4-F
- [ ] Each journey has a permission or failure step
- [ ] No sleep-based waits
- [ ] Screenshots and traces contain no real data, secrets, tokens or signed URLs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated; evidence entries handed to `55`

## Failure budget
After 3 focused failed attempts on a journey, stop and report. A flaky journey is quarantined only with an issue ID and owner.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions (fixtures not client-approved), app defects found, human review focus (journey steps, permission assertions). Propose `test(e2e): add four critical journeys` and a PR description.

## Stop and ask if
A journey needs a live provider; fixtures are requested that contain real creators or brands; a journey would require a feature outside scope.
