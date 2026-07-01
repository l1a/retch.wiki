# How It Works

## Overview

`retch` gathers system information from many independent, often-slow sources (GPU
drivers, package managers, network interfaces, sensors, display EDID blocks, audio
servers, Bluetooth, etc.) and renders it as a themed report next to a distro logo.
The two design problems that shape the codebase are: **don't block on slow queries
sequentially**, and **don't run slow queries at all unless the requested output mode
needs them**.

## Concurrent fetch pipeline

Slow queries (GPU, package counts, IP resolution, active network interface detection,
motherboard/BIOS, displays, audio, Wi-Fi, Bluetooth, UI theme/fonts, camera, gamepad)
run concurrently using `std::thread::scope` rather than sequentially. This is the
difference between `retch`'s ~200ms standard-mode runtime and multi-second runtimes if
each probe ran one after another. The fetch orchestration lives in
`crates/sysinfo/src/fetch.rs`.

## Output mode strata

`retch` has four output modes with increasing verbosity and acceptable runtime. Each
mode is a strict superset of the one above it — nothing is hidden or replaced when you
escalate, except the temperature view (see below).

| Mode | Flag | Typical runtime | Purpose |
|---|---|---|---|
| Short | `--short` | <100ms | Hardware snapshot — fastest, scriptable |
| Standard | *(none)* | ~200ms | Daily-use system overview |
| Long | `--long` | ~500ms | Diagnostics — consolidated thermals, network detail, firmware |
| Full | `--full` | ~5s+ | Everything, including slow and cosmetic fields |

### `--short`
Fast hardware-only snapshot. No network calls, no sensors, no cosmetic fields.
Fields: `os`, `kernel`, `host`, `cpu`, `gpu`, `memory`, `disk`, `net`.

### Standard (no flag)
Full system overview suitable for daily use. No slow fields, no sensors, no cosmetic
fields. BIOS moves to `--long` (firmware detail, not needed at a glance); gamepad
moves to `--full` (cosmetic/slow).

### `--long`
Standard plus diagnostics — aimed at understanding system health and network
configuration. Adds `bios`, consolidated `temp`, `domain`, `public-ip`, `wifi`,
`bluetooth`, `battery`, `shell`, `editor`, `terminal`, `terminal-size`, `desktop`,
`wm`, `dns`, `users`, `packages`, `locale`, `init`, `chassis`, `bootmgr`.

**Temperature consolidation**: `--long` shows one representative reading per physical
unit (CPU, GPU, SSD/NVMe, WiFi adapter, System/Motherboard) — sensors are classified
by name pattern (`k10temp`/`coretemp` → CPU, `amdgpu`/`nvidia` → GPU, `nvme` → SSD,
`ath`/`iwl` → WiFi, `acpitz`/`thinkpad` → System) and the highest reading in each
category is reported, since that's the worst-case thermal indicator you actually care
about at a glance.

### `--full`
Long plus everything slow, verbose, or cosmetic. Suitable for reporting, screenshots,
or deep diagnostics — expect multi-second runtimes. Adds:
- `temp` (all sensors) — replaces the consolidated `--long` view with every reading
- `domain-search` — per-interface DNS search domains (via `resolvectl status` or equivalent)
- Cosmetic fields: `theme`, `icons`, `cursor` (`font`/`terminal-font` stay in `--long`
  — theme/icon/cursor detection involves sqlite/gsettings queries and is purely
  cosmetic, not diagnostic)
- `weather` — current conditions via Open-Meteo (~4s network timeout)
- FUSE mounts — disk detection re-enables `statvfs` for `fuse.*` entries, skipped in
  every other mode to avoid 600ms+ hangs from cryfs/EncFS vaults

## Workspace layout

`retch` is a Cargo workspace split into a library and a CLI binary:

| Crate | Path | Description |
|---|---|---|
| `retch-sysinfo` | `crates/sysinfo` | System info library — all `detect_*` logic, `SystemInfo`, `CollectOptions`, GPU, battery. No dependency on `clap` or the CLI. |
| `retch-cli` | `.` | CLI binary — display logic, configuration, logo rendering |

`retch-sysinfo` can be used independently as a cross-platform system-information
library outside of `retch` itself.

## Logo rendering

Distro logos render through a fallback chain: full-color graphical protocols (Kitty,
iTerm2, Sixel) first, then Chafa-based Unicode symbol art, then plain ASCII art
(adapted from Fastfetch). Logo output is automatically suppressed whenever stdout is
not a terminal (e.g. `retch | bat` or `retch > file`), so piping never produces
garbled escape sequences in a file.
