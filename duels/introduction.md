# Introduction

Duels is a 1v1 and team duel plugin. Players join a queue from a menu or challenge each other directly. Every match is fought in its own copy of an arena, so any number of matches can run at the same time without ever touching each other.

## Features

- **Queue and challenges.** `/duel` opens the queue menu. `/duel <player>` sends a challenge the other player accepts with a click in chat.
- **Team duels.** 2v2 and 3v3 with a team menu (`/teamduel`), invites, a shared ladder and friendly fire off.
- **Arena copies.** Admins build one template per layout. For every match Duels pastes a fresh copy of it, and wipes it again afterwards. Copies are created on demand, there is no limit by default.
- **Arena modes.** Per arena: no building, build (place blocks and break only your own), or destroy (break everything, the map included).
- **Shrinking zone.** A coloured wall around the fight area that only the two duelists see. It shrinks after a delay, and standing outside it deals more damage the longer you stay out. Rectangular arenas get a rectangular zone.
- **Ender pearl rules.** Pearls bounce off the edge of the fight area, so nobody can pearl out of an arena or into one.
- **Ranked ladder.** Fifteen ore ranks from Copper 1 to Emerald 3 with an Elo rating behind them, a separate ladder for team duels, placement games and rules against boosting.
- **Statistics.** Wins, losses, draws, kills, deaths and streaks, stored in SQLite, MySQL / MariaDB or MongoDB.
- **Top lists and placeholders.** `/duel top` in chat and `%duels_...%` placeholders for holograms, scoreboards and the tab list.
- **Own gear.** Everything a player carries goes into the duel. The loser drops their loot like in vanilla, and the winner has a configurable time to pick it up.
- **Fully configurable.** Every text, sound and menu item is in a config file. See [Configuration](configuration/README.md).

## Soft dependencies

- **EconomyCore** (optional): duelists are never combat-tagged against outsiders, and a way out to `/spawn` is offered after the fight.
- **PlaceholderAPI** (optional): enables the `%duels_...%` [placeholders](placeholders.md).

## Where to go next

1. [Installation](installation.md) to set up the duel world and your first arena.
2. [Commands](commands.md) and [Permissions](permissions.md) for the full list.
3. [How-to Guides](how-to.md) for common recipes.
