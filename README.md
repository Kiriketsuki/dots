# Dotfiles

Personal configuration files for a Wayland-based Arch Linux desktop centered on Hyprland, managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Quick Install (Arch Linux)

```sh
git clone --recurse-submodules https://github.com/Kiriketsuki/dots.git ~/dots
cd ~/dots && bash bootstrap.sh
```

Then reboot. SDDM shows the Night Glass login screen and starts Hyprland through uwsm.

### Dry run

To see what the bootstrap would do, run `bash bootstrap.sh --dry-run`. The script prints each command that changes the system and does not run it. Read-only checks still run. Use it before you change `bootstrap.sh`.

## Contents

| Package | Purpose |
|---------|---------|
| `backgrounds/` | Wallpapers and current wallpaper pointers |
| `bash/` | Bash shell configuration |
| `chrysaki/` | [Chrysaki](https://github.com/Kiriketsuki/chrysaki) design system (git submodule) — tmux, VSCode, Ghostty, lazygit, etc. |
| `btop/` | btop++ system monitor (Chrysaki theme) |
| `Code/` | VS Code settings |
| `fontconfig/` | Font configuration |
| `eza/` | eza (modern ls) configuration |
| `ghostty/` | Ghostty terminal emulator configuration |
| `git/` | Git configuration with conditional identities (`~/dev/` vs `~/workdev/`) |
| `gtk/` | GTK 3 theme + color generation script |
| `hypr/` | Hyprland, Hyprlock, Hypridle configs + scripts |
| `lazygit/` | Lazygit configuration + color generation |
| `mime/` | MIME type associations |
| `mpd/` | Music Player Daemon configuration |
| `procs/` | procs (modern ps) configuration |
| `atuin/` | Atuin shell history configuration |
| `spicetify/` | Spicetify (Spotify customization) |
| `styles/` | Color palettes (`palette.css` + presets) |
| `quickshell/` | Quickshell bar, popovers and notification server |
| `fonts/` | Space Mono and Space Grotesk for the bar |
| `system/` | Systemd and system-level configuration |
| `tealdeer/` | tldr pages client configuration |
| `theme/` | Central `theme.css` hub (WCAG-compliant color definitions) |
| `tmux/` | tmux terminal multiplexer configuration |
| `xdg-desktop-portal/` | XDG Desktop Portal configuration |
| `zsh/` | Zsh (Zinit, Powerlevel10k, fzf, zoxide) |

## What the Bootstrap Script Does

1. Installs `git`, `stow`, `base-devel` via pacman
2. Builds and installs `yay` (AUR helper) if not present
3. Installs all required packages (shell, Hyprland ecosystem, fonts, audio, etc.)
4. Enables services: NetworkManager, Bluetooth, TLP, Docker, Tailscale, sshd
5. Configures SSH keepalive (60s interval) to prevent idle disconnections
6. Builds and installs [kilour](https://github.com/Kiriketsuki/kilour) (Go color palette extractor)
7. Installs `uv` (Python toolchain), `nvm` + Node.js LTS, global npm tools (Claude Code, Gemini CLI)
8. Backs up conflicting config files, then stows all dotfile modules
9. Initialises the Chrysaki submodule and symlinks tmux + VSCode configs
10. Sets `zsh` as the default shell, installs Zinit + plugins
11. Enables SDDM with the Night Glass theme
12. Initialises PostgreSQL, refreshes font cache
13. Applies the Chrysaki color theme across all apps

## Chrysaki Single-Source Theme Pipeline

The entire desktop theme is derived from the Chrysaki canonical palette. Wallpaper rotation is cosmetic and does not affect theming.

```
chrysaki/core/chrysaki.json                    (pinned chrysaki-core artifact)
  → theme/scripts/generate_theme_css.py        (resolved JSON → CSS, WCAG text colors)
    → theme/theme.css                           (@define-color chrysaki-<name>)
      → gtk/scripts/update_colors.py    → gtk-3.0/gtk.css
      → hypr/scripts/update_colors.py   → hypr/colors.lua
      → ghostty/scripts/update_colors.py → ghostty/colors
      → lazygit/scripts/update_colors.py → lazygit/colors.yml
      → btop/scripts/update_colors.py   → btop/themes/chrysaki.theme
```

Re-apply after deliberately updating the pinned core release and synchronized umbrella artifacts:

```sh
cd ~/dots/chrysaki && npm ci && npm run check
python3 ~/dots/theme/scripts/regen_all.py --stow
```

`regen_all.py` runs the bridge and every per-app `update_colors.py` script, then re-stows the changed packages. To run the steps by hand, see "Theme Regeneration" in CLAUDE.md.

For rollback, restore the previous dots commit so the Chrysaki submodule pin and generator source change together. The legacy SCSS parser and `_palette.scss` path remain supported during migration.

## Packages Installed

| Category | Packages |
|----------|----------|
| Shell & Terminal | `zsh`, `ghostty`, `tmux`, `fzf`, `zoxide` |
| Editors | `neovim`, `visual-studio-code-bin` |
| Hyprland ecosystem | `hyprland`, `hyprlock`, `hyprpaper`, `hyprpicker`, `uwsm` |
| Status & notifications | Quickshell (`quickshell/`): bar, popovers and notifications |
| Launcher & file manager | Quickshell launcher, `thunar` |
| Audio & media | `mpd`, `pipewire`, `wireplumber`, `playerctl`, `pavucontrol` |
| Fonts | `redhat-fonts`, `ttf-ibmplex-mono-nerd`, `ttf-iosevkatermslab-nerd`, `ttf-jetbrains-mono-nerd`, `noto-fonts-cjk`, `noto-fonts-emoji` |
| Portals | `xdg-desktop-portal-hyprland`, `xdg-utils` |
| Screenshots | `hyprshot`, `grim`, `slurp` |
| Networking | `network-manager-applet`, `tailscale`, `openssh`, `lan-mouse` |
| Dev tools | `go`, `docker`, `github-cli`, `lazygit`, `git-delta`, `nvm`, `python-pip` |
| Databases | `postgresql`, `pgbouncer`, `pgloader`, `dbeaver` |
| Desktop apps | `firefox`, `thunderbird`, `slack-desktop-wayland`, `spotify`, `obsidian-bin` |
| System | `brightnessctl`, `bluez`, `tlp`, `polkit-kde-agent`, `imagemagick` |

## Chrysaki Theme

The [Chrysaki](https://github.com/Kiriketsuki/chrysaki) design system is included as a git submodule. It provides themed configs for tmux, VSCode, Ghostty, lazygit, and more.

The tmux config is symlinked from `chrysaki/tmux/` into `~/.config/tmux/`. It requires **IosevkaTermSlab Nerd Font** for powerline glyphs.

## Git Setup

```sh
~/dots/git/gh-setup.sh
```

Configures dual GitHub identities with separate SSH keys:

| Directory | Identity | SSH key |
|-----------|----------|---------|
| `~/dev/` | kiriketsuki | `id_personal` |
| `~/workdev/Aurrigo/` | Jovian-Aurrigo | `id_work` |

## Versioning

`YY.Major.Minor.Patch[Suffix]` (e.g. `26.3.2.1`, `26.3.2.1a`). Git tags hold the version. There is no `VERSION` file.

No merge changes the version. The owner pushes a version tag on `main`. The `release --dry-run` command of kTemplate picks the next tag from the Conventional Commit type of each squash commit since the last tag. The highest bump wins.

| Commit type | Bump |
|-------------|------|
| `epic`, `saga` or a breaking change | Major |
| `feat` | Minor |
| `hotfix` | Suffix (a, b, c...) |
| Any other type | Patch |

To see the next tag, run `npx --yes github:Kiriketsuki/kTemplate#v0.1.1 release --dry-run`.

## Issue & PR Workflow

Issues use structured templates: **Epic**, **Feature**, **Task**, **Bug**, and **Hotfix**. When an issue gets the `start` label as well as its type label, the branch handler creates the branch and a draft PR.

| Label | Branch prefix | PR title prefix | Version bump | Targets |
|-------|---------------|-----------------|--------------|---------|
| `epic` | `epic/` | `epic:` | +Major | `main` |
| `feature` | `feature/` | `feat:` | +Minor | parent epic or `main` |
| `task` | `task/` | `chore:` | +Patch | parent feature/epic or `main` |
| `bug` | `bug/` | `fix:` | +Patch | `main` |
| `hotfix` | `hotfix/` | `hotfix:` | +Suffix | `main` |

Features nest inside Epics. Tasks nest inside Features or Epics. Bugs and Hotfixes always target `main`. All PRs are squash-merged to keep history linear.

## Management

- **Update**: `cd ~/dots && git pull --recurse-submodules`
- **Restow a module**: `stow -R <module>`
- **Remove a module**: `stow -D <module>`
- **Reload Hyprland**: `hyprctl reload`
- **Re-apply theme**: `python3 ~/dots/theme/scripts/generate_theme_css.py`
