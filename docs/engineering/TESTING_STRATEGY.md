# Testing and acceptance — UGC Vault

Status: **cases defined; execution not yet recorded**. Use approved synthetic creators, brands, content and a payment-provider test account. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| UV-F1-P / UV-F1-F | Agency catalog | **Pass:** the agency creates a catalog and only approved/listed content appears to permitted brand/public viewers. | **Fail:** invalid config, unapproved/rejected content or cross-agency item is not listed; creator/brand/anonymous cannot manage catalog; cross-agency access is denied. |
| UV-F2-P / UV-F2-F | Creator submission | **Pass:** an approved creator uploads valid preview/source/license terms and the agency reviews/lists or rejects with reason. | **Fail:** invalid/oversize file or missing license leaves the submission unlisted; creator cannot approve/list or access another creator's source; brand/anonymous cannot access source. |
| UV-F3-P / UV-F3-F | Brand checkout/verification | **Pass:** the brand selects listed content, pays through provider-hosted checkout and a verified callback/reference records the purchase. | **Fail:** provider unavailable, invalid signature, amount/currency mismatch or duplicate reference leaves the purchase unverified and releases no file; brand cannot mark paid; no card data touches the app. |
| UV-F4-P / UV-F4-F | File release/dispute | **Pass:** a verified, non-refunded purchase receives private expiring access to the approved file and delivery is audited; a manual dispute/refund updates access under the rule. | **Fail:** unverified/refunded/other-brand purchase receives no access; expired/revoked token is denied; failed grant is retryable; worker cannot resolve disputes; creator cannot release paid content. |

## State, payment and access checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including rejection, unverified payment, delivery, dispute and refund/revocation.
- Replay the same provider callback and delivery retry; confirm one purchase and one logical grant with no duplicate file access records.
- Test license/price mismatch, private source URL guessing, token expiry/scope and refund/chargeback revocation.
- Verify no screen, export or document calls standard capture “escrow” and no automated creator payout occurs.

## Security and operational checks

- Creator cannot access another creator's source; brand cannot access another brand's purchase; public cannot access source/unlisted content; worker cannot approve/resolve disputes.
- Source files are private, type/size checked and served only through authorized expiring grants; logs/exports exclude provider secrets and unapproved personal fields.
- Staging smoke, backup restore and one representative submission/catalog/purchase/delivery/dispute verification are recorded before M3. Provider test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, unpaid-file-access or data-loss defect is accepted. The agency owner approves F1–F4, license/payment/dispute policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Catalog/license evidence | Submission/review status, license version and visibility result |
| Payment/delivery evidence | Provider reference, verification, grant scope/expiry and dispute/refund outcome |
| Handover | Accepted limitations, retention owner and client signatory |
