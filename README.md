# Steelbow

A dark, architectural Omarchy theme built around a towering matte-steel naval prow against deep Mediterranean cobalt sky, with native ambient cloud drift and parallax breathing loops.

![Steelbow theme preview](preview.png)

## Install

```sh
omarchy theme install https://github.com/Bulkhead-Studio/omarchy-steelbow-theme
omarchy theme set "Steelbow"
```

## Wallpapers & Native Motion

Steelbow ships a pixel-locked three-weather 4K (`3840x2160`) trilogy centered on the exact same dead-vertical steel ship keel—each with identical keel position, pull-back intro animation (`intros/`), and seamless ambient loop (`loops/`), changing only sky, weather, and lighting around it:

| Background | Weather & Mood | Native 4K OWE Motion |
|---|---|---|
| `1-steelbow.webp` | Clear Mediterranean cobalt day & sunlit steel ridge | `intros/1-steelbow.mp4` pull-back reveal + `loops/1-steelbow.mp4` 16 s parallax zoom & cloud drift |
| `2-night-watch.webp` | Moonlit midnight blue hour & silver-lit stem | `intros/2-night-watch.mp4` pull-back reveal + `loops/2-night-watch.mp4` 16 s parallax zoom & midnight cloud drift |
| `3-stormfront.webp` | Approaching maritime squall & towering cumulonimbus | `intros/3-stormfront.mp4` pull-back reveal + `loops/3-stormfront.mp4` 16 s parallax zoom, storm drift & distant sheet-lightning glow |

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

- **Ship bow photography & theme:** Original photograph by Guy Dahan ([Bulkhead Studio](https://bulkhead.studio)), released under the [MIT License](LICENSE).
- **Sky backdrops (CC0 Public Domain):** Upward-projected from 8K HDRIs on [Poly Haven](https://polyhaven.com/license) (CC0 1.0 — unrestricted commercial and non-commercial redistribution):
  - Day (`1-steelbow`): [`kloppenheim_05_puresky`](https://polyhaven.com/a/kloppenheim_05_puresky)
  - Night (`2-night-watch`): [`kloppenheim_02_puresky`](https://polyhaven.com/a/kloppenheim_02_puresky)
  - Storm (`3-stormfront`): [`approaching_storm`](https://polyhaven.com/a/approaching_storm)
