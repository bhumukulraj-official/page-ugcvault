# Deployment, integrations and operations — UGC Vault

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, payment provider, private storage bucket or production URL exists yet. Runtime: one Next.js full-stack application with server-side modules, one payment provider, private object storage and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and one private object-storage bucket/container with no public source access.
- One approved payment provider with hosted checkout, server-side keys and webhook/verification access (UV-03). Client agency owner supplies agency/creator/brand roles, creator approval and catalog visibility (UV-01).
- Client supplies content license/usage terms, preview/source file limits and ownership confirmation (UV-02), private access/expiry/revocation/retry behavior (UV-04), manual dispute/refund process and creator payout handling outside the app (UV-05), representative synthetic fixtures and acceptance signatory (UV-08).
- The client pays payment-provider, storage, hosting and transaction fees directly. Standard checkout is not escrow. Custodial escrow, split settlements and automated creator payouts are not required or claimed.

## Provider-specific readiness

Close UV-01 to UV-05 and UV-08 before activation. Verify `../architecture/INTEGRATION_CONTRACT_PAYMENT.md` and `../architecture/INTEGRATION_CONTRACT_STORAGE.md` in provider test mode: hosted checkout/signature/amount/license verification, duplicate callback, private upload, purchase-scoped expiring grant and refund/dispute revocation. Confirm no card data touches the app and no unpurchased source file is public. A payment or storage failure must remain visible and never release a file.

## Environment separation

Use separate synthetic development, staging and production agencies, databases, payment accounts and private buckets. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and agency/creator/brand sessions.
- `AGENCY_SCOPE_RULE`, `CREATOR_APPROVAL_REQUIRED=true`, `CATALOG_VISIBILITY_RULE` — roles and catalog.
- `CONTENT_LICENSE_RULE`, `PREVIEW_ALLOWED_TYPES`, `SOURCE_ALLOWED_TYPES`, `UPLOAD_MAX_BYTES`, `UPLOAD_OWNERSHIP_REQUIRED=true` — submissions.
- `PAYMENT_PROVIDER`, `PAYMENT_API_BASE_URL`, `PAYMENT_SECRET_KEY`, `PAYMENT_WEBHOOK_SECRET`, `PAYMENT_CURRENCY`, `PAYMENT_AMOUNT_CHECK_RULE`, `PAYMENT_MAX_ATTEMPTS` — hosted checkout/verification.
- `STORAGE_PROVIDER`, `STORAGE_BUCKET`, `STORAGE_PREFIX`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`, `FILE_ACCESS_TTL_SECONDS`, `FILE_REVOCATION_RULE` — private storage/delivery.
- `DISPUTE_STATE_RULE`, `REFUND_ACCESS_RULE`, `CREATOR_PAYOUT_EXTERNAL_RULE` — manual dispute handling.
- `RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — retention and sanitized logging.

Never commit real creator/source media, signed URLs, brand/payment data, provider keys or session secrets. Use synthetic assets and payment test mode until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and a private bucket/container with public access blocked. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Configure the payment test webhook/verification path. Run F1–F4 smoke and failure cases: unapproved creator/content, invalid file/license, unverified/mismatched payment, duplicate callback, cross-brand purchase, expired/revoked grant and dispute/refund.
4. Verify one agency-approved catalog entry, one creator submission, one provider-hosted test purchase and one private file delivery. Replay callbacks/grants and confirm no duplicate purchase/delivery; confirm the unverified purchase receives no file and no source URL is public.
5. Deploy production only after client approval and the written escrow-to-checkout re-scope. Record version, migration, license/payment/storage/dispute rule versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client agency owner/technical contact owns database/storage backups, payment-provider recovery and creator/brand retention. Proposed baseline until UV-02/UV-04/UV-05 close: daily encrypted PostgreSQL and private-bucket backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Submission/license/purchase/delivery/dispute/refund retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe payment verification failures, unverified releases, duplicate callback attempts, storage grant failures, public-access policy changes, database health and backup age. Alert through one client-approved channel without source media, signed URLs, buyer data or secrets. Track payment/storage usage against the approved cap and pause delivery on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Payment provider outage/expired credential:** stop release, preserve pending purchases, rotate/re-authorize and replay verification idempotently; verify no duplicate purchase/grant and no false paid state.
- **Incorrect file release/public source exposure:** revoke affected grants and public access immediately, preserve sanitized evidence and notify the agency owner under the approved response process.
- **Dispute/refund mismatch:** freeze affected delivery, preserve payment/dispute evidence, obtain agency decision and apply revocation/preservation with an audit reason.
- **Bad deploy/migration:** stop writes/delivery, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
