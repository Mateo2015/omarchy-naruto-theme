# Naruto Theme for Omarchy

![Naruto Theme Preview](preview.png)

A warm dark theme for [Omarchy](https://omarchy.org/) inspired by Naruto, built around a deep obsidian background (`#141110`) with vibrant orange (`#ff7b24`) and gold (`#f2b84b`) accents.

## Installation

```bash
omarchy theme install https://github.com/Mateo2015/omarchy-naruto-theme
omarchy theme set naruto
```

## Wallpapers & Copyright Notice

> **Important:** **No wallpapers or official Naruto images are included or redistributed in this repository.**

The wallpapers shown in the preview are sourced directly from the official Naruto website:
**<https://naruto-official.com/en/special/wallpaper>**

All Naruto artwork, characters, and trademarks belong to their respective copyright holders (**Masashi Kishimoto / Shueisha Inc.**). This is an unofficial, non-commercial fan theme created for personal desktop customization, with no intention to sell, monetize, or claim ownership of any artwork.

### Option 1 — Manual download

Download wallpapers of your choice directly from <https://naruto-official.com/en/special/wallpaper> and place them in:

```
~/.config/omarchy/backgrounds/naruto/
```

### Option 2 — Optional wallpaper download & sync script (`extras/`)

> **Note:** `omarchy theme install` **never** installs, copies, or executes scripts from `extras/`. Everything in `extras/` is completely optional and must be installed manually if you want it.

`extras/naruto-wallpaper-sync` is an **optional helper script whose sole purpose is to download official wallpapers directly from `naruto-official.com`**, compose a 3-panel 16:9 triptych collage fitted to your monitor resolution, and save it to `~/.config/omarchy/backgrounds/naruto/`. When `ffmpeg` and `python-cairo` are installed, it renders each collage as a seamless-loop 10s 30fps `.mp4` video (subtle ambient pan, pulsing chakra aura, border sheen, drifting embers and leaves, and gentle panel float) played natively by Omarchy; otherwise, it automatically falls back to a static `.jpg`. The center border, aura, sheen, and particles dynamically adapt to the center wallpaper's dominant accent color (falling back to classic Naruto orange for monochrome or low-saturation artwork).

**Requirements:** `python3` and `imagemagick` (`magick`).  
**Optional (for animated `.mp4` loops):** `ffmpeg` and `python-cairo` (`pycairo`).

Useful flags:
- `--static`: generate a static `.jpg` triptych instead of an animated `.mp4`.
- `--reanimate`: rebuild today's existing triptych panels as an animated `.mp4` (or `.jpg` with `--static`) without scraping or advancing the rotation.

#### Install the optional sync script

```bash
# 0. Clone the repo temporarily (Omarchy marketplace installs do not check out extras/)
git clone --depth 1 https://github.com/Mateo2015/omarchy-naruto-theme /tmp/omarchy-naruto-theme

# 1. Install the downloader script
install -Dm755 /tmp/omarchy-naruto-theme/extras/naruto-wallpaper-sync ~/.local/bin/naruto-wallpaper-sync

# 2. (Optional) Hook to apply/sync the collage when switching to the naruto theme
install -Dm755 /tmp/omarchy-naruto-theme/extras/naruto-wallpaper.hook ~/.config/omarchy/hooks/theme-set.d/naruto-wallpaper

# 3. (Optional) Daily systemd user timer to fetch newly published wallpapers
install -Dm644 /tmp/omarchy-naruto-theme/extras/naruto-wallpaper.service ~/.config/systemd/user/naruto-wallpaper.service
install -Dm644 /tmp/omarchy-naruto-theme/extras/naruto-wallpaper.timer ~/.config/systemd/user/naruto-wallpaper.timer
systemctl --user daemon-reload
systemctl --user enable --now naruto-wallpaper.timer

# Clean up temporary clone
rm -rf /tmp/omarchy-naruto-theme

# Run an initial sync right away
~/.local/bin/naruto-wallpaper-sync --force-apply
```

#### Uninstall the optional sync script

```bash
systemctl --user disable --now naruto-wallpaper.timer 2>/dev/null || true
rm -f ~/.config/systemd/user/naruto-wallpaper.service ~/.config/systemd/user/naruto-wallpaper.timer
systemctl --user daemon-reload
rm -f ~/.config/omarchy/hooks/theme-set.d/naruto-wallpaper
rm -f ~/.local/bin/naruto-wallpaper-sync
rm -rf ~/.cache/naruto-wallpaper ~/.local/state/naruto-wallpaper
```

## License

The [MIT License](LICENSE) applies **only** to the theme configuration files (`colors.toml`, `icons.theme`) and optional scripts in this repository—**not** to any third-party Naruto artwork or wallpapers.
