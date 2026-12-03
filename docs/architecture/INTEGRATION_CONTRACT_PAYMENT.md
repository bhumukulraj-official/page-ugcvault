# Integration contract — Hosted checkout and purchase verification (UGC-Vault)

Status: **proposed; payment provider, hosted checkout, webhook and refund/chargeback behavior not yet confirmed**. Owner: Client agency owner + Studio lead. Close UV-03 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved payment provider; outbound brand redirect to provider-hosted checkout and inbound payment callback for purchase verification. No custodial escrow, split settlement or automated creator payout. |
| Sandbox vs live | Provider test mode and synthetic purchases first; live only after provider/account and client approval. |
| Credentials / scopes | Server-side key/secret reference with minimum checkout/read scopes; rotate at handover. |
| Webhook/callback | Verify callback signature, validate provider reference, content/license, amount/currency and persist before acknowledging. |
| Idempotency | Unique provider payment reference; duplicate callbacks cannot create a second purchase or file grant. |
| Failure / timeout | Provider unavailable, signature failure or amount/license mismatch leaves the purchase unverified and no file is released. |
| Retry | Bounded backoff for transient callback/verification failures; permanent failures stop for agency review. Manual verification is explicitly recorded. |
| Refund / dispute | Refund/chargeback/dispute state follows UV-05 and revokes or preserves access with an audit reason; standard capture is never labelled escrow. |
| Data limits | No card data touches the app. Logs, exports and previews exclude provider secrets and unpurchased source files. |
