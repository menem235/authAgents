# C10 — Token & Secret Leakage

Scope: reset/magic/OTP/session tokens and credentials exposed via mail, URL, Referer, third-party telemetry, WebView, logs, or debug endpoints.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C10-01 | OTP/token in API response | OTP-send / auth API | Read body, headers, nested debug/meta fields; sweep sibling domains. | Code/token present → any-account login. | H1-51,H1-52 | crit |
| C10-02 | Password in cleartext email | signup/reset/change mail | Read body *and raw source* for password/reusable token; check URL/analytics. | Plaintext credential in mail. | H1-12 | low |
| C10-03 | Reset token via redirect wrapper | reset mail link | Read raw link; look for `google.com/url?q=`, tracking/redirector domains, token in query; find Referer leak. | Token passes through third party / leaks via Referer. | B16 | low |
| C10-04 | Reset link over plain HTTP | reset/verify emails | Inspect every URL scheme; request http:// URL and see if token returned before redirect. | Credential travels in cleartext. | B17 | med |
| C10-05 | Session ID in Referer | URL session tracking | Look for `;jsessionid`, `?sid=`, `?session=`, `PHPSESSID`; inspect Referer to all third parties; history/shared links. | Session token sent to third parties. | B29 | low |
| C10-06 | Debug endpoint reflects cookies | `csstest`,`echo`,`headers`,`debug`,`test`,`phpinfo`,`trace` | Fetch endpoint; look for reflected Cookie/Authorization/X-Api-Key; read cross-origin via loose CORS or XSS. | HTTPOnly cookie exposed in body. | H1-19 | med |
| C10-07 | Post-login ReturnUrl sends token to arbitrary host | login with `ReturnUrl` | Set `ReturnUrl=https://evil.com`; inspect redirect for `token`,`code`,`ticket`,`sso`,`jwt` in query/fragment; test relative/backslash tricks. | Session token delivered to attacker host. | H1-66 | med |
| C10-08 | Whitelisted subdomain XSS → token theft | login `redirectUrl`/`return_to` allow-list | Enumerate whitelisted hosts; find reflected XSS/open redirect; run XSS after login in auth origin to leak token; exchange at auth-token endpoint. | Auth token leaked → JWT/session. | H1-67 | high |
| C10-09 | Analytics/RUM/session-replay token leak | reset/magic pages with token in URL | Watch all third-party requests on load (Segment, Datadog RUM, etc.) before submit; look in `page.search/url`,`view.url`,`properties`; confirm token still valid. | Live token shipped to telemetry vendor. | H1-97,H1-98 | low |
| C10-10 | Mobile WebView static cookie header leak | Android/iOS WebView | Find static header maps, `CookieManager.getCookie`, `addJavascriptInterface`; test `javascript://host/%0a…`, `intent://`, `file://`; unanchored URL regex. | Cookies sent to attacker URL. | H1-90 | high |
| C10-11 | Trusted-domain regex bypass → token theft | `?continue=` cross-domain transfer | Read `.js.map`; find unescaped `.`, missing `^`/`$`, `.*`, ungrouped alternation; register matching domain; pass `continue=`; replay token. | Victim transfer token delivered to attacker; session replayable. | H1-93 | crit |
| C10-12 | XSS → mint durable API token | upload + PAT/API-key endpoint | Bypass MIME deny-list (`.png` + `video/mp2t`, svg/html), get same-origin XSS; fetch token-mint endpoint (PAT/API keys); exfil raw token. | Attacker holds API token for victim. | B10 | high |
| C10-13 | Sensitive auth token exposure | UI/logs/config | Search response bodies, JS, logs, error pages for bearer/session/API tokens. | Reusable credential exposed. | appendix | low |

Notes: after any leaked token, prove it is still live from a clean client and state the exact leak channel.
