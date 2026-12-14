# C3 — Registration, Email Verification & Account State

Scope: signup, invite/join, activation, email/phone change, contact verification, account state transitions (pending→active, deactivate/reactivate).

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C3-01 | Pre-account takeover via email claim + old reset link | signup + email change + reset | Register throwaway & verify → request reset (keep link) → change account email to victim's → victim cannot register → use stored reset link after victim's recovery attempt. | Account bound to victim email without verification; old token takes it back. | B11 | high |
| C3-02 | Email verification bypass via invite/admin action | org invite / member-add | Invite an address you don't own; join with your own account; see whether the target address is treated as verified. | Invitee address marked verified without proving control. | B12 | med |
| C3-03 | Activation bypass via email update (verify repro!) | pending account + email change | Register unactivated → change email → check if active; also after reset and after admin edit. | Pending account becomes active on a mutable-field change. | B31 | low (disputed) |
| C3-04 | Disposable / plus / dot address multi-account | signup | Register with mailinator/temp-mail, `user+tag@`, Gmail dots; confirm and see account capability (credits/invites). | Unlimited active accounts from one mailbox. | B32 | low |
| C3-05 | Email change to victim → lockout | profile email change | Change your email to an already-registered victim address; check uniqueness error vs silent success; test victim login afterwards. | Victim login breaks / account collision; attacker row wins. | H1-34 | high |
| C3-06 | Email squat then merge into victim | Google/OAuth signup + email change | Change email to an unregistered victim address (no verification) → register that address as new account → observe old session resolving into it. | Old session lands in the victim's new account. | H1-85 | high |
| C3-07 | Missing email verification → identity squat | multi-step apply/onboard | Pre-claim an identity with unverified email; see if real owner is refused ("email already used"). | Victim cannot register; attacker owns the identity. | H1-57 | med |
| C3-08 | Email-change OTP race (one OTP, two addresses) | change email + OTP | Fire two change requests in parallel (victim addr, own addr) via single-packet attack; compare codes. Submit shared OTP with victim addr. | Same OTP verifies both; victim addr bound. | H1-73 | high |
| C3-09 | Signup identity field swapped at final step | multi-step signup | Change `EmailAddress`/username/phone at *every* step; swap to an existing address on `provisionuser`. | Final value becomes the account identity / ATO. | H1-74 | crit |
| C3-10 | Open self-registration on internal tool | publicly exposed chat/dashboard/admin | Try `/register`, signup with throwaway email; inspect reachable features/model spend. | Account created on internal service; data/cost access. | H1-75 | low |
| C3-11 | Unlinked registration route | ASP.NET Identity etc. | Hit `/Account/Register`, `/Account/ForgotPassword`, `/Account/ResetPassword`, `/Identity/Account/Register`, `/Account/ConfirmEmail`, `/Account/Manage`. | Functional self-service registration/session. | H1-99 | med |
| C3-12 | Register → reset activates pending account | Craft CMS / similar | Register (pending) → request reset for pending → submit reset code `set-password`. | Account becomes `active` via the reset path. | H1-92 | med |
| C3-13 | Confirmation state/status parameter self-approve | TYPO3 femanager etc. | Replay confirm link with `status=adminConfirmation` / `approved` / `verified`; enumerate `status,state,step,action,type,role`. | Account self-approved (admin confirmation bypass). | H1-103 | med |
| C3-14 | Contact method persisted before verification | add phone/email/recovery | Start change, abandon at OTP (refresh/back/close), re-open settings; trigger recovery/2FA. | Unverified number/email stored and receives OTPs. | H1-22 | crit |

Notes: 2FA-specific lockout/squat (2FA on unverified email) → C4-16. Disposable-email abuse severity → C9.
