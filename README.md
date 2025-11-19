# My HyDE Configs Overlay for Caelestia-Dots/Shell

This repository contains custom configs (keybindings, themes, terminal settings, fish plugins) extracted from HyDE, designed to overlay on top of [caelestia-dots/shell](https://github.com/caelestia-dots/shell) for enhanced functionality and theming.

## Prerequisites

1. Install [caelestia-dots/shell](https://github.com/caelestia-dots/shell) as per its README:
   - Clone the repo: `git clone https://github.com/caelestia-dots/shell.git ~/.local/share/caelestia-shell`
   - Run the install script: `~/.local/share/caelestia-shell/install.fish`
   - Follow any additional setup (e.g., dependencies like Quickshell, fish, etc.).

2. Ensure you have the base caelestia-shell running.

## Installation

1. Clone or download this repo/gist to a temporary location.

2. Copy the files to the appropriate locations in your caelestia-shell setup:
   - `hypr/keybindings.conf` → `~/.config/hypr/keybindings.conf` (overlays Hyprland keybindings).
   - `hyde/themes/Ice Age/waybar.theme` → `~/.config/hyde/themes/Ice Age/waybar.theme` (Waybar colors for Ice Age theme).
   - `hyde/themes/Ice Age/wallpapers/winter-16.png` → `~/.config/hyde/themes/Ice Age/wallpapers/winter-16.png` (Ice Age wallpaper).
   - `hyde/themes/Ice Age/kitty.theme` → `~/.config/hyde/themes/Ice Age/kitty.theme` (Kitty terminal colors).
   - `kitty/kitty.conf` → `~/.config/kitty/kitty.conf` (Full Kitty config with functionality).
   - `fish/config.fish` → `~/.config/fish/config.fish` (Fish shell config).
   - `fish/functions/` → Copy all files to `~/.config/fish/functions/` (Fish plugins/functions).

3. Reload configs:
   - Hyprland: `hyprctl reload`
   - Kitty: Restart terminal or `killall -SIGUSR1 kitty`
   - Fish: Restart shell or `source ~/.config/fish/config.fish`
   - Waybar: `killall waybar; waybar` (if using waybar instead of Quickshell).

## Features

- **Keybindings**: HyDE-style Hyprland shortcuts for window management, apps, and utilities.
- **Themes**: Ice Age theme colors for Waybar and Kitty, with winter wallpaper.
- **Terminal**: Full Kitty config with Kanagawa theme, transparency, and functionality.
- **Fish Shell**: Config with abbreviations and fzf-based plugins for fuzzy finding, history, etc.

## Notes

- These configs are overlays for caelestia-dots/shell; they may require adjustments for full compatibility.
- If using Quickshell (from caelestia), ensure it's installed and configured.
- Backup your existing configs before overwriting.
- For issues, refer to HyDE or caelestia-shell documentation.

## License

Configs are based on HyDE (GPL-3.0) and caelestia-dots (various licenses). Use at your own risk.