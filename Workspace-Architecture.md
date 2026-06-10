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
├── src/                  # retch-cli source code
│   ├── cli.rs            # Clap arguments and flags
│   ├── config.rs         # TOML parsing & merge logic
│   ├── display.rs        # Output formatting and rendering
│   ├── fetch.rs          # Thin re-export shim → retch_sysinfo::fetch
│   ├── gpu.rs            # Thin re-export shim → retch_sysinfo::gpu
│   ├── logo.rs           # Logo rendering (Kitty/iTerm2/Sixel/Chafa/ASCII)
│   ├── theme.rs          # Theme definitions and color resolution
│   └── main.rs           # Entry point and config creation
└── crates/
    └── sysinfo/          # retch-sysinfo subcrate (standalone library)
        ├── Cargo.toml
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
            ├── gamepad.rs      # Gamepad and joystick controller detection
            ├── packages.rs     # Installed package count detection
            ├── motherboard.rs  # Motherboard / system model detection
            ├── bios.rs         # BIOS / firmware version detection
            ├── shell.rs        # Shell detection and version querying
            ├── theme.rs        # UI theme, icon, cursor, and font detection
            ├── terminal.rs     # Terminal emulator detection and font config reading
            └── win_reg.rs      # Windows registry helpers (shared, Windows-only)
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
The main binary command-line interface. It handles terminal detection, configuration parsing, logo rendering, and output formatting. The system information fetching and hardware detection logic has been extracted into `retch-sysinfo`; `src/fetch.rs` and `src/gpu.rs` are thin re-export shims so all existing call sites continue to compile unchanged.

### 2. `crates/sysinfo` (`retch-sysinfo` v0.1.11)
The core system information library. All hardware detection and slow external queries live here, executed concurrently using `std::thread::scope`. Each subsystem is isolated in its own module.

- **`fetch.rs`**: Parallel fetching pipeline. Spawns scoped threads for all slow queries and collects results into `SystemInfo`. Exposes `CollectOptions` to decouple collection from the CLI argument parser, making the library usable without `clap`.
- **`gpu.rs`**: GPU detection across Linux (`/proc`, `/sys`, PCI ID database lookup), macOS (`system_profiler`), and Windows (WMI/registry).
- **`display.rs`**: Display detection and EDID parsing. On Linux, reads `/sys/class/drm` and raw EDID bytes directly, falling back to `xrandr`. Parses monitor names, preferred resolutions, refresh rates, and serial numbers from EDID Detailed Timing Descriptor (DTD) blocks.
- **`network.rs`**: Network interface detection, IP resolution, and Wi-Fi. Detects the active interface and local IP via `/proc/net/route` (Linux native) or platform routing commands, fetches the public IP, builds the formatted interface list with per-interface IPv4/IPv6 addresses, and detects the connected Wi-Fi SSID and link parameters via `iw`/`nmcli` (Linux), `airport` (macOS), or `netsh` (Windows).
- **`audio.rs`**: Audio server and device detection. On Linux, scans the process list for PipeWire/PulseAudio and reads hardware card names from `/proc/asound` codec files. On macOS, queries `system_profiler SPAudioDataType`. On Windows, queries `wmic Win32_SoundDevice`.
- **`bluetooth.rs`**: Bluetooth controller state and connected device detection. On Linux, reads `/sys/class/bluetooth` sysfs entries, resolves adapter hardware via USB (`/usr/share/hwdata/usb.ids`) and PCI ID databases, and queries connected devices via `bluetoothctl`. On macOS, parses `system_profiler SPBluetoothDataType`. On Windows, probes via PowerShell `Get-Service`/`Get-PnpDevice`.
- **`battery.rs`**: Cross-platform battery statistics — reads `/sys/class/power_supply/` on Linux, calls native `ioreg` on macOS, and queries WMI/Win32 API on Windows.
- **`camera.rs`**: Camera and webcam detection. Reads `/sys/class/video4linux` on Linux, parses `system_profiler SPCameraDataType` on macOS, and queries PnP devices on Windows. Filters out IR/depth cameras.
- **`gamepad.rs`**: Gamepad and joystick controller detection. Reads `/sys/class/input/js*` on Linux, parses `system_profiler SPUSBDataType`+`SPBluetoothDataType` on macOS, and queries PnP HID devices on Windows.
- **`packages.rs`**: Installed package count. Supports Pacman, Dpkg, Gentoo portage, XBPS, and RPM (SQLite) on Linux; Homebrew and MacPorts on macOS; Scoop and Chocolatey on Windows.
- **`motherboard.rs`**: Motherboard/system model detection. Uses `sysctl hw.model` FFI on macOS, reads `/sys/class/dmi/id/board_*` on Linux, and queries the Windows registry (`HARDWARE\DESCRIPTION\System\BIOS`).
- **`bios.rs`**: BIOS/firmware version detection. Parses `system_profiler SPHardwareDataType` on macOS, reads `/sys/class/dmi/id/bios_*` on Linux, and queries the Windows registry.
- **`shell.rs`**: Shell detection and version querying. Resolves from `$SHELL` env var or process-tree walk. Queries version via `--version` flag and parses output for bash, zsh, fish, nushell, elvish, tcsh, pwsh, and PowerShell.
- **`theme.rs`**: UI theme, icon pack, cursor, and font detection. On Linux, reads GTK settings files and `gsettings`/KDE `kdeglobals`. On macOS, reads `defaults AppleInterfaceStyle`. On Windows, reads the registry `AppsUseLightTheme` value.
- **`terminal.rs`**: Terminal emulator detection and font configuration reading. Detects from env vars (`TERM_PROGRAM`, `TERMINAL_EMULATOR`) and process-tree walk. Reads font config from kitty, alacritty, wezterm, foot, ptyxis, and konsole config files.
- **`win_reg.rs`**: Shared Windows registry helpers (`get_reg_string`, `get_reg_u32`) used by motherboard, bios, and theme modules. Windows-only; compiled with `#[cfg(target_os = "windows")]`.
