# Cost — UGC Vault

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹35,000
- Total in paise for payment APIs: 3500000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹7,000 | 700000 |
| Implement the approved pilot workflow | ₹19,250 | 1925000 |
| Acceptance tests and defect corrections | ₹5,250 | 525000 |
| Deployment instructions and handover | ₹3,500 | 350000 |
| **Total** | **₹35,000** | **3500000** |

## Payment schedule
- Advance, on accepted quote: ₹17,500 (1750000 paise)
- Final, on the agreed review gate: ₹17,500 (1750000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Custodial escrow, automated creator payouts, open multi-vendor marketplace, copyright verification. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| UV-01 agency/creator/brand roles, creator approval and catalog visibility | Client agency owner | Open — blocker | M1; blocks F1/F2 |
| UV-02 content license/usage terms, preview/source limits and ownership confirmation | Client agency owner + creator | Open — blocker | M1; blocks F2/F3 |
| UV-03 payment provider, hosted checkout, webhook/verification and refund/chargeback handling | Client agency owner + provider | Open — blocker | M1; blocks F3/F4 |
| UV-04 private file access, expiry/revocation and delivery/retry behavior | Client agency owner + Studio lead | Open — blocker | M1; blocks F4 |
| UV-05 manual dispute states, resolution owner and creator payout handling outside app | Client agency owner | Open — blocker | M1; blocks F4 |
| UV-08 named acceptance signatory and representative creator/brand/purchase fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| UV-06 standard checkout is not escrow; no automated creator payout or copyright verification | Studio lead + Client owner | Resolved for this pilot | Written in PRD/SCOPE/architecture |
| UV-07 request wording re-scoped from “escrow payment” to ordinary provider-hosted checkout at ₹35,000 | Studio lead + Client owner | Resolved for this pilot, client sign-off required | Written in PRD/SCOPE/request; licensed escrow later |
| UV-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
