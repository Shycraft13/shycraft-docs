# Commands

## Player commands

Require `duels.use` (granted to everyone by default).

| Command | Description |
| --- | --- |
| `/duel` | Open the queue menu. While you are in the queue or have an open challenge, it leaves the queue or cancels the challenge instead. |
| `/duel <player>` | Challenge a player. They accept with the `[ACCEPT]` button in chat. Challenges are never ranked. |
| `/duel draw` | Offer the opponent a draw (during a match). The offer stays open for a configurable time. |
| `/duel leave` | Leave. During a fight this is a forfeit and asks for confirmation. After a win it sends you home early. |
| `/duel stats [player]` | Show the rank and statistics of yourself or another player, also when they are offline. |
| `/duel top [elo\|team\|wins\|kills\|streak]` | Show the top 10 of a list. Without an argument the rank list is shown. |
| `/teamduel` | Open the team menu. |
| `/teamduel 2v2` / `3v3` | Create a team of that size. You become the leader. |
| `/teamduel invite <player>` | Invite a player to your team. |
| `/teamduel accept <player>` | Accept the team invite of a player. |
| `/teamduel leave` | Leave your team. |
| `/teamduel kick <player>` | Remove a player from your team (leader only). |

Team duels can be turned off with `teams.enabled: false` in [config.yml](configuration/config.md).

While `database.yml` works, the names `stats` and `top` cannot be used as player names in `/duel <player>`.

## Admin commands

Require `duels.admin` (operators by default).

| Command | Description |
| --- | --- |
| `/duelmanager status` | Show the version and the duel world. |
| `/duelmanager reload` | Re-read every config file. Nothing is changed when a file does not parse. `database.yml` is only read at startup. |
| `/duelmanager stop <player>` | End the match of a player. |

### Arena commands

All start with `/duelmanager arena`.

| Command | Description |
| --- | --- |
| `wand` | Get the selection wand. Left click = position 1, right click = position 2. |
| `pos1` / `pos2` | Set a position to the block you stand in. |
| `create <name>` | Add an arena by name. |
| `setregion <name>` | Make the selection the copy region and take the snapshot. |
| `setfight <name> [clear]` | Make the selection the fight area. `clear` makes it the whole region again. |
| `save <name>` | Take a new snapshot after you changed the build. |
| `setspawn <name> <1\|2>` | Set a spawn where you stand. |
| `mode <name> <none\|build\|destroy>` | Set what players may do with blocks. |
| `enable <name>` / `disable <name>` | Allow or stop matches in an arena. |
| `list` | List every arena with its state. |
| `info <name>` | Show region, fight area, spawns and state. |
| `tp <name>` | Teleport to the template. |
| `delete <name>` | Delete an arena. |

### Arena modes

| Mode | Placing | Breaking |
| --- | --- | --- |
| `none` | no | no |
| `build` | yes | only blocks placed in this match |
| `destroy` | yes | everything, the map included |

Blocks of the map never drop items in any mode, and chests and other containers of the map cannot be opened.
