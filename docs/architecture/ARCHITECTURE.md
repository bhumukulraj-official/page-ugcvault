# Architecture — UGC Vault

Status: proposed minimal design for the ₹35,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with one provider-hosted payment integration and private file storage.** Modules: agency identity/roles → creator submission/preview/license → agency review/catalog → brand selection/provider checkout → verified purchase → private expiring delivery → manual dispute/refund → audit/error handling. Every mutation passes server-side validation and agency/role authorization. No escrow, automated payout or copyright-verification service exists.

Data flow: creator preview/source/license → agency review/list → brand provider checkout → verified callback/reference → agency-approved private grant → delivery/dispute. Payment callbacks and delivery are idempotent/retryable; catalog/review actions are synchronous. A provider failure leaves visible unverified state and never unpaid file access.

## Conceptual data model and access

- `Creator(id,businessId,name,status,approvedBy)` — Agency read/write/approve; Creator read own; Brand read approved public profile only.
- `Submission(id,creatorId,title,description,previewKey,sourceKey,status,reviewReason,createdAt)` — Agency read/review; Creator read/create own; Brand read approved preview only; Public read listed preview only.
- `LicenseTerm(id,submissionId,version,usageText,priceMinor,currency,approvedBy)` — Agency read/write/approve; Creator read/create own; Brand read listed terms.
- `CatalogItem(id,businessId,submissionId,licenseTermId,status,listedAt)` — Agency read/write/list; Creator read own; Brand/Public read listed only.
- `Purchase(id,catalogItemId,brandId,providerReference,amountMinor,currency,status,verifiedAt)` — Agency read/verify; Brand read/create own; Worker create/update from verified callback. Unique provider reference.
- `Delivery(id,purchaseId,grantTokenHash,expiresAt,status,issuedBy,revokedAt)` — Agency read/issue/revoke; Brand access own with valid grant; Worker create after approval.
- `Dispute(id,purchaseId,status,reason,resolution,resolvedBy,createdAt)` — Agency read/write; Brand read own; Creator read own if permitted; Worker read.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event/reference.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Agency read; service append. Redact tokens and buyer/creator fields.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with currency. Foreign keys prevent cross-agency/creator/brand/purchase relationships. Source files and grant tokens are private. Exact constraints/indexes/retention are implemented after UV-01 to UV-05 close.

## State flow and invariants

`submitted → reviewed → listed → purchased → delivered_or_disputed`

- Agency review: `submitted → reviewed`; approval lists as `reviewed → listed`; rejection returns to the creator with reason and no public visibility.
- Brand checkout/verified purchase: `listed → purchased`; unverified/mismatched payment does not release files.
- Verified purchase and approved release: `purchased → delivered_or_disputed` with delivered status; a dispute moves to `delivered_or_disputed` with dispute status and manual resolution.
- Refund/chargeback/revocation follows the approved rule and removes or preserves access with an audit reason.
- Duplicate provider callbacks and delivery retries cannot create duplicate purchases or grants.

Reject actions that do not apply to the current state and use version/transaction guards on purchase/delivery/dispute mutations. A failed provider action preserves retryable state and visible evidence. No preview or catalog view releases a file.

## Security and privacy model

- Single-agency scope. Every creator, submission, catalog, purchase, delivery and dispute query checks agency and role scope; public routes expose only explicitly public listed previews.
- Use one maintained auth mechanism with secure sessions. Creators access own submissions; brands access own purchases; agency approves/releases/disputes; worker cannot approve content or resolve disputes.
- Verify payment callback signatures over the required payload and persist before acknowledging. Validate file type/size, license/price, provider references and dispute fields; parameterize database access.
- Store source files privately and issue short-lived signed/authorized grants scoped to purchase/file; store token hashes only. Record audit entries for review, payment, delivery, dispute and denied attempts.
- Use synthetic content and provider test mode until production approval. Agree license, retention/backup and refund/dispute handling before real sales.

## Product-specific safety / design decisions

- Standard payment capture is not described as escrow; no custodial escrow or automated creator payout is provided.
- Only verified, non-refunded purchases receive private file access; unverified/other-brand access is denied.
- Content license/usage terms are explicit and versioned; copyright verification is not claimed.
- Disputes/refunds are manual, audited and follow the approved access rule.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
