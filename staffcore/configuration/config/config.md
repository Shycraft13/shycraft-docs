# `config/config.yml`

Location: `plugins/StaffCore/config/config.yml`

Network-wide settings: identity of this node and how the plugin participates
in cross-server behaviour. Feature-specific settings live in
[`punishments/config.yml`](../punishments/config.md).

```yaml
staffcore:
  debug: false

  server-id: ""

  lowercase-commands: true

  chat-messages: true

  actionbar-messages: true

features:
  punishments: true

  teleports: true

  inspect: true

  refund: true

  gamemodes: true

  chat: true

  utils: true

  announcement: true

  staffchat: true

  spy: true

  freeze: true

  vanish: true

  reports: true

  commands: true

cross-server:
  enabled: true
  poll-interval-seconds: 5

  ban-event-batch-size: 500

  node-heartbeat-seconds: 10
  node-ttl-seconds: 30

  online-heartbeat-seconds: 15
  online-ttl-seconds: 60

proxy:
  enabled: false
  wait-for-proxy: true
  timeout-ms: 2000

push:
  keep-backup: true
  payload-ttl-seconds: 300

update:
  payload-ttl-seconds: 900

mute:
  blocked-commands:
    - msg
    - tell
    - w
    - whisper
    - r
    - reply
    - pm
    - message
  blocked-message: "&cYou are muted. You can't use /%command% right now."

freeze:
  blocked-switch-message: "&cYou are frozen. You can't switch servers."

glist:
  override: true
  permission: ""
  header: "&7Online: &f%online%&7 / &f%total%"
  server-line: "&7[&f%server%&7] &7(&f%count%&7): &f%names%"

hidden-channels:
  - "staffcore:ban"
  - "bungeecord:main"
  - "bungeecord"
  - "luckperms:update"
```

## Keys

| Key | Default | Description |
| --- | --- | --- |
| `staffcore.debug` | `false` | Verbose logging for diagnostics. |
| `staffcore.server-id` | `""` (empty) | Unique identifier for THIS node inside the network. Required whenever cross-server or Redis is enabled. Used as the origin stamp on every event, the node-discovery heartbeat key, and the human-readable tag in logs. If left empty the plugin logs a WARNING and falls back to a per-boot random UUID. |
| `staffcore.chat-messages` | `true` | Send StaffCore's one-line messages to chat, with their prefix. `false` turns chat off for these messages for every player. |
| `staffcore.actionbar-messages` | `true` | Send the same one-line messages to the action bar, without the prefix. `false` turns the action bar off for these messages for every player. |
| `features.punishments` | `true` | Master switch for the whole punishments feature group. When `false`, none of `/ban`, `/unban`, `/mute`, `/unmute`, `/warn`, `/unwarn`, `/warns`, `/kick`, `/punish`, `/history` or `/alts` is registered; no database tables are opened; no chat / sign / book / anvil / voicechat mute enforcement runs; cross-server ban events are ignored on this node. Set to `false` when another plugin owns bans and you only want the rest of staffcore. |
| `features.teleports` | `false` | Master switch for the teleport feature group (`/tp`, `/tphere`, `/tppos`, `/back`). When `false`, none of these commands is registered, no last-location snapshot is kept, and no back-stack is recorded. Turn on to enable; per-feature settings and the cross-server switch live in [`teleports/config.yml`](../teleports/config.md). |
| `features.inspect` | `true` | Master switch for the inspect feature group (`/invsee`, `/echestsee`). When `false`, neither command is registered and no inspect-related listeners run. |
| `features.refund` | `true` | Master switch for the refund feature group (`/refund`). When `false`, the command is not registered, no snapshots are captured on death / join / quit / enderchest-close, and cross-server refund events are ignored on this node. Per-feature settings (retention, capture triggers, cross-server switch) live in [`refund/config.yml`](../refund/config.md). |
| `features.gamemodes` | `true` | Master switch for the gamemode feature group (`/gamemode`, `/gm`, `/gms`, `/gmc`, `/gma`, `/gmsp`). When `false`, no gamemode command is registered on this backend, no cross-server gamemode events are processed, and no offline `.dat` writes are performed. Per-feature settings (cross-server switch, offline switch, target notification) live in [`gamemodes/config.yml`](../gamemodes/config.md). |
| `features.chat` | `false` | Master switch for the chat-filter feature group. When `true`, staffcore runs its five server-side chat filters (language, anti-repeat, caps, cooldown, rate limit) on every non-muted chat message. Off by default because another plugin usually owns the chat pipeline; turn on when staffcore is the sole chat gatekeeper. Filters live in [`chat/config.yml`](../chat/config.md). |
| `cross-server.enabled` | `true` | Poll the shared database for events written by other nodes and apply them locally. Only works if the database is actually shared (mysql or mongodb). |
| `cross-server.poll-interval-seconds` | `5` | How often the poller runs. When Redis is on, this is only a safety net; events arrive via Redis within milliseconds. |
| `proxy.enabled` | `false` | Delegate `/ban`, `/unban` and `/kick` to the Velocity proxy for edge-enforcement. Requires the staffcore proxy JAR to be installed on Velocity. |
| `proxy.wait-for-proxy` | `true` | Block the command until the proxy ACKs. Cleaner semantics; the staff member sees success only when the proxy has actually done the work. |
| `proxy.timeout-ms` | `2000` | Fall back to a direct DB write / local kick if the proxy is silent for this long. |

## Chat and action bar messages

`staffcore.chat-messages` and `staffcore.actionbar-messages` decide where StaffCore's
one-line messages appear: in chat (with their prefix), on the action bar (without it), or
both. With EconomyCore installed, each player can also turn either one off for themselves
in `/settings` ("Chat Messages", "Action Bar Messages"); without it only these two keys
apply. Errors show in red on the action bar and as `ERROR » <text>` in chat. Longer output
such as help pages, lists, `/checkban` and `/checkmute` always goes to chat. Punishment
results (ban, mute, kick, warn and their undo, freeze) and the notice the punished player
gets also always go to chat, whatever the settings say, so staff can scroll back to them. A message left
empty (`""`) in a messages file is not sent at all.

## Proxy edition

On a Velocity proxy the same file lives at
`plugins/staffcoreproxy/config/config.yml`. The proxy uses a top-level
`server-id: ...` (no `staffcore.` prefix). The `proxy:` block is ignored on
the proxy side. The two message keys work there too (under `staffcore:`), without per-player
toggles.

## See also

- [Cross-server & Proxy](../../cross-server.md) for the full multi-node setup guide.
