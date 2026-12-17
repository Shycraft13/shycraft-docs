# Installation

## Requirements

- **Server software**: Paper 1.21.8 or newer, or a Paper fork.
- **Java**: 21 or newer.
- **A void world for the duels.** Duels never creates or loads worlds, you make this one yourself.
- **EconomyCore**: optional.
- **PlaceholderAPI**: optional, needed for the [placeholders](placeholders.md).

## Install

1. Stop your server.
2. Drop `Duels-<version>.jar` into `plugins/`.
3. Create the duel world (see below) and start the server.
4. Duels writes its configuration files into `plugins/Duels/`. See [Configuration](configuration/README.md).

The database drivers for SQLite, MySQL / MariaDB and MongoDB are downloaded by the server on the first start. The server needs internet access for that one time.

## Create the duel world

Make an empty void world, for example with your world-management plugin, and name it `worlds_duels` (or any name, then set it under `arena.world` in [config.yml](configuration/config.md)).

In that world, turn off:

- mob spawning
- weather
- the daylight cycle
- fire spread
- mob griefing

Nobody but the two players of a match and the admins building arenas belongs in this world. Players without a match are kept out, and commands are limited to the list `allowed-commands` in [config.yml](configuration/config.md). Admins with `duels.bypass` are never restricted.

## Build your first arena

1. In the duel world, build the map. This build is the **template**.
2. `/duelmanager arena create <name>` adds the arena.
3. Get the selection wand with `/duelmanager arena wand`. Left click a block for position 1, right click one for position 2. While you hold the wand the box is outlined for you. You can also stand on a spot and run `/duelmanager arena pos1` and `pos2`.
4. `/duelmanager arena setregion <name>` makes the selection the **copy region**. Everything inside it is copied for every match. It must be at least 3 blocks high.
5. Optional: select a smaller box and run `/duelmanager arena setfight <name>`. This is the **fight area**: players cannot leave it, pearls bounce off its edge and the zone starts there. Without one, the whole region is the fight area. `/duelmanager arena setfight <name> clear` removes it again.
6. Stand on each spawn and run `/duelmanager arena setspawn <name> 1`, then `2`. Both spawns must lie inside the fight area.
7. The arena is ready once both spawns are set and it is enabled. After every step you are told what is still missing.
8. Optional: `/duelmanager arena mode <name> none|build|destroy`. New arenas start in `build`.

Changed the build later? Run `/duelmanager arena save <name>` and new copies follow.

`/duelmanager arena list` shows every arena with its state, `/duelmanager arena info <name>` shows the details, and `/duelmanager arena tp <name>` takes you to the template.

## Verify

- `/duelmanager status` shows the version and the duel world.
- Join the queue with `/duel` from two accounts. Both should be teleported into a fresh arena copy after the countdown.

## Folders

```
plugins/Duels/
├── config.yml
├── messages.yml
├── sounds.yml
├── ranks.yml
├── database.yml
├── gui/
│   └── queue.yml
└── templates/        arena list, snapshots and copy slots (do not edit by hand)
```

Keep the `templates/` folder. Everything else may be deleted and is written again with defaults on the next start.
