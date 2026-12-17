# `sounds.yml`

Location: `plugins/Duels/sounds.yml`

Format `sound|volume|pitch`. Set an entry to `""` to play no sound. This includes the menu click (`click`) and the error sound (`error`).

```yaml
sounds:
  click: "minecraft:block.cherry_wood_button.click_on|0.3|0.6"
  error: "minecraft:entity.villager.no|1.0|0.9"
  join: "minecraft:block.note_block.pling|1.0|1.2"
  leave: "minecraft:block.note_block.bass|1.0|0.8"
  matched: "minecraft:entity.player.levelup|0.7|1.6"
  countdown: "minecraft:block.note_block.hat|0.4|1.0"
  teleport: "minecraft:entity.experience_orb.pickup|1.0|1.0"
  fight: "minecraft:entity.ender_dragon.growl|0.5|1.4"
  victory: "minecraft:ui.toast.challenge_complete|0.8|1.0"
  defeat: "minecraft:entity.wither.death|0.4|1.2"
  draw: "minecraft:block.note_block.chime|1.0|0.8"
  duel-sent: "minecraft:block.note_block.bit|1.0|1.0"
  duel-received: "minecraft:block.note_block.chime|1.0|1.0"
  team-invite: "minecraft:block.note_block.bell|0.8|1.0"
  team-join: "minecraft:entity.experience_orb.pickup|0.8|1.2"
  zone-shrink: "minecraft:block.beacon.deactivate|0.8|0.8"
  draw-offer: "minecraft:block.note_block.bell|0.8|1.2"
  pearl-bounce: "minecraft:block.amethyst_block.hit|0.8|1.4"
  pearl-break: "minecraft:entity.ender_eye.death|0.8|1.0"
  rank-up: "minecraft:ui.toast.challenge_complete|0.8|1.2"
  rank-down: "minecraft:block.beacon.deactivate|0.8|1.0"

searching-music:
  enabled: true
  step-ticks: 6
  notes:
    - "minecraft:block.note_block.bass|0.4|0.707;minecraft:block.note_block.pling|0.3|1.782"
    - "-"
    - "minecraft:block.note_block.harp|0.2|0.891;minecraft:block.note_block.harp|0.2|1.335"
    - "minecraft:block.note_block.pling|0.3|1.587"
    - "minecraft:block.note_block.bass|0.4|0.53;minecraft:block.note_block.pling|0.3|1.335"
    - "minecraft:block.note_block.harp|0.2|0.891;minecraft:block.note_block.harp|0.2|1.335"
    - "-"
    - "-"
    - "minecraft:block.note_block.bass|0.4|0.595;minecraft:block.note_block.pling|0.3|1.414"
    - "-"
    - "minecraft:block.note_block.harp|0.2|0.707;minecraft:block.note_block.harp|0.2|1.059"
    - "minecraft:block.note_block.pling|0.3|1.335"
    - "minecraft:block.note_block.bass|0.4|0.891;minecraft:block.note_block.pling|0.3|1.059"
    - "minecraft:block.note_block.harp|0.2|0.707;minecraft:block.note_block.harp|0.2|1.059"
    - "-"
    - "-"
    - "minecraft:block.note_block.bass|0.4|0.794;minecraft:block.note_block.pling|0.3|1.189"
    - "-"
    - "minecraft:block.note_block.harp|0.2|0.944;minecraft:block.note_block.harp|0.2|1.414;minecraft:block.note_block.pling|0.3|1.414"
    - "-"
    - "minecraft:block.note_block.bass|0.4|0.595;minecraft:block.note_block.pling|0.3|1.587"
    - "minecraft:block.note_block.harp|0.2|0.944;minecraft:block.note_block.harp|0.2|1.414"
    - "minecraft:block.note_block.pling|0.3|1.414"
    - "-"
    - "minecraft:block.note_block.bass|0.4|0.53;minecraft:block.note_block.pling|0.3|1.335"
    - "-"
    - "minecraft:block.note_block.harp|0.2|0.667;minecraft:block.note_block.harp|0.2|0.944"
    - "minecraft:block.note_block.pling|0.3|1.587"
    - "minecraft:block.note_block.bass|0.4|0.794;minecraft:block.note_block.pling|0.3|1.335"
    - "minecraft:block.note_block.harp|0.2|0.667;minecraft:block.note_block.harp|0.2|0.944"
    - "minecraft:block.note_block.pling|0.3|1.587"
    - "-"
```
