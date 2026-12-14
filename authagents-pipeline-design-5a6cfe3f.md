# Auth-surface pipeline: design for `menem235/authAgents`

Scope: login and registration surfaces only. One person builds it. This replaces the 21,000-word spec; it keeps only what your own repo and your own description require.

Three rules drive every decision below: the captcha gate runs first and alone, the category agents run in the order your order file fixes, and every request leaves through Playwright.

---

## 0. What your repo actually contains

Read at commit `HEAD` of `https://github.com/menem235/authAgents` (16 files, 574 lines, no code).

It is a **test matrix, not an agent system**. There are no agent definitions, no prompts, no tool schemas, no orchestrator, no code. What it has:

- `00-INDEX.md`: 14 categories (C1–C14), 143 test rows, 14 phases, universal rules, severity shorthand, a "highest-yield first" list.
- `00-TEST-ORDER.md`: the order file. 144 rows sequenced by auth lifecycle into P0–P13, plus a dependency-rules section at the end.
- `01`–`14-*.md`: one matrix per category, each row with `ID | Test | Surface | Steps & payload | Vulnerable signal (server-side) | Ref | Sev`.

The index says the category files are "detail lookups referenced from that plan" and that a subagent executes a matrix "row by row". So the 14 sub-agents you mean are the 14 category executors, and they exist only as these files. That is enough to build on: each file becomes one agent's prompt and its test list. Nothing in the repo has to be rewritten.

**The order file is `00-TEST-ORDER.md`, and it is not numeric order.** The index states this outright: do not run C1→C14; run the phase plan top to bottom. Two consequences the design must carry:

- A phase draws rows from several categories, so a category agent gets invoked once per phase it appears in. C3 appears in P0, P1, P5 and P6.
- The dependency rules at the end of the order file are the real scheduling constraints: P1 before P2/P5, P2 before P3/P4/P6, P9/P10 need accounts A and B, P13 last.

### Two gaps in the order file

Diffing the 143 defined test IDs against the 144 rows in `00-TEST-ORDER.md`:

- **`C10-01`** (OTP/token in API response) and **`C14-06`** (PHP supergate/dispatcher superglobal mismatch) are defined in their category files but appear in no phase. They would never run. Fix: add C10-01 to P4 as 4.0 and C14-06 to P2 as 2.0a.
- **`C3-01`** and **`C13-03`** are each scheduled twice (1.7→5.16 and 1.11→8.5). That is correct by design: the first pass starts the test, the second finishes it. Keep both, and mark the second row `resume` so the harness does not restart the flow.

### Which of your agents stay, which change, which are missing

| Repo file | Verdict | Note |
|---|---|---|
| `01`–`02`, `04`–`14` (13 files) | **Stay as-is** | Unchanged content. Each becomes one agent's system prompt plus its test list. |
| `03-registration-email-verification.md` | **Changes role** | Same 14 tests, but this agent also becomes the **Registrar**: the only process allowed to create accounts. See §3. |
| `00-TEST-ORDER.md` | **Stays as the scheduler's source** | Parsed at startup, not reimplemented. Add the two missing rows above. |
| `00-INDEX.md` | **Stays as shared policy** | Universal rules, severity shorthand and "stop at proof" are inherited by every agent, not restated. |
| Captcha agent (your step 1) | **Missing entirely** | No file describes it. New: `00-captcha.md`. See §4. |
| Mail agent | **Missing** | Your matrix assumes a mailbox (verification links, OTP codes, reset mails) but no file defines it. New: an MCP server, not an agent. See §6. |
| Orchestrator / Operator | **Missing** | The order file is a plan, not a scheduler. New: one process that enforces stage order and owns the report. See §1, §8. |
| Playwright harness | **Missing** | The repo says "capture the raw request/response" and twice suggests `curl` for the clean-client check. That contradicts your rule 3. New: a harness library, and `curl` is replaced by a clean Playwright context. See §5. |
| Account store, proxy binding | **Missing** | Your rules 5 and 6 have no home in the repo. New: one SQLite file. See §3, §7. |
| Finding validator | **Missing, and deliberately not an agent** | A separate skeptic agent is the complexity you rejected. Its one useful function survives as a mandatory clean-client recheck inside the harness (§5.4). |

So: 13 agents carry over untouched, 1 changes job, 3 things are added (captcha agent, mail MCP, orchestrator), and 2 layers are added as code (harness, identity store).

---

## 1. The pipeline

Fifteen stages. S0 is your step 1. P0–P13 are your order file, unchanged.

| Stage | Owner | Runs when | Gate to pass | Hands on |
|---|---|---|---|---|
| **S0** Captcha gate | C0 Captcha | Always, first, alone | Captcha state is *known*: vendor, sitekey, field, where enforced, and one of `bypass` / `solver` / `absent`. Otherwise the run aborts. | `captcha.json` + a working token source → Operator |
| **P0** Recon | C13, C10, C1, C3, C9, C7 (rows 0.1–0.8) | After S0 | Endpoint map, JS secrets, protected-prefix list | `surface.json` → all agents |
| **P1** Registration | **C3 (Registrar)** | After P0 | Accounts A and B exist, verified, each bound to its own proxy, sessions saved | `identity store` → all agents |
| **P2** Login | C1, C14, C10 (rows 2.1–2.12) | After P1 | Every row has a verdict or a `blocked` reason | `findings.jsonl` |
| **P3** Session | C5, C10 | A logged in | Same | Same |
| **P4** MFA | C4 | A has an MFA step or MFA can be enabled | Same | Same |
| **P5** Reset | C2, C10, C4, C9, C3 | After P1+P2 | Same | Same |
| **P6** Email/phone change | C3, C2, C4 | Authenticated session | Same | Same |
| **P7** SSO/OAuth/SAML/JWT | C6, C10, C13 | Same | Same | Same |
| **P8** IdP defaults | C13 | Same | Same | Same |
| **P9** Authorization on auth objects | C11 | A and B | Same | Same |
| **P10** CSRF / clickjacking | C8 | Authenticated | Same | Same |
| **P11** Client-side trust | C12 | After P4/P5/P10 | Same | Same |
| **P12** Rate limit / enumeration | C9, C10 | After functional flows mapped | Same | Same |
| **P13** Path normalization | C7 | Last | Same | Same |

### Dispatch rule

The Operator loads `00-TEST-ORDER.md` and builds a queue of `(phase, row_id, test_id, owning_category, prereq)`. It walks the queue in order. For each row it calls the owning category agent with exactly one row. A row that needs `A` or `B` gets a lease from the identity store before the agent starts.

Within a phase, rows are dispatched **sequentially by default**. Two exceptions run in parallel because they touch different accounts and different surfaces: rows on account A and rows on account B, and pure read-only recon rows. Everything else is sequential, because your order file's dependency rules exist precisely because order changes results.

### Handoff contract

Every agent call is one JSON object in, one JSON object out. No agent reads another agent's files directly.

```json
// in
{"run_id":"r-2026-12-14-01","target":"acme","phase":"P4","row":"4.1","test_id":"C4-01",
 "surface":{"login_url":"...","register_url":"...","captcha_field":"g-recaptcha-response"},
 "accounts":[{"id":"a1","role":"A","storage_state":"state/a1.json","proxy":"px-07"}],
 "prior":{"captcha":"captcha.json","findings":"findings.jsonl"}}

// out
{"row":"4.1","test_id":"C4-01","status":"vuln|no|blocked|needs-auth|skipped",
 "severity":"crit|high|med|low","signal":"server-side observation in one sentence",
 "evidence":"evidence/C4-01/1/","replay":"python -m harness.replay C4-01 --evidence ...",
 "blocked_reason":null,"accounts_used":["a1"],"cost":{"requests":14,"captcha_solves":0}}
```

`status` values come from your index: `no`, `blocked`, `needs-auth` are all valid results. A `blocked` row is a lead, not a failure, exactly as your index says.

---

## 2. Agent roster

Fifteen agents: the captcha gate, the 14 categories. Two of the 14 (C3, C0) have extra duties. Everything else is "read your matrix file, run your rows, report."

Shared tool surface, available to every agent, and nothing else:

| Tool | Does |
|---|---|
| `browser.open(account_id, url)` | Returns a Playwright page bound to that account's context and proxy. The only way to reach the network. |
| `browser.clean(url)` | A fresh context, no cookies, no storage, same proxy pool. This is what replaces `curl` in the "clean client" checks. |
| `browser.act(steps)` | Declarative actions: fill, click, drag, wait_for, read_response, intercept. Each step is logged. |
| `browser.capture(tag)` | Writes trace, HAR, screenshot, storage_state into the row's evidence dir. |
| `mail.*` | §6. |
| `accounts.request(role, props)` | Registrar only in the write direction; everyone else gets a lease. §3. |
| `captcha.token(vendor, sitekey)` | Returns a token from the current working technique or the solver. §4. |
| `state.get/set(key)` | Per-run key-value for carrying values between rows (a captured token, a reset link). |
| `report.row(result)` | The only write path for results. |

There is no HTTP client, no `requests`, no `curl`, no shell in any agent. Rule 3 is enforced by removing the capability, not by asking politely.

| Agent | Job | Inputs | Outputs | Extra tools beyond the shared set |
|---|---|---|---|---|
| **C0 Captcha** | Open login and registration, fingerprint the captcha, try every technique in §4, decide bypass / solver / absent | Login + register URLs, `captcha.json` template, solver credentials | `captcha.json`, one report, a working `token_source` | `captcha.probe(technique)`, `captcha.solve(vendor, sitekey, url, proxy)` |
| **C3 Registration + Registrar** | Own every account creation; run C3's 14 tests | Account spec from the Operator, mail aliases | Rows in `accounts`, `sessions`, `mail_aliases`; C3 findings | `accounts.create(spec)`, `accounts.verify(id)`, `accounts.bulk(n)` |
| **C1 Login** | C1-01…08 | A | Findings | none |
| **C2 Reset** | C2-01…07 | A, mail | Findings | none |
| **C4 MFA** | C4-01…20 | A with MFA, mail | Findings | `mail.wait_for`, `mail.code` |
| **C5 Session** | C5-01…11 | A session snapshots | Findings | `browser.clean` |
| **C6 SSO** | C6-01…13 | A, an IdP you control for C6-05 | Findings | none |
| **C7 Path** | C7-01…06 | Protected-prefix list from P0 | Findings | none |
| **C8 CSRF** | C8-01…11 | A, a second origin you control | Findings | none |
| **C9 Rate limit** | C9-01…11 | A, `accounts.bulk` for 9-11 | Findings + per-axis attempt counts | `accounts.bulk(n)` (proxied to Registrar) |
| **C10 Leakage** | C10-01…13 | Mail, JS bundles, network log | Findings | `mail.raw` |
| **C11 Authz** | C11-01…08 | A and B | Findings | none |
| **C12 Client trust** | C12-01…08 | Flows already mapped in P2–P5 | Findings, each with a clean-client recheck | `browser.clean` |
| **C13 IdP defaults** | C13-01…07 | P0 JS secrets | Findings | none |
| **C14 Injection** | C14-01…06 | A | Findings | none |

Agent prompt shape, identical for all 14: *you own `NN-*.md`; the universal rules in `00-INDEX.md` apply; run only the row you are given; a VULN requires the server-side signal named in the row; if the row cannot run, return `blocked` with the reason and stop; never create an account unless you are C3.*

---

## 3. Account lifecycle and the identity store

Your rule 6 has two halves, and both are code, not convention.

**One creator.** C3 is the Registrar. No other agent holds `accounts.create`. If C9 needs 20 accounts for a disposable-domain test, it calls `accounts.bulk(20)` and the Registrar creates them. If C3 is unavailable, account-dependent stages stop; they do not fall back to self-service creation.

**One owner per account at a time.** An account is leased, not shared. A lease is `(account_id, agent, phase, row, acquired_at)` with a 20-minute expiry. Two agents on one account produce interleaved cookies and false findings.

### States

```
spec → created → pending → verified → active ─┬→ mfa_enrolled → active
                                              ├→ locked        (rate-limit/lockout tests)
                                              └→ burned        (banned, captcha-looped, or IP dead)
```

`burned` is terminal for the account and its proxy. Findings from a burned account stay valid; findings recorded after the burn are dropped.

### Store: one SQLite file, `state/identities.db`

```sql
accounts(id, target, email, alias, password_ref, role,        -- A | B | bulk | admin_probe
         status, proxy_id, created_by, created_at, verified_at, burned_reason, notes)
sessions(id, account_id, storage_state_path, issued_at, last_ok_at, cookie_names)
proxies(id, host, port, user_ref, country, asn, assigned_account_id, health, burn_reason)
mail_aliases(alias, account_id, target, created_at, last_seen_at)
leases(account_id, agent, phase, row, acquired_at, expires_at)
state(run_id, key, value, written_by)                          -- cross-row carry
captcha_state(target, host, vendor, sitekey, field_name, enforced_on, verdict,
              technique, token_source, solved_at, notes)
```

`password_ref` and `user_ref` are pointers into a local secrets file, never the value itself. `storage_state_path` holds live session cookies: it stays on disk, is never quoted into a report, and is deleted at run end unless the account is being kept.

### Lifecycle, end to end

1. Operator reads the account spec for the target: how many, which roles. Default is A (attacker) and B (victim-shaped), plus `bulk` only if a C9 row needs it.
2. Operator reserves a free proxy for each account and writes `accounts` rows as `spec`.
3. Registrar creates the account through the registration page in Playwright, on that account's proxy, with its own alias from the mail MCP. Captcha tokens come from `captcha.token()`.
4. Registrar waits for the verification mail, follows the link **through the same browser context and proxy** (a link opened from a different IP is a classic false `blocked`), and confirms the account is `verified`.
5. Registrar saves `storage_state` and flips the account to `active`.
6. Any agent needing A takes a lease and loads `storage_state`. It does not log in again unless the row is about logging in.
7. After the run: `sessions` and `storage_state` deleted unless the Operator is told to keep the account.

### What is stored, and what is not

Stored: email, alias, account id, role, status, proxy binding, session state file, timestamps, which agent created it. Not stored: plaintext passwords in the report, cookies in any finding, tokens in any file outside `evidence/`.

---

## 4. Captcha bypass matrix

Your step 1 asks for a matrix of all techniques plus whatever the scenario suggests. Twenty rows, ordered cheapest first. Each row is one `captcha.probe()` call with a binary pass signal.

The decision procedure at the end is what C0 actually implements.

### Group A: enforcement failures (no solving needed; these are the findings)

| # | Technique | Applies to | Probe | Pass signal |
|---|---|---|---|---|
| A1 | Token field absent | all | Submit the form with the captcha field removed from the payload entirely | Account created / login succeeds |
| A2 | Empty value accepted | all | Submit with `""` in the field | Succeeds |
| A3 | Arbitrary value accepted | all | Submit `"1"`, `"PASSED"`, a 40-char random string | Succeeds (server checks presence, not validity) |
| A4 | Token replay, same account | v2, hCaptcha, Turnstile | Mint one valid token, use it on two consecutive submits | Second submit succeeds |
| A5 | Token replay across accounts | same | Token from A's session used in B's submit | B succeeds |
| A6 | Stale token | all | Use a token 10 minutes after minting (v3 tokens expire in ~2 min) | Succeeds |
| A7 | Cross-host token | v2, hCaptcha | Mint a token on your own page with the same public sitekey, submit it to the target | Succeeds → hostname not validated |
| A8 | Captcha script never loaded | all | Block `google.com/recaptcha/*`, `hcaptcha.com/*`, `challenges.cloudflare.com/*` in `context.route`, then submit | Succeeds |
| A9 | Test key in production | reCAPTCHA v2 | Compare the page's `data-sitekey` to Google's published test site key `6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI`; if equal, the secret is Google's test secret and every token passes | Sitekey matches → guaranteed pass |
| A10 | v3 `action`/`score` not enforced | v3, Enterprise | Mint a token with a different `action` than the form uses; also submit a token from a headless context | Accepted |
| A11 | Gate on step 1, absent on final submit | multi-step signup | Complete step 1 by hand, then replay the final step's request with no token | Account created |
| A12 | Alternate surface has no captcha | any | Hit the API/mobile/ROPC endpoint the SPA uses (this is your C1-06 row) | Login/token issued without any token |
| A13 | Captcha on login, not on register (or reverse) | any | Enumerate both pages and both endpoints | One side unprotected |
| A14 | Client-side only | SPA | Flip the response field to success, then prove server state from `browser.clean` | Clean client shows the action happened |
| A15 | Format check only | all | Token of correct length/prefix but random body | Accepted |

### Group B: solving (costs money or time; this is the fallback)

| # | Technique | Applies to | Probe | Pass signal |
|---|---|---|---|---|
| B1 | Checkbox pass on a warm profile | v2 | Persistent profile, residential IP, real UA, browse 2 pages before the form, then click the checkbox | Checkbox passes with no image challenge, 5/5 runs |
| B2 | Audio challenge + speech-to-text | v2 | Switch to audio, transcribe, submit | Passes; repeatable rate noted |
| B3 | hCaptcha accessibility cookie | hCaptcha | Load your own accessibility token (encrypted cookie, reusable several times a day, refreshed periodically) into the context | Challenge auto-passes |
| B4 | Solver API token | v2, hCaptcha, Turnstile, FunCaptcha, GeeTest | `captcha.solve()` returns a token; inject into `g-recaptcha-response` / `h-captcha-response` / `cf-turnstile-response` | Server accepts |
| B5 | Solver with the account's proxy | Turnstile, region-locked | Re-run B4 with `proxy` passed to the solver so the token is minted from the same egress IP | Only then accepted (proxyless tokens rejected) |
| B6 | Cloudflare clearance reuse | cf challenge | Solve once, keep the same IP and UA, reuse `cf_clearance` for the session | Cleared for the session lifetime |
| B7 | Slider / puzzle | GeeTest, custom | Solver returns a drag offset; drag with humanized mouse steps, not one jump | Passes |
| B8 | Simple image / math captcha | legacy | Read the challenge image, OCR or evaluate the expression | Passes |

### Group C: score evasion (not a bypass; keeps the run alive)

| # | Technique | Applies to | Probe | Pass signal |
|---|---|---|---|---|
| C1 | Humanized driver | v3, Turnstile, managed | Real UA, no `navigator.webdriver`, bezier mouse, per-key delay, no `--headless` marker | Login accepted; measure pass rate over 5 runs |
| C2 | Warm session | v3, DataDome, PerimeterX | Visit homepage and one product page before the auth page in the same context | Pass rate rises; record both numbers |

### The decision procedure C0 runs

1. Fingerprint: which vendor, which sitekey, which field name, on which pages, and is the widget invisible. One page load, no interaction.
2. No captcha at all → `verdict: absent`, done in under a minute.
3. Run Group A in order. Stop at the first pass. Record it as a **bypass finding** and write the report your step 1 asks for.
4. Group A exhausted → run Group B cheapest first (B1, B3, B2, B6, then B4/B5). A pass here is **not** a finding: it is a token source. Record it as `verdict: solver`.
5. Group C is always applied before B, because a humanized driver often removes the need to solve at all.
6. Nothing works → `verdict: none`. The run aborts with a report saying so. This is your step 1's "closes and reports no bypass found", except the run does not continue into P0–P13 with a broken gate.

Two details that decide whether C0's verdict survives into P1: the token source must be callable from another agent's context on that account's proxy (`captcha.token()` wraps it), and B5 must be the default when the target uses Turnstile, because a proxyless token from a different IP is rejected by some sites and looks like a failed bypass.

---

## 5. Playwright harness

The harness is the only thing that touches the network. Four requirements make a finding reproducible; everything else is convenience.

### 5.1 Context model

Three context types, all launched with the same fingerprint settings:

- **account**: one persistent context per account, proxy bound to the account, `storage_state` loaded and saved. Default for every test.
- **clean**: fresh context, no cookies, no storage, used for every "prove it server-side" check that the repo's rules demand. This is what replaces `curl`.
- **probe**: a context whose requests are deliberately modified (blocking the captcha script, dropping a field). Every probe context records what it modified, because a probe that changes the environment proves nothing unless the change is named.

Fixed per run, recorded once in `run.json`: user agent, viewport, locale, timezone, `--disable-blink-features=AutomationControlled`, and the `navigator.webdriver` patch. These must not drift mid-run or the target's bot score moves and you cannot tell a bypass from a lucky session.

### 5.2 Routing middleware

One `context.route('**/*')` per context, and every request goes through it. It does three things and refuses to do more:

1. **Scope check.** Host must be in `scope.txt` for this target. Not in scope → `abort()`, logged as `out_of_scope`. This is the one place where a mistake is unrecoverable, so it is a hard abort, not a warning.
2. **Tagging.** Every request gets `(run_id, phase, row, test_id, account_id, context_type)`. This is what makes evidence sortable and what lets the report say which test a request belonged to.
3. **Logging.** NDJSON line per request: method, URL, status, content-length, whether a body was captured. Bodies captured only for auth endpoints, and scrubbed of `Set-Cookie` values before hitting disk.

### 5.3 Evidence layout

Per row, per attempt:

```
evidence/<test_id>/<attempt>/
  trace.zip            Playwright trace, full
  network.ndjson       tagged requests
  before.png after.png
  storage_state_after.json   (secret, excluded from the report)
  result.json          the row's output object
  env.json             UA, viewport, proxy id, captcha verdict in force
```

`result.json` plus `env.json` plus the trace is enough for someone else to rerun the row and get the same answer. That is the standard: a finding nobody can replay is a note, not a finding.

### 5.4 The clean-client recheck

Every `vuln` from C11, C12 and any "response tampering" row is re-run in a `clean` context before it is written. The harness does this automatically: `verify_server_state(test_id)` replays the decisive request with no cookies and no local modifications. If the clean client does not show the effect, the status is downgraded to `no` with the note `client-side only`, which is the language your C12 file already uses. This replaces the separate validator agent.

### 5.5 What the harness refuses

- Raw HTTP: no `requests`, `httpx`, `aiohttp` import anywhere in the agent process. The dependency is not installed, so the rule cannot be broken by accident.
- Header-only tests: if a row's steps say "send `Host`/`X-Forwarded-For`", the harness sets it via `route` continuation on a real browser request, not a synthetic one.
- Parallel work on one account: the lease enforces it.
- A second browser for the same account: `browser.open` returns the existing context if the lease is held by the caller.

---

## 6. Mail MCP server

One local MCP server, stdio, no network listener. It is the only source of verification links and codes.

**Read-only by design.** You asked for a mailbox agent that reads messages and passes them to other sub-agents. The passing is the MCP tool return; there is no outbound mail capability at all. Nothing in the pipeline needs to send mail, and an agent that can send is an agent that can mail a target's users by accident.

### Tools

```python
mail.create_alias(target: str, account_id: str) -> {alias: str}
    # catch-all on your domain: <target>-<account>-<rand>@yourdomain
    # one alias per account, so every inbound mail maps to exactly one identity

mail.wait_for(alias: str, timeout_s: int = 120,
              from_contains: str | None = None,
              subject_contains: str | None = None,
              since: str | None = None) -> Message
    # polls, returns the first match; raises Timeout with count of seen messages

mail.get(message_id: str, raw: bool = False) -> {subject, from, to, received_at,
                                                text, html, headers, links[]}
    # raw=True returns the source, for C10-02 (password in cleartext) and C10-04 (http:// links)

mail.links(message_id: str) -> [{url, host, is_redirector, final_host}]
    # flags tracking/redirect wrappers: google.com/url, sendgrid, mailgun, bit.ly
    # a link whose host is outside scope is marked and must not be followed without the Operator

mail.code(message_id: str, pattern: str | None = None) -> {code: str, kind: "otp"|"token"}
    # default patterns: 4-8 digit codes, and long hex/base64url tokens

mail.mark(message_id: str, tag: str) -> None
```

### Rules the server enforces

- One alias per account, created before the account is. A mail arriving at an unknown alias is rejected, not delivered to an agent, because an unknown alias means a flow leaked an address.
- `wait_for` never returns a message older than `since`; default `since` is the alias creation time. This prevents a stale verification mail from a previous run being used.
- Links are resolved to `final_host` before the agent sees them. A verification link that redirects through a tracker is a scope risk, and the agent must know before clicking.
- Raw HTML and headers are available, because C10 needs them, but the default return is text plus links.

### Implementation for one person

An IMAP IDLE loop against the catch-all mailbox, SQLite for `mail_aliases` and a `messages` cache, ~300 lines. No SMTP. If your provider has a webhook API, use it instead of IDLE; the tool surface does not change.

---

## 7. Per-account proxy scheme

One IP per account, sticky, bound at creation, never shared. This is your rule 5, and it exists because account flows (registration, verification click, login) that change IP mid-flow trip fraud checks, and a tripped fraud check reads exactly like a vulnerability.

| Concern | Decision |
|---|---|
| Granularity | 1 proxy ↔ 1 account, sticky for the account's whole life |
| Binding moment | Before account creation, recorded in `proxies.assigned_account_id` |
| Reuse | The verification link is opened on the same proxy. Reset links, OTP flows, email changes: same proxy |
| Rotation | Only when the IP is burned (banned, captcha-looped, ASN blocked). Rotating marks the account `burned`; it does not get a new IP mid-life |
| Captcha | Solver tokens minted through the same egress (B5) whenever the vendor binds tokens to IP |
| `cf_clearance` | Same IP and UA as the solve. It is tied to the visitor it was issued to, so a new IP invalidates it |
| The captcha agent | Gets its own dedicated "recon" proxy, no account, so S0 probing does not contaminate an account's IP reputation |
| Pool size | `accounts_per_target × targets_in_parallel + 1` (the recon IP). Start with 4: A, B, bulk, recon |
| Type | Residential or mobile for anything with bot scoring; datacenter is fine only for targets with no WAF |

Failure handling: two consecutive `403`/challenge responses on an account's proxy → mark the proxy `unhealthy`, stop that account's rows, and report it. Do not retry through the same IP; that is how a soft block becomes a hard ban.

---

## 8. Report format the Operator receives

Two artifacts per run, plus the evidence tree.

### `run-report.md`

```markdown
# <target>: auth surface run <run_id>
Scope: <hosts> | Authorized under: <program, ID> | Started/ended: <times, Cairo>
Captcha: <vendor> | verdict: bypass|solver|absent|none | technique: <id> | evidence: <path>

## Findings
| ID | Test | Sev | Status | One-line signal | Accounts | Evidence |
|----|------|-----|--------|-----------------|----------|----------|
| F1 | C4-01 | crit | vuln | OTP 0000 accepted for any enrolled number | a1,a2 | evidence/C4-01/2/ |

## Per finding
### F1: C4-01 default OTP accepted
Precondition, accounts, exact steps (numbered, replayable), the server-side signal observed,
the clean-client recheck result, leak path, impact, remediation, dedup hints, confidence,
and the replay command.

## Coverage
| Phase | Rows | vuln | no | blocked | needs-auth | skipped |
Blocked reasons grouped by cause (captcha, rate limit, WAF, missing account, out of scope).

## Run facts
Accounts created / burned, proxies used and their health, captcha solves and cost,
total requests, wall time, rows that never ran and why.
```

### `findings.jsonl`

One line per row, the exact `result` object from §1. This is what feeds dedup and what you diff against a previous run.

### Rules the Operator applies

- A row with `status: vuln` and `severity: crit|high` is listed first, but nothing is called a finding until the clean-client recheck exists in `result.json`.
- `blocked` rows are listed as leads with the blocking cause. They are never counted as "tested".
- The report never contains cookies, tokens, or passwords. Evidence paths only.
- Coverage is mandatory. The whole point of a matrix over a vibe-driven scan is that you can see the 60 rows that did not run.

---

## 9. Stop rules

Three levels, all enforced in code by the harness and the Operator, not by prompt text.

### Per probe (inside one row)

- Max 3 attempts per probe variant.
- Stop the row on 2 consecutive identical block signals (same status, same body hash).
- Stop immediately on any `429` or on a `403` that appears after previously-`200` responses on the same proxy.
- Never exceed the row's request budget, default 30 requests, 60 for C9 rows.

### Per agent (inside one stage)

- Stop the agent after 3 consecutive `blocked` rows with the same reason. Return the stage with what is done.
- Stop on account lockout or `burned`. Do not switch to another account to continue the same row; that changes the test.
- Stop on a 5xx rate above 5% of requests in the stage. That is the target breaking, not a finding.
- Stop on any out-of-scope host. Hard stop, whole run.
- C9 only: stop a rate-limit probe at 100 attempts, or as soon as lockout/throttle is observed, whichever is first. Your index's "stop at proof" applies.

### Per run (Operator)

- Abort if S0 returns `verdict: none`.
- Abort if the kill-switch file `STOP` exists in the run directory, checked before every dispatch.
- Abort if the solver spend for the run exceeds the cap.
- Abort if more than half of one phase's rows come back `blocked` for the same cause. That means the gate is broken, not that the target is hardened, and continuing burns the account pool.
- Abort if two accounts burn in one phase.
- Always finish: write the report even on abort, with the coverage table showing where it stopped. A run that dies silently is worse than a run that reports nothing.

### Never (from your own universal rules, unchanged)

No real user accounts. No exfiltration beyond proof. No mass mail. No destructive action on anything but a disposable object you created. Timing tests need 30+ samples with 2 warm-ups dropped.

---

## 10. Build order for one person

| Step | Work | Days |
|---|---|---|
| 1 | Harness: three context types, routing middleware, scope check, evidence writer, replay command | 3 |
| 2 | Identity store + Registrar (C3 create/verify path only) | 2 |
| 3 | Mail MCP: alias, wait_for, links, code | 2 |
| 4 | C0 Captcha: Group A (15 probes), then B4 solver, then Group C | 3 |
| 5 | Orchestrator: parse the order file, lease accounts, dispatch, collect | 2 |
| 6 | Agent prompts: 14 files, one per category, plus shared policy | 2 |
| 7 | Operator: report template, coverage table, clean-client recheck hook | 2 |
| 8 | One target end to end: S0 → P0 → P1 → P2 → P3, then stop and read the report | 3 |

Nineteen days to a working pipeline through P3 on one target. P4–P13 need no new code, only the agent prompts from step 6, which is why they come last: the first real run tells you whether the row format survives contact with a live site.

---

## 11. Questions only you can answer

1. **Mailbox.** Do you have a domain you can point a catch-all at, or should the MCP server read a provider mailbox (Gmail/Outlook API) with plus-addressing? This decides §6's implementation.
2. **Solver.** Which API (2Captcha, CapSolver, Anti-Captcha, other), and what monthly cap should the Operator enforce? It is the only per-run cost besides proxies.
3. **Proxies.** Which provider, and how many accounts per target: A and B only, or also bulk accounts for the disposable-domain rows?
4. **Runtime.** Are these agents markdown files in your coding agent (OMP/OpenCode style, one file per agent with its own tools), or a standalone Python process? That decides whether §2's roster is 15 prompt files or 15 classes.
5. **Authorization.** Which programs are these targets in, and do any forbid automated testing? The scope allowlist in §5.2 is only as good as the list you give it.
6. **IdP for C6-05.** Do you have a SAML/OIDC IdP you control (Keycloak locally is enough) to point the target's SSO parameter at?
7. **Two things I decided, tell me if wrong.** (a) No outbound mail capability at all, even though you mentioned sending; the MCP return covers passing messages to other agents. (b) `curl` in your repo's clean-client checks becomes a clean Playwright context, because rule 3 says no raw HTTP.
