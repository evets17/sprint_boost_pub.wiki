# Quick Start: Bump N Jump

This page explains the game-level setup used for Bump N Jump.

## Config file used

- `{usb_root}\boosted\Bump N Jump_boost.toml`

## What this example demonstrates

This example combines several Sprint Boost systems in one game:

- 2-player `game_info` tracking (active player, lives, score, smashed cars)
- `play_stats` persistence across game sessions
- On-screen leaderboards shown in a custom game layout
- Player-specific visual switching based on whose turn is active

## Bump N Jump game-level config

```toml
#-------------MENU-------------
[menu.menus.display.item9]
label = "Switch to Leaderboard View"
action = { command = "switch_layout", layout = "bnj_layout" }

# -------------GAME INFO-------------
[game_info.values.active_player]
address = "0x01A0"
decode = "u16"
transform = { op = "offset", value = 1 }

[game_info.values.active_lives]
address = "0x019C"
decode = "u16"

[game_info.values.active_smashed_cars]
address = "0x019D"
decode = "u16"

[game_info.values.active_score_low]
address = "0x0314"
decode = "u16"

[game_info.values.active_score_thousands]
address = "0x0315"
decode = "u16"
transform = { op = "mul", value = 1000 }

[game_info.derived.active_score]
op = "sum"
terms = ["active_score_low", "active_score_thousands"]

[game_info.values.p1_score_low]
address = "0x01A9"
decode = "lo_bytes_le"

[game_info.values.p1_score_thousands]
address = "0x01AB"
decode = "u16"
transform = { op = "mul", value = 1000 }

[game_info.derived.p1_score]
op = "sum"
terms = ["p1_score_low", "p1_score_thousands"]

[game_info.values.p2_score_low]
address = "0x01B3"
decode = "lo_bytes_le"

[game_info.values.p2_score_thousands]
address = "0x01B5"
decode = "u16"
transform = { op = "mul", value = 1000 }

[game_info.derived.p2_score]
op = "sum"
terms = ["p2_score_low", "p2_score_thousands"]

# -------------PLAY STATS-------------
[play_stats]
enabled = true
stats_file = "{gv.game_play_stats_path}"
auto_save_quit = true
auto_save_reset = true

[play_stats.players.p1]
label = "P1"

[[play_stats.players.p1.save_conditions]]
game_info = "p1_score"
op = "gt"
value = 0

[play_stats.players.p1.tracked.score]
game_info = "active_score"
mode = "amount_increased"
[[play_stats.players.p1.tracked.score.update_conditions]]
game_info = "active_player"
op = "eq"
value = 1

[play_stats.players.p1.tracked.smashed_cars]
game_info = "active_smashed_cars"
mode = "amount_increased"
[[play_stats.players.p1.tracked.smashed_cars.update_conditions]]
game_info = "active_player"
op = "eq"
value = 1

[play_stats.players.p2]
label = "P2"

[[play_stats.players.p2.save_conditions]]
game_info = "p2_score"
op = "gt"
value = 0

[play_stats.players.p2.tracked.score]
game_info = "active_score"
mode = "amount_increased"
[[play_stats.players.p2.tracked.score.update_conditions]]
game_info = "active_player"
op = "eq"
value = 2

[play_stats.players.p2.tracked.smashed_cars]
game_info = "active_smashed_cars"
mode = "amount_increased"
[[play_stats.players.p2.tracked.smashed_cars.update_conditions]]
game_info = "active_player"
op = "eq"
value = 2

# -------------DISPLAY-------------
[display]
default_layout = "bnj_layout"

[display.layouts.bnj_layout]

[[display.layouts.bnj_layout.elements]]
type = "leaderboard"
play_stat = "score"
order = "desc"
header = "High Scores"
include_players = ["p1", "p2"]

[[display.layouts.bnj_layout.elements]]
type = "leaderboard"
play_stat = "smashed_cars"
order = "desc"
header = "Smashed"
include_players = ["p1", "p2"]

[[display.layouts.bnj_layout.elements]]
type = "image"
source = "{gv.assets_images}/bnj_side_p{gi.active_player}.png"
fallback = "none"
```

## 2-player game_info and on-screen stats

The layout reads active-player values and shows them directly on screen:

- active lives
- active smashed cars
- active score

It also tracks each player’s own score values (`p1_score`, `p2_score`) so Sprint Boost can separate player history and leaderboard entries cleanly.

## Play stats persisted across sessions

This config enables `play_stats` with autosave on quit and reset, writing to:

- `stats_file = "{gv.game_play_stats_path}"`

Because stats are saved and reloaded, score and smashed-car history persists between play sessions instead of resetting every launch.

## Understanding the play_stats entries

Use this section as a quick reference for what each `play_stats` config part does:

- `enabled = true` turns play-stats tracking on for this game.
- `stats_file` sets where the game’s persistent stats are stored.
- `auto_save_quit = true` saves stats automatically when you quit.
- `auto_save_reset = true` saves stats automatically when you reset.
- `[play_stats.players.p1]` / `[play_stats.players.p2]` define each tracked player profile and display label.
- `save_conditions` decides if that player’s session should be saved at all (here: only if their score is greater than 0).
- `tracked.<name>` defines each metric to track (here: `score` and `smashed_cars`).
- `game_info = ...` inside a tracked item tells Sprint Boost which live value to watch.
- `mode = "amount_increased"` means only positive gains are added to the stored total.
- `update_conditions` filters when a tracked value applies, so stats are only credited to the active player (`active_player == 1` for P1, `== 2` for P2).

In short, this setup watches shared in-game counters, then routes updates to the correct player and persists those totals across sessions.

## Leaderboards on the custom game screen

The default layout is `bnj_layout`, which includes two live leaderboard elements:

- High Scores leaderboard
- Smashed Cars leaderboard

Both include `p1` and `p2`, so the custom game screen acts as both gameplay view and persistent stat board.

## Active-player image switching

This layout uses a dynamic image source:

- `bnj_side_p{gi.active_player}.png`

As `active_player` changes in memory, Sprint Boost switches the side image automatically so each player gets their own visual when it is their turn.

## Why this is useful

This pattern is a strong example of combining live memory reads, persistent tracking, and layout-driven UI in a single game profile.

## Next step

Continue to the final Quick Start game page:

- [[Quick Start: AD&D - Treasure of Tarmin]]