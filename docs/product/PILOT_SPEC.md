# Pilot specification — UGC Vault

Status: **Proposed for client confirmation**. Price: **₹35,000**. Buyer: Influencer Agency. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Brands hunt UGC creators in DMs. The buyer is one influencer agency. The buyer pays the studio **₹35,000**; tax treatment is unconfirmed. The client pays payment-provider, storage, hosting and transaction fees directly.

### Current workflow and cost baseline

Today the agency discovers creators and negotiates in DMs, collects files through chat/drive links, checks payments manually and tracks disputes across messages and spreadsheets. Cost sits in coordination time, slow delivery, payment/storage fees and weak license/dispute evidence. Before M1, confirm creators/deals per month, cycle time, average manual touches and current payment/storage fees; no sales, payout or copyright-verification claim is made.

### Jobs to be done

1. Create a single-agency creator content catalog.
2. Let approved creators submit previews and license terms.
3. Let a brand select content and pay through provider-hosted checkout.
4. Release approved files after verified purchase, with manual dispute handling.

### Client-showable outcome

The client can show an agency-moderated catalog, creator preview/license submission, brand selection with provider-hosted payment, verified file release and a manual dispute trail. Standard payment capture is not called escrow, and no automated creator payout or copyright verification is claimed.

### Constraints and assumptions

- One agency, approved creators, brand buyers, one payment provider, private file storage and one production environment. No custodial escrow, automated creator payouts, open multi-vendor marketplace or copyright verification.
- The request's “escrow payment” wording is explicitly re-scoped to ordinary provider-hosted checkout with verified purchase and manual dispute handling, subject to client sign-off (UV-07). Licensed escrow/split settlements are a later priced, legally reviewed phase.
- The client supplies agency/creator/brand roles, content license/usage terms, preview/file access, payment provider/webhook, purchase verification/release and dispute/refund process.
- Success means F1–F4 pass, unverified purchases receive no file, licenses and access are enforced, disputes/refunds are recorded and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Agency operator/admin:** approves creators/content, manages catalog/license terms, reviews purchases/disputes and releases/revokes files.
- **Creator:** submits previews/files and license terms for approval; views own submissions/status. Cannot publish directly, access other creators' files or release paid content.
- **Brand buyer:** browses listed previews, selects content, pays through provider-hosted checkout and accesses purchased files. Cannot access unlisted/other brands' purchases.
- **Worker/service:** processes approved payment callbacks and generates private file access after verification; cannot approve content, verify its own payment or resolve disputes.
- **Anonymous/public:** may view only explicitly public catalog previews; no source files, submissions or purchase data.

### F1 — Create single-agency catalog

- **Actor:** Agency operator.
- **Input:** catalog title/description, categories, visibility and approved creator list.
- **Output:** agency-scoped catalog with listed/approved content only.
- **Validation:** required fields/lengths, agency scope and visibility; only approved submissions can be listed.
- **Empty state:** no approved content shows an empty catalog and a creator-submission action.
- **Error state:** invalid catalog/config preserves safe values and shows field errors; unapproved content is not listed.
- **Permission failure:** creator/brand/anonymous cannot manage the catalog or view unlisted content; cross-agency access is denied.

### F2 — Approved creator preview submission

- **Actor:** Creator submits; agency reviews.
- **Input:** preview file, source file, title/description, content license/usage terms and creator confirmation.
- **Output:** `Submission` in `submitted`, then `reviewed`/`listed` or rejected with reason.
- **Validation:** preview/source type/size limits, required license terms, private source storage and safe text; agency approval required before listing.
- **Empty state:** no submissions shows an empty creator dashboard and upload action.
- **Error state:** invalid/oversize file or missing license leaves the submission unlisted and shows a retryable error.
- **Permission failure:** creator cannot approve/list or access another creator's source; brand/anonymous cannot access source files.

### F3 — Brand selection and provider-hosted payment

- **Actor:** Brand buyer; agency configures provider.
- **Input:** listed content, license/price, provider-hosted checkout and buyer reference.
- **Output:** `Purchase` in `pending_verification`, then verified through an approved provider callback/operator check.
- **Validation:** amount/currency/license match; provider callback signature is verified; duplicate provider references are rejected; no card data touches the app.
- **Empty state:** no listed/selected content means no checkout action.
- **Error state:** provider unavailable, mismatched amount or failed callback leaves the purchase unverified and no file is released.
- **Permission failure:** brand cannot mark paid or access another brand's purchase; worker cannot approve content; anonymous access is denied.

### F4 — Release approved files and handle disputes manually

- **Actor:** Agency operator approves release; worker generates private access; operator records dispute/refund outcome.
- **Input:** verified purchase, approved source file, license terms and optional dispute/refund decision.
- **Output:** `Delivery` with private expiring access and `Dispute` record/status when applicable.
- **Validation:** only verified, non-refunded purchases receive access; token is scoped to purchase/file and expires; disputes/refunds revoke or preserve access under the approved rule.
- **Empty state:** no verified purchase means no file access.
- **Error state:** failed grant leaves the purchase verified but delivery retryable; revoked/expired access shows the approved recovery path.
- **Permission failure:** brand cannot access another purchase or source file; creator cannot release paid content; worker cannot resolve disputes.

### State and action rules

`submitted → reviewed → listed → purchased → delivered_or_disputed`

- Agency review: `submitted → reviewed`; approval lists as `reviewed → listed`; rejection returns to the creator with reason and no public visibility.
- Brand checkout/verified purchase: `listed → purchased`; unverified/mismatched payment does not release files.
- Verified purchase and approved release: `purchased → delivered_or_disputed` with delivered status; a dispute moves to `delivered_or_disputed` with dispute status and manual resolution.
- Refund/chargeback/revocation follows the approved rule and removes or preserves access with an audit reason.
- Duplicate provider callbacks and delivery retries cannot create duplicate purchases or grants.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| UV-01 | Agency/creator/brand roles, creator approval and catalog visibility | Client agency owner | **Open — blocker** | Blocks F1/F2 and M1 |
| UV-02 | Content license/usage terms, preview/source file limits and ownership confirmation | Client agency owner + creator | **Open — blocker** | Blocks F2/F3 |
| UV-03 | Payment provider, hosted checkout, webhook/verification and refund/chargeback handling | Client agency owner + provider | **Open — blocker** | Blocks F3/F4 |
| UV-04 | Private file access, expiry/revocation and delivery/retry behavior | Client agency owner + Studio lead | **Open — blocker** | Blocks F4 |
| UV-05 | Manual dispute states, resolution owner and creator payout handling outside the app | Client agency owner | **Open — blocker** | Blocks F4 |
| UV-06 | Standard checkout is not escrow; no automated creator payout or copyright verification | Studio lead + Client owner | **Resolved for this pilot** | Written in PRD/SCOPE/architecture |
| UV-07 | Request wording re-scoped from “escrow payment” to ordinary provider-hosted checkout at ₹35,000 | Studio lead + Client owner | **Resolved for this pilot, client sign-off required** | Written in PRD/SCOPE/request; licensed escrow later |
| UV-08 | Named acceptance signatory and representative creator/brand/purchase fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| UV-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved role, license, payment, file-access, dispute and acceptance-owner items must be closed before a development prompt is treated as build-ready.
