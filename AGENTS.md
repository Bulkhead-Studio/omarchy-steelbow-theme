# Steelbow (Omarchy Theme)

Read [README](README.md) and [decisions](DECISIONS.md). `colors.toml` is the single palette source; Omarchy generates every app theme from it.

## Verification

```sh
omarchy agent look theme .
```

Run `omarchy agent look theme .` after any change to `colors.toml` or `backgrounds/` and verify `problems: none`.

## Registry Constraints

- Keep theme files at the repository root (`colors.toml`, `backgrounds/`, `preview.png`).
- Never commit symlinks (blocked by `omarchy-theme-registry` with `SYMLINK`) or scripts/executables (triggers `NON_THEME_PAYLOAD`).
- Never commit files Omarchy drops on repo install (`*.lua`, `alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`, `vscode.json`).
- Keep lowercase extensions in `backgrounds/`, and name companion clips in `backgrounds/intros/` and `backgrounds/loops/` to match their still stem.
- Keep `preview.png` a 16:9 desktop screenshot (>= 1000 px wide) showing themed apps in use, never a bare wallpaper.

Work directly on `main` with linear commits; verify before pushing.
