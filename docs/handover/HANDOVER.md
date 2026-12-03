# Handover — UGC Vault

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹35,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for catalog, creator submission, hosted payment and private delivery/dispute |
| Live/staging application | Not deployed | HTTPS URL, agency access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Payment provider and credentials | Not configured | Client-owned hosted checkout, test/live evidence and rotated secrets |
| Private storage and delivery | Not configured | Private bucket policy, expiring grants, retention and revocation evidence |
| Escrow re-scope | Pending client sign-off | Written acceptance that ordinary checkout is not escrow and payouts occur outside the app |
| Operational transfer | Not performed | Commands, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named agency signatory and approval date |

## Product-specific artifacts to verify

- Agency-moderated catalog with creator approval and visibility.
- Creator preview/source submission with ownership confirmation and content license/usage terms.
- Brand provider-hosted checkout with verified amount/currency/license, duplicate-callback protection and no card data in the app.
- Private source storage, approved preview exposure and purchase/file-scoped expiring delivery.
- Manual dispute/refund/chargeback record with revocation/preservation reason; standard capture is never called escrow and creator payouts occur outside the app.
- Permission evidence: creator cannot approve/list or access another creator's source; brand cannot access another purchase or unpurchased source; anonymous/cross-agency access is denied.

## Open integration/compliance gates

- UV-01: agency/creator/brand roles, creator approval and catalog visibility — Client agency owner — **Open — blocker**.
- UV-02: content license/usage terms, preview/source limits and ownership confirmation — Client agency owner + creator — **Open — blocker**.
- UV-03: payment provider, hosted checkout, webhook/verification and refund/chargeback handling — Client agency owner + provider — **Open — blocker**.
- UV-04: private file access, expiry/revocation and delivery/retry behavior — Client agency owner + Studio lead — **Open — blocker**.
- UV-05: manual dispute states, resolution owner and creator payout handling outside the app — Client agency owner — **Open — blocker**.
- UV-06: standard checkout is not escrow; no automated payout or copyright verification — Studio lead + Client owner — **Resolved for this pilot**.
- UV-07: request wording re-scoped from “escrow payment” to ordinary provider-hosted checkout at ₹35,000 — Studio lead + Client owner — **Resolved for this pilot, client sign-off required**.
- UV-08: named acceptance signatory and representative creator/brand/purchase fixtures — Client owner — **Open — blocker**.
- UV-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, license/payment/storage/dispute rule versions, synthetic fixtures and known limitations. Invite the client to its own hosting, payment provider and private storage rather than emailing passwords. Rotate temporary payment/storage/session secrets and remove developer access only after the client verifies catalog, submission, checkout, private delivery, dispute handling and restore. Confirm submission/license/purchase/delivery/dispute/refund retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, submission/purchase/delivery/dispute IDs, access-denial results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed UGC Vault agency-moderated creator-content pilot with ordinary hosted checkout**. Do not call it built, escrow, an open marketplace or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed creator/brand assets, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm roles, licenses, payment/verification, private file access, dispute/refund handling, the ordinary-checkout re-scope, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
