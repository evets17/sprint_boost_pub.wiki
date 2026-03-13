# 03 05 Config display

This page introduces Sprint Boost display configuration at a practical level.

Because display config is large, layout definitions are documented on a separate page:

- [[03 05 Config Display Layouts]]

## Why display config matters

Display config controls how the game is shown on screen, including:

- Which layout starts by default
- Background color
- Font used for text/leaderboards
- Whether you can switch layouts at runtime (through menus/hotkeys)

## Where display can be used

Display settings are relevant for:

- `boost_mode = "enhanced"`

In `off` and `basic`, Sprint Boost is not using the enhanced display compositor path.

## Basic display section example

```toml
[display]
default_layout = "fullscreen"
background_color = "#313131"
font_path = "{gv.assets_fonts}/immortal.ttf"
```

## Core display settings

### `default_layout`

Sets the layout name Sprint Boost tries first at startup.

```toml
default_layout = "fullscreen"
```

Helpful mental model:

- Sprint Boost has a built-in `fullscreen` layout behavior that fills the screen with the game.
- If you define your own layout named `fullscreen`, your definition becomes the active `fullscreen` layout.
- You can set `default_layout` to any other layout name you define (for example `old_tv`, `tot_layout`, etc.).

### `background_color`

Sets the display background/panel color behind layout content.

This is especially noticeable when the game does not fill the full screen.

Common example:

- If your game view is 4:3, the left/right side areas use `background_color`.
- Can choose this color to match their overlay/theme style.

```toml
background_color = "#313131"
```

### `font_path`

Sets the font used for display text and leaderboard rendering.

```toml
font_path = "{gv.assets_fonts}/immortal.ttf"
```

If omitted, Sprint Boost tries built-in default font locations.

## Layout switching concept

Display layouts are named presets (for example `fullscreen`, `old_tv`, or game-specific layouts).

You can:

- start with one layout using `default_layout`
- switch layouts at runtime with menu/hotkey actions like `switch_layout`

Runtime switching changes the current session view, but does not rewrite your config file.

## Sprint window behavior

Sprint usage is effectively single-window.

In practice, most Sprint users can leave window-control settings at defaults and focus on layout configuration (`default_layout` and layout definitions).

## About secondary layouts

A secondary layout is often used as a temporary overlay view.

A common pattern is:

- Base layout includes `type = "game"`
- Secondary layout may include only images/text (no game element)
- Hotkeys show/hide or toggle that secondary layout for quick reference aids

This is how many field-guide and overlay patterns are built.

## Overrides (folder-level vs game-level)

Display config follows normal config precedence:

- Folder-level display settings provide shared defaults
- Game-level display settings override for one title

Typical override examples:

- Change `default_layout` for one game
- Use a game-specific `font_path`
- Define game-specific layouts while keeping shared defaults elsewhere

## Next step

For layout structure, elements, and examples, continue to:

- [[03 05 Config Display Layouts]]