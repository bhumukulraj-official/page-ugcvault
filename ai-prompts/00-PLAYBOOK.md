# 00 — Playbook · UGC Vault (for the human)

## 1. Product, stack, gates
- **UGC Vault** (repo `page-ugcvault`): a ₹35,000 bounded pilot for one influencer agency. Approved creators submit previews, source files and license terms. The agency reviews and lists them. Brands buy through provider-hosted checkout. Verified, non-refunded purchases get private expiring file access. Disputes and refunds are manual. It is ordinary checkout, **not escrow** (UV-06, UV-07).
- Stack: one Next.js full-stack app, PostgreSQL, one payment provider (open, UV-03), one private object-storage service (open). Everything else (TypeScript, Prisma, auth library, test runner, host) is proposed only. `10` and `12` record the choices.
- Gates (`docs/product/SCOPE.md`): **M1** scope feasibility (F1 inputs, sample data, access/permissions, provider sandbox success; owner approves scope and fixtures) · **M2** reviewable pilot (F1–F4 and failure handling on staging; owner reviews) · **M3** handover (acceptance tests, repository, deployment instructions, restore evidence; named signatory accepts).

## 2. Run order
Numeric, with **one stated exception to "do the next number": `16` (cross-cutting foundations) must be finished before any `20+` feature prompt starts**, and `14` and `15` before it. Features `20`–`23` are built against two small ports (`PaymentGateway`, `ObjectStore`) with test fakes. The real provider adapters come later in `30`/`31`, so no provider has to be chosen to start. Commit after each green stage. One stage per chat for the long ones.

| # | Prompt | Mode · fresh chat | Attach | Artifact | Checkpoint for you |
|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Read-only · yes | All `docs/`, 01, 02 | `_state/SPEC-LOCK.md` | Answer the questions. Which UV decisions are closed, which assumptions do you approve? |
| 11 | `11-plan.md` | Plan · yes | SPEC-LOCK | `_state/PLAN.md` | Approve the slices and dependency list before any code |
| 12 | `12-scaffold.md` | Agent · no | PLAN | Tooling, README, env schema, first commit | Do the real commands run? Fill them into `01` and save it as `AGENTS.md` |
| 13 | `13-ci-guardrails.md` | Agent · no | PLAN | CI, templates, scans | Enable branch protection and reviewers yourself |
| 14 | `14-data-model.md` | Agent · no | SPEC-LOCK, ADR-002 | Schema, migrations, seed | Review constraints against the entities |
| 15 | `15-auth-permissions.md` | Agent · no | SPEC-LOCK | Auth, roles, denial tests | Review every denial test |
| 16 | `16-cross-cutting-foundations.md` | Agent · no | PLAN | Logger, errors, headers, guards | Check redaction rules |
| 20 | `20-feature-F1-catalog.md` | Plan then Agent · yes | PLAN | F1 = **golden example** | Review closely: all later prompts imitate it |
| 21 | `21-feature-F2-submissions.md` | Plan then Agent · yes | F1 anchor | F2 with `ObjectStore` fake | Check review state machine |
| 22 | `22-feature-F3-checkout.md` | Plan then Agent · yes | F1 anchor | F3 with `PaymentGateway` fake | Check amount and verification rules |
| 23 | `23-feature-F4-delivery-disputes.md` | Plan then Agent · yes | F1 anchor | F4 | Check grant, revoke, dispute rules |
| 30 | `30-integration-payment.md` | Agent · yes | Payment contract | Real adapter, signature verify | Needs UV-03 closed and provider test account |
| 31 | `31-integration-storage.md` | Agent · yes | Storage contract | Real adapter, grants | Needs storage test bucket |
| 32 | `32-payments.md` | Agent · yes | 22, 30 | Server-side amount and S10 sweep | Check no-escrow wording |
| 33 | `33-files-and-storage.md` | Agent · yes | 21, 31 | Upload hardening | Check limits against UV-02 |
| 35 | `35-background-work.md` | Agent · yes | PLAN | Retry/worker jobs | Confirm worker shape |
| 38 | `38-ui-states-and-a11y.md` | Agent · yes | F1–F4 | Consistent states | Click through on a phone |
| 39 | `39-privacy-consent-retention.md` | Agent · yes | SPEC-LOCK | Consent, erasure, retention | Counsel reviews text |
| 50 | `50-unit-test-gap-pass.md` | Agent · yes | Coverage | Unit tests | Read new tests |
| 51 | `51-integration-tests.md` | Agent · yes | — | Real DB tests | — |
| 52 | `52-e2e-acceptance.md` | Agent · yes | TESTING_STRATEGY | 4 journeys | — |
| 53 | `53-negative-security-privacy-tests.md` | Agent · **fresh, from docs only** | Docs, no source | Denial tests | Human-review every test |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent · yes | — | Replay/race tests | — |
| 55 | `55-test-evidence-register.md` | Agent · yes | — | `docs/engineering/TEST_EVIDENCE.md` | Reviewer names are yours |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent · yes | — | axe and keyboard evidence | Do the manual pass |
| 57 | `57-performance-smoke.md` | Agent · yes | — | Query plans, smoke | — |
| 60 | `60-self-review-and-human-pass.md` | Plan · no | Diff | Cleanup | Read the diff yourself |
| 61 | `61-security-review.md` | Plan · yes | Docs, code | Findings and fixes | — |
| 62 | `62-independent-review.md` | Read-only · **fresh** | Docs, code | Findings only | Triage findings |
| 63 | `63-supply-chain-and-license-audit.md` | Agent · yes | Lockfile | Audit report | Licence acceptable for client handover? |
| 70 | `70-deployment-staging.md` | Agent · yes | DEPLOYMENT | Staging release | Provider and bucket accounts are yours |
| 71 | `71-backup-restore-runbook.md` | Agent · yes | DEPLOYMENT | Restore drill, runbook | Name the backup owner |
| 72 | `72-handover-docs.md` | Agent · yes | Final code | Handover pack | Compare with `docs/handover/HANDOVER.md` |
| 73 | `73-release-gate-audit.md` | Plan · yes | All evidence | Gate pass/fail | Only you mark acceptance |
| 90–93 | Utilities | As needed | — | — | — |

`53` and `62` must be fresh chats. Use Plan mode for `10`, `11`, `91` and review prompts.

## 3. Traceability (case → prompt → level)
Case IDs come from `docs/engineering/TESTING_STRATEGY.md`. `UV-X1…UV-X7` are labels this suite gives to the unnamed bullets in that file's "State, payment and access checks" and "Security and operational checks" sections.

| Case | What | Proven in (level) |
|---|---|---|
| UV-F1-P | Catalog lists only approved/listed content to permitted viewers | 20 (unit, integration) · 52 J1 (e2e) |
| UV-F1-F | Invalid config, unapproved or cross-agency item not listed; non-agency cannot manage | 20 (unit, integration) · 53 |
| UV-F2-P | Approved creator submits; agency lists or rejects with reason | 21 (unit, integration) · 52 J1 |
| UV-F2-F | Bad file or missing license stays unlisted; no cross-creator or source access | 21 · 33 · 53 |
| UV-F3-P | Brand pays at hosted checkout; verified callback records purchase | 22 (unit, integration) · 30 (contract) · 52 J2 |
| UV-F3-F | Provider down, bad signature, mismatch, duplicate reference leaves unverified, no file | 22 · 30 · 32 · 53 · 54 |
| UV-F4-P | Verified, non-refunded purchase gets expiring private access; dispute/refund updates access | 23 (unit, integration) · 52 J2, J4 |
| UV-F4-F | Unverified, refunded, other-brand, expired, revoked denied; grant failure retryable | 23 · 53 · 54 · 52 J3 |
| UV-X1 | Every transition incl. rejection, unverified, delivery, dispute, refund/revocation | 21, 22, 23 (unit, property) · 50 |
| UV-X2 | Replayed callback and delivery retry: one purchase, one logical grant | 54 (integration) · 22 · 23 · 35 |
| UV-X3 | License/price mismatch, source URL guessing, token expiry and scope, refund revocation | 22 · 23 · 33 · 53 |
| UV-X4 | No "escrow" wording anywhere; no automated payout | 32 · 38 (unit copy scan) |
| UV-X5 | Role denials: creator/brand/public/worker | 15 · 53 (integration) |
| UV-X6 | Source private; logs and exports exclude secrets and unapproved fields | 16 · 33 · 53 |
| UV-X7 | Staging smoke, backup restore, one representative submission→dispute run | 70 · 71 · 55 (staging) |

E2E journeys in `52`: **J1** agency lists a creator's approved submission · **J2** brand buys and downloads · **J3** unverified/failed payment, no file · **J4** dispute and refund revoke access.

## 4. Open-decision register
`10` must run first. The owner answers before the gated prompts. Source: `docs/product/PILOT_SPEC.md` §3.

| ID | Decision | Owner | Status | Blocks |
|---|---|---|---|---|
| UV-01 | Roles, creator approval, catalog visibility | Client agency owner | Open | 14, 15, 20, 21, 38 |
| UV-02 | License/usage terms, preview and source limits, ownership confirmation | Client agency owner + creator | Open | 14, 21, 22, 31, 33, 39, 71 |
| UV-03 | Payment provider, checkout, webhook, refund/chargeback handling | Client agency owner + provider | Open | 22, 23, 30, 32, 35, 54, 70 |
| UV-04 | File access, expiry, revocation, delivery retry | Client agency owner + Studio lead | Open | 14, 23, 31, 33, 35, 54, 70, 71 |
| UV-05 | Dispute states, resolver, creator payout outside the app | Client agency owner | Open | 14, 23, 32, 39, 71 |
| UV-06 | Not escrow, no payout, no copyright verification | Studio lead + client | Resolved | all copy and tests |
| UV-07 | "Escrow" re-scoped to ordinary checkout | Studio lead + client | Resolved, **sign-off required** | 32 and 38 (approved copy), production deploy (human), 73 |
| UV-08 | Acceptance signatory, representative fixtures | Client owner | Open | 52, 55, 73 |
| UV-09 | Tax, revisions, warranty/support, IP terms | Studio lead + client | Open, commercial | 72, 73 |

## 5. Human-only tasks
Create and own the payment provider account, test keys and webhook secret (UV-03) · create the private storage account and test bucket · hosting, domain, DNS and HTTPS · production credentials and any live-mode switch · KYC and provider approvals · approve license text, ownership wording, retention and dispute rules · legal review (§10) · branch protection and reviewer assignment · name the acceptance signatory and record acceptance · mark payments received · run production deploys · client sign-off of the checkout re-scope (UV-07).

## 6. Operating the agent safely
Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real creator/brand data in any session. Keep `.env*` out of agent context with `.cursorignore`. Read every file in each diff before committing. Record tool and model in the PR description. Provider test mode and synthetic media only until you approve production.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Plan Mode for `10`, `11`, `91` and review prompts. `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups. Save `01-AGENT-RULES.md` as `AGENTS.md` during `12`. Agents update `_state/PROGRESS.md`; use `92` when a chat is lost.

## 8. Skipped prompts
- `34-llm-features.md` — Skipped: no model is called (`docs/architecture/ARCHITECTURE.md`; no LLM requirement).
- `36-realtime-or-live-updates.md` — Skipped: no realtime requirement. Unverified or retryable state is shown on refresh and by status fields, not live.
- No PDF/DOCX export prompt: no export feature is defined (see gap 6).

## 9. Known doc gaps and standards conflicts
1. No `User`/account, `Brand` or `Catalog` entity exists in the data model, although F1 needs catalog title, categories and visibility, and `Purchase.brandId` needs a brand. Handled in `10` and `14` as flagged assumptions.
2. The single state chain (`submitted → reviewed → listed → purchased → delivered_or_disputed`) mixes submission, catalog item and purchase. It does not say whether a listed item can sell once or to many brands (exclusive vs non-exclusive). `10` asks; `14` models separate statuses.
3. `delivered_or_disputed` combines two outcomes; purchase, delivery and dispute status names beyond `pending_verification` are undefined (UV-05).
4. Both an operator release approval and a worker-issued grant are required (F4). The order is implied, not stated.
5. `INTEGRATION_CONTRACT_STORAGE.md` says "short-lived tokens" while `Delivery.grantTokenHash` implies an app-issued token. Default: the app issues an opaque token (hash stored) that resolves to a short-lived storage URL. Needs owner approval.
6. "Exports" are mentioned (logs/exports must exclude secrets) but no export feature is defined. Treated as no feature; only the exclusion rule is tested.
7. Evidence location: `docs/handover/HANDOVER.md` says to retain evidence in `TESTING_STRATEGY.md`. This suite writes `docs/engineering/TEST_EVIDENCE.md` and proposes the copy to you; it never edits the docs.
8. Docs name no auth mechanism, password policy, CSRF, rate-limit, health path, or accessibility level beyond "keyboard-accessible". The baseline applies and is stricter (WCAG 2.2 AA, ASVS levels).
9. `RETENTION_DAYS` and backups (seven daily copies) are unset or proposed; the baseline's one-year security-log rule needs reconciling (UV-02/04/05).
10. Whether the "worker" is a separate process or in-app jobs is not stated (scheduler flag OPEN). `35` decides the simplest option with your approval.
11. Dispute visibility to creators is "if permitted" with no rule (UV-05).
12. `docs/operations/DEPLOYMENT.md` marks `npm`, Prisma and the env names as proposed. They are used as defaults, not facts.
13. PRD text contains generic template language ("customer, member, applicant, signer"). Ignored; PILOT_SPEC roles govern.

## 10. For the client's counsel (not legal advice)
Content license and usage text and the ownership-confirmation wording · the re-scope from "escrow" to ordinary checkout and the exact UI wording · refund, chargeback and dispute terms · creator payout arrangements outside the app (tax and contract) · copyright takedown handling (verification is excluded) · whether content may depict minors · DPDP notice, consent, retention and breach steps (core obligations stated to commence 13 May 2027, confirm) · payment provider terms and card-data scope · privacy notice and terms of use · tax treatment (UV-09).
