# Workspace Architecture

`retch` is structured as a Cargo workspace to keep the codebase modular, clean, and reusable.

## Repository Layout

```
.
├── Cargo.toml            # Root workspace config
├── Cargo.lock
├── Justfile              # Command runner scripts
├── README.md
├── docs/                 # Manual pages & documentation
├── assets/logos/         # Distro ASCII logo text files (loaded via include_str!)
├── src/                  # retch-cli source code
│   ├── cli.rs            # Clap arguments and flags
│   ├── config.rs         # TOML parsing & merge logic
│   ├── display.rs        # Output formatting and rendering
│   ├── fields.rs         # Field registry: single source of truth for fields + output strata
│   ├── logo.rs           # Logo rendering (Kitty/iTerm2/Sixel/Chafa/ASCII)
│   ├── theme.rs          # Theme definitions and color resolution
│   └── main.rs           # Entry point and config creation
└── crates/
    └── sysinfo/          # retch-sysinfo subcrate (standalone library)
        ├── Cargo.toml
        ├── build.rs        # Propagates macOS framework link directives to final linker
        └── src/
            ├── lib.rs          # Public API surface
            ├── fetch.rs        # Parallel scoped-thread fetching pipeline + SystemInfo struct
            ├── gpu.rs          # GPU detection and PCI ID lookup
            ├── display.rs      # Display detection and EDID parsing
            ├── network.rs      # Network interfaces, IP resolution, and Wi-Fi
            ├── audio.rs        # Audio server and device detection
            ├── bluetooth.rs    # Bluetooth controller state and connected devices
            ├── battery.rs      # Cross-platform battery implementation
            ├── camera.rs       # Camera and webcam detection
            ├── disk.rs         # Physical disk model, size, and type detection
            ├── gamepad.rs      # Gamepad and joystick controller detection
            ├── input.rs        # Keyboard and pointing-device detection
            ├── io.rs           # Disk and network I/O throughput sampling
            ├── media.rs        # Active media player and currently playing track detection
            ├── memory.rs       # Physical RAM slot detection (type, speed, capacity)
            ├── packages.rs     # Installed package count detection
            ├── motherboard.rs  # Motherboard / system model detection
            ├── bios.rs         # BIOS / firmware version detection
            ├── shell.rs        # Shell detection and version querying
            ├── wm.rs           # Window manager detection via /proc scan
            ├── theme.rs        # UI theme, icon, cursor, and font detection
            ├── terminal.rs     # Terminal emulator detection, font config, and size
            ├── macos_ffi.rs    # macOS native framework FFI (CoreFoundation, IOKit, CoreAudio, CoreGraphics)
            ├── win_reg.rs      # Windows registry helpers (shared, Windows-only)
            └── win_setupapi.rs # Windows SetupAPI device enumeration (shared, Windows-only)
```

## Cargo Workspace

The root `Cargo.toml` specifies the workspace members:

```toml
[workspace]
members = [
    ".",
    "crates/sysinfo",
]
```

### 1. `retch-cli` (Root Package)
The main binary command-line interface. It handles terminal detection, configuration parsing, logo rendering, and output formatting. All system information fetching and hardware detection logic lives in `retch-sysinfo`.

Layout and logo geometry live in two places, and both are deliberately structured as pure functions so they can be tested without a terminal:

- **`src/display.rs`** — `plan_layout()` decides side-by-side vs. stacked and returns two *separate* numbers: `text_column_width` (the wrap width for field lines beside the logo, clamped to 45–65) and `logo_column` (`terminal width − logo width`, i.e. flush against the right margin). Collapsing them into one value is what made the logo drift inward before v0.9.2. `compose_side_by_side_row()` builds a single rendered row from an info line, a logo line and the logo column. It is a free function rather than inline code in the render loop for a specific reason: `display()` previously carried a local `visible_len` closure that **shadowed** the module-level function of the same name, so the layout silently used an older character-counting implementation while the module function — and its unit tests — measured columns. A free function cannot be shadowed by a local binding in another function's body.
- **`src/logo.rs`** — `fit_logo_cells()` is the single source of truth for a graphical logo's cell footprint. The same result feeds the protocol escape (Kitty `c=`/`r=`, iTerm2 `width=`/`height=`, the Sixel resize target) *and* `plan_layout`, so the reserved area and the drawn area cannot disagree. It rounds up at both the pixel and the cell step, so the reservation is never smaller than the image actually drawn.

`visible_len()` measures **terminal columns**, not characters, via the `unicode-width` crate (a direct dependency of `retch-cli` with no transitive dependencies of its own). Every layout number in `display.rs` is denominated in columns, so a double-width glyph in a field value — a CJK track title from `media`/`player`, for instance — must count as two.

The set of displayable fields — and which output mode (`--short`, standard, `--long`, `--full`) each one appears in — is defined once in `src/fields.rs` as a `FIELDS` table keyed by canonical field name and least-verbose `Mode`. The collection allow-list (`main.rs`), the display allow-list (`display.rs`), and the commented `fields = [...]` block in the generated config (`main.rs` / `config.rs`) all derive from it via `fields::fields_for(mode)` and `fields::config_fields_block()`, so they can no longer drift apart. A guardrail test additionally asserts every field is documented in `README.md` and the man page.

### 2. `crates/sysinfo` (`retch-sysinfo`)
The core system information library. All hardware detection and slow external queries live here, executed concurrently using `std::thread::scope`. Each subsystem is isolated in its own module.

- **`fetch.rs`**: Parallel fetching pipeline. Spawns scoped threads for all slow queries and collects results into `SystemInfo`. Exposes `CollectOptions` to decouple collection from the CLI argument parser, making the library usable without `clap`.
- **`gpu.rs`**: GPU detection across Linux (`/proc`, `/sys`, PCI ID database lookup), macOS (IOKit `AGXAccelerator`/`IOPCIDevice` via native FFI), and Windows (WMI/registry).
- **`display.rs`**: Display detection and EDID parsing. On Linux, reads `/sys/class/drm` and raw EDID bytes directly, falling back to `xrandr`. Parses monitor names, preferred resolutions, refresh rates, and serial numbers from EDID Detailed Timing Descriptor (DTD) blocks.
- **`network.rs`**: Network interface detection, IP resolution, Wi-Fi, DNS, and domain names. Detects the active interface and local IP via `/proc/net/route` (Linux native) or platform routing commands, fetches the public IP, builds the formatted interface list with per-interface IPv4/IPv6 addresses, detects the connected Wi-Fi SSID and link rate via `iw` (Linux), CoreWLAN `CWInterface` Obj-C runtime FFI with `/usr/sbin/ipconfig getsummary` fallback (macOS), or `netsh` (Windows), and parses configured DNS nameservers from `/etc/resolv.conf` (Linux/macOS) or `Get-DnsClientServerAddress` (Windows). Also parses the DNS domain name (from the `domain` or first `search` directive in `/etc/resolv.conf`) and per-interface search domain lists (from `resolvectl status`). On macOS, only TX rate is available from `CWInterface.transmitRate`; macOS 10.15+ Location Services restrictions mean `CWInterface.ssid` returns nil without authorization — see `macos_ffi::get_wifi_info` for the full fallback chain.
- **`audio.rs`**: Audio server and device detection. On Linux, scans the process list for PipeWire/PulseAudio and reads hardware card names from `/proc/asound` codec files. On macOS, queries device names via CoreAudio `AudioObjectGetPropertyData` FFI. On Windows, queries `wmic Win32_SoundDevice`.
- **`bluetooth.rs`**: Bluetooth controller state and connected device detection. On Linux, reads `/sys/class/bluetooth` sysfs entries, resolves adapter hardware via USB (`/usr/share/hwdata/usb.ids`) and PCI ID databases, and queries connected devices via `bluetoothctl`. On macOS, reads power state and chipset from `IOBluetoothHCIController` via IOKit FFI. On Windows, spawns nothing: power state comes from the `bthserv` service via the Service Control Manager, and the adapter name and connected devices from SetupAPI. Connected devices are found by reading `System.Devices.Connected` on each Bluetooth device node, which covers Bluetooth Low Energy peripherals as well as classic ones — the previous `bthprops` (`BluetoothFindFirstDevice`) approach was BR/EDR-only and silently omitted every LE mouse, keyboard and headset (fixed in v0.10.2). A dual-mode device enumerates once per transport and is de-duplicated by address.
- **`battery.rs`**: Cross-platform battery statistics — reads `/sys/class/power_supply/` on Linux, reads the `AppleSmartBattery` IOKit service via native FFI on macOS, and queries WMI/Win32 API on Windows.
- **`camera.rs`**: Camera and webcam detection. Reads `/sys/class/video4linux` on Linux, enumerates USB UVC devices (`bInterfaceClass = 0x0E`) via IOKit FFI on macOS, and queries PnP devices on Windows. Filters out IR/depth cameras.
- **`disk.rs`**: Physical disk detection. On Linux, enumerates `/sys/class/block/`, skipping partitions and virtual devices, reading model from `device/model`, size from `size` (512-byte sectors), and type from `queue/rotational` (0=SSD/NVMe, 1=HDD). On macOS, spawns `diskutil list -plist` (using the `WholeDisks` key to pre-filter to whole-disk identifiers) and `diskutil info -plist <disk>` per drive, parsing `BusProtocol`, `SolidState`, `TotalSize`, and `VirtualOrPhysical` (skips entries where value is `"Virtual"`). Model name prefers `MediaName` over `IORegistryEntryName`, which appends a " Media" suffix on Apple Silicon. On Windows, runs `Get-PhysicalDisk | ConvertTo-Csv` via PowerShell, classifying drives by `BusType` (NVMe) first then `MediaType` (SSD/HDD); `BusType` takes precedence because `MediaType` is often "Unspecified" for NVMe drives.
- **`gamepad.rs`**: Gamepad and joystick controller detection. Reads `/sys/class/input/js*` on Linux, enumerates HID devices by usage page/usage (0x01/0x04-0x05) via IOKit FFI on macOS, and queries PnP HID devices on Windows.
- **`media.rs`**: Active media player and currently playing track detection. 100% native FFI / socket with zero subprocess forks: queries WinRT COM `GlobalSystemMediaTransportControlsSessionManager` via `combase.dll` on Windows, direct Unix domain socket D-Bus client (`org.mpris.MediaPlayer2`) on Linux, and Objective-C runtime `SBApplication` FFI on macOS.
- **`io.rs`**: Disk and network I/O throughput sampling (Linux and Windows since v0.11.0; returns empty elsewhere). The kernel exposes only **cumulative** counters, so a rate requires two samples and a known interval — and the interval is the whole design problem for a one-shot fetcher. fastfetch sleeps ~1 s for it (measured: `fastfetch -s NetIO` takes 1.00 s against 0.00 s for a counter-only module), which retch cannot afford in a `--long` run budgeted at ~500 ms. Instead `fetch.rs` samples before the concurrent probe scope and diffs after it, making the run's own collection window the sampling window — the same approach `cpu-usage` uses on Windows since v0.3.49. The second sample is taken deliberately *after* the `cpu_usage` block, so the 200 ms sleep that block already performs on Unix widens the window instead of being paid for twice. A ~100 ms floor applies only when almost nothing was requested. `parse_diskstats` takes an **injected** device filter for the same reason `parse_xrandr_displays_with` does: the unit tests run against a verbatim `/proc/diskstats` fixture rather than the block devices of whichever machine runs them. Two details are load-bearing and both are commented in place — diskstats counts **512-byte** bio sectors regardless of the device's `hw_sector_size` (keying off the hardware value inflates every figure 8× on a 4 KiB-sector drive), and deltas use `saturating_sub`, because an interface going down and up resets its counters and a wrapping subtraction renders an exabyte-per-second reading from an ordinary event. The whole-disk filter is shared with `disk.rs` (`is_virtual_block_name`) so `phys-disk` and `disk-io` cannot drift into disagreeing about what counts as a disk; on Windows the drive-scan range (`disk::MAX_PHYSICAL_DRIVES`) is shared for the same reason. The Windows arms use hand-written `extern "system"` FFI in the module's own `win_ffi`: `IOCTL_DISK_PERFORMANCE` against each `\\.\PhysicalDriveN` (a `FILE_ANY_ACCESS` IOCTL, so a zero-access handle suffices and no elevation is needed) and `GetIfTable2` for per-interface octet counters — chosen over the older `GetIfTable`, whose `MIB_IFROW` counters are 32-bit and wrap every 4 GB. **`GetIfTable2` returns one row per NDIS lightweight filter bound to an adapter, each repeating that adapter's counters**, so a Wi-Fi-only machine reports five identical rows unless they are excluded; the rule keys on the `FilterInterface` flag rather than on `HardwareInterface`, because a WireGuard tunnel is neither a hardware interface nor a filter and must still be reported. `MIB_IF_ROW2`'s counters sit past 1.2 KB of preceding fields, so the struct carries `size_of`/`offset_of!` guards — including one on `description`, which is what pins the `alias` array's length after a mutation test showed the other assertions could not see a one-`WCHAR` error absorbed by padding.
- **`input.rs`**: Keyboard and pointing-device detection (Linux; returns empty elsewhere). Parses `/proc/bus/input/devices` into records via the pure `parse_input_devices`, then classifies each one **exclusively** — keyboard, mouse, or neither — with `classify_device`. A `kbd` handler alone does not make a keyboard (power buttons, `Video Bus` nodes, PC speakers and hotkey drivers all register one), so the test is the handler *plus* the full alphabetic key block. Devices claiming both keyboard and pointer capability are merged HID++ receiver endpoints, indistinguishable by any kernel-visible signal; they are resolved through an **injected** `model_name` resolver (production reads the HID++ battery `model_name` from the owning hid device) and omitted when that yields nothing. The injected resolver is the same parameterisation `display.rs` uses for `parse_xrandr_displays_with`, and for the same reason: the unit tests run against a verbatim `/proc/bus/input/devices` fixture rather than whatever is plugged into the test machine. `parse_bitmap` is a separate tested function because the kernel prints capability bitmaps most-significant word first — the reversal is load-bearing and inverting it would break every capability test silently.
- **`memory.rs`**: Physical RAM slot detection. On Linux, spawns `dmidecode --type 17` and parses `Size:`, `Type:`, and `Speed:` fields per DIMM slot, returning `None` gracefully when root access is unavailable. On macOS, parses `system_profiler SPMemoryDataType`, handling both Apple Silicon unified memory and multi-slot Intel Macs. Groups identical slots with a count prefix (e.g. "2× 8 GB DDR5 4800 MT/s"). On Windows, queries `Win32_PhysicalMemory` via `Get-CimInstance | ConvertTo-Csv` (PowerShell), decoding `SMBIOSMemoryType` codes to DDR generation strings; falls back to `Win32_ComputerSystem.TotalPhysicalMemory` on Hyper-V VMs where DIMM rows are not exposed, labelling the result "(VM — DIMM info unavailable)".
- **`packages.rs`**: Installed package count. Supports Pacman, Dpkg, Gentoo portage, XBPS, and RPM (SQLite) on Linux; Homebrew and MacPorts on macOS; Scoop and Chocolatey on Windows.
- **`weather.rs`**: Weather information via Open-Meteo and ipinfo.io. Geocodes named locations using the Open-Meteo geocoding API (`geocoding-api.open-meteo.com`), bypassing geocoding for raw lat/lon inputs. Fetches current temperature and WMO weather code from `api.open-meteo.com`. Auto-detects location from the outbound IP via `ipinfo.io/json` when no location is configured. Maps WMO codes to emojis. Temperature unit is controlled by `CollectOptions::weather_unit` (`WeatherUnit::Fahrenheit` default). All HTTP via `curl -sf --max-time 4`; returns `None` silently on any network failure or JSON parse error. Depends on `serde_json` for response parsing.
- **`motherboard.rs`**: Motherboard/system model detection. Uses `sysctl hw.model` FFI on macOS, reads `/sys/class/dmi/id/board_*` on Linux, and queries the Windows registry (`HARDWARE\DESCRIPTION\System\BIOS`).
- **`bios.rs`**: BIOS/firmware version detection. Reads the `version` property from `IODeviceTree:/rom` via IOKit FFI on macOS, reads `/sys/class/dmi/id/bios_*` on Linux, and queries the Windows registry.
- **`wm.rs`**: Window manager detection. On Linux, scans `/proc` for known Wayland compositor and X11 WM process names (e.g. `kwin_wayland`, `sway`, `openbox`). Suppressed in output when the WM name matches the Desktop field (case-insensitive) to avoid redundancy.
- **`shell.rs`**: Shell detection and version querying. Walks the process tree first to find the *running* shell, falling back to `$SHELL` (login shell) only when the scan yields nothing. Queries version via `--version` flag and parses output for bash, zsh, fish, nushell, elvish, tcsh, pwsh, and PowerShell.
- **`theme.rs`**: UI theme, icon pack, cursor, font, WM theme, and desktop wallpaper detection. On Linux, reads GTK settings files, KDE `kdeglobals`/`kwinrc`/`desktop-appletsrc`, XFCE XML, Sway/Hyprland/Feh/Nitrogen configs directly with zero subprocesses. On macOS, reads appearance and wallpaper via native `macos_ffi` FFI. On Windows, reads theme name, light/dark preference, and wallpaper path via native `win_reg` registry FFI.
- **`terminal.rs`**: Terminal emulator detection, font configuration reading, terminal color scheme / theme detection, and terminal size. Detects from env vars (`TERM_PROGRAM`, `TERMINAL_EMULATOR`) and process-tree walk. Reads font and theme configs from Kitty, Alacritty, WezTerm, Foot, Windows Terminal, Konsole, Ptyxis, iTerm2, and Apple Terminal. Reports terminal dimensions (columns × rows) via `ioctl(TIOCGWINSZ)` on Linux/macOS, with `$COLUMNS`/`$LINES` fallback; suppressed when stdout is not a tty.
- **`win_reg.rs`**: Shared Windows registry helpers (`get_reg_string`, `get_reg_u32`) used by motherboard, bios, and theme modules. Windows-only; compiled with `#[cfg(target_os = "windows")]`.

- **`win_setupapi.rs`**: Shared SetupAPI device enumeration — the native equivalent of `Get-PnpDevice`, with no subprocess. `present_device_names(class_guid)` returns friendly names for a setup class (used for the Bluetooth adapter), `present_interface_device_names(interface_guid)` enumerates by device *interface* class instead (used by `camera`, where the Image setup class would otherwise include scanners), and `present_devices(class_guid)` additionally returns each device's instance id and its `System.Devices.Connected` state (used by `bluetooth`). The last of these reads the unified device property model via `SetupDiGetDevicePropertyW`, which exposes live connection state that the older `SPDRP_*` registry properties do not. Windows-only; compiled with `#[cfg(target_os = "windows")]`.
- **`macos_ffi.rs`**: Safe FFI wrappers for CoreFoundation, IOKit, CoreAudio, CoreGraphics, CoreWLAN, AppKit, and the Objective-C runtime (`objc`). Provides `OwnedCF` RAII wrapper and safe helper functions used by the bios, gpu, display, audio, camera, gamepad, bluetooth, battery, theme, and network modules. Key entry points: `get_wifi_info()` (CoreWLAN SSID + TX rate with ipconfig fallback), `get_battery_raw()` (AppleSmartBattery IOKit), `get_gpus()` (AGXAccelerator + IOPCIDevice), `get_audio_device_names()` (CoreAudio), `get_displays()` (CoreGraphics + IODisplayConnect), `get_macos_appearance()` (CFPreferences), `get_macos_wallpaper()` (NSWorkspace/NSScreen). macOS-only; compiled with `#[cfg(target_os = "macos")]`.
