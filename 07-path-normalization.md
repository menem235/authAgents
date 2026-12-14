# C7 — Path Normalization & Edge Auth Bypass

Scope: auth enforced at a proxy/ALB/WAF/edge rule that parses the path differently from the backend (SSO proxy, admin prefixes, wp-login).

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C7-01 | Percent-encoded bypass | protected prefix behind SSO proxy (e.g. `/sso`) | Request `/%73so` (and each char encoded). Edge matches literal and skips auth; backend decodes and serves. | Protected route served unauthenticated. | B2 | crit |
| C7-02 | Double-slash / encoded-slash admin bypass | edge-protected admin API (`/admin`, `/-/admin`) | `//-/admin/*`, `/%2f-/admin/*`, `//admin`, `/%2fadmin`, `/admin%2f`. Use a mutating method (PUT). | App-level response (validation/400), not edge 403 → reached backend. | B3 | crit |
| C7-03 | Variant sweep on every protected prefix | any edge rule | For each prefix try: `/%xx` encodings, `//`, `/./`, `/x/../`, case (`/ADMIN`), trailing dot, `;`, `%3b`, `%252f`, `%c0%af`, Unicode. | Any variant that reaches the backend handler. | B2,B3 | crit |
| C7-04 | Backend trusts edge-injected identity | SSO proxy → app | With path bypass, send/omit the identity header/token; see whether backend trusts claims it should have validated. | Backend authenticates based on client-supplied claims. | B2 | crit |
| C7-05 | WAF bypass by path normalization | `wp-login.php` etc. | `//wp-login.php`, `/./wp-login.php`, encoded separators, trailing dot/semicolon, case variants against the WAF/protected path. | WAF skips, app handles. | appendix | low |
| C7-06 | Edge vs app path confusion | ALB/WAF + ASGI/back-end | Send raw path with duplicate slashes/dot segments and a mutating method; look for app validation messages. | Inner handler reached (auth bypass). | B2,B3 | crit |

Signal discipline: distinguish edge `403`/`404` (blocked) from backend `400`/`405`/validation (reached).
