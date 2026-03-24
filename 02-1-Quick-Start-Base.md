# Quick Start: Base

This page explains what is defined in the folder-level Quick Start config:

- `{usb_root}\boosted\boost.toml`

## Scope of this file

This `boost.toml` is a **folder-level** config.

That means settings here apply to:

- all games directly inside `boosted`
- all games inside subfolders under `boosted`

More specific configs (for example, game-level files) can still override values when needed.

## What this base config includes

This base file sets shared behavior that all games in boosted folder can use.

At a high level, it provides:

- Multiple display layouts (4:3, 16:9, overlay views, and old TV view)
- Shared hotkeys for pause, reset, quit, and 'quick-glance' overlay display
- A pause menu and display submenu available during gameplay
- Shared global paths for assets, logs, and play stats

### Important input controls

Quick Start includes two shared control behaviors available across games:

- **Pause + menu:** press `5 + lower-left action`  
	- `C1_5 + C1_ACTION_LEFT` or `C2_5 + C2_ACTION_LEFT`
	- This pauses gameplay and brings up the configured pause menu.

- **Controller overlay:** press **lower-left + lower-right action** together  
	- `C1_ACTION_LEFT + C1_ACTION_RIGHT` or `C2_ACTION_LEFT + C2_ACTION_RIGHT`
	- This shows the temporary overlay while held, then hides it when released.

## 1) Base mode

Quick Start Base enables enhanced Sprint Boost features:

```toml
boost_mode = "enhanced"
```

## 2) Global variables

Global variables create reusable paths so the rest of the config stays clean and easy to maintain.

```toml
[global_variables]
assets_path = "{usb_mount}/boosted/.boost_assets"
assets_fonts = "{assets_path}/fonts"
assets_images = "{assets_path}/images"
assets_palettes = "{assets_path}/palettes"
game_play_stats_path = "{usb_mount}/boosted/.play_stats/{game_file}.boostats.jsonl"
game_log_path = "{usb_mount}/boosted/.logs/{game_file}.log"
```

## 3) Logging

Logging is configured but off by default in this base profile.

```toml
[logging]
enabled = false
level = "INFO"
path = "{gv.game_log_path}"
```

## 4) jzintv flags

This base file applies a palette flag globally:

```toml
[jzintv.flags]
"gfx-palette" = "{gv.assets_palettes}/sva2_palette.txt"
```

## 5) Display defaults and layouts

The base display section sets shared defaults, then defines multiple layout choices.

### Display defaults

```toml
[display]
background_color = "#313131"
```

### Fullscreen 4:3 layout

```toml
[[display.layouts.fullscreen.elements]]
type = "game"
x = "center"
y = "center"
width = 960
height = 720
aspect = "force_4x3"
```

### Fullscreen 16:9 layout

```toml
[[display.layouts.fullscreen16x9.elements]]
type = "game"
x = 0
y = 0
height = "100%"
width = "100%"
aspect = "force_16x9"
```

### Overlay + QR + game layout

```toml
[[display.layouts.left_overlays_right_game.elements]]
type = "image"
source = "{game_folder}/{game_file}_big_overlay.png"
fallback = "none"
x = 10
y = { anchor = "top", offset = 30 }
width = "100%"
height = "100%"
scaling = "none"
alpha = 1.0

[[display.layouts.left_overlays_right_game.elements]]
type = "game"
x = { anchor = "right" }
y = "center"
width = "75%"
height = "100%"
aspect = "force_4x3"
alpha = 1.0

[[display.layouts.left_overlays_right_game.elements]]
type = "image"
source = "{game_folder}/{game_file}_qrcode.png"
fallback = "none"
x = "left"
y = "bottom"
width = 180
height = 180
scaling = "fit"
alpha = 1.0
```

### Old TV layout

```toml
[[display.layouts.old_tv.elements]]
type = "game"
x = { anchor = "center", offset = -75 }
y = { anchor = "center", offset = -42 }
width = "48%"
height = "65%"
aspect = "stretch"
alpha = 1.0

[[display.layouts.old_tv.elements]]
type = "image"
source = "{gv.assets_images}/boolay_crt_tv.png"
fallback = "none"
x = "center"
y = "center"
width = "100%"
height = "100%"
scaling = "fit"
alpha = 1.0
```

### Secondary overlay layout

This layout intentionally does **not** include a `game` element.

It is an example of an overlay-only layout that can be shown on top of your normal game layouts.

In this base setup, it is used for temporary overlay display via hotkeys and menu actions.

```toml
[[display.layouts.secondary_layout_default.elements]]
type = "image"
source = "{game_folder}/{game_file}_big_overlay.png"
fallback = "none"
x = 5
y = { anchor = "top", offset = 20 }
width = "100%"
height = "100%"
scaling = "none"
alpha = 1.0
```

## 6) Input mapping

Base input mapping is `default`, and reset is intentionally handled by hotkeys.

`C0_RESET` represents the Sprint Console’s physical reset button.

Setting `C0_RESET = false` means Sprint Boost does not pass that physical reset press straight through as a default reset action.

Instead, Sprint Boost handles reset/quit behavior using the hotkey bindings defined later in this file.

```toml
[input]
mapping = "default"

[input.maps.default]
C0_RESET = false
C1_ACTION_LEFT = { modify_key = "C1_5", modify_map_to = false} # don't send C1_ACTION_LEFT to game if C1_5 is pressed 
C2_ACTION_LEFT = { modify_key = "C2_5", modify_map_to = false} # don't send C2_ACTION_LEFT to game if C2_5 is pressed
```

It also includes an optional `run_and_gun` map that uses a controller remap technique: most Controller 1 keypad inputs are mapped to Controller 2 inputs.

This map is defined globally in this folder-level file for reuse, but it is **not active by default**.

It only takes effect when a specific game-level `boost.toml` explicitly assigns `input.mapping = "run_and_gun"`.

```toml
[input.maps.run_and_gun]
C1_1 = "C2_1"
C1_2 = "C2_2"
C1_3 = "C2_3"
C1_4 = "C2_4"
C1_6 = "C2_6"
C1_7 = "C2_7"
C1_8 = "C2_8"
C1_9 = "C2_9"
C1_0 = "C2_0"
C1_Clear = "C2_Clear"
C1_Enter = "C2_Enter"
C0_RESET = false
```

## 7) Hotkeys

The base file defines hotkeys for quit/reset, pause, and temporary overlay display.

### C1 and C2 5 + top action: long press Quit, short press Reset

This combo uses press duration:

- **Long press** (hold about 2.5 seconds): `QUIT`
- **Short press** (release before 2.5 seconds): `RESET`

### C1/C2 5 + lower-right action: Pause toggle

These bindings pause gameplay on release. This is the shared quick-pause control used across games.

```toml
[[input.hotkeys.binding]]
keys = ["C1_5", "C1_ACTION_TOP" ]
on_press = { command = "emulator_command", value = "QUIT" }
on_short_release = { command = "emulator_command", value = "RESET" }
menu_enabled = true
duration_ms = 2500

[[input.hotkeys.binding]]
keys = ["C2_5", "C2_ACTION_TOP" ]
on_press = { command = "emulator_command", value = "QUIT" }
on_short_release = { command = "emulator_command", value = "RESET" }
menu_enabled = true
duration_ms = 2500

# Set Pause to keypad 5 + Action Left
[[input.hotkeys.binding]]
keys = ["C2_5", "C2_ACTION_LEFT" ]
on_release = { command = "emulator_command", value = "PAUSE" } # Use on_release for pause
menu_enabled = false
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C1_5", "C1_ACTION_LEFT" ]
on_release = { command = "emulator_command", value = "PAUSE" } # Use on_release for pause
menu_enabled = false
duration_ms = 0
```

### Hold both bottom action buttons: show temporary overlay

These bindings display `secondary_layout_default` while held, then hide it when released.

```toml
[[input.hotkeys.binding]]
keys = ["C1_ACTION_LEFT", "C1_ACTION_RIGHT" ]
on_press = { command = "show_layout", layout = "secondary_layout_default" }
on_release = { command = "hide_layout" }
menu_enabled = true
duration_ms = 0

[[input.hotkeys.binding]]
keys = ["C2_ACTION_LEFT", "C2_ACTION_RIGHT" ]
on_press = { command = "show_layout", layout = "secondary_layout_default" }
on_release = { command = "hide_layout" }
menu_enabled = true
duration_ms = 0
```

### Physical Sprint reset button: long press Quit, short press Reset

This gives the console reset button dual behavior using press duration:

- **Long press** (hold about 2.5 seconds): `QUIT`
- **Short press** (release before 2.5 seconds): `RESET`

```toml
[[input.hotkeys.binding]]
keys = ["C0_RESET"]
on_press = { command = "emulator_command", value = "QUIT" }
on_short_release = { command = "emulator_command", value = "RESET" }
menu_enabled = true
duration_ms = 2500
```

## 8) Menu system

The base file enables a pause menu and a display submenu with layout controls.

```toml
[menu]
on_pause = "pause"

[menu.style]
header_color = "#000000"
header_font_size = 50
height = 0
item_color = "#ffffff"
item_font_size = 36
line_gap = 20
padding = 8
panel_alpha = 220
panel_border = true
panel_border_alpha = 220
panel_border_color = "#FFFFFF"
panel_color = "#3c70aa"
selected_item_color = "#FFFF66"
show_panel = true
slot_color = "#A0A0A0"
width = 0
x = "center"
y = { anchor = "top", offset = 16 }
```

Pause menu actions:

```toml
[menu.menus.pause]
allow_directional_nav = true
header = "Pause Menu"
footer = "Press 'clear' to Hide/Show Menu"

[menu.menus.pause.item1]
label = "Resume Game"
action = { command = "emulator_command", value = "PAUSE_OFF" }

[menu.menus.pause.item2]
label = "Reset Game"
action = { command = "emulator_command", value = "RESET" }

[menu.menus.pause.item3]
label = "Quit Game"
action = { command = "emulator_command", value = "QUIT" }

[menu.menus.pause.item4]
label = "Display"
action = { command = "show_menu", menu = "display" }
```

Display menu actions:

```toml
[menu.menus.display]
allow_directional_nav = true
header = "Display"
footer = "Press 'clear' to go back"

[menu.menus.display.item1]
label = "Toggle Secondary Overlay"
action = { command = "toggle_layout", layout = "secondary_layout_default" }

[menu.menus.display.item3]
label = "Switch to 16:9 View"
action = { command = "switch_layout", layout = "fullscreen16x9" }

[menu.menus.display.item4]
label = "Switch to 4:3 View"
action = { command = "switch_layout", layout = "fullscreen" }

[menu.menus.display.item5]
label = "Switch to 4:3 with Overlay View"
action = { command = "switch_layout", layout = "left_overlays_right_game" }

[menu.menus.display.item6]
label = "Switch to Old TV View"
action = { command = "switch_layout", layout = "old_tv" }
```

## Next step

Continue with game-specific Quick Start pages to see what each example adds on top of this base:

- [[02 2 Quick Start Pitfall]]
- [[02 3 Quick Start Utopia]]
- [[02 4 Quick Start Advanced Dungeons and Dragons]]
- [[02 5 Quick Start BurgerTime]]
- [[02 6 Quick Start Bump N Jump]]
- [[02 7 Quick Start AD&D - Treasure of Tarmin]]
