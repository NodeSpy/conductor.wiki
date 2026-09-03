# Integration PagerDuty

`pagerduty` turns a page into an agent that starts triage against the affected repo,
or runs a command. It consumes PagerDuty **V3 webhook subscriptions** over a direct
listener or a smee channel, and verifies the `X-PagerDuty-Signature` HMAC (accepting
the multiple `v1=` signatures PagerDuty sends during secret rotation).

## Config

```yaml
integrations:
  - type: pagerduty
    name: oncall
    smee_url: ${PAGERDUTY_SMEE_URL}    # and/or  listen: ":8097"
    # path: /pagerduty                 # listener path, default /pagerduty
    signing_secret: ${PAGERDUTY_SIGNING_SECRET}
    rules:
      - match: { event_types: [incident.triggered, incident.escalated], urgencies: [high], services: [RosterStream API] }
        repo: EdnitionCode/RosterStream          # triaged + checked out
        actions:
          type: agent
          agent: fixer
          checkout: branch-off
          prompt: "PagerDuty {{.pagerduty.title}} ({{.pagerduty.priority}}/{{.pagerduty.urgency}}) on {{.pagerduty.service}} — {{.url}}. Start triage in {{.repo}}: find the likely cause, propose a mitigation."
```

| Field | Meaning |
| --- | --- |
| `listen` | Direct HTTP listener address. |
| `smee_url` | A smee.io channel URL. |
| `path` | Listener path, default `/pagerduty`. |
| `signing_secret` | The webhook subscription's signing secret — verifies `X-PagerDuty-Signature`. |
| `rules` | Ordered list; the **first** matching rule wins. |
| `rules[].match.event_types` | e.g. `incident.triggered`, `incident.escalated`, `incident.resolved`. Empty = match-any. |
| `rules[].match.services` | Service **summary or id**. Empty = match-any. |
| `rules[].match.urgencies` | `high` \| `low`. Empty = match-any. |
| `rules[].match.priorities` | `P1`, `P2`, … (the priority summary string). Empty = match-any. |
| `rules[].repo` | `owner/name` to triage and check out. Omit for a synthetic (`checkout: none`) target. |
| `rules[].actions` | An action or [named variants](Configuration#actions-and-named-variants). |

At least one of `listen`/`smee_url` is required; at least one rule is required.

## Behavior

- The event's interesting object lives under `event.data` in a PagerDuty V3 payload;
  the integration reads `id`, `number`, `status`, `title`, `html_url`, `urgency`,
  `priority.summary`, `service.summary`, `service.id`.
- A delivery with no `id` and no `title` is dropped as not actionable.
- **Signature verification**: `X-PagerDuty-Signature` is a comma-separated list of
  `v1=<hex hmac-sha256>` values (plural during secret rotation — the old and new
  secret both sign, and either matching passes). An unset `signing_secret` disables
  verification entirely.
- **Dedup** is per incident id + event type (`<id>:<event_type>`) via an in-memory
  ring (capacity 2048) — an escalation and the original trigger on the same incident
  are distinct dedup keys, so both can fire, but a redelivered copy of the same event
  type doesn't.
- Rule matching is case-insensitive; `services` matches against either the service
  summary string or its id. The first rule whose four filters all pass is used.
- A rule with no `repo` gets a synthetic target and every action variant is forced to
  `checkout: none`.
- The trigger's `Kind` is always `pagerduty_incident`.

## Template context

Every action gets `{{.pagerduty.title}}`, `{{.pagerduty.urgency}}`,
`{{.pagerduty.priority}}`, `{{.pagerduty.service}}`, `{{.pagerduty.service_id}}`,
`{{.pagerduty.event_type}}`, `{{.pagerduty.status}}`, `{{.pagerduty.number}}`,
`{{.pagerduty.id}}`, and `{{.url}}` (the incident page, `html_url`).

## Setup

1. In PagerDuty: **Integrations → Generic Webhooks (v3) → New Webhook Subscription**.
2. Select the incident events you care about (`incident.triggered`,
   `incident.escalated`, `incident.resolved`, …).
3. Point the webhook URL at your `listen` address or a smee channel.
4. Copy the subscription's signing secret into `signing_secret` (via `${ENV}`).

## Explanation

Like Sentry, `pagerduty` is repo-agnostic at the protocol level — `rules` decides
which repo an incident is "about" via service/urgency/priority/event-type filters
before anything gets checked out.

See [[Configuration]] for the shared action shape.
