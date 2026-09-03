# Integration Cron

`cron` is a schedule-driven integration: it emits a trigger on a cron spec or a fixed
interval, carrying a `command` or `agent` action — the same action types every other
integration uses.

## Config

```yaml
integrations:
  - type: cron
    name: chores
    schedules:
      - name: rate-limit-check
        every: 6h                       # or: cron: "0 */6 * * *"  |  cron: "@daily"  |  cron: "@every 6h"
        action: { type: command, backend: local, command: ["gh", "api", "rate_limit"] }
      - name: tidy-cache
        cron: "0 4 * * *"
        run_on_start: false             # also fire once at startup when true
        action:
          type: command
          backend: local
          workdir: ~/Projects/myrepo    # cwd for the command ('~' and {{.repo}}-style templates ok)
          command: ["make", "clean"]
```

| Field | Meaning |
| --- | --- |
| `schedules` | List of named schedules. |
| `schedules[].name` | Unique within the instance; required. |
| `schedules[].cron` | Standard 5-field cron spec, or a descriptor (`@daily`, `@hourly`, `@every 6h`). Parsed with `robfig/cron/v3` (`Minute\|Hour\|Dom\|Month\|Dow\|Descriptor` fields — no seconds field). |
| `schedules[].every` | A duration (e.g. `6h`) as an alternative to `cron:`; internally rewritten to `@every <dur>`. |
| `schedules[].run_on_start` | Also emit once immediately when the integration starts (in addition to the schedule). Default `false`. |
| `schedules[].action` | A `command` or `agent` action — same shape as a GitHub rule's actions. |

Exactly one of `cron` or `every` must be set per schedule; `Validate()` rejects a
schedule with neither. Schedule names must be unique within the instance.

## Behavior

- Each schedule registers with a single `robfig/cron.Cron` scheduler; `Start` blocks
  until the integration's context is cancelled, then stops the scheduler cleanly.
- The emitted `core.Trigger` carries `Source: "cron"`, `Kind: <schedule name>`,
  `Title: "cron: <instance>/<schedule>"`, and `Context: {"schedule": <schedule name>}`.
  The schedule name is therefore both the trigger `Kind` and part of the dedup/attempt
  key space.
- **Agent actions with no repo context run in the base workspace** (`checkout: none`)
  — a cron job has no PR/repo to check out unless the action's own `workdir`/prompt
  supplies one.
- List `type: cron` more than once (different `name`) for separate schedule groups,
  same as `github`.

## Template context

Cron triggers expose no special template variables beyond the standard ones every
action gets (`{{.gh_token}}`, `{{.app_token}}` if a github integration is configured,
etc.) — there is no per-item payload like `{{.item.*}}` (rss) or `{{.body.*}}`
(webhook), since a cron tick carries no external data.

## Explanation

Cron is the integration to reach for when the trigger is time, not an external
event: a periodic `gh api rate_limit` check, a nightly `make clean`, a weekly
dependency-bump agent run. Because its action is the same `config.Action` shape as
every other integration, a cron schedule can dispatch a full multi-step `steps:`
workflow exactly like a GitHub rule can.

See [[Configuration]] for the shared `Action` field reference and [[Workflows]] for
multi-step actions.
