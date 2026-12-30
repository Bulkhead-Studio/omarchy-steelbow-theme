# Steelbow

A dark, architectural Omarchy theme built around a towering matte-steel naval prow against deep Mediterranean cobalt sky, with native ambient cloud drift and parallax breathing loops.

![Steelbow theme preview](preview.png)

## Install

```sh
omarchy theme install https://github.com/Bulkhead-Studio/omarchy-steelbow-theme
omarchy theme set "Steelbow"
```

## Wallpapers & Native Motion

Steelbow ships a cohesive three-weather 4K (`3840x2160`) trilogy centered on the same dead-vertical brushed-steel ship keel—each paired with a native 4K Omarchy Wallpaper Engine (`owe`) loop (plus a boot/switch intro):

| Background | Weather & Mood | Companion Motion |
|---|---|---|
| `1-steelbow.webp` | Clear Mediterranean cobalt day & sunlit steel ridge | `intros/1-steelbow.mp4` 4K pull-back reveal + `loops/1-steelbow.mp4` 16 s 4K seamless parallax zoom & cloud drift |
| `2-night-watch.webp` | Moonlit midnight blue hour & silver-lit stem | `loops/2-night-watch.mp4` 16 s 4K seamless midnight cloud drift & subtle zoom |
| `3-stormfront.webp` | Approaching maritime squall & towering cumulonimbus | `loops/3-stormfront.mp4` 16 s 4K storm-cloud drift, parallax zoom & subtle distant in-cloud lightning glow |

Cycle backgrounds at any time with `Super + Ctrl + Space` (`omarchy theme bg next`).

## Palette

Native Omarchy `colors.toml` (all 26 core keys + 4 boot/login `splash_*` keys):

| Role | Hex | Inspiration |
|---|---|---|
| `background` | `#0d131d` | Deep hull-shadow slate |
| `dark_background` | `#090d14` | Bridge console shadow |
| `lighter_background` | `#182232` | Elevated steel deck |
| `selection` | `#1d3358` | Deep cobalt wash |
| `foreground` | `#dfe6f0` | Overcast steel-white |
| `accent` / `blue` | `#5c9cff` | Mediterranean cobalt sky |
| `cyan` | `#68c7dc` | Moonlit stem crest |
| `orange` | `#d98d54` | Weld-seam patina & brass lamp |
| `yellow` | `#e2bc72` | Instrument brass |
| `red` | `#e06870` | Port navigation lantern |
| `green` | `#6fc29a` | Starboard radar phosphor |
| `magenta` | `#a694e0` | High-altitude twilight |

## Credits & License

Original ship bow photography by Guy Dahan ([Bulkhead Studio](https://bulkhead.studio)). Atmospheric sky backdrops (`g87g2e`, `k9g51q`, `2eejry`) sourced via [Wallhaven](https://wallhaven.cc) and color-graded to match the Steelbow palette. Released under the [MIT License](LICENSE).
