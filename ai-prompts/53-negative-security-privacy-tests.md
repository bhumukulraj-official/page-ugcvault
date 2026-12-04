# 53 — Negative, security and privacy tests · UGC Vault

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes, mandatory.** Do not open implementation code to write the tests; derive them from the docs, then run them.
**Run after:** `51-integration-tests.md`; app routes exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (roles, permission failures), `docs/architecture/ARCHITECTURE.md` (security and privacy model), `docs/architecture/ADR.md` ADR-003, ADR-004, both `INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md` (security and operational checks), `02-STANDARDS.md` §S1, §S7. Read the route list and the test helpers only.
**Anchor:** the denial tests from `15-auth-permissions.md`
**Gate:** none
**Human inputs needed:** a human reviews every test written here
**Produces:** negative and abuse tests, flagged for human review

## Role
An independent security tester writing adversarial tests for UGC Vault from the written rules, not from the code.

## Context
- Roles: agency, creator, brand, worker, anonymous. Each permission failure in `PILOT_SPEC.md` must be a test: creator cannot approve, list or read another creator's source or release paid content; brand cannot mark paid or read another brand's purchase or any source file; worker cannot approve content, verify its own payment or resolve disputes; anonymous sees only explicitly public listed previews; cross-agency access denied.
- Public routes expose only explicitly public listed previews. No source key, signed URL, grant token or bucket name may appear in public or other-role payloads.
- Callback rules (`INTEGRATION_CONTRACT_PAYMENT.md`): signature, unique reference, amount/currency/license match; failure leaves unverified, releases no file.
- Logs and exports exclude provider secrets, tokens and unapproved personal fields.
- Single agency in the pilot, but cross-agency denial is required, so tests use two synthetic agencies.
- SSRF: not applicable (the app fetches no user-supplied URL); assert that no endpoint accepts a URL to fetch.

## Task
Write tests, grouped by area, for the cases below. Each test name embeds a case ID.
1. **Role × action matrix** for every route and server action: every role against every forbidden action returns 401 or 403 and writes an `AuditEntry` without secrets (UV-X5, UV-F1-F … UV-F4-F).
2. **Object-level access:** change ids in URLs and bodies to those of another creator, brand, purchase, submission, delivery, dispute and agency; expect denial and no existence leakage (same response for missing and forbidden).
3. **Hidden fields:** payloads for brand, creator, anonymous contain no source key, no grant token hash, no provider reference of others, no internal notes, no other users' emails (UV-X6).
4. **Webhook forgery:** unsigned, wrongly signed, signed with an old secret, body altered after signing, replayed event, stale timestamp if the provider defines one, oversized body, wrong content type (UV-F3-F, UV-X2).
5. **Token abuse:** guessed token, truncated token, expired, revoked, token for another purchase or file, many failures (rate limit 429) (UV-X3).
6. **Upload abuse:** wrong real type with allowed extension, oversize, traversal filename, double extension, zero-byte file (UV-F2-F).
7. **Input abuse:** malformed JSON, oversized fields, script and markup in title, description and license text rendered as text, SQL metacharacters, negative and huge prices, unknown enum values.
8. **Session abuse:** missing CSRF token on mutations, session fixation after login, logout invalidation, login rate limit, cookie attributes.
9. **Log redaction:** run each abuse test above and assert captured logs contain no secret, token, signed URL, source key, payload body or personal field.
10. **Wording:** no response or page text calls the flow "escrow" (only the allow-listed "not escrow" sentence may use the word) or promises a creator payout (UV-X4).

## Process
1. **Explore (read-only):** read the docs and only the route inventory and fixtures. Do not read implementation logic to shape assertions.
2. **Plan:** at most 6 bullets (matrix size, helpers, risks).
3. **Tests first:** write the tests, run them. A failing test is a possible defect: record it and do not change the implementation in this stage. A passing test must be proven able to fail by temporarily breaking the guard, then revert.
4. **Implement:** none except test helpers.
5. **Verify:** format, lint, typecheck, run the suite.
6. **Self-review:** only test files changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs, small builders, no shared state.
- Standards for this stage: `§S1` (access control, input, webhooks, file handling, logging, abuse limits), `§S2` test integrity, `§S7` determinism.
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts.
- Do not build: features, fixes, penetration-test claims or certification wording.
- No new dependency unless the plan names it.
- Never edit, skip or loosen an existing test; add only.
- Synthetic data, disposable database, test mode only.

## Acceptance (done means)
- [ ] Every permission failure in `PILOT_SPEC.md` has a named test
- [ ] Items 1–10 covered with case IDs
- [ ] Each passing guard test shown able to fail
- [ ] Failing tests listed as findings with severity guess
- [ ] Format, lint, typecheck, tests and audit pass for the passing set
- [ ] `_state/PROGRESS.md` updated; output flagged for human review

## Failure budget
After 3 focused failed attempts on a test, stop and report. Do not soften an assertion to get green.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, findings (failing tests), new dependencies, assumptions, open questions, human review focus (every test in this stage). Propose `test(security): add role, webhook, token and upload abuse tests` and a PR description.

## Stop and ask if
A test needs a real provider or a real user; you are about to read implementation to decide an expectation; a doc is ambiguous on who may see something.
