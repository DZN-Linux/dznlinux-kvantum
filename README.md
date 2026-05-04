# DZNLinux Kvantum

Kvantum Qt theme configuration for DZN Linux, deployed to new user home directories via `/etc/skel`. Applies the KvMojave# dark theme — a translucent, macOS Mojave-inspired Qt style — as the default Kvantum theme for all new users.

## Features

- KvMojave# dark theme with translucency and blur effects
- Configures Kvantum as the active Qt style engine automatically
- Translucent window backgrounds and popup menus
- Dark color palette with neutral grays and subtle highlights
- Blur applied to windows, menus, and tooltips
- Compatible with KDE Plasma 6.6 on both X11 and Wayland

## Compatibility

- **Desktop Environments**: KDE Plasma 6.6 (primary), LXQt, and any Qt-based desktop
- **Display Server**: X11 and Wayland
- **Distribution**: Arch Linux and Arch-based distributions
- **Qt Version**: Qt 5 and Qt 6 (via kvantum)

## Installation

### From DZN Linux Repository (Recommended)

First, add the DZN Linux repository to your system:

```bash
# Add the PGP key
sudo pacman-key --recv-key BB31837564255477
sudo pacman-key --lsign-key BB31837564255477
```

Add the following to `/etc/pacman.conf`:

```ini
[dznlinux_repo]
SigLevel = Required DatabaseOptional
Server = https://repo.dozzen.me/archlinux/$repo/$arch

[dznlinux_repo_3party]
SigLevel = Required DatabaseOptional
Server = https://repo.dozzen.me/archlinux/$repo/$arch
```

Then install the package:

```bash
sudo pacman -Sy
sudo pacman -S dznlinux-kvantum-git
```

### Manual Installation

```bash
# Clone this repository
git clone https://github.com/DZN-Linux/dznlinux-kvantum.git

# Copy configuration to your home directory
cp -r dznlinux-kvantum/etc/skel/.config/Kvantum ~/.config/
```

## Configuration

### Applying the Theme in KDE Plasma

The package sets KvMojave# as the active Kvantum theme. To activate Kvantum as the Qt style engine in KDE Plasma:

Open **System Settings → Appearance → Application Style** and select **kvantum** from the list.

Or set it from the terminal:

```bash
kvantummanager --set KvMojave#
```

### Changing the Active Theme

To switch to a different Kvantum theme, open **Kvantum Manager** and select from the installed themes, or edit `~/.config/Kvantum/kvantum.kvconfig`:

```ini
[General]
theme=YourThemeName
```

### Translucency and Blur

Translucency and blur are enabled by default in `KvMojave#.kvconfig`. Both require a compositor to be active:

- **KDE Plasma (Wayland)**: compositor is always active
- **KDE Plasma (X11)**: ensure KWin compositing is enabled under **System Settings → Display & Monitor → Compositor**

To disable translucency, set `translucent_windows=false` and `blurring=false` in `~/.config/Kvantum/KvMojave#/KvMojave#.kvconfig`.

## File Structure

```
etc/skel/.config/Kvantum/
├── kvantum.kvconfig          # Sets KvMojave# as the active theme
└── KvMojave#/
    └── KvMojave#.kvconfig    # Full theme definition — colors, layout, blur, translucency
```

## License

Licensed under the GNU General Public License v3.0 or later (GPL-3.0-or-later).

See [LICENSE](LICENSE) file for details.

## Credits

- KvMojave theme: Tsu Jan
- DZN Linux adaptation: Seth Dawson

## Links

- GitHub: https://github.com/DZN-Linux/dznlinux-kvantum
- DZN Linux: https://github.com/DZN-Linux
- Kvantum upstream: https://github.com/tsujan/Kvantum

## Troubleshooting

### Qt applications are not themed

Ensure Kvantum is set as the Qt style engine in **System Settings → Appearance → Application Style**. Kvantum must be selected there for any Kvantum theme to take effect.

### Windows are not translucent

Translucency requires an active compositor. On X11, check that KWin compositing is enabled:

```bash
# Check compositor status
qdbus org.kde.KWin /Compositor active
```

If it returns `false`, enable it in **System Settings → Display & Monitor → Compositor**.

On Wayland, the compositor is always active — if translucency is still missing, verify `translucent_windows=true` in `~/.config/Kvantum/KvMojave#/KvMojave#.kvconfig`.

### kvantum command not found

Install the Kvantum package:

```bash
sudo pacman -S kvantum
```

### Theme not listed in Kvantum Manager

Verify the theme files are in place:

```bash
ls ~/.config/Kvantum/
# Should show: KvMojave#/  kvantum.kvconfig
```

If missing, re-copy from `/etc/skel`:

```bash
cp -r /etc/skel/.config/Kvantum ~/.config/
```
