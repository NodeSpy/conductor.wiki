# Integration Webhook

`webhook` is a force-multiplier integration: any service that can POST JSON —
CloudWatch/SNS, Statuspage, a vendor, a form — becomes a trigger with no bespoke Go.
One instance hosts many named **sources**; each maps body fields into a trigger via
Go `text/template` templates over `{{.body.<...>}}`, optionally verifies an HMAC
signature, and carries one or more [actions](Configuration#actions-and-named-variants).

## Config

```yaml
integrations:
  - type: webhook
    name: inbound
    smee_url: ${WEBHOOK_SMEE_URL}      # and/or  listen: ":8099"
    sources:
      - name: cloudwatch               # becomes the trigger Kind
        path: /hooks/cloudwatch        # required with a listener; smee routes by `match`
        sign: { header: X-Amz-Signature, secret: ${CW_SECRET}, scheme: hex }   # optional HMAC
        match: '{{if eq .body.detail.state "ALARM"}}true{{end}}'  # optional: only fire when true
        title: "{{.body.detail.alarmName}} → {{.body.detail.state}}"
        dedup: "{{.body.detail.alarmName}}-{{.body.time}}"        # "" = fire on every delivery
        repo: EdnitionCode/infra       # optional real repo (enables checkout); omit → scratch
        actions:
          type: agent
          agent: fixer
          prompt: "CloudWatch alarm {{.body.detail.alarmName}} fired — investigate {{.repo}}."
```

| Field | Meaning |
| --- | --- |
| `listen` | Direct HTTP listener address, e.g. `:8099`. |
| `smee_url` | A smee.io channel URL — no public ingress required. |
| `sources` | List of named sources; each maps to a trigger `Kind`. |
| `sources[].path` | HTTP path for the listener transport (e.g. `/hooks/cloudwatch`). Required if `listen` is set. |
| `sources[].sign` | Optional HMAC verification: `header` (request header carrying the signature), `secret`, `scheme` (`""` \| `hex` \| `sha256` \| `base64`). |
| `sources[].match` | Optional template predicate over `{{.body}}` — the source only fires when it renders exactly `"true"`. Required when routing more than one source off a shared `smee_url` channel. |
| `sources[].title` | Template → `Trigger.Title`. |
| `sources[].dedup` | Template → `Trigger.Dedup`. Empty string means fire on every delivery (no dedup). |
| `sources[].repo` | Template → a real `owner/name`. Enables checkout. Omit for a synthetic (non-clonable) target that runs `checkout: none` automatically. |
| `sources[].actions` | An [action or list of named variants](Configuration#actions-and-named-variants). |

At least one of `listen`/`smee_url` is required at the instance level. At least one
source is required. Every source name must be unique. `match`/`title`/`dedup`/`repo`
templates are validated as parseable Go templates at load time.

## Behavior

- **Direct listener**: each source registers its own path on the shared listen
  address (`internal/inbound.Register`); a non-POST request is rejected with 405, a
  body over 25MB is rejected, and a failing signature check returns 401 and drops the
  delivery.
- **smee**: a single smee connection carries *every* source's traffic for the
  instance; each incoming frame is tried against every configured source (routed by
  `match`), and HMAC verification (if configured) is applied inline per source since
  smee re-serializes the JSON body (best-effort — see the caveat under
  [[Integration-GitHub]]).
- The raw body is parsed as JSON into a `map[string]any` (or exposed as
  `{"raw": "<string>"}` if it isn't valid JSON) and passed to every template as
  `{{.body}}`.
- `match` templates use `Option("missingkey=zero")`, so referencing a field the
  payload doesn't have renders a zero value rather than erroring — a delivery that
  doesn't match a source's shape simply fails the predicate instead of crashing the
  handler.
- Delivery dedup: an in-memory ring (`inbound.DeliveryDedup`, capacity 2048) keyed on
  `source name + rendered dedup string` drops duplicate/redelivered payloads (e.g. a
  smee redelivery or a retried POST) before a trigger is even considered.
- A source with **no `repo`** gets a synthetic, non-clonable `core.Target` (id derived
  by hashing the source name + dedup string) and every action variant is forced to
  `checkout: none` (`inbound.ForceNoCheckout`) — it cannot be checked out since there's
  no real repo behind it.
- Each enabled action variant (see [Named action variants](Configuration#actions-and-named-variants))
  emits its own `core.Trigger` with `Source: "webhook"`, `Kind: <source name>`,
  `Variant: <action name>`.

## Template context

Every action under a source has `{{.body.<...>}}` available (the parsed JSON body,
dot-addressed by field name) in addition to the standard `{{.repo}}` (if a real repo
was set) and credential variables.

## Explanation

Use `webhook` for any external system that isn't already a first-class integration
(Sentry, PagerDuty). It requires no Go code — the entire mapping from an arbitrary
JSON payload to a conductor trigger lives in YAML templates. A source with `repo` set
gets full checkout support (branch-off, worktree, etc.) like a GitHub-originated
trigger; a source with no `repo` is inherently `checkout: none` and runs in the
scratch workspace.

See [[Configuration]] for the shared action shape and [[Examples]] for a worked
CloudWatch-alarm cookbook entry.
