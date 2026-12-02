# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal dotfiles repository for a Wayland-based Linux desktop (Arch Linux) centered on the Hyprland compositor. **GNU Stow** manages the configurations. Each top-level directory is a stow package that symlinks into `~/.config/`, `~/.local/`, etc.

## Stow Commands

```bash
# Install all configs: bootstrap.sh stows each package by name.
# `stow .` does not work here, because it treats the repo as one package.
./bootstrap.sh

# Install a single package
stow <package>     # e.g. stow hypr

# Uninstall a package
stow -D <package>
```

## Architecture

### Chrysaki Single-Source Theme Pipeline

The desktop theme comes from the canonical palette of Chrysaki. Wallpaper rotation is purely cosmetic and does not affect theming. The repo commits all theme outputs. The desktop needs no runtime generation.

```
chrysaki/ags/.config/ags/styles/_palette.scss  (single source of truth)
  → theme/scripts/generate_theme_css.py        (dev-time bridge: SCSS → CSS, WCAG text colors)
    → theme/theme.css                           (@define-color chrysaki-<name> / text-chrysaki-<name>)
      → gtk/scripts/update_colors.py    → gtk-3.0/gtk.css, gtk-4.0/gtk.css
      → hypr/.config/hypr/scripts/update_colors.py → hypr/colors.lua
      → ghostty/scripts/update_colors.py → ghostty/colors
      → lazygit/.config/lazygit/scripts/update_colors.py → lazygit/colors.yml
      → btop/scripts/update_colors.py   → btop/themes/chrysaki.theme
      → firefox/scripts/update_colors.py → firefox/chrome/userChrome.css
```

- `_palette.scss`: Chrysaki canonical tokens as SCSS variables (`$name: #HEX;`)
- `theme/theme.css`: central color definitions with WCAG AA contrast-safe text colors (`@define-color chrysaki-<name>` / `@define-color text-chrysaki-<name>`)
- Per-app `update_colors.py` scripts read theme.css named tokens and emit app-specific formats
- The repo commits all outputs. Run the bridge and the individual scripts only after you bump the Chrysaki submodule

### Color Variable Convention

All theme scripts use named Chrysaki tokens: `chrysaki-<name>` with matching `text-chrysaki-<name>` for accessible text on each background.

### Git Conditional Config

`git/.config/git/config` uses `includeIf` for different identities: `~/dev/` (personal) vs `~/workdev/` (work).

### Shell

Zsh with the Zinit plugin manager and an Oh My Posh prompt (config from `chrysaki/ohmyposh/`). Zinit loads plugins in turbo mode. Config in `zsh/`.

## Versioning

Git tags hold the version. There is no `VERSION` file. Scheme: `YY.Major.Minor.Patch[Suffix]` (kTemplate calver). No merge changes the version. The owner pushes a tag on `main`. Each squash commit since the last tag sets the next tag by its type. `epic`, `saga` or a breaking change gives +Major. `feat` gives +Minor. `hotfix` gives +Suffix (a,b,c...). Other types give +Patch. To see the next tag, run `npx --yes github:Kiriketsuki/kTemplate#v0.1.1 release --dry-run`. The `ktemplate.json` file and `.github/workflows/` come from kTemplate. Change them with `ktemplate sync`.

## Theme Regeneration

After bumping the Chrysaki submodule, regenerate all theme outputs with one command:

```bash
python3 theme/scripts/regen_all.py            # bridge, then every per-app script
python3 theme/scripts/regen_all.py --only btop,gtk   # bridge, then a subset
python3 theme/scripts/regen_all.py --skip-bridge     # per-app scripts only
python3 theme/scripts/regen_all.py --stow            # also run stow --restow for changed packages
```

The script runs the steps in the order below and stops at the first failure.
Without `--stow` it prints the stow commands it would run.
The per-app scripts still read and write under `~/.config`, so run it from the stowed checkout.

Manual fallback, the same steps one by one:

```bash
cd ~/dots

# 1. Generate central theme.css from Chrysaki palette
python theme/scripts/generate_theme_css.py

# 2. Update per-app color configs (each reads theme/theme.css)
python btop/scripts/update_colors.py
python ghostty/scripts/update_colors.py
python gtk/scripts/update_colors.py
python hypr/.config/hypr/scripts/update_colors.py
python lazygit/.config/lazygit/scripts/update_colors.py
python firefox/scripts/update_colors.py

# Link the Firefox userChrome.css into each profile (first time, or after a new profile)
firefox/scripts/install_chrome.sh

# 3. Re-stow the changed packages to link updated outputs
stow <package>
```

## Stow Packages

Every top-level directory is a stow package. List them with `ls -d ~/dots/*/`.

## Key Scripts

| Script | Purpose |
|--------|---------|
| `theme/scripts/generate_theme_css.py` | Bridge: reads Chrysaki _palette.scss → generates theme.css with WCAG text colors |
| `*/scripts/update_colors.py` | Per-app color generators (btop, ghostty, gtk, hypr, lazygit, firefox) |
| `hypr/.config/hypr/scripts/sync_workspaces.py` | Multi-monitor workspace synchronization |
| `hypr/.config/hypr/scripts/smart_spawn.py` | Intelligent window spawning |
| `quickshell/.config/quickshell/Launcher.qml` | App launcher with apps, windows, calc, clipboard, emoji, Firefox profiles and power modes |
