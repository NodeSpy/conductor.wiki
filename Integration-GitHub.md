# Integration GitHub

`github` is the primary integration: a GitHub App delivers webhooks (via smee or a
direct listener — see [[GitHub-App-Setup]]), and each event is normalized into one
of a fixed set of trigger kinds, matched against `rules:`/`defaults:`, and
dispatched as an `agent` or `command` action. Every kind below is a configurable
`action`; enable, disable, and tune it per repo.

## Config

```yaml
integrations:
  - type: github
    name: github
    enabled: true
    app:
      app_id: 123456
      private_key_path: ~/.config/conductor/github-app.pem
      webhook_secret: ${GH_WEBHOOK_SECRET}
      verify_signature: false          # false with smee, true behind a direct listener
    webhook:
      smee_url: ${GH_SMEE_URL}
      # listen: 127.0.0.1:8787
      # path: /webhook
    sweep:
      enabled: false                   # off by default; catch-up-only re-derivation
      interval: 6h                     # ceiling cadence once quiet/connected (default 6h)
      min_interval: 10m                # tight floor after startup/reconnect (default 10m)
      repos: ["your-org/*"]            # concrete owner/name, or an owner glob
    identity:
      read_token: app                  # app (default) | gh_auth | <literal>
      write_token: gh_auth             # gh_auth (default) | <literal PAT, e.g. ${GH_PAT}>
      commit_author: self              # self (default): commits/pushes carry your git identity
    retry: { max: 3, backoff: 10s }    # re-attempt a `paseo run` that fails with a transient git error
    project_map:                       # OPTIONAL: repo -> paseo project name (case-insensitive keys)
      EdnitionCode/RosterStream: ednition/rosterstream
    project_rewrite: { org: ednition } # OPTIONAL org-wide shortcut; project_map wins
    defaults:
      me: { logins: [your-login] }     # your GitHub login(s) — defines "you"
      actions:
        merge_conflict:  { type: agent, agent: fixer, prompt: "..." }
        pr_behind:       { type: command, backend: local, command: ["gh","pr","update-branch","{{.repo}}#{{.pr}}"] }
        failing_checks:  { type: agent, agent: fixer, flaky_rerun: { enabled: true, max: 1 }, prompt: "..." }
        stuck_checks:    { type: command, backend: local, stuck_after: 30m, poll_interval: 15m, command: ["..."] }
        changes_requested: { type: agent, agent: fixer, rerequest_review: true, prompt: "..." }
        new_comment:     { type: agent, agent: fixer, ignore_users: ["github-actions[bot]"], prompt: "..." }
        review_requested: { type: command, backend: local, gates: { not_draft: true }, command: ["critique","--review","{{.repo}}#{{.pr}}","--post"] }
        self_review:     { type: command, backend: local, enabled: false, command: ["critique","--review","{{.repo}}#{{.pr}}"] }
        issue_matched:   { labels_all: ["Ready"], steps: [ ... ] }
        merge_ready:     { type: command, backend: local, enabled: false, require_label: automerge, method: squash, gates: { ... } }
        release:         { type: command, backend: local, enabled: false, command: ["gh","release","view","{{.tag_name}}","--repo","{{.repo}}","--web"] }
        deployment_status: { type: agent, agent: fixer, prompt: "..." }
        dependabot_alert:  { type: agent, agent: fixer, prompt: "..." }
        secret_scanning_alert: { type: command, backend: local, command: ["..."] }
    rules:
      - match: { repos: ["your-org/*"] }
      - match: { repos: ["your-org/your-repo"] }
        actions:
          failing_checks: { agent: fixer, prompt: "checks failing on {{.repo}}#{{.pr}} — diagnose, fix, push." }
```

## Trigger kinds

**Your authored PRs**

| Kind | Trigger | Default action |
| --- | --- | --- |
| `merge_conflict` | PR becomes conflicting with base | agent: resolve conflicts + push |
| `pr_behind` | PR is behind base, not conflicting | `gh pr update-branch` |
| `failing_checks` | CI reaches a failing conclusion on a check | flake-rerun once, then agent: fix + push |
| `stuck_checks` | a CI run is stuck `in_progress` past `stuck_after` (dead runner) | anything: re-run the run (`{{.run_id}}`) |
| `changes_requested` | a review requests changes | agent: address + push |
| `new_comment` | a comment (conversation or inline review) / bot review | agent: act + reply |
| `merge_ready` | fully green: mergeable, approved, threads resolved, not draft | `gh pr merge` |

**Reviews**

| Kind | Trigger | Default action |
| --- | --- | --- |
| `review_requested` | your review is requested — or a draft with you already requested is marked ready for review | run [critique](https://github.com/EdnitionCode/critique), post as you |
| `self_review` | you open/update your own PR | critique your own PR |

**Issues**

| Kind | Trigger | Default action |
| --- | --- | --- |
| `issue_matched` | an issue assigned to you matches filters (labels/author/assignees/gates); re-evaluated on any issue change *or* Projects v2 move | agent: start work on a fresh branch |

**Releases**

| Kind | Trigger | Default action |
| --- | --- | --- |
| `release` | a release is **published** in a matched repo | anything: cut docs, announce, kick a downstream job |

**CI/CD & security**

| Kind | Trigger | Default action |
| --- | --- | --- |
| `deployment_status` | a deployment reports **failure/error** | agent: start triage (`{{.environment}}`/`{{.state}}`/`{{.url}}`) |
| `dependabot_alert` | a Dependabot alert is **created** | agent: assess/bump (`{{.severity}}`/`{{.package}}`/`{{.summary}}`) |
| `secret_scanning_alert` | a secret-scanning alert is **created** | rotate/investigate (`{{.secret_type}}`/`{{.url}}`) |

`release` fires only on the `release` event's `published` action — prereleases are
skipped by default (`include_prereleases: true` opts in), draft publishes are
ignored, and dedup is per tag. `deployment_status` fires only on `failure`/`error`
(success/pending ignored); `dependabot_alert` and `secret_scanning_alert` fire on
`created` and dedup per alert number. Each of these requires subscribing the App to
its own webhook event (`releases`, `deployment_status`, `dependabot_alert`,
`secret_scanning_alert` — see [[GitHub-App-Setup]]).

## Rules and defaults

`rules:` is the primary structure; `defaults:` is a shared base every rule merges
over. The **most-specific matching rule wins**, order-independent: an exact
`owner/repo` beats `owner/*` beats `*/*`; ties keep the earlier rule. `match.repos`
takes Go `path.Match` globs (`owner/*`, `*/*`, `owner/svc-*`) — a bare `*` does not
cross `/`, so use `owner/*` or `*/*` instead.

`me` (rule or `defaults` level) is your GitHub login(s) — it defines "you" for
ignoring your own comments, detecting your own PRs (`self_review`), and picking
your authored PRs during sweep. The gating actors on individual checks — `reviewer`
on `review_requested`, `assignee` on `issue_matched` — both **default to `me`**;
set them explicitly only to broaden (e.g. a team).

## Reacting to issues

`issue_matched` is the one issue trigger. It fires on `issues` events
(opened/edited/labeled/assigned/…) and on `projects_v2_item` moves, re-checking the
issue's *current* state each time — so a plain assignment, a label change, or a
drag to a "Ready" column all funnel through the same matcher. With no filters it's
just "assigned to me"; narrow it with `labels_all`/`labels_any`/`authors`/
`sole_assignee`/`exclude`. Optional GraphQL-backed `gates` (checked only once the
payload filters matched) add `no_branch: true` (skip if a branch/PR already exists
for the issue) and `project: { <field>: <value(s)> }` (a Projects v2 field must
match). Subscribe the App to `issues`, and to `projects_v2_item` (plus the
Organization → Projects permission) if you gate on board columns.

`issue_matched` can be a **list of named variants** (different labels → different
agents/prompts), or a **multi-step workflow** (`steps:`) — e.g. assess the issue
cheaply, then implement it or ask the reporter for more detail depending on the
result. See [[Workflows]].

## Adopting an open workspace

By default, PR feedback (`new_comment`, `changes_requested`) not already owned by a
conductor agent spawns a fresh worktree. Setting top-level `adopt_open_workspaces:
true` changes this: conductor looks for an agent whose checkout is already on the
PR's head branch — one you opened yourself — and routes the feedback there
(`paseo send`) instead of duplicating a worktree. With several agents on that
branch it picks the most-recently active; with none, it starts fresh as usual. An
adopted agent is yours — conductor never relabels or reaps it.

## Sweep and recovery

smee.io does not buffer: any webhook delivered while conductor is disconnected is
lost. The **sweep** (`sweep.enabled`) is the catch-up net — it re-derives state
directly from live PR data rather than relying on the missed event:

| Recovered kind | How |
| --- | --- |
| `review_requested` | re-lists PRs where your review is currently requested |
| `merge_conflict` | re-checks mergeability of your open PRs |
| `pr_behind` | re-checks whether your open PRs are behind base |
| `changes_requested` | re-checks for unresolved change-request reviews |
| `new_comment` | re-lists each of your PRs' recent comments (conversation + inline review) from the last 24h |

Plain-issue events (`issue_matched`) aren't re-derivable this way and are not
covered by the sweep.

For `new_comment`, a per-PR **comment high-water mark** — advanced whenever a
`new_comment` dispatches, tracked separately for conversation and inline review
comments since GitHub numbers them from different sequences — drops comments
already handled, so a recovered comment fires once, not on every sweep. A comment
older than one already handled of the same kind on the same PR is not recovered;
the mark only moves forward.

**Adaptive cadence**: the sweep runs immediately on startup and on every smee
reconnect, then follows up starting at `sweep.min_interval` (default `10m`) and
backs off ×2 toward the ceiling `sweep.interval` (default `6h`) while nothing
disrupts it — a quiet, connected daemon settles at the ceiling. A reconnect after a
drop resets to the tight follow-up immediately, so a gap is caught promptly instead
of waiting up to a full `interval`.

`conductor sweep --now` signals the running daemon (`SIGUSR1`) to sweep immediately
and reset the cadence. Plain `conductor sweep` is a dry-run preview in a separate
process — it never touches the daemon. `conductor force <kind> <owner/repo>#<n>`
injects one specific action for one target over a local control socket, bypassing
applicability filters (reviewer match, draft, exclude) and dedup/liveness/backoff
gates — the kill switch and pause still apply.

## Identity and rate limits

conductor separates duties so ordinary reads never burn your personal rate limit:

| Operation | Identity used |
| --- | --- |
| conductor's own reads/enrichment (PR state, checks, labels) | the **GitHub App installation token** — its own rate pool |
| everything a dispatched agent or command does (comments, reviews, replies, `gh`/API writes) | **your** write token (`GH_TOKEN`/`GITHUB_TOKEN`) — never the App bot |
| commits and pushes | **SSH** with your git identity — no token, no API cost |

The App token is handed to a dispatched agent only as `PC_GH_APP_TOKEN` for
optional rate-limited *reads* — it is never the default and never used to write.
This is structural: the agent's default identity is you, so a stray `gh pr review`
can't post as the bot.

The split is configurable per `github` instance via `identity:` — `read_token`
(default `app`), `write_token` (default `gh_auth`, i.e. `gh auth token`), and
`commit_author` (default `self`). Without `gh` installed, point writes at a PAT
instead: `write_token: ${GH_PAT}` — any value other than the `gh_auth`/`app`
keywords is used as a literal token.

## `control.pause_label`

```yaml
control:
  pause_label: conductor:off
```

Any PR or issue carrying this label is left alone: a trigger whose payload labels
include it is skipped with `"carries pause label"`. This applies both to
state-change events (which carry labels natively) and to comment/review feedback
triggers, which are enriched with the head ref and labels via a REST fetch
specifically so pause_label works there too. It is a per-object opt-out, distinct
from the global `control.enabled` kill switch.

## Behavior

- **Loop-safety**: per-`(pr, kind, head)` attempt caps. Past `max_attempts_per_head`
  (default 3), retries don't stop outright — they switch to a growing backoff
  (10m→30m→90m→…→24h), with a one-time "backing off" notification.
  `new_comment` dedups per comment id and stays uncapped.
- Kinds whose completion is externally re-checkable (`review_requested`,
  `merge_conflict`, `changes_requested`) are **not** marked done on dispatch — the
  sweep re-derives reality each run and re-fires until the condition clears,
  skipping only while an agent is already working/parked for it.
- **One worker per PR**: feedback arriving for a PR with a live conductor agent is
  handed to that agent (`paseo send`) rather than spawning a duplicate. Sweep
  re-derivations skip while an agent is live; only fresh webhook events queue.
- A re-requested review only re-engages `review_requested` when the PR head has
  actually advanced since the last review — a duplicate webhook or a re-request on
  an unchanged head is suppressed while an agent is still working/parked on it.

## Explanation

Every GitHub trigger kind funnels through the same engine as every other
integration: match `rules:`, check applicability, dedup, dispatch. What's specific
to `github` is the breadth of kinds (PR lifecycle, reviews, issues, releases,
CI/CD, security alerts) and the sweep, which exists because the webhook path
(smee) is not itself reliable end-to-end. See [[GitHub-App-Setup]] for wiring the
App and choosing a transport, [[Configuration]] for the shared `Action` shape, and
[[Workflows]] for multi-step `issue_matched`/`review_requested` flows.
