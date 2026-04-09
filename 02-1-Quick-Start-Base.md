# Quick Start: Base

This page explains the shared folder-level config in:

- `{usb_root}\boosted\boost.toml`

This is the base setup that other game-specific configs build on top of.

## Scope of this file

This `boost.toml` is a folder-level config.

That means it applies to:

- all games directly inside `boosted`
- all games inside subfolders under `boosted`

More specific configs can still override it later.

For example:

- a game-specific `Thunder Castle_boost.toml` can change the default layout for that one game
- a subfolder `boost.toml` can change behavior for everything inside that subfolder

## What this base config gives you

At a high level, this base file provides:

- shared asset, log, and play-stats paths
- a default enhanced-mode setup
- several ready-to-use display layouts
- a built-in screensaver that can pause the game after inactivity
- a built-in manual viewer layout for per-game manual pages
- shared pause, reset, quit, and quick-glance hotkeys
- a pause menu with separate Standard Layouts and Old TV Layouts menus

## 1) Enhanced mode

Quick Start Base turns on Enhanced mode:

```toml
boost_mode = "enhanced"
```

This is what enables custom layouts, images, menus, text, leaderboards, and other display features.

## 2) Global variables

Global variables keep paths simple and reusable.

```toml
[global_variables]
assets_path = "{usb_mount}/boosted/.boost_assets"
assets_fonts = "{assets_path}/fonts"
assets_images = "{assets_path}/images"
assets_palettes = "{assets_path}/palettes"
game_play_stats_path = "{usb_mount}/boosted/.play_stats/{game_file}.boostats.jsonl"
game_log_path = "{usb_mount}/boosted/.logs/{game_file}.log"
```

Why this matters:

- if you move your asset folder, you update it once here
- the rest of the config can keep using short reusable references like `{gv.assets_images}`

## 3) Logging

Logging is set up here, but it starts disabled.

```toml
[logging]
enabled = false
level = "DEBUG"
path = "{gv.game_log_path}"
```

Plain meaning:

- no log file is written unless you turn logging on
- when you do turn it on, each game writes to its own log file

## 4) Shared jzIntv flag

This base config applies one shared palette file to all games in this folder tree:

```toml
[jzintv.flags]
"gfx-palette" = "{gv.assets_palettes}/sva2_palette.txt"
```

## 5) Display defaults

The base display section sets shared defaults used by all layouts.

```toml
[display]
background_color = "#313131"
default_layout = "border_4x3"
```

Important change from older examples:

- the default layout is now `border_4x3`
- so games start in a 4:3 view with a matching border by default, not plain fullscreen

## 6) Screensaver

The base file now includes a screensaver configuration:

```toml
[display.screensaver]
enabled = true
inactive_seconds = 30
layout = "screensaver_layout"
pause_emulation = false
drift_pixels_per_second = 24
background_color = "#000000"
```

Plain meaning:

- if the cabinet sits idle for 30 seconds, Sprint Boost switches to a screensaver layout
- the screensaver uses a black background so the normal layout does not stay visible behind it
- the screensaver image drifts slowly instead of staying fixed in one spot
- this base setup does not pause the emulator when the screensaver starts

Why this is useful:

- it gives the system a cleaner idle state
- it helps avoid leaving a busy gameplay screen sitting up when nobody is playing
- it gives you a built-in attract-style mode without needing a separate per-game setup

## 7) Standard layouts

The base file includes a few general-purpose layouts that are useful across many games.

### Fullscreen 4:3

```toml
[[display.layouts.fullscreen.elements]]
type = "game"
x = "center"
y = "center"
width = 960
height = 720
aspect = "force_4x3"
```

Use this when you want a clean, simple 4:3 game view.

### Fullscreen 16:9

```toml
[[display.layouts.fullscreen16x9.elements]]
type = "game"
x = 0
y = 0
height = "100%"
width = "100%"
aspect = "force_16x9"
```

Use this when you want the game stretched to fill a widescreen layout.

### 4:3 with border

This is the current default layout.

```toml
[[display.layouts.border_4x3.elements]]
type = "game"
x = "center"
y = "center"
width = 960
height = 720
aspect = "force_4x3"

[display.layouts.border_4x3.elements.border]
enabled = true
mode = "fit"
base_size = 42
color = "game"
center_on = "game_frame"
left_adjust = 14
right_adjust = 14
top_adjust = 0
bottom_adjust = 0
```

What the border does:

- it adds extra space around the game picture
- the border color follows the game’s current border color
- this can make a plain game view feel less cramped and more intentional
- the border size is now explicit in pixels instead of percent-based, which helps make the result more stable and predictable

In practice, this is a good general default for games that do not have custom artwork yet.

### Native 3x

```toml
[display.layouts.native_3x]
enable_game_border_background_color = true

[[display.layouts.native_3x.elements]]
type = "game"
x = "center"
y = "center"
width = 1100
height = 680
aspect = "integer_scale"
alpha = 1.0
```

This layout keeps the game scaled in whole-number steps.

Why you might use it:

- it gives a sharper, more pixel-clean look
- it avoids the slightly softer look that can happen with free scaling

## 8) Overlay layouts

### Left overlay + QR + game

This layout puts the game on the right and uses the left side for artwork.

```toml
[display.layouts.left_overlays_right_game]
enable_game_border_background_color = true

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
source = "{game_folder}/{game_file}_big_overlay.png"
fallback = "none"
x = 10
y = { anchor = "top", offset = 30 }
width = "100%"
height = "100%"
scaling = "none"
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

This is useful when a game has:

- control art
- reference art
- a QR code
- extra game-specific help you want visible while playing

### Secondary quick-glance overlay

This layout is overlay-only. It has no `game` element.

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

This is meant for a temporary “hold to peek” overlay.

## 9) Manual viewer

The base file now includes a ready-to-use manual viewer layout:

```toml
[display.layouts.layout_manual]
background_color = "#101820"
pause_on_enter = { enabled = true, resume_on_exit = false, hide_pause_menu = true }
default_focus_element = "manual_pages"

[[display.layouts.layout_manual.elements]]
type = "image_viewer"
id = "manual_pages"
x = { anchor = "center", offset = 0 }
y = { anchor = "center", offset = 0 }
width = 1000
height = 720
source_folder = "{gv.manual_path}"
source_order = "natural"
source_filters = [
	{ op = "exclude", pattern = "_*" }
]
background_color = "#000000"
wrap_navigation = true
```

Plain meaning:

- Sprint Boost looks in your shared manual folder for images to show
- files starting with `_` are skipped, which is useful for helper images or pages you do not want in the normal browsing flow
- the manual opens in its own focused layout with a dark background
- page order follows natural filename order, which is usually what you want for numbered manual pages

Why this is useful:

- you can ship one manual folder structure and reuse it across games
- players can open reference material without leaving the game environment
- you do not need a custom per-game viewer layout just to get basic manual support

The base file also adds left and right guide art around the manual viewer so it feels more like a finished screen than a raw image browser.

## 10) Old TV layouts

The base config also includes several Old TV layouts.

We do not list every one here because they all follow the same general pattern and would make this page repetitive. In actual use, you reach them through the dedicated **Old TV Layouts** menu.

What they have in common:

- a `game` element positioned inside the TV screen area
- a `border` on the game element so the gameplay sits better inside the frame
- a large TV artwork image on top
- `enable_game_border_background_color = true` so the unused background matches the game better

Here is one representative example:

```toml
[display.layouts."old_tv6"]
enable_game_border_background_color = true

[[display.layouts."old_tv6".elements]]
type = "game"
x = { anchor = "center", offset = 0 }
y = { anchor = "center", offset = -1 }
width = "48%"
height = "75%"
aspect = "force_4x3"
alpha = 1.0

[display.layouts.old_tv6.elements.border]
enabled = true
mode = "fit"
base_size = "4%"
color = "game"
center_on = "game_frame"
left_adjust = 0
right_adjust = 0
top_adjust = 0
bottom_adjust = 0

[[display.layouts."old_tv6".elements]]
type = "image"
source = "{gv.assets_images}/old_tvs/old_tv6.png"
fallback = "none"
x = 0
y = 0
width = "100%"
height = "100%"
scaling = "none"
blend = "normal"
alpha = 1.0
transparent_region_optimization = { mode = "transparent_hole_split", alpha_threshold = 200 }
```

The important new idea here is `transparent_region_optimization`.

Plain meaning:

- the TV image has a large transparent middle where the gameplay shows through
- Sprint Boost can optimize that kind of image so it is cheaper to draw
- you usually do not need this for normal artwork, but it is very useful for bezel or TV-frame images with a large hole in the middle

## 11) Input mapping

The default input map starts here:

```toml
[input]
mapping = "default"

[input.maps.default]
C0_RESET = false
C1_ACTION_LEFT = { modify_key = "C1_5", modify_map_to = false}
C2_ACTION_LEFT = { modify_key = "C2_5", modify_map_to = false}
```

Plain meaning:

- the Sprint reset button is not passed straight through by default
- reset and quit are handled by the hotkeys later in this file
- the left action button is blocked from reaching the game when used as part of the pause combo

The base file also includes a reusable `run_and_gun` map.

That map is not active by default. It only becomes active if a game-level config explicitly selects it.

## 12) Shared hotkeys

### Pause and menu

Shared pause control:

- `C1_5 + C1_ACTION_LEFT`
- `C2_5 + C2_ACTION_LEFT`

This pauses the game and opens the pause menu.

### Reset and quit

Shared reset / quit control:

- `C1_5 + C1_ACTION_TOP`
- `C2_5 + C2_ACTION_TOP`
- `C0_RESET`

Behavior:

- short release = `RESET`
- long press = `QUIT`

### Quick glance overlay

Shared quick-glance control:

- `C1_ACTION_LEFT + C1_ACTION_RIGHT`
- `C2_ACTION_LEFT + C2_ACTION_RIGHT`

This shows `secondary_layout_default` while held, then hides it on release.

### Manual viewer controls

The base file also includes shared manual-viewer controls for both controllers.

Plain meaning:

- left and right action buttons move between pages
- the number pad directions pan around zoomed manual pages
- `1` and `3` zoom in and out
- `0` resets the view
- `Enter` closes the manual viewer

The pause menu also includes an **Open/Close Manual** item, so users do not have to memorize the layout name.

## 13) Menus

The base config enables a pause menu and two layout submenus.

### Pause menu

The pause menu gives you:

- resume
- reset
- quit
- Standard Layouts menu
- Old TV Layouts menu
- Open/Close Manual
- Screensaver

### Standard Layouts menu

This menu gives quick access to the main shared layouts:

- Fullscreen 16:9
- Fullscreen 4:3
- Fullscreen 4:3 with Border
- 4:3 with Overlay
- Native 3x - 960x600

### Old TV Layouts menu

This is a dedicated menu just for the TV-style layouts.

That keeps the pause menu simpler while still making all the themed TV layouts easy to reach.

## Next step

Continue with game-specific Quick Start pages to see what each example adds on top of this base:

- [[02 2 Quick Start Pitfall]]
- [[02 3 Quick Start Utopia]]
- [[02 4 Quick Start Advanced Dungeons and Dragons]]
- [[02 5 Quick Start BurgerTime]]
- [[02 6 Quick Start Bump N Jump]]
- [[02 7 Quick Start AD&D - Treasure of Tarmin]]
