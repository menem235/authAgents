# C11 — Authorization on Auth Objects (IDOR / Mass Assignment / Signatures)

Scope: object-level authorization over auth-related objects, session/body account binding, mass assignment across permission boundaries, signature verification, tokens derived from requester-controlled data.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C11-01 | Identifier used as capability (cross-session) | "recently viewed", recommendations, project pages | Fresh cookie-free session; take exposed UUIDs; read/mutate those objects (fetch CSRF token first). | Cross-session read/write by identifier alone. | B21 | med |
| C11-02 | Session/body account mismatch | `destroy`, export, email change, device list | Call with session for account A but body identifiers for account B (`email`,`userId`,`authPW`). | Acts on B while authenticated as A. | H1-65,H1-18 | high |
| C11-03 | Mass assignment across permission boundary | address/profile update with shared permitted-attributes | Add `user[password]`, `password_confirmation`, `email`, `role_ids`, `admin`, `verified` to a lesser-privileged form; read `permit(...)` lists. | Sets admin password / role / verified. | H1-104 | high |
| C11-04 | Signature verified by fetching traversal path | invite `signature`/token param | Put `/../../../../any/endpoint` in signature; find an always-200 endpoint; apply same to destructive endpoints. | Traversal-satisfied signature accepts attacker join/delete. | B33 | high |
| C11-05 | Webhook signature bypass | Slack/Teams webhook endpoint | Empty signature header, signature with empty/default secret, stale timestamp+replay, JSON-vs-form body mismatch, `v0:` prefix confusion. | Endpoint accepts unauthenticated operations. | B34 | high |
| C11-06 | Token derived from requester-controlled data | gate token `md5(email+ip)` | Compute the token yourself from `email+ip`/`md5(email)`; send it in the same request. | Content unlocked with only a public email; no nonce/cookie. | H1-100 | med |
| C11-07 | Presigned/signed URL accepts expired/garbage | `?OC-*`, `?sig=`,`?token=` | Vary one field: expired/far-future date, empty/wrong/missing signature, different credential/verb, replay after logout. | Validation returns success on the error path. | H1-10 | high |
| C11-08 | Signature reuse on destructive endpoints | link `signature` param | Reuse a valid/traversal signature on DELETE/remove endpoints. | Destructive cross-tenant action. | B33 | high |

Notes: keep to disposable objects you own; capture the authorization response that proves the cross-account effect.
