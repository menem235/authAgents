# C6 — SSO / OAuth / SAML / OIDC / JWT

Scope: assertion processing, IdP/provider trust, OAuth redirect/consent/codes, JWT verification, SCIM/directory sync, SAML entry points.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C6-01 | Unsigned/fabricated SAML assertion | `/saml/acs`, `/Shibboleth.sso/SAML2/POST` | POST a SAMLResponse with no signature, NameID = admin, to the ACS. Variants: strip signature, keep sig + change NameID, swap signing cert. | Authenticated session as chosen user in one request. | B1 | crit |
| C6-02 | XML signature wrapping / comment injection | SAML ACS | Duplicate `Assertion` nodes, XML comment injection in NameID, entity/namespace tricks to keep a valid signature on a decoy. | Signature passes but asserts attacker identity. | B1 | crit |
| C6-03 | Trusted identity claims from edge/proxy not re-verified | SSO reverse proxy + backend | Send identity header/token the edge normally injects; try to set it yourself; combine with path bypass. | Backend trusts client-supplied identity → access. | B2 | crit |
| C6-04 | JWT with no/weak signature | any endpoint taking id_token/JWT | `alg:none`, empty/truncated signature, HS256 signed with public key, edit `email`/`sub` keeping signature, `azp`/`aud` from page config. | Logged in as victim / account created. | H1-16,H1-20 | crit |
| C6-05 | Client-supplied IdP/provider trusted | SSO login form (`openid`,`idp`,`provider`,`issuer`,`realm`,`tenant`) | Point the parameter at your own IdP/metadata; self-issue an assertion. | App logs you in as any existing account. | H1-13 | high |
| C6-06 | `redirect_uri` not validated | OAuth authorize | Change host, `/callback/../..`, `@evil.com`, `.evil.com`, `//evil.com`, `good.com%2f@evil.com`; exchange code at `/oauth/token`. | Code/token delivered to attacker host. | H1-62,H1-101 | crit |
| C6-07 | Implicit grant / token in fragment | OAuth AS | Try `response_type=token`, `type=user_agent`, `response_mode=fragment`; register client with `localhost`/custom scheme/wildcard redirect. | Victim bearer token arrives with no code/secret. | H1-101 | crit |
| C6-08 | Auth code reusable / wrong expiry column | OAuth token endpoint | Exchange code, exchange again; retry after stated lifetime; compare code expiry vs token expiry. | Same code mints multiple tokens / expired accepted. | H1-94 | med |
| C6-09 | Open redirect via RelayState/return/next | SAML/OAuth post-login | Set RelayState/return/redirect/next to attacker URL; test `//evil.com`, `https:evil.com`, `/\/evil.com`. | Authenticated user redirected to attacker. | B30 | med |
| C6-10 | SCIM split username/email | SCIM/directory sync | Feed conflicting `userName` vs `emails[0].value`, `externalId`, `displayName`; see which is checked vs written. | Domain check passes on one field; victim email rewritten silently. | H1-69 | high |
| C6-11 | OAuth app mass assignment (`trusted`) | "create application/client" form | Append `doorkeeper_application[trusted]=0&...[trusted]=1`; try `verified`,`skip_consent`,`confidential=false`,`scopes`,`owner_id`. | App auto-approves consent → silent token mint. | H1-71 | high |
| C6-12 | SAML group filter skipped on alternate entry | `user_saml` WebDAV/Dav entry | Prime session via `/remote.php/dav`, second request on same cookie; compare with normal SAML entry that calls `assertGroupMemberships()`. | Rejected principal gets file/CalDAV/CardDAV + UI access. | H1-105 | med |
| C6-13 | SSO email-match bypass via unverified email | "Sign in with X" account matching | Launder an unverified address to verified (invite/alias/`+`), then log in to SP matching a privileged local user by email. | SP grants the privileged local role. | H1-3 | high |

Notes: domain-normalization bypass on SAML-enforced signup → C14-02. OAuth consent clickjacking → C8-10. Post-login token leak via ReturnUrl → C10-07.
