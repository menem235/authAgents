# C1 — Login & Credential Validation

Scope: login endpoints, credential checks, hidden/exposed auth handlers, alternate auth surfaces that skip the web checks.
Use two accounts you own. For each row capture the raw request and the issued cookies/tokens.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal (server-side) | Ref | Sev |
|---|---|---|---|---|---|---|
| C1-01 | Any-password / missing credential accepted | `POST /login`, `/api/login` | Send the target username with: empty pw, `null`, missing `password` key, duplicate `password`, array/object/number type, and a plain wrong pw. Diff body + Set-Cookie vs invalid user. | A session/token is issued (or Set-Cookie differs) without a valid password. | B6 | crit |
| C1-02 | Client trust flag skips password | JSON login bodies | Add/flip `"gateway":true`, `trusted`, `sso`, `verified`, `mfa_passed`, `is_admin`, `skip`; substitute victim identity in the same request. Also test `op:"u"`/`"a"` values. | Endpoint returns a session for the substituted identity. | H1-41 | crit |
| C1-03 | Hidden / commented auth handler | ASP.NET WebForms; hidden inputs; disabled buttons; JS auth calls | Enumerate control IDs incl. HTML comments; drive `__EVENTTARGET=btnGuest` then submit `document.forms[0]`. Call JS-discovered auth endpoints directly. | Visitor becomes authenticated (guest/admin). | B7 | med |
| C1-04 | Unauthenticated session-creating endpoint | bespoke `*Session*`,`*Login*`,`*Auth*`,`*Token*`,`*Ifc*`,`sso`,`callback`,`return` | Wordlist the app root + read JS; request each unauthenticated, follow redirects. | You land authenticated after the redirect chain. | H1-35 | high |
| C1-05 | Identity/impersonation parameter | login/SSO entry | Try `signin`, `user`, `as`, `login`, `account`, `email`, `impersonate`, `switch` = victim, as GET and with session; read source for `clientid/clientsecret`. | Authenticated as the named account without credentials. | H1-9 | crit |
| C1-06 | Alternate auth surface skips web challenges | `/oauth/token` ROPC, git basic auth, mobile login, app passwords | Loop `grant_type=password` with valid creds from an untrusted IP while the account faces email-verification/2FA on web; compare. | Token issued although the web flow demanded an extra challenge. | H1-40 | high |
| C1-07 | Password policy enforced on one path only | signup vs reset vs change vs admin-set vs API | Submit `a1234`, `0000`, username, email, `password`, all-digits to each setting surface. | A path accepts passwords other paths reject. | H1-44 | low |
| C1-08 | Password reuse / history not enforced | reset / change password | Set new password = old password; then cycle one back. Cite NIST 800-63B §5.1.1.2. | Old/identical password accepted. | H1-88 | low |

Notes:
- Default/sample credentials → see C13. Login-side injection → C14. Rate limits/enumeration → C9.
- For C1-01 also test whether the token is issued *before* the password check completes (race/early response).
