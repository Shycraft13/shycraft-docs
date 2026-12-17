# Configuration

Duels keeps one file per topic.

```
plugins/Duels/
├── config.yml     queue, match, zone and arena settings
├── messages.yml   every text
├── sounds.yml     every sound
├── ranks.yml      ranked ladder, ranks, rules against boosting
├── database.yml   where statistics are stored
├── gui/
│   └── queue.yml  the /duel menu
└── templates/     arena list, snapshots and copy slots (managed by the plugin)
```

## Pages

- [config.yml](config.md)
- [messages.yml](messages.md)
- [sounds.yml](sounds.md)
- [ranks.yml](ranks.md)
- [database.yml](database.md)
- [gui/queue.yml](gui/queue.md)

Run `/duelmanager reload` after editing a file. If a file does not parse, nothing is reloaded and the console tells you why. `database.yml` is read at startup only.

New options added by an update are written into your files on the next start, your own values are kept.
