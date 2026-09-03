# Commands

`conductor` is a single binary; every subcommand loads the same config file
(default `~/.config/conductor/config.yaml`) via `--config PATH`, so `conductor
validate` is a reliable preflight for what `conductor run` will do. Read-only commands (`status`,
`report`, plain `sweep`) read on-disk state directly and never touch the daemon's
store, so they're safe to run against a live process.

## Command reference

| Command | Purpose |
| --- | --- |
| `run` | Start the daemon (the service unit runs this). |
| `validate` | Load and validate config, then exit. |
| `replay` | Run a saved webhook fixture through the pipeline as a dry-run. |
| `sweep` | Preview (dry-run) or trigger a catch-up sweep. |
| `status` | Print a snapshot of what conductor is doing right now. |
| `report` | Print an activity summary from the audit log. |
| `pause` / `resume` | Stop or resume dispatch at runtime, no restart. |
| `force` | Inject one specific action for one target into the running daemon. |
| `service` | Install, sync, or uninstall the background service unit. |
| `update` | Self-update to the latest (or a pinned) release. |
| `version` | Print the binary's version. |

## run

```sh
conductor run [--config PATH]
```

Starts the daemon: builds every configured integration, opens the webhook
transports, starts the sweep/cron/rss pollers, and begins dispatching. This is
what the systemd/launchd unit executes; it also opens the control socket used by
`force` and installs the `SIGUSR1` handler used by `sweep --now`.

## validate

```sh
conductor validate [--config PATH]
```

Loads config, builds every integration, and cross-checks every `agent:` reference
in `actions:` against a defined `agents.<name>` profile. Prints `ok: N
integration(s) configured (M enabled), K agent profile(s)` on success — the same
load path `run` uses, so it catches typos before the daemon does. `service
install` gates its initial start on this passing.

## replay

```sh
conductor replay <event.json> [--config PATH]
```

Runs a saved webhook payload through the matching pipeline as a dry-run, without
waiting for GitHub to redeliver a real event. Fixtures are JSON:
`{"event": "<x-github-event>", "body": { ...payload... }}` — see
[`testdata/`](testdata/) for examples.

## sweep

```sh
conductor sweep [--config PATH]         # dry-run preview, runs in this process
conductor sweep --now [--config PATH]   # signal the running daemon to sweep now
```

Plain `conductor sweep` builds the integrations in a separate process and prints
what a catch-up sweep would emit, never touching the running daemon or its store.
`conductor sweep --now` instead sends `SIGUSR1` to the running daemon (pid read
from the state directory's pidfile), which runs a real catch-up sweep immediately
and resets the adaptive backoff cadence — for when a review is waiting and you
don't want to sit through the normal interval. See [[Integration-GitHub]] for what
the sweep recovers and its adaptive cadence.

## status

```sh
conductor status [--config PATH]
```

Reads the on-disk state/runs/audit files and `paseo ls` — never the store itself —
so it's safe against a live daemon. Reports the service's running state, live
conductor agents, in-flight multi-step workflows (repo#number, kind, current step,
last update), tracked objects sitting in retry backoff, and the most recent
escalate/needs-input events: the "what's it doing / what's stuck / what needs me"
view without `journalctl`.

## report

```sh
conductor report [--days N]
```

Summarizes activity from the audit log over a trailing window (`--days`, default
`7`): dispatches broken down by kind × outcome (`ok`/`failed`/`queued`/`adopted`/
`skipped`/`shadow`), plus attention counts (`escalate`/`needs_input`/`complete`).
Read-only.

## pause / resume

```sh
conductor pause      # stop dispatch now
conductor resume      # resume dispatch
```

Writes (or removes) a `paused` marker file next to the state file; the running
daemon checks it per trigger, taking effect immediately with no restart.
Independent of `control.enabled` in config, which is a file toggle needing a
reload — `pause`/`resume` is the runtime lever. See [[Configuration]] for
`control.enabled` and `control.pause_label`.

## force

```sh
conductor force review_requested EdnitionCode/RosterStream#5332
conductor force merge_conflict acme/widget#7 --integration default
```

Injects one specific action for one target (`<kind> <owner/repo>#<n>
[--integration NAME]`) into the running daemon over its local control socket. It
builds the trigger from live PR state — bypassing the applicability filters
(reviewer match, draft state, `exclude`) — and marks it `Force`, so the engine
skips its dedup/liveness/backoff gates and runs the action now even if it
considers the state already handled. `--integration` is needed only when more than
one integration configures the target repo. Aimed at PR-state kinds:
`review_requested`, `merge_conflict`, `pr_behind`, `self_review`, `merge_ready` —
kinds needing event-specific data (a comment body, a CI run id) get empty template
values. The kill switch (`control.enabled: false`) and `conductor pause` still
apply.

## service

```sh
conductor service install      # write the unit and start it (if the config validates)
conductor service sync         # rewrite the unit if its template changed, and reload
conductor service uninstall    # stop and remove it
```

Generates and manages the per-OS background service unit (`systemd --user` on
Linux, `launchd` LaunchAgent on macOS). `install` starts it only if `conductor
validate` currently passes; on a bad config the unit is written but left stopped,
with a hint printed to start it manually once config is fixed. `sync` is what
`conductor update` and the auto-updater call after a release changes the unit
template, so an upgrade never requires reinstalling the service by hand. See
[[Installation]] for the unit's PATH handling and log locations.

## update

```sh
conductor update                 # self-update to the latest release (uses gh)
conductor update --tag v0.2.0    # pin a version
conductor update --force         # reinstall even if already current
```

Downloads and installs the latest (or pinned, via `--tag`) release binary for this
OS/arch. After a successful update it re-syncs the service unit if the template
changed, and restarts an already-running service into the new binary. See
[[Installation]] for the `update:` config block that runs this automatically.

## version

```sh
conductor version
```

Prints the binary's version string.

## Behavior

- Config path resolution is shared by every subcommand: `--config PATH` if given,
  else `~/.config/conductor/config.yaml`.
- `force` and `sweep --now` are the only commands that reach into a *running*
  daemon — over the Unix control socket at `<state dir>/control.sock`, and via
  `SIGUSR1` to the pid in `<state dir>/conductor.pid`, respectively. Both
  fail with a clear error if no daemon is listening.
- `pause` writes `<state dir>/paused`; its presence is checked per-trigger
  regardless of which command created it.

See [[Configuration]] for config file layout and the `store:` paths referenced
above, and [[Installation]] for the service lifecycle these commands manage.
