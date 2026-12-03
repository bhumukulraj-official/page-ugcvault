# Integration contract — Private preview/source storage and delivery (UGC-Vault)

Status: **proposed; storage provider, bucket/container, access policy and retention not yet confirmed**. Owner: Client agency owner + Studio lead. Close UV-02/UV-04 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved private object-storage service; inbound creator preview/source upload and outbound authorized preview/download delivery. No public source bucket or third-party marketplace. |
| Sandbox vs live | Private test bucket and synthetic media first; live only after access policy, retention and client approval. |
| Credentials / scopes | Server-side credential reference with least-privileged read/write to the approved bucket/prefix; rotate at handover. |
| Callback | No provider webhook is required. Upload checksum/metadata and signed-access generation are the evidence. |
| Idempotency | Upload/grant keys are scoped to submission/purchase/file; retry returns the existing object/grant and cannot create a duplicate purchase or delivery. |
| Failure / timeout | Upload denial, checksum mismatch, timeout or grant failure leaves the submission unlisted or delivery retryable; no false available status. |
| Retry | Bounded backoff for transient storage failures; permanent failures stop for agency review. Manual retry reuses the same keys. |
| Access control | Source files are private. Preview exposure follows catalog approval; purchased files use short-lived tokens scoped to one purchase/file and are revoked on expiry/refund per UV-04/UV-05. |
| Data limits | Enforce approved file type/size/checksum and safe filenames. Public pages, logs and exports contain only approved preview metadata, never source keys or signed URLs. |
