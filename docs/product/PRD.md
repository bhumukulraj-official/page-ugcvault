# Product requirements — UGC Vault

Status: proposed for client confirmation. Budget envelope: ₹35,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
Brands hunt UGC creators in DMs. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Influencer Agency; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Create a single-agency creator content catalog.
2. **F2:** Let approved creators submit previews.
3. **F3:** Allow brand selection and provider-hosted payment.
4. **F4:** Release approved files after verified purchase with manual dispute handling.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `submitted → reviewed → listed → purchased → delivered_or_disputed`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- Do not describe standard payment capture as escrow. The request's “escrow payment” wording is explicitly re-scoped to ordinary provider-hosted checkout, subject to client sign-off.
- Escrow or split settlements need licensed provider capability and legal approval and are a later priced phase.
- Define content licenses/usage terms. Copyright verification and automated creator payouts are not claimed.
- The client supplies agency/creator/brand roles, license terms, preview/file access, payment provider/webhook, purchase verification/release and dispute/refund process (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged role access, private source files, expiring purchase-scoped grants, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. UV-01 through UV-05 and UV-08 are unresolved build/acceptance blockers; UV-09 is a commercial gate. UV-06 records the no-escrow/no-payout boundary and UV-07 records the proposed client re-scope at ₹35,000.
