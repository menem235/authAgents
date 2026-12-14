# C14 — Input Normalization & Injection in Auth

Scope: parsing/normalization mismatches and injection that change an auth decision — NoSQL operators in login/tokens, email-domain enforcement bypass, Unicode/homoglyph identities, split-secret parsing, PHP superglobal mismatch.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C14-01 | NoSQL operator injection in login/token | Mongo-backed login, token/invite validation | Replace string with `{"$ne":null}`, `{"$exists":false}`, `{"$gt":""}`, `{"$regex":".*"}`, `["x"]`, `{"$in":[...]}` for `loginToken`,`token`,`password`. | Logs in as first/victim user; token oracle returns true. | H1-37,H1-38 | crit |
| C14-02 | Token/ID validity oracle via NoSQL | `/validateInviteToken` | `{"token":{"$regex":"^a"}}`; walk alphabet position-by-position to recover a valid token; check expired-token shadowing. | Boolean oracle leaks a live token. | H1-37 | high |
| C14-03 | Email-domain enforcement bypass | SSO-enforced signup, allow/deny lists, tenant routing | Append `%0d%0a`,`%0a`,`%09`,`%20`, NUL, Unicode homoglyph dots, case variants to email; check created account + normalized stored email + whether policy re-evaluated at login. | Account created on enforced domain; SSO-linked. | H1-7 | high |
| C14-04 | Username homoglyph / zero-width / RTL | username / display name | `admin`+U+200B, `admin`+U+202E+`test`, Cyrillic `а`+`dmin`, full-width, combining marks; check uniqueness compare + rendered admin UI. | Visually identical duplicate account created. | H1-81 | med |
| C14-05 | Split-secret parsing (nil/empty) | `bot_key`/`<id>-<secret>`, API keys | Send secret part empty (`2-`), extra separators, separator alone; check NULL/empty comparison in ORM (`find_by(x: nil)` → `IS NULL`). | Impersonate user with NULL secret; enumerate ids. | H1-80 | high |
| C14-06 | PHP gate vs dispatcher superglobal mismatch | `tix_action`, `action`, `do`, `page`, `cmd` | Gate reads `$_REQUEST`, dispatcher reads `$_GET`. Send query `?tix_action=checkout` + body `tix_action=payment_notify`; vary values across query/body/cookie. | Exempt action passes gate; dispatcher runs protected action. | H1-106 | med |

Notes: for injection, prove the operator changed the query result (e.g. logged in as a different user), not just a 500.
