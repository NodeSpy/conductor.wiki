# Integration RSS

`rss` polls RSS/Atom feeds and turns new items into triggers — watch a changelog, an
API spec feed, or a dependency's release feed, and have an agent assess "does this
affect us?" Feed parsing is stdlib-only (`encoding/xml`) — no new dependency.

## Config

```yaml
integrations:
  - type: rss
    name: upstream
    feeds:
      - name: canvas-changelog
        url: https://example.instructure.com/doc/api/file.changelog.html   # any RSS/Atom URL
        interval: 1h                   # default 30m
        match: "deprecat|breaking|remov|LTI|roster"   # optional case-insensitive regex (title+summary)
        # repo: EdnitionCode/RosterStream            # optional; omit → runs in scratch (checkout none)
        actions:
          type: agent
          agent: planner
          checkout: none
          prompt: "Canvas changelog: {{.item.title}} ({{.url}}). Does this affect RosterStream's adapters? File a heads-up issue if so."
```

| Field | Meaning |
| --- | --- |
| `feeds` | List of named polled feeds. |
| `feeds[].url` | Must be `http://` or `https://`. |
| `feeds[].interval` | Poll interval; default `30m` if unset/zero. |
| `feeds[].match` | Optional case-insensitive regex (`(?i)` prefixed internally), matched against `title + "\n" + summary`. Compiled/validated at load. |
| `feeds[].repo` | Optional `owner/name`; enables checkout. Omit for a synthetic (`checkout: none`) target. |
| `feeds[].actions` | An action or [named variants](Configuration#actions-and-named-variants). |

At least one feed is required; feed names must be unique.

## Behavior

- Each feed is polled on its own goroutine and its own ticker. Feeds are **staggered**
  at startup (a deterministic `idx * 3s` delay, no randomness) so they don't all fetch
  on the same tick.
- Each fetch requests `application/rss+xml, application/atom+xml,
  application/xml;q=0.9, */*;q=0.8` with a 20s HTTP client timeout and an 8MB body cap,
  and the response is parsed first as RSS 2.0 (`<rss><channel><item>`), falling back to
  Atom (`<feed><entry>`) if RSS parsing finds no items.
- Each item normalizes to `Title`, `Link`, `ID` (RSS `guid` / Atom `id`, falling back to
  `Link`, then `Title`), `Summary` (RSS `description` / Atom `summary` or `content`),
  `Published`.
- **Cold-start**: on a feed's first successful poll, every item is added to the
  in-memory `seen` set but **none are emitted** — this seeds the backlog silently so an
  existing history of items isn't replayed as a flood of new triggers. Only items seen
  on the *second and later* polls that aren't already in `seen` are candidates to emit.
- A candidate new item is only emitted if it also passes the `match` regex (when set).
- **Dedup**: each item's stable id (GUID/link/title) is combined with the feed name as
  `Trigger.Dedup` (`<feed name>\x00<item id>`), so the engine's persistent store also
  suppresses re-emitting the same item across a conductor restart (the in-memory
  `seen` set alone wouldn't survive a restart).
- A feed with no `repo` gets a synthetic target and every action variant is forced to
  `checkout: none`.
- The trigger's `Kind` is the feed's `name`.

## Template context

Every action gets `{{.item.title}}`, `{{.item.link}}` (also exposed as `{{.url}}`),
`{{.item.id}}`, `{{.item.summary}}`, `{{.item.published}}`.

## Explanation

`rss` is one-way: it has no signature verification or delivery model to configure —
it's a plain poller. Use `match` to keep noisy feeds from flooding an agent on every
entry; use `checkout: none` (the default for a feed with no `repo`) for pure
assessment work that doesn't need a working tree.

See [[Configuration]] for the shared action shape.
