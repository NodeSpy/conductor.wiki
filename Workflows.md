# Workflows

Any action can be a single run or a **`steps:`** list — an ordered workflow where each
step dispatches its own agent or command, can produce structured **output**, and can
gate on an **`if:`** condition over an earlier step's output. This is how you plan
with a cheap model, then act with a stronger one, and branch on what the plan found —
`issue_matched`, or any other kind, can carry a workflow in place of a single action.

## Steps

```yaml
issue_matched:
  labels_any: ["Ready"]
  steps:
    - id: evaluate                       # cheap model assesses the issue
      type: agent
      agent: planner
      checkout: none                     # assessing only — no branch/worktree
      output_schema:                     # agent returns JSON matching this
        type: object
        properties: { has_context: { type: boolean }, summary: { type: string } }
      prompt: "Is there enough detail to implement {{.repo}}#{{.issue}}? Return has_context + summary."
    - id: work                           # only if there's enough context
      if: "steps.evaluate.outputs.has_context == true"
      type: agent
      agent: fixer
      checkout: branch-off
      prompt: "Implement {{.repo}}#{{.issue}} — {{.steps.evaluate.outputs.summary}}. Open a draft PR."
    - id: ask                            # otherwise, ask the reporter
      if: "steps.evaluate.outputs.has_context == false"
      type: command
      command: ["gh","issue","comment","{{.repo}}#{{.issue}}","--body","Please add repro/scope."]
      env: { GH_TOKEN: "{{.gh_token}}" }
```

Each step is a full action: `type: agent` (an `agents:` profile + `prompt`) or
`type: command` (an argv + `env`). `id` defaults to `step1`, `step2`, … if omitted,
but naming a step is required to reference its output from a later one.

| Field | Meaning |
| --- | --- |
| `id` | Step identifier; referenced as `steps.<id>.outputs.*` and `{{.steps.<id>.outputs.<key>}}`. |
| `if` | A gate expression evaluated against earlier steps' outputs; a false step is skipped, not failed. |
| `output_schema` | JSON schema an agent step's reply must match; the parsed object becomes that step's `outputs`. |
| `background` | Hands the step off to you as a live, interactive review instead of running it unattended. |
| `handoff` | Names a `handoffs:` entry for a `background: true` step (see [[Hand-offs]]). |
| `retry` | Re-runs the step on an interval while its output matches a regex (see below). |

**Outputs.** An agent step declares `output_schema` and must emit a JSON object
matching it; a command step's stdout is parsed as JSON automatically, or exposed
as `.text` if it isn't valid JSON. Either way, later steps read it via
`{{ .steps.<id>.outputs.<key> }}` in a prompt/command, and `if:` reads it as
`steps.<id>.outputs.<key>`.

**Conditions (`if:`).** Dotted paths into earlier outputs; `==`/`!=` against literals
(`true`, `"question"`, `7`); numeric ordering `>`/`<`/`>=`/`<=` (e.g.
`steps.evaluate.outputs.score >= 8` for a scoring step); truthiness (`x`/`!x`); and
`&&`/`||` to combine conditions.

Steps run **in order and fail-fast** — a failing step stops the workflow rather than
continuing past it — and the whole workflow runs off the main event loop, so a
long-running step doesn't block other triggers from being processed.

## `background: true` — hand-off steps

A step flagged `background: true` hands off a **live agent for you to drive and
close** — a manual review point in an otherwise automated workflow:

```yaml
steps:
  - id: draft
    type: agent
    agent: fixer
    checkout: branch-off
    prompt: "Draft a fix for {{.repo}}#{{.issue}}."
  - id: review
    background: true
    handoff: page               # a named handoffs: entry — see Hand-offs
    type: agent
    agent: fixer
    prompt: "Present the draft for review."
```

The reaper never archives a hand-off step's agent. It also never shares the auto
scratch workspace used by non-interactive `checkout: none` steps (like an assess/
triage step): with a PR/repo it gets its own PR-centric branch worktree even if
`checkout: none` was set on it; otherwise its own dedicated workspace. By default
the review is driven in paseo itself; configuring `handoffs:` routes it over a
portable web/Slack/Discord channel instead — useful when the step's agent isn't on
paseo. See [[Hand-offs]] and [[Controllers]].

## `retry:` — retry while deferred

A foreground step can re-run itself while a command's output signals "not ready
yet", instead of either failing or blocking indefinitely:

```yaml
retry:
  while_output_matches: "status: retry"   # regexp against the step's captured output
  interval: 2m                            # poll cadence (default 1m)
  timeout: 30m                            # give up (not fail) after this (default 15m)
```

This only applies to a step run in the foreground as part of a workflow (not a
fire-and-forget top-level dispatch). On timeout the workflow moves on rather than
erroring — the periodic sweep is the backstop for anything still unresolved.

## Named action variants

Any kind's action can also be a **single mapping** (the common case) or a **list of
named variants** — same repo, same kind, different routes. Every variant is
evaluated independently on a matching event, and each one that applies dispatches
its own agent with its own dedup/attempt state, keyed `kind#name`:

```yaml
actions:
  merge_conflict: { type: agent, agent: opus }     # single, unnamed — unchanged

  issue_matched:                                    # a list → named variants
    - name: backend
      agent: backend-fixer
      labels_all: [Ready, backend]
    - name: frontend
      agent: frontend-fixer
      labels_all: [Ready, frontend]
```

The variant name also appears as a `variant=<name>` label on the dispatched agent and
in the logs. An unnamed single action keeps the bare `kind` key — nothing changes for
existing configs.

## Behavior

- **Resumable workflows.** Progress (completed steps and their outputs) is persisted
  to `runs.json` after each step. If conductor restarts or crashes mid-flight, it
  resumes on startup: completed steps are not re-run, and the one step that was in
  progress re-runs (at-least-once). Any GitHub App token a step needs is re-minted on
  resume — it is never persisted.
- **One worker per PR.** When feedback arrives for a PR that already has a live
  conductor agent — a burst of comments, or a change request landing mid-fix — the
  new work is handed to that agent (`paseo send`) so it drains a queue, instead of a
  duplicate agent spawning or the feedback being dropped. Sweep re-derivations skip
  entirely while an agent is already live for that PR; only fresh webhook events
  queue onto it.
- A `background: true` step's PR/session binding is persisted by the session broker,
  so an interactive hand-off survives a conductor restart — the next follow-up
  re-attaches to the same session by id instead of orphaning the old one.
- An agent parked on a `background: true` step that needs you isn't reaped even if
  its profile sets `archive_when_done: true` — the reaper skips agents blocked on a
  permission or holding a `.paseo-hold` marker.

See [[Configuration]] for the full `Action` field reference shared by every kind,
[[Integration-GitHub]] for `issue_matched`'s payload filters and gates, and
[[Examples]] for complete workflow configs.
