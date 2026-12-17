# Permissions

| Node | Default | Description |
| --- | --- | --- |
| `duels.use` | `true` | Use `/duel` (queue, challenges, draw, leave, stats, top) and `/teamduel`. |
| `duels.admin` | `op` | Use `/duelmanager`: arenas, status, reload, stop. |
| `duels.bypass` | `op` | Enter the duel world and use any command there without a match. |

## Examples

Hide duels from a group (LuckPerms):

```
/lp group newbie permission set duels.use false
```

Give a moderator the arena tools but not the bypass:

```
/lp group mod permission set duels.admin true
```
