# C5 — Session Management, Cookies & Re-Auth

Scope: session lifetime/rotation, logout, password-change revocation, re-auth enforcement, cookie flags, session leakage, cache.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C5-01 | Logout does not invalidate server session | any cookie session | Snapshot cookies → logout → replay cookie on a JSON endpoint (not cached page); revisit root/`/login`; new tab. Check refresh token revocation. | Cookie still authenticates after logout. | B27,B28,H1-14,H1-26,H1-59,H1-77 | med |
| C5-02 | Pre-change session survives password change | self/admin/CLI/IdP reset | Hold a session, change password via each interface, replay old session/tokens/remember-me. | Old session still valid; tokens not revoked. | H1-15,H1-64 | med |
| C5-03 | Re-auth enforced only in UI | settings → password/2FA/delete/export | Capture the XHR sent *after* the re-auth prompt; replay it with only the session cookie; also via `/ocs/v2.php`, `/api/v1`, GraphQL. | Action succeeds without re-auth. | H1-5 | med |
| C5-04 | Cookie missing security flags | login Set-Cookie | Inspect `Secure`, `HttpOnly`, `SameSite`, domain/scope; send `http://` request and sniff Cookie header. | Cookie sent in cleartext / readable by JS / cross-site. | B18 | med |
| C5-05 | Session token in URL leaked cross-origin | `;jsessionid`, `?sid=`, `?session=` | Load page via proxy; inspect Referer to every third-party host; check history/shared links. | Session token sent to third parties. | B29 | low |
| C5-06 | Session not rotated on privilege change | pre/post 2FA, login→admin | Compare pre-auth vs post-auth session id; check fixation before/after 2FA. | Identical id across privilege change → fixation/hijack. | H1-26 | high |
| C5-07 | Timeout enforced on one surface only | SSO portal vs console vs CLI vs API | Let session time out; hit each surface; check CLI cache reuse, portal re-entry, remembered device. | A surface still accepts the expired session. | H1-56 | med |
| C5-08 | Back-button / cache after logout | authenticated pages | After logout: Back, Forward, reload, deep link from history; inspect `Cache-Control`/`Pragma`. | Authenticated page served from cache/interactive. | H1-79 | low |
| C5-09 | Exported mobile activity force-logs-out / navigates | Android manifest | `dumpsys package` / decompile; list exported activities/services/receivers with no permission; `am start -n ... --es <extra>`. | Session torn down or arbitrary navigation by any app. | H1-95 | med |
| C5-10 | Trusted-device/2FA enrolment not treated as credential change | 2FA/email change | After enabling 2FA / changing email, act from untouched session/device. | Pre-existing sessions/trusted state survive. | H1-8,H1-58 | med |
| C5-11 | Captured response replay (triage guard) | login 200/session | Take captured `Set-Cookie` and use it directly in fresh curl after logout. If the server accepts it → session-invalidation bug; if only your edited proxy works → no bug. | Server accepts captured cookie. | H1-60 | med |

Notes: re-auth "drop the request" client-side trick → C12-04. Session cookie leak via analytics/WebView → C10.
