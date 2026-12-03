# Architecture Decision Records — UGC Vault

These records cover the ₹35,000 bounded pilot for one agency, approved creators, brand buyers and ordinary provider-hosted checkout.

## ADR-001 — Next.js full-stack application with one payment provider

- **Status:** Accepted
- **Context:** The request promised escrow, but custodial escrow and split settlements require licensed providers and legal approval. The core job is a moderated catalog, purchase and controlled file release.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one provider-hosted checkout/payment integration. Describe the flow as ordinary checkout, not escrow. Keep catalog, submissions, purchases, delivery and manual disputes in one codebase. Do not add automated creator payouts or copyright verification.
- **Consequences:** The pilot has one provider contract and no escrow claim. The client must sign off the re-scope (UV-07). Licensed escrow/split settlements require a new ADR, legal/provider review and scope/price decision.

## ADR-002 — PostgreSQL for catalog, submissions, purchases and disputes

- **Status:** Accepted
- **Context:** Only approved content may be listed, only verified purchases may receive files, and disputes/refunds must be auditable. Payment callbacks can repeat.
- **Decision:** Use PostgreSQL for `Creator`, `Submission`, `CatalogItem`, `LicenseTerm`, `Purchase`, `Delivery`, `Dispute`, `ProviderEvent` and `AuditEntry`. Enforce agency/creator/brand scope, unique provider purchase references and idempotent delivery grants. Store license terms with the submission/purchase and keep source files private.
- **Consequences:** Catalog, payment and delivery evidence is reproducible. The client must approve license, retention and dispute rules. Exact constraints/indexes are set after UV-01 to UV-05 close.

## ADR-003 — Agency, creator and brand authorization

- **Status:** Accepted
- **Context:** Creators must only manage their own submissions, brands only their own purchases, and the agency controls approval/release. Public previews must not expose source files.
- **Decision:** Use one maintained authentication mechanism with secure sessions and agency-scoped authorization. Creators access own submissions; brands access listed previews and own purchases/deliveries; agency approves content/releases/disputes. Worker may process verified callbacks/generate approved grants but cannot approve content or resolve disputes. Public routes expose only explicitly public previews.
- **Consequences:** No open marketplace or cross-creator/brand access is built. The client must own role provisioning/offboarding. Multi-agency or public creator onboarding needs a new ADR and price.

## ADR-004 — Verified payment, private expiring delivery and manual disputes

- **Status:** Accepted
- **Context:** Payment callbacks can time out or repeat, and source files must not leak before verified purchase. Disputes/refunds require a human decision, not automatic escrow logic.
- **Decision:** Verify provider callback signatures over the required payload and persist unique provider references before acknowledging. Release files only after verified purchase and agency approval, using private object storage and short-lived signed/authorized grants scoped to purchase/file. Record delivery and manual dispute/refund decisions with audit; revoke or preserve access under the approved rule. Do not call the flow escrow.
- **Consequences:** Provider outages leave visible unverified/retryable state and no unpaid file access. The operator handles disputes and creator payouts outside the app. Licensed escrow, split settlements or automated payouts require new scope and legal/provider review.
