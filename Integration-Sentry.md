# Integration Sentry

`sentry` turns a Sentry issue/error/event alert into an agent that root-causes it
against the affected repo. It consumes Sentry's **Integration-Platform webhooks**
(resources `issue`, `error`, `event_alert`) directly — no field-mapping DSL, it knows
Sentry's payload shape — and verifies the `Sentry-Hook-Signature` HMAC using the
integration's client secret.

## Config

```yaml
integrations:
  - type: sentry
    name: prod
    smee_url: ${SENTRY_SMEE_URL}       # and/or  listen: ":8098"
    # path: /sentry                    # listener path, default /sentry
    client_secret: ${SENTRY_CLIENT_SECRET}
    rules:
      - match: { projects: [rosterstream], levels: [error, fatal], environments: [production] }
        repo: EdnitionCode/RosterStream          # investigated + checked out
        actions:
          type: agent
          agent: fixer
          checkout: branch-off
          prompt: "Sentry {{.sentry.short_id}}: {{.sentry.title}} ({{.sentry.culprit}}). Root-cause in {{.repo}} — see {{.url}}. Open a draft PR or a findings issue."
```

| Field | Meaning |
| --- | --- |
| `listen` | Direct HTTP listener address. |
| `smee_url` | A smee.io channel URL. |
| `path` | Listener path, default `/sentry`. |
| `client_secret` | The Sentry integration's client secret — used to verify `Sentry-Hook-Signature` (HMAC-SHA256, hex). |
| `rules` | Ordered list; the **first** matching rule wins. |
| `rules[].match.projects` | Sentry project slugs to match (case-insensitive). Empty = match-any. |
| `rules[].match.levels` | Sentry levels (`error`, `fatal`, `warning`, …). Empty = match-any. |
| `rules[].match.environments` | Environment names. Empty = match-any. |
| `rules[].repo` | `owner/name` to investigate and check out. Omit for a synthetic (`checkout: none`) target. |
| `rules[].actions` | An action or [named variants](Configuration#actions-and-named-variants). |

At least one of `listen`/`smee_url` is required; at least one rule is required.

## Behavior

- The webhook resource is read from the `Sentry-Hook-Resource` header (over a direct
  listener) or the equivalent smee frame header. The body's interesting object nests
  under `data.issue`, `data.error`, or `data.event` depending on resource — the
  integration tries each in turn so `issue`, `error`, and `event_alert` all normalize
  to the same internal `facts` struct (`Resource`, `Action`, `Title`, `Level`,
  `Environment`, `Culprit`, `ShortID`, `Project`, `URL`).
- A delivery with no `ShortID` and no `Title` is treated as not actionable and dropped.
- **Dedup is per Sentry short-id** (falling back to title if the short-id is empty),
  combined with the alert's `Action` field, via an in-memory ring (capacity 2048) —
  repeated alerts on the same Sentry issue don't pile up duplicate agent runs.
- Rule matching (`match`) is case-insensitive containment against `projects`/
  `levels`/`environments`; an empty list in any field matches anything. The first rule
  whose three filters all pass is used; no rule matching means the alert is dropped.
- A rule with no `repo` gets a synthetic target and every action variant is forced to
  `checkout: none`.
- The trigger's `Kind` is always `sentry_alert` (not per-project or per-rule); the
  variant name (if using named action variants) distinguishes routes within one
  matched rule.

## Template context

Every action gets `{{.sentry.title}}`, `{{.sentry.level}}`, `{{.sentry.culprit}}`,
`{{.sentry.short_id}}`, `{{.sentry.project}}`, `{{.sentry.resource}}`,
`{{.sentry.action}}`, `{{.sentry.environment}}`, and `{{.url}}` (the Sentry permalink).

## Setup

1. In Sentry: **Settings → Developer Settings → New Internal Integration**.
2. Subscribe to the `issue`/`error` (and, if wanted, `event_alert`) webhooks.
3. Point the webhook URL at your `listen` address or a smee channel (same pattern as
   the GitHub App: `smee_url` set on both the Sentry integration and conductor's
   config).
4. Copy the integration's client secret into `client_secret` (via `${ENV}`).

## Explanation

Sentry alerts are inherently repo-agnostic — the same organization's Sentry project
might map to any of several repos. `rules` is how conductor decides which repo an
alert is "about" before it can check anything out; get the `projects`/`levels`/
`environments` filters right and the rest (checkout, prompt, dedup) follows
automatically.

See [[Configuration]] for the shared action shape.
