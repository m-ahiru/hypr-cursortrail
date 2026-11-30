# hypr-cursortrail

An osu!-style cursor for [Hyprland](https://hyprland.org): a smooth, glowing trail behind the
pointer and a circle cursor that replaces the arrow. Everything is drawn by the compositor with
its own shaders, so it works in every app and follows your colors (e.g. from
[matugen](https://github.com/InioX/matugen)).

![preview](assets/preview.png)

## Features

- **Glowing trail**: a spline through your mouse movement with a solid core and a soft bloom.
  It's drawn every frame at your monitor's refresh rate and stays glued to the cursor.
  - Optional head → tail color gradient, and the trail gets wider the faster you move.
  - Additive (light-like) or normal blending, or `auto`: a glow on dark backgrounds that turns
    into a deep shade of the same color wherever the screen under it is bright (white pages).
  - No spikes on sharp flicks or 180° turns, and round ends.
- **Circle cursor**: a filled circle with a ring, a soft glow and a drop shadow so it stays
  visible on any background. It grows over links/buttons and while a mouse button is held.
  16 shapes to pick from (see [Cursor styles](#cursor-styles)).
- **Styled text cursor**: over text you get an I-beam in the same look, and the trail pauses
  there. Quickly passing over text doesn't count, so the trail doesn't flicker on and off.
- **Sakura petals** (optional, off by default): petals drift down over your wallpaper, behind
  every window and bar. Some land on the top edge of a window, stay there for a while (moving
  along when you drag the window) and slide off again. A quick flick of the mouse blows them
  around, and they follow your matugen colors. They pause while something is fullscreen.
  Instead of sakura petals you can also have star-shaped lotus flowers (`petals_style`).
- **Game-friendly**: when a game hides or locks the pointer, nothing is drawn and no extra
  frames are scheduled.
- **Configurable**: both the Lua config (Hyprland 0.55+) and the classic `hyprland.conf` work,
  and changes apply live.

## Requirements

- **Hyprland 0.55, 0.56 or 0.57**. Plugins are compiled against one Hyprland version. If you
  update Hyprland, rebuild the plugin (hyprpm and Nix do that for you).
- A C++23 compiler (GCC 14+ or Clang 18+), CMake ≥ 3.27, pkg-config.
- For the circle and text cursor: **software cursors**, `cursor:no_hardware_cursors = 1`.
  With hardware cursors you keep your normal cursor, but the trail still works.

## Installation

### hyprpm (any distro)

```sh
hyprpm update
hyprpm add https://github.com/m-ahiru/hypr-cursortrail
hyprpm enable cursortrail
hyprpm reload
```

Then add `exec-once = hyprpm reload -n` (hyprlang) or the Lua equivalent to your autostart.

### Nix / NixOS

Add the flake and use its **overlay**. It builds the plugin with your own nixpkgs'
`mkHyprlandPlugin`, so it always matches the Hyprland you actually run:

```nix
# flake.nix
inputs.cursortrail.url = "github:m-ahiru/hypr-cursortrail";

# NixOS / Home Manager module
nixpkgs.overlays = [ inputs.cursortrail.overlays.default ];
# → pkgs.hyprlandPlugins.cursortrail
```

Home Manager with the classic config:

```nix
wayland.windowManager.hyprland.plugins = [ pkgs.hyprlandPlugins.cursortrail ];
```

If your Hyprland comes from a **pinned nixpkgs** that differs from your system nixpkgs, build
the plugin from that pin, otherwise the versions won't match:

```nix
let
  hyprPkgs = inputs.nixpkgs-hyprland.legacyPackages.${system};
  cursortrail = hyprPkgs.callPackage "${inputs.cursortrail}/nix" {
    inherit (hyprPkgs.hyprlandPlugins) mkHyprlandPlugin;
  };
in "${cursortrail}/lib/libcursortrail.so"
```

`packages.<system>.default` is built against nixpkgs-unstable's Hyprland and is mostly
useful for CI and testing.

### Manual

You need Hyprland's headers installed (`hyprland.pc` must be found by pkg-config):

```sh
git clone https://github.com/m-ahiru/hypr-cursortrail
cd hypr-cursortrail
make
mkdir -p ~/.local/share/hypr-cursortrail
cp build/libcursortrail.so ~/.local/share/hypr-cursortrail/
```

## Loading and configuration

**Lua config** (`hyprland.lua`, see [`examples/cursortrail.lua`](examples/cursortrail.lua)):

```lua
hl.plugin.load(os.getenv("HOME") .. "/.local/share/hypr-cursortrail/libcursortrail.so")

-- options only exist once the plugin is loaded; skip them on the very first parse
if hl.get_config("plugin.cursortrail.enabled") ~= nil then
    hl.config({ cursor = { no_hardware_cursors = 1 } })
    hl.config({ plugin = { cursortrail = {
        color        = "rgb(ff5800)",
        cursor_color = "rgb(ffe600)",
    } } })
end
```

**Classic config** (`hyprland.conf`, see [`examples/hyprland.conf`](examples/hyprland.conf)):

```ini
plugin = ~/.local/share/hypr-cursortrail/libcursortrail.so

cursor {
    no_hardware_cursors = 1
}

plugin {
    cursortrail {
        color = rgb(ff5800)
        cursor_color = rgb(ffe600)
    }
}
```

Wallpaper colors with matugen: see [`examples/matugen.lua`](examples/matugen.lua).

## Options

All options live under `plugin.cursortrail` (Lua) / `plugin:cursortrail` (hyprlang).
Colors accept any Hyprland color, e.g. `rgb(ff5800)` or `rgba(ff5800ff)`.

### Trail

| option | default | description |
|---|---|---|
| `enabled` | `true` | draw the trail |
| `lifetime` | `175` | how long a point stays, in ms |
| `opacity` | `0.75` | 0–1 |
| `blend` | `additive` | `additive` (glows, adds light), `normal` (also visible on white) or `auto`: glows on dark backgrounds, and where the screen under the trail is bright it becomes a saturated, dark shade of the same color instead. Decided per pixel, averaged over a few px so text doesn't make it flicker |
| `width` | `8` | core width in px |
| `glow` | `1.0` | glow strength, `0` = off |
| `glow_size` | `4.0` | glow width as a multiple of the core |
| `hot_core` | `0.5` | 0–1, pushes the center towards white |
| `velocity_size` | `true` | faster movement = wider trail |
| `velocity_intensity` | `0.15` | how much speed widens it |
| `color` | `rgb(ff5800)` | head color |
| `gradient` | `false` | fade to `tail_color` along the trail |
| `tail_color` | `rgb(ffd84a)` | tail color |
| `color_boost` | `0` | 0–1, saturates trail and ring colors while keeping the hue (great for pastel matugen colors) |
| `hide_in_fullscreen` | `true` | no trail over fullscreen windows |

### Circle cursor

| option | default | description |
|---|---|---|
| `cursor` | `true` | replace the cursor with the circle |
| `cursor_style` | `0` | shape, `0`–`15`, see [Cursor styles](#cursor-styles) |
| `cursor_size` | `11` | outer radius in px |
| `cursor_ring` | `4` | ring thickness |
| `cursor_glow` | `1.0` | glow outside the ring, `0` = off |
| `cursor_glow_size` | `7` | glow reach in px |
| `cursor_shadow` | `0.45` | soft dark halo behind it, for light backgrounds |
| `cursor_shadow_size` | `9` | halo reach in px |
| `cursor_contrast` | `0` | 0–1, an inverted hairline that's visible on literally anything |
| `cursor_outline` | `0` | 0–1, hard dark edge |
| `cursor_hover_scale` | `1.25` | size over links / buttons |
| `cursor_click_scale` | `1.2` | size while a mouse button is held |
| `cursor_color` | `rgb(ffe600)` | ring and glow |
| `cursor_center_color` | `rgb(ffffff)` | filled center |
| `cursor_in_fullscreen` | `true` | keep the circle over fullscreen windows |

### Cursor styles

Pick a shape with `cursor_style`. All of them use the same options: `cursor_size` is the
outer size, `cursor_ring` the ring/rim thickness, `cursor_color` the ring and glow,
`cursor_center_color` the center. Glow, shadow, outline, contrast and hover/click scaling work
with every style.

![cursor styles](assets/cursor-styles.png)

<sub>Rendered with the plugin's shaders at 4× scale and default colors
(`tools/render-styles.py`).</sub>

### Text cursor

| option | default | description |
|---|---|---|
| `cursor_keep` | `crosshair,cross,tcross,cross_reverse,diamond_cross` | cursor shapes that are never replaced (e.g. the crosshair while taking a screenshot); the trail pauses there too. Also works for apps that send the theme's image instead of the name (slurp) |
| `debug` | `false` | show a notification whenever an app sends its own cursor image: size, the theme images found, and whether it was kept |
| `cursor_keep_linger` | `500` | ms without any cursor after a kept one ends, so a screenshot taken right after slurp has no cursor in it (software cursors are part of screenshots); `0` = off |
| `cursor_keep_text` | `true` | over text: show an I-beam and pause the trail (`false` = circle everywhere) |
| `cursor_text_delay` | `200` | ms the pointer has to stay over text before that kicks in |
| `cursor_text_style` | `true` | draw the I-beam in the circle's style (`false` = your theme's I-beam) |
| `cursor_text_height` | `20` | I-beam height in px |
| `cursor_text_width` | `5` | I-beam thickness in px |

### Sakura petals

Petals fall over the wallpaper only: windows, bars and widgets cover them. A petal that hits the
visible top edge of a window may land there instead and lie on it (drawn above that window but
still under bars and overlays). It rides along when the window moves, slides off after a while,
flies off when you fling the window or flick the mouse right next to it, and disappears when the
window closes, gets covered or its workspace is switched away. Off by default.

| Option | Default | Description |
|---|---|---|
| `petals` | `false` | turn the petals on |
| `petals_style` | `sakura` | `sakura` (the petals from mahiru.dev) or `lotus` (star-shaped flowers with 5–6 pointed petals and a dark center, a bit bigger) |
| `petals_count` | `18` | petals per monitor, `1`–`64` |
| `petals_color` | `rgb(b490fc)` | accent color; the petals fade from a pale tint of it to the color itself (lotus: color at the base, pale tips, a darker shade in the middle), and the glow uses it too |
| `petals_opacity` | `1.0` | 0–1, multiplies each petal's own opacity |
| `petals_size` | `1.0` | size multiplier, `0.25`–`4` |
| `petals_speed` | `1.0` | fall, sway and spin speed, `0.1`–`4` |
| `petals_glow` | `1.0` | glow strength, `0` = off, up to `3` |
| `petals_wind` | `1.0` | how hard fast mouse moves blow petals away, `0` = off, up to `5` |
| `petals_fps` | `60` | animation frame rate, `10`–`240`; lower uses less GPU |
| `petals_land` | `0.35` | chance that a petal hitting a window's top edge lands on it, `0` = never, `1` = always |
| `petals_rest` | `8` | seconds a landed petal stays (each one randomly 0.5–1.5×) before it slides off |

They only redraw the small areas the petals pass through and pause while a window is
fullscreen (games, videos). With windows covering the whole wallpaper, nothing
is visible but the frames are still drawn, so lower `petals_fps` or turn them off if you care
about every watt.

## FAQ

**Can I get banned by anti-cheat?**
The plugin runs inside Hyprland, not inside the game. It doesn't touch game memory or input; it
only reads the pointer position the compositor already has and draws on top of the final image,
like Hyprland's own borders and animations. No guarantees, but there's nothing for a
game-side anti-cheat to see.

**The crosshair (slurp, screenshots) still gets replaced.**
Turn on `debug = true` and start slurp. If the notification says `theme 'default'` and the match
is well below 100 %, `XCURSOR_THEME` / `XCURSOR_SIZE` aren't set in your Hyprland session, so
slurp can't find your theme and draws a built-in arrow instead of a crosshair. Set them for the
session, e.g. `env = XCURSOR_THEME,Vimix-cursors` and `env = XCURSOR_SIZE,32` (Lua:
`hl.env("XCURSOR_THEME", "Vimix-cursors")`).

**Some apps/games still show their own cursor.**
Games often hide the system cursor and draw their own inside the game. That's part of the
game's image and can't be replaced by the compositor. Terminals show the text cursor almost
everywhere; set `cursor_keep_text = false` if you want the circle there too.

**The circle doesn't show up.**
It needs `cursor:no_hardware_cursors = 1`. Also check `hyprctl plugin list` and the Hyprland
log for `[cursortrail]` messages.

**It stopped working after a Hyprland update.**
Rebuild the plugin against the new version (`hyprpm update`, or rebuild your Nix config). If
Hyprland's plugin API changed, the plugin needs an update. Open an issue with your
`hyprctl version`.

## How it works

- **Trail**: the mouse positions are thinned out and smoothed, then turned into a centripetal
  Catmull-Rom spline. The tail end is clipped exactly at its lifetime, so it retracts smoothly.
  For drawing, the spline is resampled to ≤ 64 points and sent as a uniform array. A single
  quad over the trail's bounding box computes, per pixel, the distance to every segment and
  keeps the **maximum** contribution. That's why folds and self-crossings never double up or
  spike. With `blend = auto` the screen under the trail is copied right before drawing
  (`glBlitFramebuffer` into a small mipmapped texture); the shader reads its brightness a few
  mip levels down, so it's averaged over ~8 px, and picks glow or dark shade per pixel.
- **Cursor**: Hyprland draws software cursors as a texture pass element. The plugin finds that
  element in the frame's render pass and swaps in its own shader-drawn cursor at the same
  position, so the cursor stays on top of the trail. The current cursor shape (arrow, link,
  text, app-supplied image) is tracked by hooking `CCursorManager::setCursorFromName` and
  `setCursorSurface`.

- **Petals**: each petal follows the same math as the CSS animation on
  [mahiru.dev](https://mahiru.dev) (fall, eased sway, spin with a 3D flip), with wind as an extra
  offset that decays and resets when a petal starts a new fall. They're drawn in the
  `RENDER_POST_WALLPAPER` stage, right after the wallpaper and before any layer or window, in one
  draw call; the lens shape, gradient and glow come from a single fragment shader. A timer at
  `petals_fps` damages only the boxes the petals move through. For landing, the plugin rebuilds
  the window stack in Hyprland's draw order (tiled, focused, floating, special, pinned) each
  frame and checks whether a petal's lower edge crossed a window's top edge where that edge is
  actually visible. Landed petals are drawn in `RENDER_POST_WINDOWS`.

## Building against a new Hyprland version

1. `hyprpm update` / update your flake inputs.
2. `make`. If it fails, the plugin API changed. Things that moved between versions are wrapped
   in `src/compat.hpp` (version detection in `src/hyprversion.hpp`); the rest of the Hyprland calls are in `src/Trail.cpp` (render pass,
   pointer, renderer) and `src/main.cpp` (config, events, hooks).
3. After pushing a fix, add a pin to `hyprpm.toml`: `["<hyprland commit>", "<this repo's commit>"]`.

## License

[MIT](LICENSE)
