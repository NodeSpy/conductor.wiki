# conductor

conductor is an event-driven orchestrator that sits next to your local [Paseo](https://github.com/NodeSpy/paseo)
daemon (or another agent runtime) and turns external events — a GitHub webhook, a
cron tick, a Sentry alert, a PagerDuty page, an RSS item, a Slack mention, an
arbitrary JSON POST — into agent runs. It decides whether an event is worth
acting on, resolves what to run and with which identity, dispatches it, and
tracks the result so the same event doesn't get re-dispatched.

## Mental model

```
event  →  decide  →  run agents as you
```

- **Event**: an `integrations:` entry receives something (a GitHub webhook over
  a GitHub App, a cron schedule firing, a Sentry/PagerDuty webhook, an RSS poll,
  a Slack Socket Mode message, a generic `webhook` POST) and normalizes it into
  a `core.Trigger` — a `Kind`, a `Target` (repo/PR/issue or a synthetic
  non-clonable target), a `Dedup` signature, and a `Context` map of template
  variables.
- **Decide**: the engine matches the trigger against `rules:`/`defaults:`
  (most-specific repo wins), checks applicability filters (labels, authors,
  reviewer, exclude, gates), checks the kill switch/pause/pause-label, checks
  dedup + attempt/backoff state, and enforces one live agent per PR/issue.
- **Run agents as you**: a matching, un-gated trigger dispatches an `agent` or
  `command` action (or a multi-step workflow) through a [[Controllers|controller]]
  — by default the local `paseo` daemon — using your git identity and your
  `gh`/App tokens as configured, so commits, pushes, and PR comments are
  attributed to you, not a bot.

Everything downstream of "decide" is the same regardless of which integration
produced the trigger: the same `Action` shape (`type: agent` \| `type:
command`, `prompt`/`command`, `checkout`, `env`, `steps`) is dispatched by
every integration, tracked in the same on-disk state/audit files, and subject
to the same global `control:` kill switch.

## Quick start

```
curl -fsSL https://raw.githubusercontent.com/NodeSpy/conductor/main/scripts/install-release.sh | bash
conductor validate --config ~/.config/conductor/config.yaml   # edit config.yaml + conductor.env first
conductor service install
journalctl --user -u conductor -f     # or: tail -f ~/Library/Logs/conductor.log
```

See [[Installation]] for the full walkthrough and [[GitHub-App-Setup]] for wiring
the primary integration.

## Wiki map

**Getting started**
- [[Home]] — this page
- [[Installation]] — install script, source build, the service, updates
- [[Configuration]] — config file layout, `imports:`, the shared `Action` shape, `control:`, `store:`, `update:`
- [[GitHub-App-Setup]] — registering the GitHub App: permissions, events, keys, smee
- [[Commands]] — the `conductor` CLI: run, validate, replay, sweep, status, report, pause/resume, force, update

**Integrations**
- [[Integration-GitHub]] — every GitHub kind: triggers, config, sweep/recovery, identity, pause_label
- [[Integration-Cron]] — schedule-driven commands/agents
- [[Integration-Webhook]] — generic JSON-POST → trigger, no bespoke Go
- [[Integration-Sentry]] — Sentry issue/error alerts → triage agent
- [[Integration-RSS]] — feed polling → impact-assessment agent
- [[Integration-Slack]] — Socket Mode control plane (mention/react/slash)
- [[Integration-PagerDuty]] — incident webhooks → triage agent

**Runtimes**
- [[Controllers]] — how conductor runs an agent: paseo, ACP, opencode, agent-deck, raw CLI
- [[Agents]] — named `agents:` profiles: provider/model/mode, workspace, controller, guidance

**Human-in-the-loop**
- [[Hand-offs]] — `handoffs:` channels: web link (with tunnels), Slack, Discord
- [[Notifications]] — the six `notify:` sinks, events, digest

**Workflows**
- [[Workflows]] — multi-step actions, `background:` hand-off steps, `if:` gates, retry-while-deferred

**Examples**
- [[Examples]] — a cookbook of complete `config.yaml` snippets
