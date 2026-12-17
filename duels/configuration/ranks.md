# `ranks.yml`

Location: `plugins/Duels/ranks.yml`

Changes apply with `/duelmanager reload`.

## Options

| Key | Description |
| --- | --- |
| `enabled` | Turn the ranked ladder on or off. Statistics count either way. |
| `start-elo` | Rating of a player who never played a ranked duel. |
| `k-factor` | Points at stake per duel. |
| `placement-games`, `placement-k-factor` | The first ranked games use the higher factor. |
| `min-elo` | Nobody falls below this. |
| `anti-boost.*` | Rules against boosting, see [How-to](../how-to.md#tune-the-rules-against-boosting). |
| `tiers` | The ranks: `name`, the rating it starts at (`min-elo`), a `color` and the menu `icon`. |

## File

```yaml
enabled: true

start-elo: 1000
k-factor: 32
placement-games: 10
placement-k-factor: 48
min-elo: 0

anti-boost:
  repeat-limit: 3
  repeat-window-hours: 24
  same-ip: true
  min-fight-seconds: 20

tiers:
  - name: "Copper 1"
    min-elo: 0
    color: "&#F97603"
    icon: COPPER_INGOT
  - name: "Copper 2"
    min-elo: 800
    color: "&#F97603"
    icon: COPPER_INGOT
  - name: "Copper 3"
    min-elo: 900
    color: "&#F97603"
    icon: COPPER_INGOT
  - name: "Iron 1"
    min-elo: 1000
    color: "&f"
    icon: IRON_INGOT
  - name: "Iron 2"
    min-elo: 1100
    color: "&f"
    icon: IRON_INGOT
  - name: "Iron 3"
    min-elo: 1200
    color: "&f"
    icon: IRON_INGOT
  - name: "Gold 1"
    min-elo: 1300
    color: "&#FCE300"
    icon: GOLD_INGOT
  - name: "Gold 2"
    min-elo: 1400
    color: "&#FCE300"
    icon: GOLD_INGOT
  - name: "Gold 3"
    min-elo: 1500
    color: "&#FCE300"
    icon: GOLD_INGOT
  - name: "Diamond 1"
    min-elo: 1600
    color: "&#00A4FC"
    icon: DIAMOND
  - name: "Diamond 2"
    min-elo: 1700
    color: "&#00A4FC"
    icon: DIAMOND
  - name: "Diamond 3"
    min-elo: 1800
    color: "&#00A4FC"
    icon: DIAMOND
  - name: "Emerald 1"
    min-elo: 1900
    color: "&#00FC00"
    icon: EMERALD
  - name: "Emerald 2"
    min-elo: 2000
    color: "&#00FC00"
    icon: EMERALD
  - name: "Emerald 3"
    min-elo: 2100
    color: "&#00FC00"
    icon: EMERALD
```
