# Configuration & Theming

`retch` is highly configurable, allowing you to select which system fields are queried and how they are colored.

## Configuration File

The default configuration file is loaded from:
- Linux/macOS: `~/.config/retch/config.toml` (or respects `$XDG_CONFIG_HOME/retch/config.toml`)
- Windows: `%USERPROFILE%\.config\retch\config.toml`

### Configuration Commands

- **Generate config template** (prints to stdout):
  ```bash
  retch --generate-config
  ```
- **Write config directly** to the default path:
  ```bash
  retch --write-config
  ```
- **Merge defaults** into an existing configuration file (adds comments for any missing keys):
  ```bash
  retch --merge-config
  ```

---

## Configuration Options

Below are the primary top-level settings in `config.toml`:

### `theme`
Sets the active color scheme.
- **Value**: String (e.g. `"auto"`, `"neutral"`, `"dark"`, `"light"`, `"custom"`, `"catppuccin-mocha"`)
- **Default**: `"auto"` (follows system dark/light preference)

### `show_logo`
Toggles the distribution logo display.
- **Value**: Boolean (`true` or `false`)
- **Default**: `true`
- **Note**: The logo is automatically suppressed when stdout is not a terminal (e.g. when piped to a pager like `bat` or redirected to a file), regardless of this setting.

### `ascii_only`
Forces text-only ASCII logo display.
- **Value**: Boolean (`true` or `false`)
- **Default**: `false`

### `logo`
Overrides the auto-detected distribution logo.
- **Value**: String — supported values: `"arch"`, `"debian"`, `"fedora"`, `"nixos"`, `"ubuntu"`, `"pop"`, `"manjaro"`, `"endeavouros"`, `"opensuse"`, `"mx"`, `"linuxmint"`, `"kali"`, `"zorin"`, `"garuda"`, `"macos"`, `"windows"` (falls back to Tux for unknown values)
- **Default**: Detected distro name

### `weather_location`
Location for the `weather` field lookup.
- **Value**: String — city name (`"London"`), US ZIP code (`"10001"`), or lat/lon (`"48.8566,2.3522"`). Can also be set via `--weather-location` on the CLI.
- **Default**: Auto-detected from IP address via ipinfo.io

### `weather_unit`
Temperature unit for the `weather` field.
- **Value**: `"fahrenheit"` or `"celsius"`. Can also be set via `--weather-unit` on the CLI.
- **Default**: `"fahrenheit"`

### `fields`
An ordered list of details to retrieve and display. Leaving this empty or omitting it shows all.
- **Value**: Array of strings. Available fields:
  - `os`, `kernel`, `host`, `domain` *(DNS domain name; `--long` and above)*, `chassis`, `init`, `locale`, `arch`
  - `cpu`, `cpu-freq`, `cpu-cache`, `cpu-usage`, `gpu`, `motherboard`, `bios`, `bootmgr`, `display`
  - `audio`, `camera`, `memory`, `phys-mem` *(Linux: requires root/sudo)*, `swap`, `uptime`, `procs`, `load`, `disk`, `phys-disk`, `temp`
  - `net`, `wifi`, `bluetooth`, `battery`
  - `shell`, `editor`, `terminal`, `terminal-font`, `terminal-size`, `desktop`, `wm`
  - `dns`, `domain-search` *(per-interface search domains via resolvectl; full mode only)*
  - `theme`, `icons`, `cursor`, `font`, `gamepad` *(full mode only)*
  - `users`, `packages`, `weather` *(requires network; full mode only by default)*

---

## Theming

### Built-in Themes
- **auto**: Detects light/dark preference from the system. On Linux, reads GTK 3 settings (`gtk-3.0/settings.ini`) for GNOME, or `kdeglobals` window background luminance for KDE/Plasma. Falls back to `neutral` when running over SSH/mosh or when no preference is detected. On macOS, reads the Aqua appearance preference. On Windows, reads the `AppsUseLightTheme` registry value.
- **neutral**: Balanced clean output (cyan labels).
- **dark** / **light**: Standard high-contrast modes.
- **catppuccin-latte** / **frappe** / **macchiato** / **mocha**: Soft pastel color palettes.
- **solarized-dark** / **solarized-light**: Popular low-contrast solarized color schemes.

### Custom Themes
You can customize colors by setting `theme = "custom"` and defining the `[custom_theme]` block:

```toml
[custom_theme]
label_color = "bright_cyan"
value_color = "#cdd6f4"
accent_color = "bright_green"
title_color = "bright_yellow"
separator_color = "bright_black"
```

Color values can be standard terminal color names (e.g., `red`, `bright_cyan`) or hex triplet codes (`#RRGGBB`).
