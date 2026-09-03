# Configuration

conductor reads one YAML file (default `~/.config/conductor/config.yaml`) plus
an optional sibling `conductor.env` for secrets. Every subcommand (`run`, `validate`,
`replay`, `sweep`, `status`, `report`, `force`, ...) loads config the same way, so
`conductor validate` is a reliable preflight for what `conductor run` will do.

## File layout

```
~/.config/conductor/
  config.yaml        # main config
  conductor.env       # KEY=VALUE secrets, chmod 600, loaded before ${ENV} expansion
~/.local/state/conductor/
  state.json          # dedup/attempt/backoff state, per PR/issue
  audit.jsonl          # append-only audit log (rotates to .jsonl.1 at audit_max_size)
  runs.json            # in-flight multi-step workflow checkpoints
  sessions.json        # persisted controller session bindings (broker)
  holds.json           # hand-off agents the reaper must never archive
  paused              # presence = dispatch is paused (conductor pause/resume)
  conductor.pid       # pidfile, used by `sweep --now`
  control.sock         # unix socket for `conductor force`
```

`conductor.env` lines are `KEY=VALUE` (comments with `#`, quotes trimmed) and only
set a variable **not already present** in the process environment — so a real
exported secret always wins over the file. `${VAR}` references anywhere in
`config.yaml` are expanded against the combined environment (`conductor.env` +
real env) at load time; an undefined reference is left unexpanded (not blanked),
so a typo surfaces immediately as a broken config value rather than silently
empty.

## Top-level shape

```yaml
imports:
  - integrations.yaml
  - "rules-*.yaml"

integrations:
  - type: github
    name: primary
    app: { app_id: 123456, private_key_path: ~/.config/conductor/github-app.pem }
    webhook: { smee_url: ${GH_SMEE_URL} }
    defaults: { actions: { ... } }
    rules: [ ... ]

agents:
  fixer:
    provider: anthropic
    model: claude-opus-4
    archive_when_done: true
  planner:
    provider: anthropic
    model: claude-sonnet-4
    workspace: local

controllers:
  review-agent:
    agent: claude-code
    default: true

handoffs:
  default:
    web: { base_url: https://handoff.example.com, tunnel: { provider: cloudflared } }
    default: true

control:
  enabled: true
  pause_label: "conductor:off"
  shadow: false
  max_concurrent_agents: 3
  max_agents_per_hour: 0

notify:
  on: [escalate, needs_input]
  slack_webhook_url: ${NOTIFY_SLACK_WEBHOOK}
  digest: 1h

store:
  state_ttl: 720h
  max_tracked_prs: 5000
  audit_max_size: 50MB

update:
  auto: true
  interval: 10m
  apply: true

paseo_bin: paseo
dry_run: false
adopt_open_workspaces: false
agent_guidance: null
```

### `imports` — splitting config across files

`imports: [file1.yaml, "glob*.yaml"]` — paths are resolved relative to the
importing file's directory; globs expand at load time. Merge semantics:

- Maps deep-merge; the **importing file's own keys win** on conflict (so
  `config.yaml` can override a value an imported file also sets).
- Lists (e.g. `rules:`, `integrations:`) **concatenate** rather than replace.
  Diamond imports (the same file imported twice via different paths) and
  cyclic imports are deduplicated/detected rather than looping or double-adding.
- Each imported file gets its own `${ENV}` expansion pass.
- A single-file config (no `imports:` key) is unaffected — the merge path is
  opt-in and re-marshals/re-parses so custom unmarshalers (`Duration`,
  `ByteSize`) still run correctly on the merged result.

### `control:` — kill switch, shadow, and throughput caps

```go
type Control struct {
    Enabled             *bool  `yaml:"enabled"`             // default true
    PauseLabel          string `yaml:"pause_label"`
    Shadow              bool   `yaml:"shadow"`
    MaxConcurrentAgents *int   `yaml:"max_concurrent_agents"` // default 3; <=0 = unlimited
    MaxAgentsPerHour    int    `yaml:"max_agents_per_hour"`   // default 0 = unlimited
}
```

| Field | Meaning |
| --- | --- |
| `enabled` | Global kill switch. `false` makes the engine skip every trigger silently. Default `true`. |
| `pause_label` | A GitHub label (e.g. `conductor:off`) that parks a PR/issue — any trigger whose `Context["labels"]` contains it is skipped with `"carries pause label"`. Works for both state-change events (which carry labels natively) and comment/review feedback triggers (which are enriched with the head ref + labels via a REST fetch specifically so this works there too). |
| `shadow` | Global dry-run: nothing is dispatched for real, everything just logs what would run. A per-action `shadow: true` does the same for one action. |
| `max_concurrent_agents` | Caps agents running at once (a concurrency semaphore). Default **3**. `0` or negative = unlimited. |
| `max_agents_per_hour` | Caps agent dispatches per rolling hour (sheds excess, logs, records an attempt so it isn't forgotten — retried on the next pass). Default **0 = unlimited**. |

Runtime pause/resume (no restart): `conductor pause` writes a `paused` marker
file (checked per-trigger); `conductor resume` removes it. Independent of
`control.enabled` (which is a config-file toggle requiring a config reload).

### `notify:` — see [[Notifications]]

### `store:` — state, audit log, retention

```go
type Store struct {
    StateFile     string   `yaml:"state_file"`     // default <state dir>/state.json
    AuditLog      string   `yaml:"audit_log"`       // default <state dir>/audit.jsonl
    StateTTL      Duration `yaml:"state_ttl"`       // default 720h (30 days)
    MaxTrackedPRs int      `yaml:"max_tracked_prs"` // default 5000, LRU-capped
    AuditMaxSize  ByteSize `yaml:"audit_max_size"`  // default 50MB, rotates to .1
}
```
A record (dedup/attempt state for one PR/issue) is deleted outright when the PR
closes, TTL-evicted if untouched for `state_ttl`, and LRU-capped as a backstop
once `max_tracked_prs` is exceeded (oldest `updated_at` evicted first). GC runs
once at startup and every 24h thereafter.

### `update:` — auto-update

```go
type Update struct {
    Auto     bool     `yaml:"auto"`
    Interval Duration `yaml:"interval"` // default 10m
    Apply    *bool    `yaml:"apply"`    // default true
}
```
`auto: true` polls `gh api repos/NodeSpy/conductor/releases/latest` conditionally
(ETag `If-None-Match`, so an unchanged release costs nothing against the rate
limit) every `interval`. `apply: false` stages a downloaded binary on disk without
restarting into it (you restart the service yourself later); `apply: true`
(default) restarts automatically — via a clean shutdown + service-manager
relaunch (`Restart=always` / `KeepAlive`) if launched under systemd/launchd, or
an in-place `exec` re-exec otherwise. See [[Installation]].

### `paseo_bin` / `dry_run` / `adopt_open_workspaces` / `agent_guidance`

| Field | Meaning |
| --- | --- |
| `paseo_bin` | Path to the `paseo` CLI. Default `"paseo"` (resolved via `PATH`). |
| `dry_run` | Global dry-run: every dispatch just logs its argv, never runs. |
| `adopt_open_workspaces` | Routes PR feedback (`new_comment`, `changes_requested`) to an agent workspace you already have open on the PR's head branch, instead of spawning a new worktree. Adopted agents are never labeled/reaped by conductor — they stay yours. |
| `agent_guidance` | Free text appended to every dispatched agent's prompt (after the identity/write wrapper). `null`/unset = built-in concise-tone default; `""` = no extra guidance; any text = replaces the default. Overridable per-profile via `agents.<name>.guidance`. |

## The shared `Action` shape

Every integration's `actions:` (a single action or a map of named variants) uses
the same `Action` fields. Only a subset applies to any one kind — see each
[[Integration-GitHub|GitHub]]/[[Integration-Cron|cron]]/etc. page for which
fields that integration's kinds actually read.

```yaml
actions:
  type: agent                  # "agent" | "command"
  enabled: true                 # default true; false disables this variant
  backend: ""                   # override: "paseo" | "local" (rarely needed)
  shadow: false                 # per-action dry-run override
  checkout: branch-off          # "checkout-pr" | "branch-off" | "none"
  workdir: ""                   # explicit cwd (skips checkout resolution entirely)
  env: { KEY: "{{.repo}}" }     # extra env vars, templated
  agent: fixer                  # agents.<name> profile (type: agent)
  prompt: "..."                 # templated prompt (type: agent)
  command: ["gh", "pr", "comment", ...]  # templated argv (type: command)
  rerequest_review: false       # append RerequestReviewGuidance to the prompt
  exclude: { branches: [], labels: [], title: "" }
  retry: { while_output_matches: "...", interval: 1m, timeout: 15m }
  # workflow-only fields:
  steps: []                     # multi-step workflow — see Workflows
  id: ""                        # step id (defaults to step1, step2, ...)
  if: ""                        # step gate expression — see Workflows
  output_schema: {}              # JSON schema hint for a schema-producing step
  background: false              # hand-off step — see Hand-offs
  handoff: ""                    # named handoffs: entry for a background step
  # applicability filters (kind-dependent — see each integration page):
  reviewer: {}
  assignee: {}
  max_attempts_per_head: 0        # 0 = default 3 (except new_comment, uncapped)
  ignore_checks: []
  flaky_rerun: { enabled: false, max: 1 }
  stuck_after: 30m
  poll_interval: 15m
  from_users: []
  ignore_users: []
  labels_any: []
  labels_all: []
  authors: []
  sole_assignee: false
  require_label: ""
  include_prereleases: false
  method: ""
  gates: {}
  project: {}
```

### Named action variants

Any integration's `actions:` field accepts either a single `Action` (bare) or a
map of named variants, each a full `Action`:

```yaml
actions:
  triage:
    type: agent
    agent: planner
    prompt: "..."
  fix:
    type: agent
    agent: fixer
    checkout: branch-off
    prompt: "..."
```

Each enabled variant that passes its own applicability filters emits its own
`core.Trigger` (same `Kind`, distinct `Variant`) — so one webhook event can fan
out into several independent dispatches (e.g. one that comments and one that
opens a fix branch). Disable one without removing it via `enabled: false`.

### `retry:` (step/action-level output retry)

```yaml
retry:
  while_output_matches: "still building"   # regex against captured output
  interval: 1m                              # default 1m
  timeout: 15m                              # default 15m
```
Only meaningful for a foreground (`Wait: true`) dispatch — a workflow step, not
a fire-and-forget top-level action. Re-runs the same step on `interval` while
its output matches the regex, giving up (not failing) after `timeout` — the
periodic sweep is the backstop for anything still unresolved.

### `exclude:`

```yaml
exclude:
  branches: ["release/*"]   # head-branch glob
  labels: ["no-autopilot"]  # case-insensitive label name
  title: "[skip-ci]"        # case-insensitive substring
```

### `gates:` (free-form, interpreted per kind)

A `map[string]any` read differently by different kinds — `merge_ready` reads
`not_draft`/`merge_state`/`review_decision`/`non_author_approval`/
`threads_resolved` (booleans, all on by default, opt out individually);
`issue_matched` reads `no_branch` (bool) and `project` (field→value(s));
`review_requested` reads `not_draft` (bool, default **off** — opt in). See
[[Integration-GitHub]] for the full semantics of each.

## Config loading order and validation

`conductor validate [--config PATH]` loads config + builds every integration +
cross-checks every `agent:` reference in `actions:` against a defined
`agents.<name>` profile, then prints `ok: N integration(s) configured (M
enabled), K agent profile(s)`. Run this after any edit — it's the same load
path `run` uses, so it catches typos before they reach the running daemon.

Config directory resolution (`configDir()`): `~/.config/conductor`. Override the
file with `--config PATH` on any subcommand. See [[Installation]] for the
installer layout.

See also: [[Agents]] for the `agents:` profile shape, [[Controllers]] for
`controllers:`, [[Hand-offs]] for `handoffs:`, [[Workflows]] for `steps:`/`if:`,
and each `Integration-*` page for the per-kind fields under `actions:`.
