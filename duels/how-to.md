# How-to Guides

Quick recipes for common tasks. Each links to the relevant config page for the full option reference.

## Let players pick the arena

Set `arena-choice: true` in [config.yml](configuration/config.md). The `/duel` menu then shows an arena button and players choose one arena or Random. With `false` (default) the arena is always random.

## Change how the zone looks

In [config.yml](configuration/config.md) under `border:`

- `style: FLAT` draws one flat translucent wall. Set the colour with `color` and the strength with `opacity` (`0.1` to `1.0`).
- `style: BLOCK` draws a stretched block. Set it with `block`, for example `RED_STAINED_GLASS`.

Bedrock players (through Geyser) do not see the wall, but the damage outside the zone still applies.

## Make the zone shrink earlier, faster or not at all

Under `border:` in [config.yml](configuration/config.md):

| Goal | Setting |
| --- | --- |
| Shrink right after the start | `delay-seconds: 0` |
| Smaller final zone | `end-size: 4` |
| Shrink over a fixed time | `shrink-seconds: 60` |
| No damage outside the zone | `max-damage-per-second: 0` |
| No zone at all | `enabled: false` |

With `shrink-seconds: 0` the zone reaches its smallest size exactly when the time limit `max-duration-seconds` runs out.

## Remove the time limit

Set `max-duration-seconds: 0` in [config.yml](configuration/config.md). A match then only ends with a win, a draw offer or a forfeit.

## Allow a command inside the duel world

Add the first word of the command (without the slash) to `allowed-commands` in [config.yml](configuration/config.md). Admins with `duels.bypass` can always use every command.

## Turn team duels off

Set `teams.enabled: false` in [config.yml](configuration/config.md). The team menu is gone and only 1v1 is possible.

## Silence the queue and result broadcasts

Set `broadcast-join: false` and `broadcast-result: false` in [config.yml](configuration/config.md).

## Change the ranks

Edit the `tiers:` list in [ranks.yml](configuration/ranks.md). Every tier has a name, the rating it starts at (`min-elo`), a colour and an item shown in the menu. Keep the list sorted by `min-elo` and make the lowest tier start at `0`. Then `/duelmanager reload`.

## Make ranks harder or easier to climb

In [ranks.yml](configuration/ranks.md):

- `k-factor` is how many points one result is worth. Higher means faster movement.
- `placement-games` and `placement-k-factor` give new players bigger swings for their first games.
- `min-elo` is the floor nobody falls below.

## Turn ranked off

Set `enabled: false` in [ranks.yml](configuration/ranks.md). Duels still count in the statistics.

## Tune the rules against boosting

Under `anti-boost:` in [ranks.yml](configuration/ranks.md):

| Option | What it does |
| --- | --- |
| `repeat-limit` and `repeat-window-hours` | The same two players only earn points this many times per window. |
| `same-ip` | Players on the same IP address earn no points against each other. |
| `min-fight-seconds` | A win in a fight shorter than this gives the winner nothing. |

Only queue matches are ranked. Challenges with `/duel <player>` never are. When a rule stops points, the players are told why in chat, and the statistics still count.

If your server sits behind a proxy, make sure the proxy forwards the real player IP. Local addresses are not compared.

## Move the statistics to MySQL or MongoDB

1. Create an empty database.
2. In [database.yml](configuration/database.md) set `type: mysql` (or `mongodb`) and fill in the connection block.
3. Restart the server. `database.yml` is only read at startup.

The tables or collections are created automatically. Existing statistics in SQLite are not moved over.

If the database cannot be reached, Duels logs an error and keeps running without statistics: no ranked, no RANK item in the menu, no placeholders.

## Show a leaderboard on a hologram

Use the [leaderboard placeholders](placeholders.md#leaderboard) in any hologram or text-display plugin that supports PlaceholderAPI.

## Change a text, sound or menu item

- Texts: [messages.yml](configuration/messages.md)
- Sounds: [sounds.yml](configuration/sounds.md)
- The `/duel` menu: [gui/queue.yml](configuration/gui/queue.md)

Run `/duelmanager reload` afterwards.
