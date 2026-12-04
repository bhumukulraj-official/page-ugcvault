# PROGRESS — UGC Vault

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`, `SKIPPED`. Case statuses: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts
| Prompt | Stage | Status | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | |
| 11-plan | Start | NOT STARTED | |
| 12-scaffold | Start | NOT STARTED | |
| 13-ci-guardrails | Start | NOT STARTED | |
| 14-data-model | Start | NOT STARTED | |
| 15-auth-permissions | Start | NOT STARTED | |
| 16-cross-cutting-foundations | Start | NOT STARTED | |
| 20-feature-F1-catalog | Build | NOT STARTED | golden example |
| 21-feature-F2-submissions | Build | NOT STARTED | |
| 22-feature-F3-checkout | Build | NOT STARTED | |
| 23-feature-F4-delivery-disputes | Build | NOT STARTED | |
| 30-integration-payment | Build | NOT STARTED | |
| 31-integration-storage | Build | NOT STARTED | |
| 32-payments | Build | NOT STARTED | |
| 33-files-and-storage | Build | NOT STARTED | |
| 35-background-work | Build | NOT STARTED | |
| 38-ui-states-and-a11y | Build | NOT STARTED | |
| 39-privacy-consent-retention | Build | NOT STARTED | |
| 50-unit-test-gap-pass | Test | NOT STARTED | |
| 51-integration-tests | Test | NOT STARTED | |
| 52-e2e-acceptance | Test | NOT STARTED | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | |
| 55-test-evidence-register | Test | NOT STARTED | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | |
| 57-performance-smoke | Test | NOT STARTED | |
| 60-self-review-and-human-pass | Review | NOT STARTED | |
| 61-security-review | Review | NOT STARTED | |
| 62-independent-review | Review | NOT STARTED | fresh chat |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | |
| 70-deployment-staging | Ship | NOT STARTED | |
| 71-backup-restore-runbook | Ship | NOT STARTED | |
| 72-handover-docs | Ship | NOT STARTED | |
| 73-release-gate-audit | Ship | NOT STARTED | |
| 90-bugfix | Utility | NOT STARTED | as needed |
| 91-change-request | Utility | NOT STARTED | as needed |
| 92-resume-context | Utility | NOT STARTED | as needed |
| 93-dependency-update | Utility | NOT STARTED | as needed |
| 34-llm-features | — | SKIPPED | no model is called |
| 36-realtime-or-live-updates | — | SKIPPED | no realtime requirement |

## Acceptance cases
`UV-X1…UV-X7` are labels given by this suite to unnamed bullets in `docs/engineering/TESTING_STRATEGY.md` (state, payment, access, security and operational checks).

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| UV-F1-P | 20; 52 (J1) | unit, integration, e2e | NOT RUN |
| UV-F1-F | 20; 53 | unit, integration | NOT RUN |
| UV-F2-P | 21; 52 (J1) | unit, integration, e2e | NOT RUN |
| UV-F2-F | 21; 33; 53 | unit, integration | NOT RUN |
| UV-F3-P | 22; 30; 52 (J2) | unit, integration, contract, e2e | NOT RUN |
| UV-F3-F | 22; 30; 32; 53; 54 | unit, integration, contract | NOT RUN |
| UV-F4-P | 23; 52 (J2, J4) | unit, integration, e2e | NOT RUN |
| UV-F4-F | 23; 53; 54; 52 (J3) | unit, integration, e2e | NOT RUN |
| UV-X1 | 21, 22, 23; 50 | unit, property | NOT RUN |
| UV-X2 | 54; 22; 23; 35 | integration | NOT RUN |
| UV-X3 | 22; 23; 33; 53 | unit, integration | NOT RUN |
| UV-X4 | 32; 38 | unit, integration | NOT RUN |
| UV-X5 | 15; 53 | integration | NOT RUN |
| UV-X6 | 16; 33; 53 | unit, integration | NOT RUN |
| UV-X7 | 70; 71; 55 | staging evidence | NOT RUN |

## Open decisions (mirror of `_state/SPEC-LOCK.md`)
| ID | Status | Approved assumption |
|---|---|---|
| UV-01 | Open | — |
| UV-02 | Open | — |
| UV-03 | Open | — |
| UV-04 | Open | — |
| UV-05 | Open | — |
| UV-06 | Resolved | — |
| UV-07 | Resolved, sign-off pending | — |
| UV-08 | Open | — |
| UV-09 | Open (commercial) | — |

## Decisions and deviations
(none yet)
