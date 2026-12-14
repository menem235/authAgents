# C12 — Client-Side Trust & Response Tampering

Scope: cases where the client (SPA/mobile/app) decides auth success from a response or flag. **These are only valid findings if the server also changes state.**

> Rule for every row: after the edit, prove server state from a **clean client** (fresh incognito / `curl`). If the server never issued a usable session, mark it `client-side only` — it is usually informational.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal (must be server-side) | Ref | Sev |
|---|---|---|---|---|---|---|
| C12-01 | OTP verify response edit | `verifyOtp` JSON | Submit wrong OTP; change `success:true`/`status:200`/remove error; then log out, log in, query profile API for the phone/email binding. | Number/account genuinely bound server-side. | B9,H1-55 | crit |
| C12-02 | Status flag flip (3→1) | email OTP 2FA | Wrong code, change `status:3`→`1`, forward; then fresh request to authenticated endpoint with resulting cookies. | Server authenticated you (session set). | H1-82 | med |
| C12-03 | 302→200 to render protected form | ASP.NET `.aspx` behind auth redirect | Intercept 302, change to 200, submit the rendered form with curl/Repeater (redirects off). | Server accepts the state-changing POST with no session. | H1-53,H1-84 | med |
| C12-04 | Re-auth by dropping the request | sensitive settings re-auth | Enter any password, intercept, drop the verification request; navigate straight to sensitive endpoint; also call endpoint directly with pre-reauth session. | Server performs the sensitive action without re-auth. | B8 | med |
| C12-05 | 2FA/plan/role gate read from UI flag | "must enable X to do Y" | Match-and-replace `false`→`true` in response; then call the action endpoint directly with curl. | Endpoint performs Y regardless of gate. | H1-89 | med |
| C12-06 | Event-code / CAC gate response tampering | registration gate | Tamper response to pass gate; then log in from a clean client and confirm the account/event exists server-side. | Account/registration created server-side. | H1-83 | low |
| C12-07 | Captured login response replay | login 200 | Capture a successful login response; log out; send wrong pw, replace 400 with captured 200+cookie. **Only counts** if the captured `Set-Cookie` works in a fresh client post-logout. | Server accepts captured cookie (→ see C5). | H1-60 | med |
| C12-08 | Client-held "2FA done" flag | multi-step login | Remove/empty/set the pending-2FA cookie; reload post-login URL; replay pre-2FA cookie to authenticated endpoints. | Server treats session as 2FA-complete. | H1-17 | crit |

Triage language: if only your proxy response changed, write "client-side authorization / no server-side bypass proved" and do not over-claim.
