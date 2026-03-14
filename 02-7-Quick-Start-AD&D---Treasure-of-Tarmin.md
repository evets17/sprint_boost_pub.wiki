# Quick Start: AD&D - Treasure of Tarmin

This page explains the game-level setup used for AD&D - Treasure of Tarmin.

## Config file used

- `{usb_root}\boosted\AD&D - Treasure of Tarmin_boost.toml`

## What this example demonstrates

This example combines several advanced Sprint Boost patterns:

- Live `game_info` values shown directly on screen
- `play_stats` used both for persistence and in-game display values
- Multiple `play_stats` tracking modes in one profile
- A controller-2 “field guide” input model that does not interfere with gameplay controls
- Manual play-stats save from menu (instead of autosave)
- A game-specific custom palette

## 1) Custom palette for this game

```toml
[jzintv.flags]
gfx-palette = "{gv.assets_palettes}/tot_palette.txt"
```

This game overrides palette behavior with a specific `tot_palette.txt` file, so visuals match the intended themed art and overlays.

## 2) Menu additions (field guide switch + manual stat save)

```toml
[menu.menus.display.item9]
label = "Switch to Field Guide View"
action = { command = "switch_layout", layout = "tot_layout" }

[menu.menus.pause.item9]
label = "Save Stats"
action = { command = "save_play_stats" }
```

What this does:

- Adds a Display-menu shortcut to jump into the custom field-guide layout.
- Adds a Pause-menu action for explicit user-driven stat persistence.

Because this profile disables autosave (shown below), `Save Stats` is the intentional persistence trigger.

## 3) game_info values used by field guide display

```toml
[game_info.values.food_count]
address = "0x017D"
decode = "u16"

[game_info.values.arrow_count]
address = "0x017C"
decode = "u16"

[game_info.values.treasure]
address = "0x0354"
decode = "u16"
transform = { op = "mul", value = 10 }

[game_info.values.war_strength]
address = "0x0167"
decode = "u16"

[game_info.values.spiritual_strength]
address = "0x0168"
decode = "u16"

[game_info.values.war_armor]
address = "0x0172"
decode = "u16"

[game_info.values.spiritual_armor]
address = "0x0173"
decode = "u16"

[game_info.values.monster_war_strength]
address = "0x0165"
decode = "u16"

[game_info.values.monster_spiritual_strength]
address = "0x0166"
decode = "u16"
```

How this is used:

- Core inventory/progress values (`food_count`, `arrow_count`, `treasure`) feed the HUD-style overlay.
- Player and monster strengths/armor feed field-guide reference layouts.
- `treasure` uses a transform (`mul * 10`) so displayed value matches expected in-game scale.

## 4) play_stats with multiple modes (manual persistence flow)

```toml
[play_stats]
enabled = true
stats_file = "{gv.game_play_stats_path}"
auto_save_quit = false
auto_save_reset = false

[play_stats.players.p1]
label = "Player"

[[play_stats.players.p1.save_conditions]]
game_info = "treasure"
op = "gt"
value = 0

[play_stats.players.p1.tracked.treasure]
game_info = "treasure"
mode = "final"

[play_stats.players.p1.tracked.food_bags_collected]
game_info = "food_count"
mode = "count_increase"
transform = { op = "offset", value = -1 }

[play_stats.players.p1.tracked.rests_taken]
game_info = "food_count"
mode = "count_decrease"

[play_stats.players.p1.tracked.food_consumed]
game_info = "food_count"
mode = "amount_decrease"

[play_stats.players.p1.tracked.quivers_collected]
game_info = "arrow_count"
mode = "count_increase"
transform = { op = "offset", value = -1 }

[play_stats.players.p1.tracked.arrows_used]
game_info = "arrow_count"
mode = "amount_decrease"
```

Mode behavior highlighted in this example:

- `final`: keeps the latest value at save time (used for final treasure value).
- `count_increase`: increments a counter each time value increases.
- `count_decrease`: increments a counter each time value decreases.
- `amount_decrease`: accumulates the total amount lost/consumed.

Why offsets are used on two metrics:

- `food_count` and `arrow_count` start at 1 in this game.
- `transform = { op = "offset", value = -1 }` converts that into “collected count from baseline.”

Persistence model in this profile:

- Tracking is live during play.
- Autosave is off by design.
- Player chooses when to persist by selecting `Save Stats` from the pause menu.

## 5) Field guide input model (controller 2 only)

```toml
[input.maps.default]
C2_1 = false
C2_2 = false
C2_3 = false
C2_4 = false
C2_5 = false
C2_6 = false
C2_7 = false
C2_8 = false
C2_9 = false
C2_0 = false
C2_CLEAR = false

[[input.hotkeys.binding]]
keys = ["C2_1"]
on_press = { command = "toggle_layout", layout = "tot_general" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_2"]
on_press = { command = "toggle_layout", layout = "tot_war_weapons" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_3"]
on_press = { command = "toggle_layout", layout = "tot_armor" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_4"]
on_press = { command = "toggle_layout", layout = "tot_spiritual" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_5"]
on_press = { command = "toggle_layout", layout = "tot_containers" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_6"]
on_press = { command = "toggle_layout", layout = "tot_books" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_7"]
on_press = { command = "toggle_layout", layout = "tot_rings_potions" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_8"]
on_press = { command = "toggle_layout", layout = "tot_bad_monsters" }
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_9"]
on_press = { command = "toggle_layout", layout = "tot_nasty_horrible_monsters" }
duration_ms = 0
```

This is the “field guide” control pattern:

- Controller 1 plays the game normally.
- Controller 2 keypad is reserved for Sprint Boost layout toggles.
- Setting `C2_* = false` prevents those keypad events from reaching the emulator.
- Hotkeys on those same keys are then free to control field-guide pages.

Result: game input stays clean while a second controller drives reference aids.

## 6) Display snippets using game_info and play_stats

```toml
[display]
default_layout = "tot_layout"
font_path = "{gv.assets_fonts}/immortal.ttf"

[[display.layouts."tot_layout".elements]]
type = "text"
text = "{gi.food_count}"

[[display.layouts."tot_layout".elements]]
type = "text"
text = "{gi.arrow_count}"

[[display.layouts."tot_layout".elements]]
type = "text"
text = "{gi.treasure}"

[[display.layouts."tot_journal".elements]]
type = "text"
text = "{ps.food_bags_collected}"

[[display.layouts."tot_journal".elements]]
type = "text"
text = "{ps.quivers_collected}"

[[display.layouts."tot_journal".elements]]
type = "text"
text = "{ps.rests_taken}"

[[display.layouts."tot_journal".elements]]
type = "text"
text = "{ps.food_consumed}"

[[display.layouts."tot_journal".elements]]
type = "text"
text = "{ps.arrows_used}"
```

Two data sources are visible in the field guide:

- `{gi.*}` shows live game memory values right now.
- `{ps.*}` shows tracked play-stat totals, including multi-mode derived counters.

This is the key pattern for “game time information on display”: live state + tracked history shown side-by-side.

## Why this is useful

This profile is a full example of using Sprint Boost as an in-game companion system: themed visuals, live memory-driven HUD, tracked session metrics, and dedicated field-guide controls that do not disrupt core gameplay input.

## Next step

Quick Start game pages are now complete. Continue with broader docs from:

- [[03 00 Configuration Overview]]