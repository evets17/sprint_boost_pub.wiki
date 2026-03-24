# Quick Start: Advanced Dungeons and Dragons

This page explains the game-level override used for Advanced Dungeons and Dragons.

## Config file used

- `{usb_root}\boosted\Advanced Dungeons and Dragons_boost.toml`

## What this example demonstrates

This example highlights three important patterns:

- A custom game-specific layout (`adnd_portal`)
- Using `game_info` to show useful in-game values outside the game view (arrow count)
- Expanding the existing Display menu at game level

## Advanced Dungeons and Dragons game-level config

```toml
# ------------Inputs: Map-------------
input.mapping = "run_and_gun"

# ------------- game info -------------
[game_info.values.arrow_count]
address = "0x01C9"
decode = "u16"

[game_info.values.lives]
address = "0x01D2"
decode = "u16"

# ------------- Display -------------
[display]
default_layout = "adnd_portal"

[display.layouts.adnd_portal]

[[display.layouts.adnd_portal.elements]]
type = "game"
x = 185
y = 110
width = 854
height = 480
aspect = "force_16x9"
alpha = 1.0

[[display.layouts.adnd_portal.elements]]
type = "image"
source = "{gv.assets_images}/adnd/adnd_border.png"
fallback = "none"
x = 0
y = 0
width = 320
height = 200
scaling = "none"
blend = "normal"
alpha = 1.0

[[display.layouts.adnd_portal.elements]]
type = "image"
source = "{gv.assets_images}/adnd/adnd_arrow_{gi:arrow_count}.png"
fallback = "{gv.assets_images}/adnd/adnd_arrow_12plus.png"
x = 390
y = 40
width = 320
height = 64
scaling = "none"
blend = "normal"
alpha = 1.0


# -------------Menu-------------
[menu.menus.display.item9]
label = "Switch to Portal View"
action = { command = "switch_layout", layout = "adnd_portal" }
```

## Custom layout behavior

This game sets its own default layout:

- `default_layout = "adnd_portal"`

The layout combines:

- a positioned game viewport
- a themed border image
- a dynamic arrow-aid image driven by `game_info`

## Using game_info for arrow count

Arrow count in this game is notoriously hard to track during play.

This config reads arrow count from memory and uses it in an image filename:

- `adnd_arrow_{gi:arrow_count}.png`

That allows Sprint Boost to show a matching arrow visual outside the game viewport.

If an exact image file for the current count is not available, fallback is used:

- `adnd_arrow_12plus.png`

## Per-game menu expansion

This config adds a game-specific Display menu item:

- `item9 = Switch to Portal View`

It extends the existing shared menu from base config instead of replacing the whole menu.

> [!TIP]
> When adding game-level menu items, start at `item9` and work downward (`item9`, `item8`, etc.).
> This helps avoid collisions if core/base menu definitions add more lower-numbered items later.

## Why this is useful

This pattern is useful when a game needs a unique HUD-style aid and layout while still inheriting the shared Quick Start foundation.

## Next step

Continue to another game example:

- [[02 5 Quick Start BurgerTime]]
- [[02 6 Quick Start Bump N Jump]]
- [[02 7 Quick Start AD&D - Treasure of Tarmin]]