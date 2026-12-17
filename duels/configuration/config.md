# `config.yml`

Location: `plugins/Duels/config.yml`

Changes apply with `/duelmanager reload`.

## Options

| Key | Description |
| --- | --- |
| `debug` | Log every arena copy paste and wipe to the console. |
| `arena-choice` | `false`: the arena is always random. `true`: players pick an arena in the menu. |
| `teleport-countdown-seconds` | Seconds between "opponent found" and the teleport. The arena copy is pasted meanwhile. |
| `arena-wait-seconds` | Longest wait for the arena copy. The match is called off after this. |
| `countdown-seconds` | Seconds both players are held on their spawn before the fight. |
| `max-duration-seconds` | Time limit. A draw when it runs out, `0` = no limit. |
| `loot-seconds` | How long the winner can pick up the loot (0 to 300). |
| `draw-return-seconds` | Seconds until both go home after a draw. |
| `draw-offer-seconds` | How long a `/duel draw` offer stays open. |
| `heal`, `feed`, `clear-effects` | What is reset before the countdown. Potion effects are kept unless `clear-effects` is on. |
| `border.*` | The zone, see [How-to](../how-to.md#make-the-zone-shrink-earlier-faster-or-not-at-all). |
| `pearl-bounce.*` | Ender pearls bounce off the fight area edge and the zone. `bounces` is how many times, `strength` is the share of speed kept. |
| `request-seconds`, `request-cooldown-seconds` | How long a challenge stays open, and how long before the same player can be challenged again. |
| `teams.enabled`, `teams.invite-seconds` | Team duels on or off, and how long an invite stays open. |
| `broadcast-join`, `broadcast-result` | Chat lines to everybody when someone joins the queue or a duel is won. |
| `allowed-commands` | Commands players may use in the duel world. |
| `arena.world` | Name of the duel world. |
| `arena.spacing-chunks` | Distance between two copies in chunks. |
| `arena.max-chunks` | Largest copy region in chunks. |
| `arena.pool.*` | How many copies are kept ready, how long idle copies live, the most copies of one arena (`0` = no limit) and the delay before a used copy is wiped. |

## File

```yaml
debug: false

arena-choice: false

teleport-countdown-seconds: 5

arena-wait-seconds: 60

countdown-seconds: 5

max-duration-seconds: 900

loot-seconds: 180

draw-return-seconds: 3

draw-offer-seconds: 30

heal: true
feed: true
clear-effects: false

border:
  enabled: true
  delay-seconds: 120
  end-size: 6
  shrink-seconds: 0
  damage-per-second: 1.0
  damage-ramp-per-second: 0.25
  max-damage-per-second: 6.0
  style: FLAT
  color: "#FC0000"
  opacity: 0.35
  block: RED_STAINED_GLASS

pearl-bounce:
  enabled: true
  bounces: 3
  strength: 0.5

request-seconds: 60
request-cooldown-seconds: 30

teams:
  enabled: true
  invite-seconds: 60

broadcast-join: true

broadcast-result: true

allowed-commands:
  - duel
  - msg
  - tell
  - w
  - r
  - reply

arena:
  world: "worlds_duels"

  spacing-chunks: 48

  max-chunks: 1024

  pool:
    spare: 0
    idle-minutes: 10
    max-copies: 0
    wipe-delay-seconds: 5
    chunks-in-flight: 8
```
