# C8 — CSRF & Clickjacking

Scope: state-changing auth actions reachable cross-site, CSRF token quality/binding, anti-framing on login/consent/sensitive pages.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C8-01 | CSRF on profile edit (email+password) | `/account/profile/edit` | Cross-site auto-POST changing email/password; remove token, change Origin/Referer, use GET, `text/plain` form. | Victim email/password changed → ATO. | H1-48,H1-49 | high |
| C8-02 | CSRF on security questions → reset | `updatesecurityquestions` + on-screen reset | CSRF the question/answer update to attacker values; then use public reset flow with them. | Full password reset → ATO. | H1-50 | high |
| C8-03 | CSRF on destructive action, no re-auth | delete/unsubscribe/remove/revoke | Auto-POST form to the endpoint; check password/OTP requirement; SameSite Lax/None top-level POST. | Destructive action without consent. | B25 | med |
| C8-04 | CSRF token not bound to session / self-compare | double-submit token routes | Use A's token in B's request; set form token = cookie value; test token survival across logout/login not rotated; check CORS `*`. | Cross-user/leaked token accepted. | H1-47 | low |
| C8-05 | Weak CSRF token entropy | token generation | Check length/charset; tokens in same second repeat; token from A accepted for B; run NIST SP 800-22 if needed. | Predictable/reusable token. | B24 | med |
| C8-06 | Reset cancel CSRF leaks requester data | `token.cgi` cancel-token | Cross-site POST with attacker's cancel token; inspect resulting email for victim IP/UA/geo. | Notification reveals victim data. | H1-46 | low |
| C8-07 | CSRF role/permission update | role update endpoint | Cross-site form sets your role to admin/owner. | Org takeover. | appendix | high |
| C8-08 | CSRF change-password | password change endpoint | Cross-site form changes victim password (no current-pw check). | ATO. | appendix | high |
| C8-09 | Clickjacking login/sensitive pages | login, signup, reset, state-changing pages | Check `X-Frame-Options` and CSP `frame-ancestors`; build iframe overlay for credential capture / forced action. | Framable + realistic overlay/forced action. | B22,B23,H1-86 | low |
| C8-10 | Double-clickjacking OAuth consent | `/oauth/authorize` consent button | XFO blocks iframe but not popup: open authorize in popup, align decoy "Double Click" over Authorize. | Consent granted → code to attacker redirect. | H1-72 | med |
| C8-11 | CSRF on invite/webhook signature | invite accept / signed webhook | Replay cross-site using traversal-satisfied signature or missing Origin check. | Join/delete performed. | B33 | med |

Notes: always show a real state change server-side. Login-page framing alone is usually informational.
