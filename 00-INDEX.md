# Auth-surface test matrix — index

Built from the 9 corpus files in this folder (3 Bugcrowd `bugcrowd-auth-notes-*` + 6 HackerOne `H1-auth-tricks-*`, 140+ disclosed auth reports). Each category has its own matrix file that a subagent can execute row by row.

> **Run order:** do NOT run categories in numeric order. Execute **`00-TEST-ORDER.md`** top-to-bottom — it sequences all tests by auth lifecycle (recon → registration → login → session → MFA → reset → email change → SSO → authz → CSRF → tampering → rate limit → path bypass). The category files below are detail lookups referenced from that plan.

## Categories

| # | Category | File | Tests | Reports covered |
|---|---|---|---|---|
| C1 | Login & Credential Validation | `01-login-credential-validation.md` | 8 | B6,B7,H1-9,H1-35,H1-40,H1-41,H1-44,H1-88 |
| C2 | Password Reset & Token Lifecycle | `02-password-reset.md` | 7 | B4,B14,B15,H1-70 + appendix host-header/reset |
| C3 | Registration, Email Verification & Account State | `03-registration-email-verification.md` | 14 | B11,B12,B31,B32,H1-22,34,57,73,74,75,85,92,99,103 |
| C4 | MFA / OTP / 2FA | `04-mfa-otp-2fa.md` | 20 | H1-1,2,17,18,21,23,24,25,27,28,29,30,31,32,33,36,39,42,51,52,58,61,76,78,96 |
| C5 | Session Management, Cookies & Re-Auth | `05-session-management.md` | 11 | B18,B27,B28,H1-5,8,14,15,26,56,59,60,64,77,79,95 |
| C6 | SSO / OAuth / SAML / OIDC / JWT | `06-sso-oauth-saml-jwt.md` | 13 | B1,B30,H1-3,13,16,20,62,69,71,94,101,105 |
| C7 | Path Normalization & Edge Auth Bypass | `07-path-normalization.md` | 6 | B2,B3 + appendix WAF path-norm |
| C8 | CSRF & Clickjacking | `08-csrf-clickjacking.md` | 11 | B22,23,24,25,H1-46,47,48,49,50,72,86 + appendix |
| C9 | Rate Limiting, Enumeration & Abuse | `09-rate-limit-enumeration.md` | 11 | B19,20,26,H1-4,6,11,43,45,54,63,68,87,91 |
| C10 | Token & Secret Leakage | `10-token-secret-leakage.md` | 13 | B10,16,17,29,H1-12,19,51,52,66,67,90,93,97,98 |
| C11 | Authorization on Auth Objects (IDOR / Mass Assignment / Signatures) | `11-authorization-auth-objects.md` | 8 | B21,B33,B34,H1-10,18,65,100,104 |
| C12 | Client-Side Trust & Response Tampering | `12-client-side-trust.md` | 8 | B8,B9,H1-17,53,55,60,82,83,84,89 |
| C13 | Identity Provider Defaults & Hardcoded Credentials | `13-idp-defaults.md` | 7 | B5,B13,H1-102 + appendix |
| C14 | Input Normalization & Injection in Auth | `14-input-normalization-injection.md` | 6 | H1-7,37,38,80,81,106 |

## Execution phase order (arranged)

Use `00-TEST-ORDER.md` for the row-level sequence. Phases and the categories they pull from:

| Phase | What you are doing | Categories involved |
|---|---|---|
| P0 | Recon / surface mapping | C13,C10,C1,C3,C9,C7 |
| P1 | Registration (create accounts) | C3,C14,C13 |
| P2 | Login & credential validation | C1,C14,C10 |
| P3 | Session & cookies | C5,C10 |
| P4 | MFA / OTP / 2FA | C4 |
| P5 | Password reset & recovery | C2,C4,C9,C10,C3 |
| P6 | Email/phone change & contact verification | C3,C2,C4 |
| P7 | SSO / OAuth / SAML / OIDC / JWT | C6,C10,C13 |
| P8 | IdP defaults & hardcoded creds | C13 |
| P9 | Authorization on auth objects | C11 |
| P10 | CSRF & clickjacking | C8 |
| P11 | Client-side trust / response tampering | C12 |
| P12 | Rate limiting, enumeration & abuse | C9,C10 |
| P13 | Path normalization & edge auth bypass | C7 |

## How a subagent uses a matrix

1. Pick the category matching the surface in scope (login form → C1, reset → C2, OTP → C4, SSO → C6, etc.).
2. Run each row's **Steps** exactly; capture the raw request/response for every attempt.
3. Only mark **VULN** when the **Vulnerable signal** is observed **server-side** (see rules). Otherwise mark `no`, `blocked`, or `needs-auth`.
4. Fill the result column and attach the request ID / evidence path.

## Universal rules (apply to every row)

- **Confirm server state from a clean client.** Re-login in a fresh browser profile or `curl` with the cookies you obtained. Response tampering that only changes your own proxy proves nothing (see C12).
- **Use two accounts you own** for identity-mix tests (A = attacker, B = victim). Never test against a real user without authorization.
- **Stop at proof.** Do not exfiltrate real data, send mass mail, or actually delete accounts beyond a disposable test object.
- **Rotate nothing you cannot restore.** Snapshot cookies/sessions before logout tests so you can replay safely.
- **Respect the program.** Match the severity to what the program accepts; many of these are closed informational unless you show impact (leak path, DoS cost, cross-account effect).
- **Timing tests:** ≥30 samples, drop 2 warm-ups, compare medians across hours.
- **Rate-limit tests:** measure per-axis (per-user / per-IP / per-session / per-token) and strip cookies/CSRF to re-measure.
- **Normalization tests:** a backend error (`400`/validation) instead of the edge `403` is the signal you reached the inner app.

## Severity shorthand

`crit` = pre-auth takeover / any-account access · `high` = targeted ATO or auth bypass with a condition · `med` = conditional bypass, DoS, sensitive leak · `low` = hardening, informational, disputed.

## Highest-yield first (when time is short)

1. C6-01..04 unsigned SAML / JWT (critical, single request)
2. C4-01..03 OTP default / leaked / absent (critical)
3. C7-01..03 path-normalization against SSO/edge (critical)
4. C13-01..04 default IdP/sample credentials (critical)
5. C14-01 NoSQL operator in login (critical)
6. C2-01 reset state confusion (critical)
7. C1-01 any-password login / C1-02 trust flag (critical)
8. C3-01 pre-account takeover chain (high)
