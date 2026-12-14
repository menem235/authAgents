# C2 — Password Reset & Token Lifecycle

Scope: forgot-password, reset completion, email-change token, reset links in mail/hosts.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C2-01 | Reset flow state confusion / skip email verification | multi-step reset (Keycloak etc.) | Walk reset step-by-step, save every cookie/form/hidden field. Jump straight to "set new password" carrying only step-1 state, or replay step-1 response. Also start reset on your account, swap identifier to victim at the final step. | Victim password changes with no valid email challenge/token. | B4 | crit |
| C2-02 | Reset token reusable after use | reset link | Complete a reset, then use the same link again; again after a password change. Show a leak path (shared machine, mail archive, proxy log, Referer). | Second use still resets/changes. | B15 | low |
| C2-03 | Reset token survives email change | reset after email change | Request reset, change account email, use old link. | Old link still resets the account at the new address. | B14 + appendix | med |
| C2-04 | Reset completion trusts client-supplied identity | reset start/verify/finish | Own two accounts. Dump the *start* response (JWT/session blob/deviceId). In *finish* use your OTP but paste the victim's token/blob (and vice-versa). | Victim's password changes; two accounts prove it. | H1-70 | crit |
| C2-05 | Email-change token reusable | email-change confirm | Use the confirm link twice; reuse after address already changed; check Wayback/cache copies. | Token repeatedly moves the account email. | B14 | med |
| C2-06 | Host-header injection in reset link | forgot-password | Send `Host`, `X-Forwarded-Host`, `X-Host`, `Forwarded` = attacker host; inspect generated reset URL in the mail. | Reset link/token points at attacker host. | appendix | high |
| C2-07 | Reset token not expired / wrong expiry source | reset token | Use token after stated TTL; compare token expiry vs response-credential expiry; retry until cleanup cron. | Expired token still valid. | H1-94 (pattern) | med |

Notes: reset enumeration/rate-limit → C9. Token leak in mail/redirect/analytics → C10.
Always report reuse with a concrete leak path or it is closed informational.
