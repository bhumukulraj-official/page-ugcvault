# 91 — Change request check · UGC Vault

**Stage:** Utility
**Mode:** Plan then Agent (implement only if in scope and approved)  ·  **Fresh chat:** yes
**Run after:** none; run whenever someone asks for something new
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/product/PRD.md`, `docs/product/PILOT_SPEC.md` §2, §3, `docs/architecture/ADR.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` §S9, `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** none; the result may reopen UV items
**Human inputs needed:** the written change request from the client or studio lead; owner decisions on any priced change
**Produces:** a classification note (in chat, optionally `_state/CHANGE-REQUESTS.md`); code only if the request is in scope and approved

## Role
A delivery lead protecting UGC Vault's fixed-price boundary while staying useful.

## Context
- Included pilot: F1 single-agency catalog, F2 approved creator preview submission, F3 brand selection with provider-hosted payment, F4 file release after verified purchase with manual disputes. One business, one operator unless a requirement explicitly needs more roles; one production environment (`docs/product/SCOPE.md`).
- **Excluded or later phase:** custodial escrow, split settlements, automated creator payouts, open multi-vendor marketplace, copyright verification; native mobile apps; enterprise multi-tenancy unless explicitly scoped; data migration; 24/7 support; custom hardware; penetration-test certification; full legal and tax compliance certification.
- "New connectors, extra roles or branches, larger batch sizes or previously excluded promises require a written change request with revised price and date; do not absorb them into this budget" (`SCOPE.md`).
- Open commercial gate UV-09: revisions, warranty and support, IP terms; not assumed free.
- Standard capture must never be called escrow. Licensed escrow needs a separate priced and legally reviewed phase (`ADR-001`).
- Provider access denied: stop and seek approval for a manual or import fallback or a re-quote; never substitute scraping, fabricated responses, fake paid transactions or undocumented connectors.

## Task
1. Restate the request in one sentence.
2. Quote the exact `SCOPE.md` and `PILOT_SPEC.md` lines that apply.
3. Classify: **in scope** (clarifies or corrects F1–F4 as written), **in scope but a decision is open** (names a UV item), or **out of scope** (change control).
4. For **in scope**: check it does not depend on an excluded item; list affected prompts and cases; propose the smallest slice and wait for approval before coding; then follow the normal build prompt format (`20`-style TDD) and update `_state/PLAN.md` and `_state/PROGRESS.md`.
5. For **out of scope**: write a change-control note: what is asked, why it is out of scope (quote), effort drivers (new provider, role, legal review, data, support), questions for the client, and which new decision IDs would be needed. Do not write code. Do not estimate a price or date: that belongs to the studio lead.
6. Flag requests that sound like in-scope but are not: "just add payouts", "hold the money until delivery" (escrow), "verify the video is original" (copyright verification), "let any creator sign up" (open marketplace), "second agency" (multi-tenancy), "mobile app", "send invoices with tax" (UV-09).

## Process
1. **Explore (read-only):** read the attached docs and the request.
2. **Plan:** at most 6 bullets (classification, rationale, next step). Ask if the request is ambiguous.
3. **Tests first:** only for approved in-scope work; failing tests from the changed rule.
4. **Implement:** the smallest approved change.
5. **Verify:** format, lint, typecheck, tests, audit when code changes.
6. **Self-review:** changes limited to the approved slice and state files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: quote, do not paraphrase scope lines.
- Standards for this stage: `§S9` (definition of done), `§S2` (protected files, no out-of-scope edits), `§S10` (no escrow, split settlement or payout beyond docs).
- Do not build: anything classified out of scope; anything that touches an unresolved UV gate without owner approval.
- No new dependency without the plan update and verification.
- Never edit, skip or loosen an existing test.
- Do not edit `docs/` or `internal-files/`. Propose wording for the studio lead instead.
- Do not quote prices or dates.
- Protected files: unchanged.

## Acceptance (done means)
- [ ] Request restated and classified with quoted scope lines
- [ ] Out-of-scope requests end with a change-control note and no code
- [ ] In-scope requests have an approved slice before code
- [ ] `_state/PLAN.md` and `_state/PROGRESS.md` updated if scope of work changed
- [ ] Format, lint, typecheck, tests and audit pass (only if code changed)

## Failure budget
If the classification stays unclear after 3 attempts, classify as "needs the studio lead" and stop.

## Output contract
Finish with a **verification report**: classification, quotes, files changed (none for out of scope), commands and results, case IDs affected, new dependencies, assumptions, open questions, human review focus (the classification itself). If code changed, propose a Conventional Commit and a PR description.

## Stop and ask if
The request touches escrow, payouts, copyright claims, multi-agency or open signup; the client wording differs from the written request; a price or date is requested.
