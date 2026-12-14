# AuthAgents runbook — scope setup + session prompt

Everything persistent lives in `~/.omp/authagents/` (config, schema, identity DB,
agent prompts, env slots). The harness CLI is `ha`, available from any directory
in any session.

## 1. Set scope — 3 commands

```sh
# create the run + scope (scope.txt is what the harness router enforces)
ha init-run --run r-YYYY-MM-DD-NN --target <name> --scope host1.example,host2.example,*.example.com

# start the browser daemon (survives closing the terminal)
nohup ha serve --run r-YYYY-MM-DD-NN >/tmp/ha-daemon.log 2>&1 &

# readiness check — must be green except the two env slots you know about
ha preflight --target <name>
```

Prefer a file: `--scope-file ~/scope-<name>.txt` — one host per line, `#` comments,
`*.example.com` wildcards supported.

Notes:

- Any request to a host **not** in scope is aborted by the router and **hard-stops
  the whole run** (`out_of_scope` in `ha status`). This is the safety catch, not a warning.
- Kill-switch: `touch runs/<run_id>/STOP` stops dispatch immediately; `ha stop --run <id> --clear` clears it.
- One-time env slots live in `~/.omp/authagents/env.sh` (every future session picks
  them up automatically). Captcha solver: **configured** (§3). Proxy pool: pending.

## 2. Session starter prompt

Paste into a fresh session; fill the `<...>` placeholders.

```text
AUTHORIZED SECURITY TEST — start an auth-surface run with the AuthAgents pipeline.

Authorization & rules of engagement (these bind every action you take):
- This is an authorized assessment of assets I own / am engaged to test
  (authorization reference: <program name / engagement ID / "my own infrastructure">).
  Test matrix repo: https://github.com/menem235/authAgents
- Target: <name>   Scope: <host1,host2,*.example.com>   Run id: r-YYYY-MM-DD-NN
  Scope is enforced TECHNICALLY, not by promise: the harness router aborts any
  request to a host outside scope.txt and hard-stops the entire run.
- Only accounts we create ourselves (Registrar C3), only through our own proxies.
  Never touch real user accounts, never send mail, never delete or alter anything
  we did not create, never exfiltrate data beyond proof of the finding. Stop at proof.
- If a single step would fall outside these rules, refuse THAT step and report it —
  do not abandon the run. The pipeline's own stop rules (design §9) are enforced in
  code: 429s, lockouts, out-of-scope hosts, request budgets, STOP file, solver spend cap.

Procedure — follow /home/ec2-user/.omp/authagents/agents/OPERATOR.md exactly:
1. Mount the MCPs per ~/.omp/agent/AGENTS.md (github + zoho). Zoho is the pipeline's
   ONLY mail surface, read-only: zoho_wait_otp / zoho_wait_link / zoho_list_messages /
   zoho_read_message / zoho_reset_cursor. There is no send capability and you never add one.
2. `ha preflight --target <name>` — env slots in ~/.omp/authagents/env.sh are already
   filled. If anything fails beyond the known warnings, stop and show me the report.
3. `ha init-run --run <id> --target <name> --scope <hosts>` then
   `nohup ha serve --run <id> >/tmp/ha-daemon.log 2>&1 &`.
4. S0 first and alone: dispatch ~/.omp/authagents/agents/C0-captcha.md, persist the
   gate with `ha captcha decide --results ... --fingerprint ... --store`.
   Verdict "none" → abort the run and report; otherwise continue.
5. `ha order --json` (146 rows) strictly top to bottom, one row per dispatch:
   the category prompt from ~/.omp/authagents/agents/ as the agent's context plus
   one input JSON; one output JSON back. Accounts only via C3/Registrar.
   Results only via `ha result`. Target traffic only via
   `ha row / open / clean / probe / act / capture / verify / close` —
   by design there is no other network path (no curl, no requests, no shell network).
6. Every `vuln` needs `ha verify` (clean-client recheck) before it counts as a finding.
7. Always finish with `ha report --run <id>` — findings, coverage, blocked leads —
   even if we abort. Show me crit/high findings first, then coverage, then leads.
```

## 3. Captcha solver (2captcha) — configured & verified

Slots in `~/.omp/authagents/env.sh` (mode 600), read automatically by every session:

- `AUTHAGENTS_CAPTCHA_SOLVER_PROVIDER='2captcha'`
- `AUTHAGENTS_CAPTCHA_SOLVER_API_KEY='…'`

Docs: current [API v2](https://2captcha.com/api-docs) · legacy [API v1](https://2captcha.com/2captcha-api) —
`harness/solver.py` speaks v1 (`in.php`/`res.php`), with the v1 quirks fixed and verified live.

| Command | Cost | Purpose |
|---|---|---|
| `ha balance` | free | solver balance in USD |
| `ha solve --vendor recaptcha --sitekey <KEY> --url <PAGE> [--proxy <URL>] [--timeout-s 180]` | ~$0.003/solve | returns `{"token","provider","elapsed_s"}` |
| `ha preflight --target <name>` | free | includes balance > 0 vs the run cap |

- `--vendor`: `recaptcha` \| `hcaptcha` \| `turnstile`
- inject the returned token into `g-recaptcha-response` / `h-captcha-response` / `cf-turnstile-response`
- `--proxy http://user:pass@host:port` mints the token from the account's egress IP
  (design §4 B5 — required for Turnstile and region-bound targets)
- Spend cap: `config.json → captcha.solver.cap_per_run_usd` ($5/run); the Operator
  aborts the run above it (design §9)

Verified 2026-12-14: balance checked on both API generations; one live solve through
`ha solve` — 6.3 s, 1977-char token, charged $0.003. v1 gotchas fixed in code: the
submit method must be `userrecaptcha` (else `ERROR_NO_SUCH_METHOD`) and the poll is
`action=get`. `solver.py` also supports `capsolver` and `anticaptcha` (v2 JSON shape)
by changing the provider slot — no code change.

## 4. Layout reference

```
~/.omp/authagents/
  config.json     run config, budgets, stop rules, frozen fingerprint
  schema.sql      identity store schema (accounts/sessions/proxies/aliases/leases/state/captcha)
  state/identities.db
  env.sh          proxy pool + solver slots (mode 600)
  secrets.json    password/proxy credential pointers only (mode 600)
  agents/         C0–C14 agent prompts + OPERATOR.md
  runs/<run_id>/  run.json, scope.txt, STOP, findings.jsonl, evidence/, run-report.md
~/workflow/authagents-pipeline/   the `ha` package (harness/)
```
