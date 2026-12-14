# 00 — Ordered test execution plan (run top to bottom)

This is the **arranged** matrix. The category files hold the detailed steps/payloads; this file fixes the **order** so prerequisites are met first (e.g. you cannot test password-reset identity swaps before you can register and log in). Each test appears once, in the phase where it first becomes executable.

Legend: `P#` = phase number. Prereq "A"/"B" = attacker account / victim-shaped second account you own. "clean client" = fresh incognito or `curl` used to prove server state.

---

## P0 — Recon & surface mapping (no account required)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 0.1 | C13-07 | Grep JS bundles / source maps for pool ids, apiKeys, authDomain, clientId, secrets | none |
| 0.2 | C10-06 | Probe debug/echo/test endpoints that reflect `Cookie`/`Authorization` | none |
| 0.3 | C10-13 | Search responses/JS/logs for exposed bearer/session/API tokens | none |
| 0.4 | C1-04 | Enumerate `*Session*`,`*Login*`,`*Auth*`,`*Token*`,`*Ifc*`,`sso`,`callback`,`return` endpoints | none |
| 0.5 | C3-11 | Probe standard registration routes (`/Account/Register` etc.) | none |
| 0.6 | C3-10 | Find internal-looking tools/dashboards exposed with open registration | none |
| 0.7 | C9-09 | WP/REST user enumeration (`/wp-json/wp/v2/users`, `?author=1`) | none |
| 0.8 | — | Map protected prefixes / edge rules (feeds C7 in P13) | none |

## P1 — Registration (create account A; B when noted)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 1.1 | C3-04 | Disposable / plus / dot multi-account | none |
| 1.2 | C3-09 | Swap `EmailAddress`/username at final signup step | signup flow mapped |
| 1.3 | C14-03 | Email-domain enforcement bypass (`%0d%0a`, NUL, homoglyph dots) | signup flow |
| 1.4 | C14-04 | Username zero-width / RTL / homoglyph duplicate | account A |
| 1.5 | C3-07 | Missing email verification → identity squat | A + victim email |
| 1.6 | C3-13 | Confirmation `status=adminConfirmation` self-approve | pending account |
| 1.7 | C3-01 | Pre-account takeover: register, keep reset link (finish in P5) | A + victim email |
| 1.8 | C3-02 | Invite/admin verification bypass | A |
| 1.9 | C3-03 | Activation bypass via email update | pending account |
| 1.10 | C3-14 | Contact method persisted before OTP verification | A |
| 1.11 | C13-03 | Exposed provider config → direct sign-up (if IdP found) | config from P0.1 |

## P2 — Login & credential validation (A exists)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 2.1 | C1-01 | Any-password / missing credential accepted | A username |
| 2.2 | C1-02 | Client trust flag (`gateway`,`trusted`,`sso`) | A |
| 2.3 | C1-03 | Hidden/commented handler (`__EVENTTARGET=btnGuest`) | login page |
| 2.4 | C1-05 | Identity/impersonation parameter (`signin`,`as`,`impersonate`) | none/A |
| 2.5 | C1-06 | Alternate auth surface skips web checks (ROPC/git/basic) | A creds |
| 2.6 | C14-01 | NoSQL operator in login/token | A + Mongo suspicion |
| 2.7 | C14-02 | NoSQL token-validity oracle | invite/reset token endpoint |
| 2.8 | C14-05 | Split-secret nil/empty (`bot_key`, API key) | discovered key format |
| 2.9 | C1-07 | Password policy enforced on one path only | password-set surfaces |
| 2.10 | C1-08 | Password reuse/history | reset/change |
| 2.11 | C10-07 | Post-login `ReturnUrl` sends token to attacker host | login form |
| 2.12 | C10-08 | Whitelisted-subdomain XSS → auth-token theft | login redirect allow-list |

## P3 — Session & cookies (after successful login)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 3.1 | C5-04 | Cookie flags (`Secure`/`HttpOnly`/`SameSite`) | A session |
| 3.2 | C5-06 | Session not rotated on privilege change | pre/post 2FA |
| 3.3 | C5-05 | Session token in URL leaked cross-origin | A session |
| 3.4 | C10-05 | Session ID via Referer to third parties | A session |
| 3.5 | C5-01 | Logout doesn't invalidate server session | A session |
| 3.6 | C5-03 | Re-auth enforced only in UI | A session |
| 3.7 | C5-07 | Timeout enforced on one surface only | SSO/portal |
| 3.8 | C5-08 | Back/cache after logout | A session |
| 3.9 | C5-09 | Exported mobile activity force-logout/navigation | app manifest |
| 3.10 | C5-10 | Trusted-device enrolment not a credential change | A session |
| 3.11 | C5-11 | Captured response replay guard | captured login 200 |
| 3.12 | C10-10 | Mobile WebView static cookie header leak | app + WebView |
| 3.13 | C5-02 | Pre-change session survives password change | after a password change |

## P4 — MFA / OTP / 2FA (A has MFA step)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 4.1 | C4-01 | Default/predictable OTP (`0000` etc.) | OTP flow |
| 4.2 | C4-02 | OTP returned in response body | OTP-send endpoint |
| 4.3 | C4-03 | Missing verification parameter accepted | verify request |
| 4.4 | C4-04 | OTP brute force, no attempt cap | verify endpoint |
| 4.5 | C4-05 | TOTP window too wide / replay | TOTP verifier |
| 4.6 | C4-06 | Client 2FA flag removed (`bb_refresh`) | 2FA prompt |
| 4.7 | C4-07 | Magic/verify link logs in without 2FA | email links |
| 4.8 | C4-09 | Weakest enrollment satisfies 2FA gate | gated feature |
| 4.9 | C4-18 | Enabling 2FA doesn't revoke sessions | A on two browsers |
| 4.10 | C4-19 | Broken 2FA enrollment (dead QR) | enrolment page |
| 4.11 | C4-16 | Local PIN/passcode brute force | app lock |
| 4.12 | C4-15 | Cookie import skips 2FA | post-2FA cookies |
| 4.13 | C4-08 | 2FA gate missed on sibling endpoint (claim/transfer/invite) | no-2FA account |
| 4.14 | C4-12 | Sensitive endpoint skips 2FA/auth header | destroy/delete endpoints |
| 4.15 | C4-14 | Cross-account 2FA lockout via identifier cookie | victim username |
| 4.16 | C4-13 | 2FA on unverified email → permanent lockout | victim email squat |
| 4.17 | C4-20 | Telco/utility OTP number swap | telco portal |

## P5 — Password reset & recovery (A + login exist; finish squatting tests)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 5.1 | C2-01 | Reset state confusion / skip email verification | reset flow |
| 5.2 | C2-04 | Reset completion trusts client identity (swap JWT/blob) | A + B |
| 5.3 | C2-02 | Reset token reusable after use | A reset link |
| 5.4 | C2-07 | Reset token expiry / wrong expiry source | A reset link |
| 5.5 | C2-06 | Host-header injection in reset link | forgot-password |
| 5.6 | C10-03 | Reset token via redirect wrapper | reset mail |
| 5.7 | C10-04 | Reset link over plain HTTP | reset mail |
| 5.8 | C10-02 | Password in cleartext email | signup/reset mail |
| 5.9 | C10-09 | Reset token leaked to analytics/RUM | reset page load |
| 5.10 | C4-10 | 2FA reset auto-completes on inaction | 2FA enabled |
| 5.11 | C4-11 | Account state transition strips 2FA | deactivate+reset |
| 5.12 | C9-05 | No per-account reset limit / mailbox flood | forgot-password |
| 5.13 | C9-07 | Timing account enumeration in reset | forgot-password |
| 5.14 | C9-08 | Error-message enumeration (SSN/account lookup) | lookup form |
| 5.15 | C3-12 | Register → reset activates pending account | pending account |
| 5.16 | C3-01 | Finish pre-account takeover (use stored reset link) | from 1.7 |

## P6 — Email / phone change & contact verification (A exists)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 6.1 | C3-05 | Email change to victim → lockout | A + victim email |
| 6.2 | C3-06 | Email squat then merge into victim | A + unregistered victim addr |
| 6.3 | C3-08 | Email-change OTP race (one OTP, two addresses) | A |
| 6.4 | C2-05 | Email-change token reusable | email-change link |
| 6.5 | C2-03 | Reset token survives email change | reset link + change |
| 6.6 | C4-17 | Trusted device survives email change | trusted device enrolled |

## P7 — SSO / OAuth / SAML / OIDC / JWT (A exists)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 7.1 | C6-01 | Unsigned/fabricated SAML assertion | ACS URL |
| 7.2 | C6-02 | XML signature wrapping / comment injection | captured SAMLResponse |
| 7.3 | C6-03 | Trusted edge identity claims not re-verified | SSO proxy |
| 7.4 | C6-04 | JWT no/weak signature (`alg:none`, claim edit) | token endpoint |
| 7.5 | C6-05 | Client-supplied IdP/provider trusted | SSO login form |
| 7.6 | C6-06 | `redirect_uri` not validated | OAuth authorize |
| 7.7 | C6-07 | Implicit grant / token in fragment | OAuth AS |
| 7.8 | C6-08 | Auth code reusable / wrong expiry column | token endpoint |
| 7.9 | C6-09 | RelayState/return open redirect | post-login |
| 7.10 | C6-10 | SCIM split username/email | provisioning |
| 7.11 | C6-11 | OAuth app mass assignment (`trusted`) | app-create form |
| 7.12 | C6-12 | SAML group filter skipped on WebDAV entry | user_saml |
| 7.13 | C6-13 | SSO email-match bypass via unverified email | SSO SP |
| 7.14 | C10-11 | Trusted-domain regex → transfer-token theft | `?continue=` transfer |
| 7.15 | C13-02 | Keycloak reset-flow state confusion | Keycloak realm |

## P8 — Identity provider defaults & hardcoded credentials

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 8.1 | C13-01 | Keycloak realm default creds (`admin/admin`, master) | realm name from P0 |
| 8.2 | C13-04 | SAP Commerce sample client secret | `/authorizationserver/oauth/token` |
| 8.3 | C13-05 | Other documented sample/default creds (Adobe/AEM/admin-cli/Spring) | product fingerprint |
| 8.4 | C13-06 | Default admin interface exposed (InterScan etc.) | admin path |
| 8.5 | C13-03 | Exposed provider config → direct signup (if not done in P1) | config |

## P9 — Authorization on auth objects (needs A + B)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 9.1 | C11-01 | Identifier-as-capability cross-session | A + clean session |
| 9.2 | C11-02 | Session/body account mismatch (destroy/export) | A + B |
| 9.3 | C11-03 | Mass assignment across permission boundary | admin + low-priv role |
| 9.4 | C11-07 | Presigned/signed URL expired/garbage | signed URL discovery |
| 9.5 | C11-04 | Signature verified by traversal path | invite link + signature |
| 9.6 | C11-08 | Signature reuse on destructive endpoints | valid signature |
| 9.7 | C11-05 | Webhook signature bypass (Slack/Teams) | webhook endpoint |
| 9.8 | C11-06 | Token derived from requester data (email+ip md5) | gated page |

## P10 — CSRF & clickjacking (authenticated)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 10.1 | C8-01 | CSRF profile edit (email+password) | A session |
| 10.2 | C8-02 | CSRF security questions → reset | A session |
| 10.3 | C8-03 | CSRF destructive action, no re-auth | A session |
| 10.4 | C8-04 | CSRF token not bound to session / self-compare | A + B |
| 10.5 | C8-05 | Weak CSRF token entropy | token generation |
| 10.6 | C8-06 | Reset-cancel CSRF leaks requester IP | reset token |
| 10.7 | C8-07 | CSRF role/permission update | A session |
| 10.8 | C8-08 | CSRF change-password | A session |
| 10.9 | C8-09 | Clickjacking login/sensitive pages | none/A |
| 10.10 | C8-10 | Double-clickjacking OAuth consent | OAuth consent |
| 10.11 | C8-11 | CSRF on invite/webhook signature | invite link |

## P11 — Client-side trust & response tampering (after flows are mapped)

> Always re-prove server state from a clean client. If only your proxy changed, the finding is informational.

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 11.1 | C12-01 | OTP verify response edit | OTP flow |
| 11.2 | C12-02 | Status flag flip (3→1) | 2FA JSON |
| 11.3 | C12-03 | 302→200 to render protected form | aspx behind redirect |
| 11.4 | C12-04 | Re-auth by dropping the request | re-auth prompt |
| 11.5 | C12-05 | 2FA/plan/role gate read from UI flag | gated action |
| 11.6 | C12-06 | Event-code/CAC gate tamper | registration gate |
| 11.7 | C12-07 | Captured login response replay | captured 200 |
| 11.8 | C12-08 | Client-held "2FA done" flag | multi-step login |

## P12 — Rate limiting, enumeration & abuse (after functional flows understood)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 12.1 | C9-01 | No login rate limit / lockout | valid username |
| 12.2 | C9-03 | Per-username counter → unlimited spraying | login |
| 12.3 | C9-02 | Per-username lockout → DoS | public username |
| 12.4 | C9-04 | IP throttle bypass via forwarded headers | throttled endpoint |
| 12.5 | C9-06 | OTP send no rate limit (SMS bomb) | OTP send |
| 12.6 | C9-10 | Oversized auth payload DoS | login/reset JSON |
| 12.7 | C9-11 | Disposable-domain multi-account abuse | signup |
| 12.8 | C10-12 | XSS → mint durable API/PAT token | upload + XSS (after P10) |

## P13 — Path normalization & edge auth bypass (uses prefixes mapped in P0)

| # | Test ID | Test | Prereq / note |
|---|---|---|---|
| 13.1 | C7-01 | Percent-encoded bypass (`/%73so`) | protected prefix |
| 13.2 | C7-02 | Double-slash / encoded-slash admin bypass | edge-protected admin |
| 13.3 | C7-03 | Full variant sweep (`//`,`/./`,`/x/../`,case,`;`,dot,`%252f`) | prefix list from P0 |
| 13.4 | C7-04 | Backend trusts edge-injected identity | SSO proxy |
| 13.5 | C7-05 | WAF path-normalization bypass (`wp-login.php`) | WAF-protected path |
| 13.6 | C7-06 | Edge-vs-app path confusion with mutating method | ALB/WAF + backend |

---

### Dependency rules (why this order matters)
- **P1 before P2/P5:** you need registered accounts before login/reset tests.
- **P2 before P3/P4/P6:** sessions/2FA require a successful login.
- **P5 after P1/P2:** reset identity-swap and squat-finish tests need accounts and a login.
- **P6 after P1/P2:** email-change tests need an authenticated session.
- **P9/P10 need A+B** so cross-account effects are provable.
- **P11 after P4/P5/P10:** tampering targets only exist once the real flows are known.
- **P13 last:** reuse protected-prefix map from P0 and identities from P2.
