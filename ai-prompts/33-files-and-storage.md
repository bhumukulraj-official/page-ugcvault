# 33 — Files and storage hardening · UGC Vault

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2-submissions.md`, `23-feature-F4-delivery-disputes.md`, `31-integration-storage.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F2, F4), `docs/architecture/INTEGRATION_CONTRACT_STORAGE.md`, `docs/engineering/TESTING_STRATEGY.md` (security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` §S1 (File handling), §S3, §S5, `_state/SPEC-LOCK.md`
**Anchor:** the F2 upload flow from `21-feature-F2-submissions.md`
**Gate:** UV-02 (preview and source types and limits, ownership confirmation), UV-04 (access, expiry, revocation) closed or approved assumption
**Human inputs needed:** the approved type allow-lists and size limits; a decision on malware scanning (yes or no)
**Produces:** upload validation module, content-type sniffing, filename and key hygiene, access tests, private-bucket check. No new feature.

## Role
A senior security-minded engineer hardening creator uploads and file access for UGC Vault.

## Context
- Creators upload a preview (public once listed) and a source file (private always) (`PILOT_SPEC.md` F2). Source files are never public, never in a public page, log, export or audit entry.
- Env: `PREVIEW_ALLOWED_TYPES`, `SOURCE_ALLOWED_TYPES`, `UPLOAD_MAX_BYTES`, `UPLOAD_OWNERSHIP_REQUIRED=true`.
- Failure rules: invalid or oversize file or missing license leaves the submission unlisted and shows a retryable error. Checksum mismatch or upload denial leaves the submission unlisted (`INTEGRATION_CONTRACT_STORAGE.md`).
- Access: preview exposure follows catalog approval; purchased files use short-lived tokens scoped to one purchase and file; revoked on expiry or refund.
- UV-X3 includes "private source URL guessing". UV-X6: logs and exports exclude source keys and signed URLs.
- Copyright verification is excluded. License ownership confirmation is the only claim-related control.

## Task
- Validate by **real content type** read from the bytes (magic bytes), not extension or client MIME; compare with the allow-lists. Enforce the byte limit while streaming, not after buffering the whole file.
- Sanitise original filenames, store opaque keys, reject path traversal sequences, control characters and very long names.
- Verify the stored checksum equals the computed one; on mismatch, delete the object and keep the submission unlisted.
- Ensure previews and sources use different key prefixes. Add a test that a listed preview link cannot be altered into a source key (key guessing returns the same denial as a missing object).
- Orphan handling: objects uploaded for a submission that never saved are listed by a maintenance function for deletion (invoked in `35`).
- Malware scanning only if the owner says yes; otherwise record "not performed" in the handover input for `72`.
- Re-confirm no source key, bucket name or signed URL is in any API response to a non-owner, in logs, in `AuditEntry`, or in error messages.

## Process
1. **Explore (read-only):** read the contract, F2 upload code and tests, the `ObjectStore` adapter.
2. **Plan:** at most 6 bullets (validation steps, files, tests, risks). Ask if a gate is open.
3. **Tests first** with synthetic bytes: a file with an allowed extension but a disallowed signature is rejected (UV-F2-F); oversize is rejected without full buffering; traversal filename is neutralised; wrong prefix key rejected; guessed source key returns the generic denial (UV-X3); a response and a log line are asserted free of source keys and signed URLs (UV-X6); a checksum mismatch keeps the submission unlisted. Show them failing.
4. **Implement** the smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review:** list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one validation module, plain functions, domain names.
- Standards for this stage: `§S1` file handling (size, real type, rename, private storage, signed URLs, traversal, never execute), `§S1` errors (generic message, internal detail), `§S5` timeouts, `§S3` data minimisation for filenames.
- Do not build: virus-scanning infrastructure unless the owner asks and the plan names it, transcoding, thumbnails, content moderation AI, copyright or content-ID matching, a public bucket.
- No new dependency unless the plan names it (a file-type sniffing library needs the full verification in `02-STANDARDS.md §S2`).
- Never edit, skip or loosen an existing test.
- Synthetic bytes only. No real media.
- Protected files: none.

## Acceptance (done means)
- [ ] UV-F2-F file cases pass at unit and integration level
- [ ] UV-X3 key-guessing and UV-X6 no-leak tests pass
- [ ] Type check uses file bytes; limit enforced while streaming
- [ ] Previews and sources are separated by key prefix
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated; malware-scanning decision recorded

## Failure budget
After 3 focused failed attempts, stop and report. Do not widen the allow-list to pass a test.

## Output contract
Finish with a **verification report**: files changed, commands and results, case IDs covered, new dependencies, assumptions, open questions, human review focus (validation module, denial tests). Propose `fix(uploads): validate content type and harden key handling` and a PR description.

## Stop and ask if
The allow-lists or limits are unapproved; a library is needed that is not in the plan; the owner asks for scanning or moderation that is not in scope; any change would make a source object readable without a verified purchase.
