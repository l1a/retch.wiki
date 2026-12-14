# Configuration & Theming

`retch` is highly configurable — which fields are queried, how they're colored, and
what CLI defaults apply are all driven by a single `config.toml`.

## Config file

`retch` reads `config.toml` from a `retch` folder in your platform's config directory:

| Platform | Path |
|---|---|
| Linux | `$XDG_CONFIG_HOME/retch/config.toml`, or `~/.config/retch/config.toml` when `XDG_CONFIG_HOME` is unset (the XDG Base Directory spec) |
| macOS | `~/Library/Application Support/retch/config.toml` |
| Windows | `%APPDATA%\retch\config.toml` |

Before v0.20.11 these docs said `~/.config/retch/` on every platform. On macOS and Windows a
file there is **not read**; move it to the path above.

No file is created on its own. All keys are optional; CLI flags take precedence over config
file values.

```bash
retch --write-config       # write a fully-commented default config to the default path
retch --generate-config    # print the same template to stdout instead
retch --merge-config       # add any missing keys (as comments) to an existing config
retch --print-config       # print resolved config, include chain, logo resolution, and warnings
retch --check-config       # validate config files/keys/fields/theme/logo_path (non-zero on error)
```

### Top-level keys

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `theme` | string | `"auto"` | Active color scheme. See [Theming](#theming) below for values. |
| `include` | string or array of strings | *(none)* | Other TOML files merged into this config. Relative paths resolve against the including file's directory. Included tables are deep-merged left-to-right as a base; keys in the including file then overlay them. Nested includes are allowed (depth capped at 8). Missing paths and include cycles are errors. See [Included theme files](#included-theme-files). |
| `include_optional` | string or array of strings | *(none)* | Like `include`, but silently skips missing (`NotFound`) files instead of erroring. Optional includes merge after required `include` entries and before the including file's own keys; directories, invalid TOML, permission errors, and cycles still fail. See [Included theme files](#included-theme-files). |
| `color` | string | `"auto"` | When to use colour: `"auto"`, `"always"`, or `"never"`. Overrides `NO_COLOR` and `TERM=dumb`; overridden by `--color`. See [Turning colour off (and on)](#turning-colour-off-and-on). |
| `show_logo` | boolean | `true` | Show the distro logo. Automatically suppressed when stdout isn't a terminal (e.g. piped or redirected), regardless of this setting. Overridden by `--show-logo` / `--no-logo`. |
| `ascii_only` | boolean | `false` | Force text-only ASCII logo, even when graphical protocols (Kitty/iTerm2/Sixel) are supported. Overridden by `--ascii-logo` / `--no-ascii-logo`; before v0.20.12 the config key was ignored and only the flag worked. |
| `chafa` | boolean | `false` | Draw the logo as Chafa symbols (needs `chafa` installed), even when an image protocol is available. Overridden by `--chafa-logo` / `--no-chafa-logo`. |
| `logo` | string | detected distro | Override the auto-detected logo (`arch`, `debian`, `fedora`, `nixos`, `ubuntu`, `pop`, `manjaro`, `cachyos`, `silverblue`, `kinoite`, `bazzite`, `alpine`, `void`, `gentoo`, `rocky`, `alma`, `freebsd`, `steamos`, `retch`, `macos`, `windows`, etc., or any custom logo stem from your logo data directories; falls back to Tux). For a custom image, set `logo_path`, put a `logo.png` next to `config.toml`, or place `<id>.<ext>` in a logo data directory. |
| `logo_path` | string | *(none)* | Path to a custom logo file (PNG/image or `.txt`/`.asc`/`.ansi` ASCII art). Supports `~/` and resolves relative paths against the defining config file. Overridden by `--logo-path`. |
| `logo_position` | string | `"right"` | Placement relative to system information: `"right"`, `"left"`, or `"top"`. Overridden by `--logo-position`. |
| `show_bars` | boolean | `true` in `--watch`, `false` otherwise | Show inline percentage progress bars on `memory`, `swap`, `disk`, `battery`, `cpu-usage`, `gpu-usage`, and `npu-usage`, plus rolling 8-sample Unicode sparklines in `--watch`. Explicit `show_bars = false` disables bars in `--watch` too; overridden by `--bars` / `--no-bars`. |
| `mode` | string | `"standard"` | Default output mode: `"short"`, `"standard"` (`"default"`), `"long"`, or `"full"`. Overridden by `--mode`, `--short`, `--long`, or `--full`. |
| `format` | string | `"text"` | Default output format: `"text"`, `"json"` (pretty), `"jsonl"` (compact single-line NDJSON), `"markdown"` (sanitized GFM table), or `"raw"` (bare unstyled line-per-value output). Overridden by `--format`, `--json`, `--markdown`, or `--raw`. |
| `sections` | boolean | `false` | Group output fields under themed section dividers (`System`, `Hardware`, `Peripherals`, `Power`, `Memory`, `Processes`, `Storage`, `Sensors`, `Network`, `Environment`), omitting empty sections. Overridden by `--sections` / `--no-sections`. |
| `weather_location` | string | auto-detected via IP | City name, US ZIP code, airport code, `"lat,lon"` or `"~landmark"`; shown as written. Equivalent to `--weather-location`. |
| `weather_unit` | string (enum) | `"fahrenheit"` | Typed unit enum: `"fahrenheit"` (`"f"`) or `"celsius"` (`"c"`), accepting uppercase/title-case aliases; invalid or padded values fail at parse time. Overridden by `--weather-unit` (case-insensitive). |
| `offline` | boolean | `false` | Skip network lookups (`public-ip`, `weather`) by default. Overridden by `--offline` / `--online` (`--no-offline`). |
| `private` | boolean | `false` | Redact or omit identifying details (`host`, `user`, local/public IPs, Wi-Fi SSID, DNS domains, weather location, home paths). Overridden by `--private` (`--redact`) / `--no-private` (`--no-redact`). |
| `temp_unit` | string (enum) | `"celsius"` | Temperature unit for hardware `temp` sensors: `"celsius"` (`"c"`) or `"fahrenheit"` (`"f"`). Overridden by `--temp-unit` (case-insensitive). |
| `fields` | array of strings | all fields | Explicit ordered list of fields to display (controls order when non-empty; omit/empty uses the active mode's canonical order). See [Fields](#fields) below. |
| `exclude_fields` | array of strings | `[]` | Fields to omit from the active mode or `config.fields` list (`--exclude-fields` overrides for CLI `--fields`). |

Unrecognized top-level keys, `[custom_theme]` keys, and unknown `--fields` / `--exclude-fields` entries emit non-fatal *"did you mean …?"* suggestions to stderr without aborting.

### Output formats, sections & `--watch`

- **JSON & JSONL (`--json`, `--format json`, `--format jsonl`)**: Structured output preserving canonical or explicit field order (`OrderedObject`) with ANSI escapes stripped, governed by the frozen Draft 2020-12 schema at [`docs/json-schema.json`](https://github.com/l1a/retch/blob/main/docs/json-schema.json) (all 79 canonical fields). `--format jsonl` (and `--watch --json`) emits compact single-line JSON (NDJSON).
- **Raw (`--raw`, `--format raw`)**: Emits bare unstyled values (one line per value, no labels, logos, or ANSI escapes) for scripts and status bars.
- **Markdown (`--markdown`, `--format markdown`)**: Renders a sanitized GitHub-Flavored Markdown table (`\| Field \| Value \|`) for bug reports and notes, escaping `\` and `\|`, stripping ANSI/control sequences, skipping color swatches (`colors`), and honoring `--private` and `--sections` (`### <Section>` headings).
- **Config diagnostics (`--print-config`, `--check-config`)**: Prints the resolved merged configuration, `include` / `include_optional` chain, non-intrusive logo resolution, and validation warnings without running system probes (`--json` / `--format jsonl` supported). `--check-config` exits non-zero when any warning or parse error is detected.
- **Symmetric negating CLI flags**: Every boolean config key has a mutually exclusive CLI pair so scripts can override `config.toml` in either direction: `--show-logo` / `--no-logo`, `--ascii-logo` / `--no-ascii-logo`, `--chafa-logo` / `--no-chafa-logo`, `--bars` / `--no-bars`, `--sections` / `--no-sections`, `--offline` / `--online` (`--no-offline`), and `--private` (`--redact`) / `--no-private` (`--no-redact`).
- **Sections (`--sections`, `sections = true`)**: Groups terminal rows under themed `── <Section> ──` dividers (contiguous across `CANONICAL_DISPLAY_ORDER`, with `wifi` and `bluetooth` placed under `Network`), omitting any section that emits no rows.
- **Live refresh (`-w, --watch [SECS]`)**: When invoked without an explicit mode or field list (`--fields`, `--short`/`--long`/`--full`/`--mode`, `config.fields`, or `config.mode`), bare `--watch` defaults to a curated 23-field `telemetry` live preset (`host`, `os`, `cpu`, `gpu`, `npu` factual context cached after tick 1 plus live-updating telemetry), while still honoring `--exclude-fields` and `config.exclude_fields`. Caches static hardware descriptors and external network lookups (`weather`, `public-ip`) across ticks while carrying cross-tick `CollectState` counter baselines (CPU, `top`, `disk-io`, `net-io`, `npu-usage`) for fast refreshes and full-interval averages without repeated baseline waits. Enables inline percentage progress bars and rolling 8-sample Unicode sparklines by default (disable with `--no-bars` or `show_bars = false`; one-shot runs stay off by default). Defers alternate-screen entry until the first frame completes, buffers full text and graphical frames before writing, wraps TTY updates in DEC Mode 2026 synchronized frames with line-tail erasures (`\x1b[K` / `\x1b[J`) instead of whole-screen clears in text mode (and deletes prior Kitty placements on graphical redraws or when scrolling off a graphical logo), clips output to the terminal height with viewport scrolling (`↑`/`↓`, `j`/`k`, `PgUp`/`PgDn`, `Space`/`b`/`u`/`d`, `Home`/`End`, `g`/`G`) and `SIGWINCH` reflow, shows an interactive TTY status footer (including `lines X-Y/Z` when taller than the viewport) with `p` (pause/resume), `r` (force full refresh), `m` (cycle live-only presets: `telemetry` 23 → `detailed` 32 → `compact` 14, preserving any explicit initial mode or `--fields` in the loop), and `q`/`Q`/`Ctrl+C` (quit), restores cursor/screen/input state on exit (including `SIGTERM`), and streams single-line NDJSON when paired with `--json` or `--format jsonl`.

### Per-distro & custom logo directories

Alongside `--logo-path` / `logo_path` and a legacy `logo.png` next to `config.toml`, `retch` discovers per-distro overrides and new custom distro logos (`<id>.png`, `.webp`, `.jpg`, `.jpeg`, `.gif`, `.bmp`, `.ico` for images; `<id>.txt`, `.asc`, `.ansi` for ASCII/ANSI art) in platform logo directories, searched highest-priority first:

| Platform | User directory (first) | System directories |
|---|---|---|
| Linux / BSD | `$XDG_DATA_HOME/retch/logos` (default `~/.local/share/retch/logos`) | `$XDG_DATA_DIRS` `<dir>/retch/logos` (default `/usr/local/share/retch/logos`, `/usr/share/retch/logos`) |
| macOS | `$XDG_DATA_HOME/retch/logos` (if absolute), then `~/Library/Application Support/retch/logos` | `$XDG_DATA_DIRS` `<dir>/retch/logos` or `/Library/Application Support/retch/logos` |
| Windows | `%APPDATA%\retch\logos` | `%PROGRAMDATA%\retch\logos` |

- **Detection & precedence**: On Linux/BSD, distro detection checks `VARIANT_ID` before `ID` / `ID_LIKE` in `/etc/os-release` so immutable variants (e.g. `silverblue`, `kinoite`, `bazzite`) match automatically. Overall resolution order is: `--logo-path` / `logo_path` > legacy `logo.png` next to `config.toml` > user logo directory > system logo directories > built-in embedded logo > `tux` fallback (including any `tux.*` in data directories). Within a logo stem directory pair, a higher-priority ASCII override is not shadowed by a lower-priority built-in PNG.
- **External ASCII formats & discovery**: Text files support plain text, raw SGR ANSI escapes (non-SGR/OSC sequences stripped safely), and Fastfetch `${1}`..`${9}` / `$1`..`$9` color placeholders (when no raw escapes are present). Discovered overrides and custom IDs appear in `retch --list-distros` and `retch --print-logos` and can be selected directly with `--logo <id>` / `logo = "<id>"`.

### Fields

When `fields` / `--fields` is non-empty it selects **and orders** the displayed fields while preserving the active mode's detail level (`cpu-usage`, multi-mount `disk`, consolidated vs raw `temp`, expanded `net`). Leave it empty or omit it to show everything the active [output mode](How-It-Works) supports in canonical display order.

| Field | Notes |
|---|---|
| `os`, `kernel`, `host`, `domain`, `chassis`, `init`, `locale`, `arch` | `domain` (DNS domain name) shown in `--long` and above |
| `cpu`, `cpu-freq`, `cpu-cache`, `cpu-usage`, `gpu`, `gpu-usage`, `npu`, `npu-usage`, `motherboard`, `bios`, `bootmgr`, `security`, `display` | `npu` (standard mode and above, silently omitted when absent) reads Linux `/sys/class/accel/accel*` (`vbnv`, PCI table, udev, Device Tree), macOS IOKit `H11ANEIn` (Apple Neural Engine), and Windows SetupAPI `ComputeAccelerator`. `npu-usage` (`--long` and above, silently omitted on Windows or when absent/unsupported) reads macOS unprivileged `IOReport` `RTBuddy(ANE)` residency and Linux `intel_vpu` sysfs `npu_busy_time_us` or `amdxdna` DRM `fdinfo` `drm-engine-npu`. `cpu-usage` and `gpu-usage` are `--long` and above: `cpu-usage` subtracts retch's own CPU time; `gpu-usage` reads Linux sysfs/NVML (respecting D3cold runtime suspend), macOS IOKit `IOAccelerator`, and Windows `nvml.dll`. `security` covers Secure Boot, SELinux/AppArmor, and root LUKS/dm-crypt on Linux, SIP/FileVault on macOS, and Secure Boot/HVCI/BitLocker on Windows. |
| `vulkan`, `opengl`, `opencl`, `codec` | Graphics/compute API versions and hardware video decode/encode codecs (`--full`), on Linux, Windows and macOS (`codec` via VA-API, VideoToolbox, Media Foundation). `vulkan` and `opencl` gained Windows support in v0.12.0 and `opengl` in v0.13.0; all three gained macOS support in v0.15.0. OpenGL needs a context to read a version from, and each platform needs a different mechanism: Linux uses headless EGL, Windows uses WGL on a window that is created hidden and never shown, macOS uses CGL and needs no window at all. On macOS the CGL **profile** decides the version — a core profile reports `4.1 Metal - 90.5` where the legacy profile reports `2.1` on the same machine — and `vulkan` is normally absent, since macOS ships no Vulkan and it exists only via MoltenVK. `opencl` reports `no device enabled` when a platform advertises a version but exposes no usable device — the normal state for Mesa's rusticl until `RUSTICL_ENABLE` is set, and a case fastfetch reports as simply working |
| `tpm` | `--long` and above, Linux, Windows (v0.20.32) and macOS (v0.21.0). TPM specification version (`2.0`, `1.2`) from `/sys/class/tpm` on Linux and `Tbsi_GetDeviceInfo` (`tbs.dll`) on Windows; Secure Enclave presence via IOKit `AppleSEPManager` (`Apple Silicon Security` on Apple Silicon, `Apple T2 Security` on Intel Macs with a T2 chip) on macOS. Omitted when no TPM or Secure Enclave is present |
| `keyboard`, `mouse` | `--long` and above, Linux, macOS (v0.16.0) and Windows (v0.20.32). Connected keyboards and pointing devices (mice, touchpads, tablets), de-duplicated by name. Linux reads `/proc/bus/input/devices` and classification is exclusive: a device paired through a Logitech Unifying/Bolt receiver has a merged capability set that is identical for a keyboard and a mouse, so those are resolved via the HID++ battery `model_name` and, failing that, listed in **neither** field rather than the wrong one. **macOS and Windows do not have that ambiguity** — macOS publishes one IOKit `IOHIDDevice` per HID interface (usage page 1, usage 6 = keyboard, usage 2 = mouse), and Windows enumerates `GUID_DEVCLASS_KEYBOARD` and `GUID_DEVCLASS_MOUSE` via SetupAPI (preferring the USB/HID `DEVPKEY_Device_BusReportedDeviceDesc` string over generic `HID Keyboard Device` / `HID-compliant mouse` descriptions when non-generic) — see [Compared to fastfetch and neofetch](Compared-to-fastfetch-and-neofetch#keyboard-and-mouse-classification) |
| `brightness`, `power-adapter`, `power-profile`, `login-manager` | `--long` and above, Linux, macOS and Windows. `power-profile` (`power`) reports ACPI `platform_profile` / EPP on Linux, Low Power Mode on macOS (`NSProcessInfo`), and active power scheme/overlay on Windows. **Linux**: backlight percentage from `/sys/class/backlight`; AC adapter name + connection state from `/sys/class/power_supply` (`Mains`); active display manager resolved from `display-manager.service`. **macOS**: `AppleARMBacklight` / `IOMobileFramebuffer` brightness, adapter wattage from `IOPSCopyExternalPowerAdapterDetails` (omitted on battery), and `Login Window`. **Windows**: `\\.\LCD` brightness (`IOCTL_VIDEO_QUERY_DISPLAY_BRIGHTNESS`), `GetSystemPowerStatus` AC state, and `LogonUI.exe` version |
| `player`, `media` | `--long` and above. Active media player name + playback status (`player`, e.g. `Spotify (Playing)`, `VLC media player`, `Chromium (Playing)`) and currently playing track artist + title (`media`, e.g. `Artist - Title`). 100% native with zero subprocess forks: Windows uses WinRT COM (`GlobalSystemMediaTransportControlsSessionManager`), Linux uses direct Unix socket D-Bus (`org.mpris.MediaPlayer2`), and macOS uses Objective-C runtime FFI (`SBApplication`) |
| `audio`, `camera`, `memory`, `phys-mem`, `swap`, `uptime`, `procs`, `load`, `disk`, `phys-disk`, `temp` | `phys-mem` on Linux reads `/run/udev/data/+dmi:id` unprivileged first and falls back to `dmidecode` as root (DMI memory tables); on Windows both read native Win32 APIs — `phys-mem` the SMBIOS table via `GetSystemFirmwareTable`, `phys-disk` the storage IOCTLs — with no PowerShell and no elevation (since v0.3.46/v0.3.47). On Linux, `phys-mem` shows the module's actual running speed alongside its rated speed when they differ, e.g. `4800 MT/s (rated 6000 MT/s)` — common when XMP/EXPO isn't enabled. The `memory` field displays as `Memory Usage:` (renamed from `Memory:` for clarity against `Phys Mem:`); the `memory` field key is unchanged. |
| `disk-io`, `net-io` | `--long` and above, Linux, Windows and macOS (added in v0.10.0; Windows in v0.11.0; macOS in v0.14.0). Throughput **rates** in bytes per second: `disk-io` per physical whole disk from `/proc/diskstats` on Linux, `IOCTL_DISK_PERFORMANCE` on Windows and the IOKit `IOBlockStorageDriver` `Statistics` dictionary on macOS (partitions excluded — their traffic is already counted against the parent device; Windows names drives `PhysicalDrive0`, macOS names them `disk0`), `net-io` per interface from `/sys/class/net/*/statistics` on Linux, `GetIfTable2` on Windows and `sysctl(NET_RT_IFLIST2)` on macOS — **not** `getifaddrs`, whose counters are 32-bit and wrap every 4 GiB —, reporting the default-route interface when it is known and otherwise every non-loopback interface that moved data. On Windows the NDIS lightweight-filter rows — which repeat an adapter's own counters under names like `Wi-Fi-QoS Packet Scheduler-0000` — are excluded, so an adapter is counted once. Neither needs PowerShell or elevation. A rate needs two samples and an interval, and retch takes them **around its own concurrent probe scope** rather than sleeping for one — so these fields add no measurable wall-clock in `--long`/`--full`, where fastfetch's equivalent modules cost a full second. The consequence is that the window varies by mode (~0.4 s in `--long`, seconds in `--full`), so the figure is the average rate over the run, not an instantaneous one. Requesting one on its own (`retch --fields disk-io`) leaves no window, so it is topped up to ~100 ms — the only case where either field costs anything |
| `btrfs`, `zpool` | `--long` and above. `btrfs` (label + used/allocated space) is Linux only; `zpool` (pool allocation + health) is Linux/macOS, empty if `zpool` isn't installed |
| `net`, `wifi`, `bluetooth`, `battery` | |
| `shell`, `editor`, `terminal`, `terminal-font`, `terminal-size`, `desktop`, `wm` | |
| `wm-theme`, `wallpaper`, `terminal-theme` | full mode only. `wm-theme` detects window decoration/frame theme (KWin, Xfwm4, Openbox, Fluxbox, IceWM, GTK/Mutter, Aqua, Windows themes); `wallpaper` detects the active desktop background path. On Linux it prefers the current DE (GNOME, KDE Plasma, XFCE, COSMIC, LXQt, LXDE) and live wallpaper daemons (Noctalia, `swww`/`awww`, `hyprpaper`, `wpaperd`, per-output `swaybg`/`wbg`/`mpvpaper`) over leftover files from another session, then Sway's config, then Feh/Nitrogen on X11. `wpaperd` 1.0 is read from `config.toml` only — a leftover pre-1.0 `wallpaper.toml` is used when that file is absent — unmatched outputs take `[default]`/`[any]`, and every per-output cmdline daemon is included. macOS uses AppKit; Windows uses the registry; `terminal-theme` detects active color scheme / palette name or background/foreground colors (Kitty, Alacritty, WezTerm, Foot, Rio, Ghostty, Zellij, Windows Terminal, Konsole, Ptyxis, iTerm2, Apple Terminal) |
| `dns`, `domain-search` | `dns` reads `/etc/resolv.conf` on Linux and `GetAdaptersAddresses` on Windows — natively since v0.11.2, replacing a PowerShell spawn that was the slowest field in `--long` there; IPv4 nameservers only on Windows. **On macOS since v0.17.1 it reads the default route's own network service via SystemConfiguration, deliberately *not* `/etc/resolv.conf`** — that file is configd's legacy compatibility view of the *merged* resolver, so on a host with a split-tunnel VPN it names the VPN's nameserver even when the VPN is not the default route (measured: resolv.conf `100.101.255.254` / `netbird.cloud` against the default route's `10.10.1.1` / `lan`). `domain-search` (per-interface search domains via `resolvectl`) is full mode only, and on macOS deliberately keeps reporting the *merged* search list, because that genuinely is what the machine searches |
| `theme`, `icons`, `cursor`, `font`, `gamepad` | full mode only except `font` |
| `users`, `packages`, `weather` | `weather` requires network access; full mode only by default. `packages` reads the RPM SQLite database read-only (`immutable=1`) on Fedora/RHEL, so it no longer needs root as of v0.6.18 |

### Example config

```toml
theme = "catppuccin-mocha"
# color = "auto"
show_logo = true
ascii_only = false
logo = "pop"

[custom_theme]
label_color = "bright_cyan"
value_color = "#cdd6f4"
accent_color = "bright_green"
title_color = "bright_yellow"
separator_color = "bright_black"

# weather_location = "London"
# weather_unit = "celsius"

fields = [
    "host", "os", "kernel", "cpu", "gpu", "memory", "disk", "net",
]
```

---

## Theming

### Built-in themes

| Theme | Description |
|---|---|
| `auto` (default) | Follows system dark/light preference. Linux: GTK 3 `settings.ini` for GNOME, or `kdeglobals` background luminance for KDE/Plasma; falls back to `neutral` over SSH/mosh or when no preference is detected. macOS: Aqua appearance preference. Windows: `AppsUseLightTheme` registry value. |
| `neutral` | Balanced clean output (cyan labels). |
| `dark` / `light` | Standard high-contrast modes. |
| `catppuccin-latte` / `-frappe` / `-macchiato` / `-mocha` | Soft pastel palettes. |
| `solarized-dark` / `solarized-light` | Popular low-contrast Solarized schemes. |

### Custom themes

Set `theme = "custom"` and define `[custom_theme]`:

```toml
[custom_theme]
label_color = "bright_cyan"
value_color = "#cdd6f4"
accent_color = "bright_green"
title_color = "bright_yellow"
separator_color = "bright_black"
```

Color values accept standard terminal color names (`red`, `bright_cyan`, ...) or hex
triplets (`#RRGGBB`).

### Included theme files

Use `include_optional` (or `include` when the fragment must exist) when another program
should own the color fragment (for example a Noctalia template that rewrites palette hex
values on wallpaper change) without fighting over the rest of `config.toml`:

```toml
# ~/.config/retch/config.toml  (stable; chezmoi-managed if you like)
include_optional = "themes/noctalia.toml"
show_logo = true
# fields, weather_*, etc.
```

```toml
# ~/.config/retch/themes/noctalia.toml  (rewritten by the theme engine)
theme = "custom"

[custom_theme]
label_color = "#89b4fa"
value_color = "#cdd6f4"
accent_color = "#a6e3a1"
title_color = "#f9e2af"
separator_color = "#6c7086"
```

Missing files listed in `include_optional` are skipped cleanly so `retch` falls back to
your remaining `config.toml` settings with no stub file needed, while non-`NotFound` errors
(invalid TOML, directories, permission errors, or cycles) still fail loudly. Required
`include` paths still error when missing. Both keys also accept arrays (`include_optional =
["base.toml", "themes/noctalia.toml"]`); required `include` files merge first left-to-right,
then `include_optional` files left-to-right, and the including file overlays everything
last. Absolute paths are accepted.

Passing `--theme <name>` on the CLI (for any built-in theme other than `"custom"`) skips
`[custom_theme]` overrides so you can still preview built-in themes when an included theme
fragment is active; pass `--theme custom` to force the configured `[custom_theme]` colors.

### Turning colour off (and on)

Colour is controlled by `--color <WHEN>` on the command line (since v0.18.0) or `color = "<WHEN>"` in `config.toml` (since v0.21.8), with precedence `--color` > `config.toml` `color` > `auto`:

| `WHEN` | Behaviour |
|---|---|
| `auto` (default) | Colour only when stdout is a terminal, `NO_COLOR` is unset or empty, **and** `TERM` is not `dumb`. Piped, redirected, or dumb-terminal output is plain text. |
| `always` | Always colour, even in a pipe, under `TERM=dumb`, or with `NO_COLOR` set — e.g. `retch --color always \| less -R`. |
| `never` | Never colour. |

`NO_COLOR` follows [no-color.org](https://no-color.org): any non-empty value turns colour
off under `auto`; `NO_COLOR=` (empty) does not, and explicit `color = "always"` in
`config.toml` (or `--color always`) overrides it. Under `TERM=dumb`, `auto` turns colour
off **and** disables graphical terminal logo protocols (Kitty, iTerm2, Sixel) and TTY
queries.

With colour off, the ASCII logo is printed without colour and a Chafa logo falls back to
the ASCII one (Chafa art is drawn with colour). Kitty, iTerm2 and Sixel image logos are
pictures rather than coloured text, so they still appear under `--color never` or
`NO_COLOR` (when `TERM` is not `dumb`). Before v0.18.0 retch coloured its output even when
piped, so scripts had to strip ANSI escapes themselves.
