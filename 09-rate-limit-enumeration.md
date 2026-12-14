# C9 — Rate Limiting, Enumeration & Abuse

Scope: login/OTP/reset throttle, lockout behaviour, username/account enumeration (timing + message), spraying, resource abuse.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C9-01 | No login rate limit / lockout | login endpoint | 50–100 wrong passwords for one valid user; watch lockout/delay/captcha/IP block; repeat across users. | Unlimited attempts, no throttle/lockout. | B26,H1-11 | med |
| C9-02 | Per-username lockout → DoS | login with username lockout | 5–10 wrong passwords for a public username; then log in with *correct* password from a second IP. | Correct login is locked out (availability attack). | H1-68 | med |
| C9-03 | Per-username counter ⇒ unlimited spraying | login | Test three axes: many pw/one user, one pw/many users, many pairs; strip cookies/CSRF and re-measure. | Spraying across usernames never tripped (1/user/window). | H1-63 | crit |
| C9-04 | IP throttle bypass via forwarded headers | any throttled auth endpoint | Add `X-Forwarded-For`, `X-Real-IP`, `Forwarded`, `CF-Connecting-IP`, `True-Client-IP` (single/comma-chained); measure delay/lockout. | Fresh bucket per spoofed IP value. | H1-4 | med |
| C9-05 | No per-account reset limit / mailbox flood | forgot-password | 20+ resets for one account from rotated IPs; count delivered mails; check reset-per-user limit. | Unbounded mails; lockout/flood impact. | B19,H1-6 | med |
| C9-06 | OTP send no rate limit (SMS bomb) | `/otp` send | 100 requests/minute per number; check whether earlier codes stay valid after #50. | Unbounded SMS; live-code pool widens brute force. | H1-43 | med |
| C9-07 | Timing account enumeration | forgot-password, basic auth, API | 30+ per class; drop 2 warm-ups; compare medians existing vs random across hours. | Stable timing gap. | B20,H1-87 | low |
| C9-08 | Error-message enumeration | lookup/reset by SSN/employee id | Diff responses for "not found" vs "found but requires X"; check limiter absence; script the space. | Distinguishable found/not-found; harvestable identifiers. | H1-45 | crit |
| C9-09 | WordPress/REST user enumeration | `/wp-json/wp/v2/users`, `/?author=1`, xmlrpc | Enumerate ids/search; check CORS `Access-Control-Allow-Credentials:true`. | Admin logins/emails harvested cross-site. | H1-54 | crit |
| C9-10 | Oversized auth payload DoS | login/reset JSON | Send 1–10 MB in password/email/string fields; measure time/memory; check for `413`. | Buffered/parsed with no size cap. | H1-91 | low |
| C9-11 | Disposable-domain multi-account abuse | signup | Register many temp-mail accounts; measure account capability/credits/invites. | Unlimited accounts enabling abuse at cost. | B32 (see C3-04) | low |

Notes: enumerate per-axis and per-header; always report the concrete request + attempt count that succeeded.
