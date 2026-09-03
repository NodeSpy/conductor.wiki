# Integration Slack

`slack` is a control plane: an @-mention, an emoji reaction, or a slash command
dispatches an agent, and you steer it from the thread. It connects over **Socket
Mode** (an outbound WebSocket, via `github.com/coder/websocket`), so it needs no
public URL and no inbound port.

This is distinct from **Slack notifications** (`notify.slack_webhook_url`, see
[[Notifications]]) and from a **Slack hand-off channel** (`handoffs: { ...: { slack:
{...} } }`, see [[Hand-offs]]) — the `slack` integration is what actually opens the
Socket Mode connection and receives events; a `slack:` hand-off channel depends on it
being configured to capture your thread/DM reply.

## Config

```yaml
integrations:
  - type: slack
    name: ops
    app_token: ${SLACK_APP_TOKEN}      # xapp-… (Socket Mode; needs connections:write)
    bot_token: ${SLACK_BOT_TOKEN}      # xoxb-… (posting)
    triggers:
      - on: app_mention                # "@conductor <task>" in any channel the bot is in
        ack:
          react: eyes                  # reactions.add on the mention message
        on_done:
          react: white_check_mark
        on_fail:
          react: x
          say: "couldn't finish: check the logs"
        actions:
          type: agent
          agent: fixer
          checkout: none
          prompt: "Slack request from <@{{.slack.user}}>: {{.slack.text}}. Do it and report back."
      - on: reaction_added             # react :eyes: on a message to trigger
        reaction: eyes
        actions: { type: agent, agent: fixer, checkout: none, prompt: "Look into: {{.slack.text}}" }
      - on: slash_command
        command: /conductor
        ack:
          say: "on it"
          ephemeral: true             # visible only to the user who ran the command
        actions: { type: agent, agent: fixer, checkout: none, prompt: "{{.slack.text}}" }
```

| Field | Meaning |
| --- | --- |
| `app_token` | `xapp-…` app-level token; required (opens the Socket Mode WebSocket via `apps.connections.open`). |
| `bot_token` | `xoxb-…` bot token; used for posting (`chat.postMessage`/`chat.postEphemeral`/`reactions.add`) and exposed to command actions as `{{.slack_bot_token}}`. |
| `triggers` | List of rules (config key `triggers`, Go field `Rules`). |
| `triggers[].on` | `app_mention` \| `reaction_added` \| `slash_command`. |
| `triggers[].reaction` | For `reaction_added`: which emoji name (no colons); empty = any. |
| `triggers[].command` | For `slash_command`: which command string (e.g. `/conductor`); empty = any. |
| `triggers[].ack` / `on_done` / `on_fail` | Optional `Feedback` blocks (see below). |
| `triggers[].actions` | An action or [named variants](Configuration#actions-and-named-variants). |

### Feedback blocks

`ack` fires when the rule matches and dispatches; `on_done` fires when the dispatched
work later finishes successfully; `on_fail` fires when it fails. Omitting a block
means silence for that moment (the default).

| Field | Meaning |
|-------------|--------------------------------------------------------------------------------------|
| `react` | Emoji name without colons; `reactions.add` on the triggering message. `slash_command` has no message to react to, so `react` there is a no-op (logged, not an error). |
| `say` | Text posted via `chat.postMessage` (or `chat.postEphemeral`). Templated over `{{.channel}}`, `{{.user}}`, `{{.text}}`, `{{.ts}}`, `{{.thread_ts}}`, `{{.reaction}}`, `{{.command}}`. |
| `ephemeral` | `say` goes only to the triggering user via `chat.postEphemeral`. Falls back to a normal post if the event carries no user id. Requires `say` to be set (validated). |
| `in_thread` | Post `say` in the triggering message's thread instead of the channel. Default `true` (`nil` pointer defaults to `true`). |

A `Feedback` block with neither `react` nor `say` set fails validation (omit the
block entirely instead).

## Behavior

- **Connection**: `Start` calls `apps.connections.open` with `Authorization: Bearer
  <app_token>`, dials the returned WebSocket URL, and reconnects with exponential
  backoff (starting at 1s, doubling, capped at 30s) whenever the connection ends —
  including on a Slack-initiated `disconnect` envelope (Slack periodically recycles
  Socket Mode connections).
- **Envelope handling**: every inbound frame is ack'd within 3 seconds by echoing its
  `envelope_id` back (Slack's Socket Mode requirement) before being processed. Frame
  types handled: `hello` (no-op), `disconnect` (triggers a reconnect), `events_api`
  (app_mention/reaction_added), `slash_commands`.
- **Hand-off reply routing**: before ordinary rule matching, any inbound `message`
  event (not `app_mention`) — a thread reply, or *any* message in a DM
  (`channel_type == "im"`) — is offered first to a hand-off reply hook (installed by
  [[Hand-offs]] when a `slack:` hand-off channel is configured). Messages posted by
  the bot itself (`bot_id` set) are always ignored so the bot can never answer its own
  hand-off. If the hook consumes the message (it was answering a pending hand-off), it
  never reaches rule matching.
- **Dedup**: each physical event is deduped by `on + ":" + channel + ":" + (ts or
  reaction+text)` via an in-memory ring (capacity 4096) — a redelivered envelope
  doesn't double-fire. If more than one rule of the same `on` type matches a single
  event, they all dispatch (sharing one `Dedup`), and the *last* matching rule's
  `ack`/`on_done`/`on_fail` wins for that moment.
- Every dispatched trigger is forced to `checkout: none` (`inbound.ForceNoCheckout`) —
  a Slack-originated trigger has no repo unless the action's own prompt/workdir
  supplies one via templating.
- **Feedback completion**: `on_done`/`on_fail` are stashed per event (keyed by the
  shared `Dedup`) with a `remaining` count = the number of action variants dispatched.
  The engine calls back through `HandleCompletion` once per dispatched trigger with
  its outcome (`ok`/`adopted`/`queued`/`failed`/`skipped`/`shadow`); once every variant
  for an event has reported, `on_fail` fires if **any** variant failed, else `on_done`
  fires, and the pending entry is dropped. The pending map is bounded to 2048 entries
  (oldest evicted first) so an event kind the engine never reports completion for
  can't leak memory. All feedback calls (react/say) are best-effort — errors are
  logged, never surfaced as a dispatch failure.
- Trigger `Kind` is the `on` value (`app_mention`/`reaction_added`/`slash_command`).

## Template context

Every action gets `{{.slack.text}}`, `{{.slack.channel}}`, `{{.slack.user}}`,
`{{.slack.thread_ts}}`, and the bot token as `{{.slack_bot_token}}` (so a `command`
action can post a threaded reply itself, independent of the `ack`/`on_done`/`on_fail`
mechanism).

## Setup

1. Create a Slack app with **Socket Mode enabled**.
2. Generate an app-level token with the `connections:write` scope → `app_token`.
3. Subscribe to the `app_mention` and `reaction_added` events (Event Subscriptions).
4. Add a bot token with the `chat:write` scope → `bot_token`. Add `im:write` too if
   any hand-off channel posts DMs.
5. No inbound URL to expose — Socket Mode is outbound-only.

## Explanation

`slack` is the only integration that is bidirectional in the sense that its own bot
token is handed to actions as a template variable — a `command` action can reply in
the same thread it was triggered from without any separate notify configuration. It
is also the transport hand-offs' `slack:` channel depends on for capturing your reply
(see [[Hand-offs]]).
