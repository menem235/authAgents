# C13 — Identity Provider Defaults & Hardcoded Credentials

Scope: IdP/agent default creds, exposed pool/client config enabling self-signup, documented sample secrets, default admin interfaces.

| ID | Test | Surface / where | Steps & payload | Vulnerable signal | Ref | Sev |
|---|---|---|---|---|---|---|
| C13-01 | IdP realm with default creds | Keycloak `/realms/<realm>/…`, `/admin/`, token endpoint | Find realm name from login redirect/`/realms/<name>`; try product defaults (`admin/admin`, `admin/password`, `master` realm). | Admin/full access with default creds. | B5 | crit |
| C13-02 | IdP reset-flow state confusion | Keycloak password reset | (Cross-ref C2-01) Reuse step-1 auth note to skip email verification; set password including admin. | Account takeover across federated estate. | B4 | crit |
| C13-03 | Exposed provider config → direct signup | page JS / bundles | Grep for `UserPoolId`,`UserPoolWebClientId`,`region`,`identityPoolId`, Firebase `apiKey/authDomain`, Auth0 `domain/clientId`, Supabase URL/anon key; call provider sign-up/token endpoint. | Registration/enumeration/password grant open. | B13 | med |
| C13-04 | Platform sample client secret | SAP Commerce `/authorizationserver/oauth/token` | `client_id=<sample>&client_secret=secret&grant_type=client_credentials`; try `trusted_client`,`mobile_android`,`backoffice`,`cmsmanager`; introspect; hit `/occ/v2/`. | JWT with admin role → data access. | H1-102 | med |
| C13-05 | Other documented sample/default creds | Adobe Commerce, AEM, Keycloak `admin-cli`, Spring, etc. | Enumerate client ids from storefront JS; try documented secrets; also default admin consoles. | Privileged token/session. | H1-102 | med |
| C13-06 | Default admin interface exposed | InterScan VirusWall, etc. | Hit known admin paths unauthenticated/default creds. | Admin access. | appendix | med |
| C13-07 | Front-end secret/config leakage | JS bundles, source maps | Search for secrets/keys/ids; validate each against its provider. | Live credential/config enabling access. | B13 | med |

Notes: always verify a discovered key/secret against the real provider from a clean client; state the exact leak location.
