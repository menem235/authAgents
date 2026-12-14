# C4 — MFA / OTP / 2FA

Scope: TOTP/SMS/email OTP, enrollment, verification endpoints, recovery, trusted devices, program-level 2FA gates.
For every bypass: confirm the server authenticates you from a clean client (see C12 rules).

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C4-01 | Default / predictable OTP | any OTP field | Try `0000`, `000000`, `1111`, `1234`, `123456`, `9999`, last-4 of number, empty. Reuse your own code against victim's number. | Code accepted for any account/number. | H1-42 | crit |
| C4-02 | OTP returned in response | OTP-send endpoint | Read body/headers/nested fields (`data.otp`, `debug`, `meta`) of the send response; sweep sibling domains. | Code present in response → log in as any number. | H1-51,H1-52 | crit |
| C4-03 | Missing verification parameter accepted | JSON signup/login | For `code/otp/token/mfa/captcha`: send correct, wrong, empty, **key absent**, `null`, `[]`, `{}`, `0`. | Absent key treated as "verified". | H1-76 | high |
| C4-04 | OTP brute force (no attempt cap) | verify endpoint | Intruder the full range (e.g. 100000–999999); watch status/length/redirect; replay pending session after failures. | Correct code found; no lockout/delay/invalidation. | H1-78,H1-96 | crit |
| C4-05 | OTP/TOTP acceptance window too wide / replay | TOTP verifier | Submit step t-1,t-2,t-3,t-4; submit same code twice for two logins; test forward skew. | Old or reused code passes; note exact window. | H1-21,H1-32 | high |
| C4-06 | Client 2FA flag removed | multi-step login cookies | At the 2FA prompt remove/empty/set-to-true each cookie (`bb_refresh`, pending markers); reload post-login URL; replay pre-2FA cookie. | Treated as fully authenticated. | H1-17 | crit |
| C4-07 | Email/magic link logs in without 2FA | verify/change/invite/reset links | Open each account-lifecycle link in a clean browser; check whether you get a session and whether 2FA is asked. | Authenticated session issued with no second factor. | H1-36 | high |
| C4-08 | Program/feature 2FA gate missed on a sibling endpoint | claim/transfer/invite/collaborator/export | With a no-2FA account, hit every endpoint completing the gated action. | Action succeeds despite 2FA requirement. | H1-24,H1-28,H1-31 | med |
| C4-09 | Weakest enrollment satisfies 2FA gate | invite/private-program gate | Enroll TOTP "without an account" (local secret), backup-codes only, email OTP to alias, passkey on shared device. | Gate accepts a factor not bound to a real identity. | H1-25 | high |
| C4-10 | 2FA reset auto-completes on inaction | reset-2FA from login | With password, request 2FA reset; wait stated window without cancelling; then log in. | 2FA removed by default (inaction disables security). | H1-27 | med |
| C4-11 | Account state transition strips 2FA | deactivate/suspend/close/undo | Deactivate → forgot password → log in; also reset-then-deactivate, reactivate from reset link. | Reactivated account has no 2FA/trusted devices. | H1-23,H1-33 | med |
| C4-12 | Sensitive endpoint skips 2FA / auth header | destroy/delete/email/password/disable-2FA | Call each with only low-assurance credential (password-only / session-only / no header); body `email`+`authPW`. | Destructive action succeeds without 2FA/bearer. | H1-18 | med |
| C4-13 | 2FA on unverified email → lockout | signup + 2FA | Register victim email (no verify), enable your TOTP; victim resets pw but cannot pass 2FA. | Address permanently usable only by attacker. | H1-61 | low |
| C4-14 | Cross-account 2FA lockout via identifier cookie | 2FA confirm step | Swap `steamid`/account-id cookie to victim, send 4 wrong codes; test correct code with swapped id. | Victim's account lockout counter increments. | H1-1 | med |
| C4-15 | Cookie import skips 2FA | post-2FA session | Complete 2FA, export cookies, import in fresh browser. Report only with no device binding / no lifetime cap / no revocation / survives password change. | Session usable without 2FA prompt. | H1-29 | med |
| C4-16 | Local PIN/passcode brute force | mobile/desktop app lock | Loop the local PIN check; check counter/delay/lockout/wipe-after-N; determine local vs server check. | 4-digit PIN falls; no limit. | H1-2 | low |
| C4-17 | Trusted device survives email change | remember-me + email change | Enroll trusted device → change email to victim's → logout/in; check OTP prompt / device binding. | Trusted state persists across identity change. | H1-58 | high |
| C4-18 | Enabling 2FA doesn't revoke sessions | 2FA enrollment | Log in on two browsers; enable/change 2FA (and password/email/passkey) on A; act from B. | B stays valid without re-auth. | H1-8 | low |
| C4-19 | Broken 2FA enrollment | TOTP setup (QR) | Block third-party QR host; check manual-secret fallback. | Users cannot enable 2FA. | H1-30 | low |
| C4-20 | Telco/utility OTP number swap | self-service portal | Change number after OTP step; reuse OTP across numbers; post-OTP API with another MSISDN. | Access another subscriber's account/data. | H1-39 | crit |

Notes: session-survival-after-logout → C5. 2FA gate enforced only client-side → C12-05. OTP send-flood → C9-06.
