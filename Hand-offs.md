# Hand-offs

An interactive review hand-off is a `background: true` step in a [[Workflows|workflow]]:
instead of running to completion unattended, it presents the agent's draft — a proposed
comment or change — and waits for you to **approve**, **revise**, or **discard** it.
`handoffs:` is a named map of channels that carry that decision to you; it exists so a
`background: true` step can be reviewed interactively even on a [[Controllers|controller]]
with no native interactive surface (a `cli` transport, or opencode's native transport),
and it's how you review from your phone instead of sitting at the paseo session itself.

## Config

`handoffs:` follows the same resolution shape as [[Controllers]] — a named map, at
most one entry flagged `default: true`, and a step picks one explicitly:

```yaml
handoffs:                       # named channels
  page:
    web: { listen: :8099, base_url: https://conductor.example.com, ttl: 30m }
    default: true
```

```yaml
steps:
  - background: true
    handoff: page               # explicit; else the default:true entry, or the sole entry if only one
```

**Resolution order**: the step's own `handoff:` name → the entry flagged `default: true`
→ the single entry if exactly one is configured → no hand-off channel at all (paseo-native
review, today's behavior, if `handoffs:` is unset entirely).

Each entry sets exactly **one** channel — `web`, `slack`, or `discord` — never more than
one per entry.

## Channel: `web`

`web` serves the draft as a page on conductor's own inbound HTTP listener (`listen`,
default `:8099`) at `/handoff`. The link surfaced to you is `base_url` + `/handoff?id=<token>`:

```yaml
handoffs:
  page:
    web:
      listen: :8099
      base_url: https://conductor.example.com   # public origin the draft link points at
      ttl: 30m                                  # how long the link stays valid (default 30m)
```

| Field | Meaning |
| --- | --- |
| `listen` | Inbound address the draft page is served on. Default `:8099`. |
| `base_url` | Public origin the surfaced link is built from. Must be an origin you can actually reach the page at. |
| `ttl` | Backstop expiry for the link. Default `30m`. |
| `tunnel` | Alternative to (or alongside) `base_url` — conductor opens a tunnel for you. See below. |

- `id` is a 192-bit crypto-random token, so the URL is unguessable — the URL itself is
  the capability, there's no separate login.
- It is delivered **only** over your `notify` sinks (the `needs_input` event — see
  [[Notifications]]), never printed publicly or posted anywhere else.
- It is invalidated the instant you decide (approve/revise/discard), and expires after
  `ttl` as a backstop if you never do.

### Tunnels

On a local machine with no public URL, set `tunnel:` instead of (or alongside)
`base_url` and conductor opens one for you per hand-off:

```yaml
handoffs:
  page:
    web:
      listen: :8099
      tunnel:
        provider: cloudflared   # lan | static | cloudflared | ngrok | tailscale | ssh | localxpose | command
```

| Provider | Mechanism | Exposure |
| --- | --- | --- |
| `lan` | No process; `http://<host>:<port>` — `host:` if set, else an auto-detected private IPv4. | LAN only |
| `static` (or `tunnel:` unset) | No process; uses `base_url` as-is. | As configured |
| `cloudflared` | `cloudflared tunnel --url http://127.0.0.1:<port>` — an anonymous quick tunnel. For a named/authenticated Cloudflare tunnel, use `command:` instead. | Public |
| `ngrok` | `ngrok http <port>` (`authtoken:` if set); the URL is read from ngrok's local API (`127.0.0.1:4040`). | Public |
| `tailscale` | `tailscale serve`/`funnel <port>`; `mode: serve` (tailnet-only, default) or `mode: funnel` (public). Works transparently over headscale — the tailnet client, not conductor, points at the control server. | Tailnet or public |
| `ssh` | `ssh -R … <ssh_host>`; presets via `ssh_host:` — `localhost.run`, `serveo.net`, `a.pinggy.io`. | Public |
| `localxpose` | `loclx tunnel http --to localhost:<port>`. | Public |
| `command` | Your own `command:` (a template — `{{.port}}`/`{{.addr}}` substituted) plus a `url_pattern:` regex to pull the URL out of its output. Every preset above is one instance of this. | Depends on the command |

Each hand-off opens its tunnel fresh — a new subprocess, a new URL — and tears it down
(kills the process) the moment you decide or the draft's `ttl` expires. `lan` and
`static` open no process at all, so their origin stays the same across hand-offs. A
spawning provider needs its binary on `PATH` (`cloudflared`, `ngrok`, `ssh`, `loclx`,
`tailscale`); conductor checks with `exec.LookPath` first, so a missing binary is named
in the error rather than surfacing a generic exec failure.

```yaml
# generic escape hatch: any command, {{.port}}/{{.addr}} substituted
tunnel:
  provider: command
  command: ["cloudflared", "tunnel", "--url", "http://{{.addr}}"]
  url_pattern: 'https://\S+\.trycloudflare\.com\S*'   # optional; default matches any https?:// URL in the output
```

## Channel: `slack`

`slack` posts the draft as a DM or a channel thread instead of a web link — no
`base_url`, no tunnel:

```yaml
handoffs:
  phone:
    slack:
      to: dm                        # dm | thread
      user: ${SLACK_USER_ID}        # to: dm — a Slack user id (e.g. U0123ABCD); required
      bot_token: ${SLACK_BOT_TOKEN}
  war-room:
    slack:
      to: thread
      channel: C0123456             # to: thread — required
      bot_token: ${SLACK_BOT_TOKEN}
```

| Field | Meaning |
| --- | --- |
| `to` | `dm` or `thread`. |
| `user` | Required for `to: dm` — a Slack user id, not a GitHub handle. There is no GitHub→Slack identity mapping, so it is never inferred or defaulted; copy it from the Slack profile ("Copy member ID"). |
| `channel` | Required for `to: thread` — replies land in that message's thread. |
| `bot_token` | Required either way; needs `chat:write` (plus `im:write` for `to: dm`). |

Capturing your reply depends on the [[Integration-Slack|`slack` control-plane
integration]] being configured and connected (Socket Mode) — it receives the DM/thread
message and feeds it back to the waiting hand-off. A `slack:` hand-off with no `slack`
integration configured logs a startup warning: the draft still posts, but the reply is
never captured.

## Channel: `discord`

`discord` posts the draft as a DM or a channel/thread message, the same shape as Slack —
no `base_url`, no tunnel:

```yaml
handoffs:
  phone:
    discord:
      to: dm                            # dm | thread
      user: ${DISCORD_USER_ID}          # to: dm — a Discord user id; required
      bot_token: ${DISCORD_BOT_TOKEN}
  war-room:
    discord:
      to: thread
      channel: "123456789012345678"     # to: thread — a channel or thread id; required
      bot_token: ${DISCORD_BOT_TOKEN}
```

| Field | Meaning |
| --- | --- |
| `to` | `dm` or `thread`. |
| `user` | Required for `to: dm` — a Discord user id, not a GitHub handle; never inferred or defaulted. Enable Developer Mode (User Settings → Advanced), then right-click the user → "Copy User ID". |
| `channel` | Required for `to: thread` — a regular channel id or a Discord thread's own channel id; replies on it resolve the hand-off. |
| `bot_token` | Required either way. |

Unlike Slack, capturing a Discord reply needs no separate `integrations:` entry —
conductor connects a Discord **bot gateway** itself (a persistent WebSocket to Discord,
reconnecting with capped backoff) whenever at least one `discord:` hand-off is
configured, one connection per distinct `bot_token` across your `handoffs:` entries.

### Setup

1. Create a bot in the [Discord developer portal](https://discord.com/developers/applications)
   and copy its token into `bot_token` (e.g. via `${DISCORD_BOT_TOKEN}`).
2. Enable the **MESSAGE CONTENT** privileged intent under the bot's settings — without
   it, every message the gateway receives arrives with empty content, so a reply can
   never be parsed.
3. Invite the bot to the server/channel a `to: thread` entry posts to (OAuth2 URL
   Generator, `bot` scope, `Send Messages` + `Read Message History`). A `to: dm` entry
   instead needs the target user to share a server with the bot — Discord does not allow
   a bot to DM a user with no server in common.

The gateway ignores the bot's own messages (so posting the draft can never resolve its
own hand-off) and identifies with the `GUILDS`, `GUILD_MESSAGES`, `DIRECT_MESSAGES`, and
`MESSAGE_CONTENT` intents.

## Behavior

- A `background: true` step never shares the auto scratch workspace, and the reaper
  never archives it: with a PR/repo context it gets its own PR/branch worktree
  (PR-centric, even if `checkout: none` was set on the step); with no PR/repo context it
  gets its own dedicated workspace. The shared scratch is reserved for auto,
  non-interactive `checkout: none` steps (an assess/triage step, say).
- By default a hand-off review is driven in paseo itself; configuring `handoffs:` swaps
  that for the named channel's present → await → revise/submit loop — the same decision,
  a different surface.
- Escalations and hand-off prompts go out through the same [[Notifications|`notify`]]
  channels as everything else (journal, plus any configured Slack/Discord/ntfy/Pushover/
  Notifiarr sink) — the `needs_input` event carries the hand-off link or, for `slack`/
  `discord` channels, the fact that a draft was posted there. Controllers and hand-off
  channels don't add a separate notification path of their own.
- Neither the `slack:` nor the `discord:` channel touches the tunnel/URL machinery — no
  inbound port, no tunnel provider, no `base_url`. Those are `web`-only concerns.

## See also

[[Controllers]] for the runtime a `background: true` step's agent actually runs on,
[[Workflows]] for `steps:`/`background:`/`if:`, [[Notifications]] for how the
`needs_input` event reaches you, and [[Integration-Slack]] for the control-plane
integration a `slack:` hand-off channel depends on.
