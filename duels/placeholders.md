# Placeholders

Every placeholder starts with `%duels_...%`. Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) on the server. Use them in scoreboards, tab lists, holograms, chat formats or any other plugin that supports PlaceholderAPI.

Players who are not known yet (or are offline) show the start values: the start rating, `0` for every counter.

## Rank (1v1)

| Placeholder | Returns | Example |
| --- | --- | --- |
| `%duels_rank%` | Rank name with its colour | `Gold 2` |
| `%duels_rank_plain%` | Rank name without colour | `Gold 2` |
| `%duels_rank_color%` | Colour code of the rank, to colour your own text | `&#FCE300` |
| `%duels_elo%` | Rating | `1432` |
| `%duels_peak_elo%` | Highest rating ever reached | `1510` |
| `%duels_ranked_games%` | Ranked games played | `37` |

## Rank (team duels)

Team duels have their own ladder.

| Placeholder | Returns | Example |
| --- | --- | --- |
| `%duels_team_rank%` | Team rank with its colour | `Iron 3` |
| `%duels_team_rank_plain%` | Team rank without colour | `Iron 3` |
| `%duels_team_rank_color%` | Colour code of the team rank | `&f` |
| `%duels_team_elo%` | Team rating | `1210` |
| `%duels_team_peak_elo%` | Highest team rating ever reached | `1250` |
| `%duels_team_games%` | Ranked team games played | `12` |

## Statistics

| Placeholder | Returns | Example |
| --- | --- | --- |
| `%duels_wins%` | Duels won | `54` |
| `%duels_losses%` | Duels lost | `31` |
| `%duels_draws%` | Duels drawn | `2` |
| `%duels_kills%` | Kills in duels | `60` |
| `%duels_deaths%` | Deaths in duels | `33` |
| `%duels_streak%` | Current win streak | `4` |
| `%duels_best_streak%` | Best win streak | `9` |
| `%duels_winrate%` | Share of wins in percent, without the `%` sign | `62` |

## Leaderboard

```
%duels_top_<list>_<place>_<field>%
```

| Part | Values |
| --- | --- |
| `<list>` | `elo` (1v1 rating), `team` (team rating), `wins`, `kills`, `streak` (best streak) |
| `<place>` | `1` to `10` |
| `<field>` | `name`, `value`, `rank` |

| Field | Returns |
| --- | --- |
| `name` | Player name, or `-` when the place is empty |
| `value` | The number the list is sorted by, or `0` when the place is empty |
| `rank` | The rank of that player with its colour, or `-` when the place is empty. Only meaningful for the `elo` and `team` lists. |

Examples:

| Placeholder | Returns |
| --- | --- |
| `%duels_top_elo_1_name%` | Name of the player with the highest 1v1 rating |
| `%duels_top_elo_1_value%` | Their rating |
| `%duels_top_elo_1_rank%` | Their rank, coloured |
| `%duels_top_wins_3_name%` | The player in third place by wins |
| `%duels_top_team_2_value%` | Team rating of second place |
| `%duels_top_streak_1_value%` | The best win streak on the server |

The rank lists (`elo`, `team`) only include players who have finished at least the number of ranked games set by `placement-games` in [ranks.yml](configuration/ranks.md). The lists refresh in the background about once a minute, and only after a result was saved.

### Hologram example

```
Top duelists
1. %duels_top_elo_1_name%  %duels_top_elo_1_rank%  (%duels_top_elo_1_value%)
2. %duels_top_elo_2_name%  %duels_top_elo_2_rank%  (%duels_top_elo_2_value%)
3. %duels_top_elo_3_name%  %duels_top_elo_3_rank%  (%duels_top_elo_3_value%)
```
