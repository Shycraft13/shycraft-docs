# `gui/queue.yml`

Location: `plugins/Duels/gui/queue.yml`

The `/duel` menu: layout, items and lore.

```yaml
GUI:
  TITLE: "&8ᴅᴜᴇʟ ǫᴜᴇᴜᴇ"
  SIZE: 27

  CANCEL:
    SLOT: 10
    MATERIAL: RED_STAINED_GLASS_PANE
    TITLE: "&#FC0000&lCANCEL"
    LORE:
      - "&7Queue"
      - ""
      - "&#FC0000Information"
      - "&fClose this menu"
      - ""
      - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to close"

  ARENA:
    SLOT: 12
    MATERIAL: GRASS_BLOCK
    MATERIAL-SELECTED: GRASS_BLOCK
    TITLE: "&#00FC00&lARENA"
    LORE:
      - "&7Queue"
      - ""
      - "&#00FC00Information"
      - "&fChoose the arena"
      - "&fyou want to fight in"
      - ""
      - "&#00FC00▶ &fSelected: &#00FC00%arena%"
      - ""
      - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to change arena"

  ARENA-FIXED:
    MATERIAL: GRASS_BLOCK
    TITLE: "&#00FC00&lARENA"
    LORE:
      - "&7Queue"
      - ""
      - "&#00FC00Information"
      - "&fThe arena is picked"
      - "&fat random for every duel"
      - ""
      - "&#00FC00▶ &fSelected: &#00FC00%arena%"

  INFO:
    SLOT: 13
    MATERIAL: CLOCK
    TITLE: "&#FC0000&lQUEUE INFO"
    LORE:
      - "&7Queue"
      - ""
      - "&#FC0000Information"
      - "&fPlayers currently"
      - "&fwaiting for a duel"
      - ""
      - "&#FC0000▶ &fIn queue: &#FC0000%queued%"
      - "&#FC0000▶ &fRunning duels: &#FC0000%matches%"
      - "&#FC0000▶ &fArenas: &#FC0000%arenas%"

  PING:
    SLOT: 14
    MATERIAL: FEATHER
    TITLE: "&#00A4FC&lYOUR PING"
    LORE:
      - "&7Connection"
      - ""
      - "&#00A4FCInformation"
      - "&fYour latency to"
      - "&fthe server"
      - ""
      - "&#00A4FC▶ &fPing: &#00A4FC%ping% ms"

  RANK:
    SLOT: 22
    MATERIAL: IRON_INGOT
    TITLE: "%color%&lYOUR RANK"
    LORE:
      - "&7Ranked"
      - ""
      - "%color%Information"
      - "&fOnly queue duels count,"
      - "&fnot duel requests"
      - ""
      - "%color%▶ &fRank: %rank% &7(%elo%)"
      - "%color%▶ &fTeam rank: %team_rank% &7(%team_elo%)"
      - "%color%▶ &fWins: %color%%wins% &7| &fLosses: %color%%losses%"
      - "%color%▶ &fWin rate: %color%%winrate%%"
      - "%color%▶ &fStreak: %color%%streak% &7(best %best_streak%)"

  CONFIRM:
    SLOT: 16
    MATERIAL: LIME_STAINED_GLASS_PANE
    TITLE: "&#00FC00&lJOIN QUEUE"
    LORE:
      - "&7Queue"
      - ""
      - "&#00FC00Information"
      - "&fJoin the 1v1 queue"
      - "&ffor &#00FC00%arena%"
      - ""
      - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to confirm"

  REQUEST:
    TITLE: "&8ᴅᴜᴇʟ"

    CANCEL:
      MATERIAL: RED_STAINED_GLASS_PANE
      TITLE: "&#FC0000&lCANCEL"
      LORE:
        - "&7Duel"
        - ""
        - "&#FC0000Information"
        - "&fClose this menu without"
        - "&fsending a request"
        - ""
        - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to close"

    ARENA:
      MATERIAL: GRASS_BLOCK
      MATERIAL-SELECTED: GRASS_BLOCK
      TITLE: "&#00FC00&lARENA"
      LORE:
        - "&7Duel"
        - ""
        - "&#00FC00Information"
        - "&fChoose the arena for"
        - "&fthe duel with &#00FC00%player%"
        - ""
        - "&#00FC00▶ &fSelected: &#00FC00%arena%"
        - ""
        - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to change arena"

    ARENA-FIXED:
      MATERIAL: GRASS_BLOCK
      TITLE: "&#00FC00&lARENA"
      LORE:
        - "&7Duel"
        - ""
        - "&#00FC00Information"
        - "&fThe arena is picked"
        - "&fat random for the duel"
        - "&fwith &#00FC00%player%"
        - ""
        - "&#00FC00▶ &fSelected: &#00FC00%arena%"

    OPPONENT:
      SLOT: 13
      MATERIAL: PLAYER_HEAD
      TITLE: "&#FC0000&l%player%"
      LORE:
        - "&7Opponent"
        - ""
        - "&#FC0000Information"
        - "&fThe player you"
        - "&fchallenge to a duel"

    CONFIRM:
      MATERIAL: LIME_STAINED_GLASS_PANE
      TITLE: "&#00FC00&lSEND DUEL"
      LORE:
        - "&7Duel"
        - ""
        - "&#00FC00Information"
        - "&fChallenge &#00FC00%player%"
        - "&fin &#00FC00%arena%"
        - ""
        - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to confirm"

LEAVE-CONFIRM:
  TITLE: "&8ʟᴇᴀᴠᴇ ᴅᴜᴇʟ"

  CANCEL:
    SLOT: 11
    MATERIAL: RED_STAINED_GLASS_PANE
    TITLE: "&#FC0000&lCANCEL"
    LORE:
      - "&7Duel"
      - ""
      - "&#FC0000Information"
      - "&fStay in the duel"
      - ""
      - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to cancel"

  INFO:
    SLOT: 13
    MATERIAL: BARRIER
    TITLE: "&#FC0000&lLEAVE DUEL"
    LORE:
      - "&7Duel"
      - ""
      - "&#FC0000Information"
      - "&fYou give up the duel"
      - "&fand lose it"
      - "&fYou drop all your items"

  CONFIRM:
    SLOT: 15
    MATERIAL: LIME_STAINED_GLASS_PANE
    TITLE: "&#00FC00&lCONFIRM"
    LORE:
      - "&7Duel"
      - ""
      - "&#00FC00Information"
      - "&fGive up and leave"
      - ""
      - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to confirm"

TEAM:
  TITLE: "&8ᴅᴜᴇʟ ᴛᴇᴀᴍ"

  CREATE2:
    SLOT: 11
    MATERIAL: IRON_SWORD
    TITLE: "&#00FC00&l2V2 TEAM"
    LORE:
      - "&7Team"
      - ""
      - "&#00FC00Information"
      - "&fCreate a team of two"
      - "&fand invite a partner"
      - ""
      - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to create"

  CREATE3:
    SLOT: 15
    MATERIAL: DIAMOND_SWORD
    TITLE: "&#00FC00&l3V3 TEAM"
    LORE:
      - "&7Team"
      - ""
      - "&#00FC00Information"
      - "&fCreate a team of three"
      - "&fand invite two partners"
      - ""
      - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to create"

  LEADER:
    MATERIAL: PLAYER_HEAD
    TITLE: "&#FC0000&l%player%"
    LORE:
      - "&7%mode% team"
      - ""
      - "&#FC0000Information"
      - "&fTeam leader"
      - "&fOnly the leader can"
      - "&fqueue or challenge"
      - ""
      - "&#FC0000▶ &fMembers: &#FC0000%count%"

  MEMBER:
    MATERIAL: PLAYER_HEAD
    TITLE: "&#FC0000&l%player%"
    LORE:
      - "&7%mode% team"
      - ""
      - "&#FC0000Information"
      - "&fTeam member"
      - ""
      - "&#FC0000▶ &fMembers: &#FC0000%count%"

  MEMBER-KICK:
    MATERIAL: PLAYER_HEAD
    TITLE: "&#FC0000&l%player%"
    LORE:
      - "&7%mode% team"
      - ""
      - "&#FC0000Information"
      - "&fTeam member"
      - ""
      - "&#FC0000▶ &fMembers: &#FC0000%count%"
      - ""
      - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to kick"

  FREE:
    MATERIAL: LIGHT_GRAY_STAINED_GLASS_PANE
    TITLE: "&#00FC00&lFREE SLOT"
    LORE:
      - "&7%mode% team"
      - ""
      - "&#00FC00Information"
      - "&fNobody here yet"
      - "&fOpen invites: &#00FC00%invited%"
      - ""
      - "&#00FC00▶ &#00FC00&l&nCLICK&r &#00FC00to invite a player"

  LEAVE:
    SLOT: 22
    MATERIAL: BARRIER
    TITLE: "&#FC0000&lLEAVE TEAM"
    LORE:
      - "&7Team"
      - ""
      - "&#FC0000Information"
      - "&fLeave your %mode% team"
      - ""
      - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to leave"

  DISBAND:
    MATERIAL: BARRIER
    TITLE: "&#FC0000&lDISBAND TEAM"
    LORE:
      - "&7Team"
      - ""
      - "&#FC0000Information"
      - "&fDisband your %mode% team,"
      - "&fall members are removed"
      - ""
      - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to disband"

  BACK:
    SLOT: 18
    MATERIAL: RED_STAINED_GLASS_PANE
    TITLE: "&#FC0000&lBACK"
    LORE:
      - "&7Navigation"
      - ""
      - "&#FC0000Information"
      - "&fClose the team menu"
      - ""
      - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to close"

  INVITE:
    TITLE: "&8ɪɴᴠɪᴛᴇ ᴘʟᴀʏᴇʀ"

    HEAD:
      MATERIAL: PLAYER_HEAD
      TITLE: "&#FC0000&l%player%"
      LORE:
        - "&7Invite"
        - ""
        - "&#FC0000Information"
        - "&fInvite this player"
        - "&fto your team"
        - ""
        - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to invite"

    EMPTY:
      SLOT: 22
      MATERIAL: BARRIER
      TITLE: "&#FC0000&lNOBODY TO INVITE"
      LORE:
        - "&7Invite"
        - ""
        - "&#FC0000Information"
        - "&fNo free player is online"
        - "&fwith duel requests on"

    PREV:
      SLOT: 45
      MATERIAL: ARROW
      TITLE: "&#FC0000&lPREVIOUS PAGE"
      LORE:
        - "&7Navigation"
        - ""
        - "&#FC0000▶ &fPage: &#FC0000%page%/%pages%"

    NEXT:
      SLOT: 53
      MATERIAL: ARROW
      TITLE: "&#FC0000&lNEXT PAGE"
      LORE:
        - "&7Navigation"
        - ""
        - "&#FC0000▶ &fPage: &#FC0000%page%/%pages%"

    BACK:
      SLOT: 49
      MATERIAL: RED_STAINED_GLASS_PANE
      TITLE: "&#FC0000&lBACK"
      LORE:
        - "&7Navigation"
        - ""
        - "&#FC0000Information"
        - "&fBack to your team"
        - ""
        - "&#FC0000▶ &#FC0000&l&nCLICK&r &#FC0000to go back"
```
