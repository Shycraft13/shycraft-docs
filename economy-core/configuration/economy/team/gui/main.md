# `economy/team/gui/main.yml`

Location: `plugins/EconomyCore/economy/team/gui/main.yml`

Bottom row of the team menu: previous page (or BACK) bottom left, next page bottom right, team home, sort, refresh, search and PvP in the middle. A section missing from your file uses the plugin's default. `SLOT` sets where a button sits, 36 to 44 only (the rows above hold the member heads).

```yaml
gui:
  title: "&8%team%"

sort:
  SLOT: 39
  MATERIAL: HOPPER
  TITLE: "&#FCE300&lSORTING"
  LORE-HEADER:
    - "&7Member Order"
    - ""
    - "&7Current Selection"
  LORE-FOOTER:
    - ""
    - "&#FCE300▶ &#FCE300&l&nCLICK&r &#FCE300to Change"
  ACTIVE-PREFIX: "&#FCE300▶ &f"
  INACTIVE-PREFIX: "&7▶ &f"
  MODES:
    ONLINE:         "Online"
    MONEY:          "Balance"
    ALPHABETICALLY: "Alphabetically"
    JOIN_DATE:      "Join Date"

# The search sign. Its text is fixed, only the slot is set here.
search:
  SLOT: 41

refresh:
  SLOT: 40
  MATERIAL: IRON_HELMET
  TITLE: "&#00FC00&lREFRESH"
  LORE:
    - "&7Members"
    - ""
    - "&#00FC00Information"
    - "&fRefresh the member list"
    - ""
    - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to Refresh"

home-set:
  SLOT: 38
  MATERIAL: LIME_BANNER
  TITLE: "&#00FC00&lTEAM HOME"
  LORE:
    - "&7Team Location"
    - ""
    - "&#00FC00Information"
    - "&fTeleport to team home"
    - ""
    - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to Teleport"

# Shares the slot of 'home-set'.
home-none:
  MATERIAL: WHITE_BANNER
  TITLE: "&7&lTEAM HOME"
  LORE:
    - "&7Team Location"
    - ""
    - "&7Information"
    - "&fNo team home set."
    - "&fUse /team sethome"

pvp-on:
  SLOT: 42
  MATERIAL: IRON_SWORD
  TITLE: "&#00FC00&lPVP ENABLED"
  LORE:
    - "&7Team PvP"
    - ""
    - "&#00FC00Information"
    - "&fTeam PvP is &#00FC00enabled&f."
    - ""
    - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to Disable"

# Shares the slot of 'pvp-on'.
pvp-off:
  MATERIAL: IRON_SWORD
  TITLE: "&#FC0000&lPVP DISABLED"
  LORE:
    - "&7Team PvP"
    - ""
    - "&#FC0000Information"
    - "&fTeam PvP is &#FC0000disabled&f."
    - ""
    - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to Enable"

prev-page:
  SLOT: 36
  MATERIAL: ARROW
  TITLE: "&#FC0000&lPREVIOUS PAGE"
  LORE:
    - "&7Navigation"
    - ""
    - "&#FC0000Information"
    - "&fGo to the previous page"
    - ""
    - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to Go Back"

# Shares the slot of 'prev-page': shown there on the first page when the team was
# opened from /teams.
back:
  MATERIAL: RED_STAINED_GLASS_PANE
  TITLE: "&#FC0000&lBACK"
  LORE:
    - "&7Navigation"
    - ""
    - "&#FC0000Information"
    - "&fBack to the team list"
    - ""
    - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to Go Back"

next-page:
  SLOT: 44
  MATERIAL: ARROW
  TITLE: "&#00FC00&lNEXT PAGE"
  LORE:
    - "&7Navigation"
    - ""
    - "&#00FC00Information"
    - "&fGo to the next page"
    - ""
    - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to Next Page"
```
