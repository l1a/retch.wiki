# Compared to fastfetch and neofetch

## fastfetch

[fastfetch](https://github.com/fastfetch-cli/fastfetch) is the direct performance
benchmark for `retch` — mature, C-based, and extremely fast. `retch` targets and beats
its runtime (see [Continuous Performance Benchmarks](https://l1a.github.io/retch/dev/bench/))
via a concurrent, Rust-based fetch pipeline (see [How It Works](How-It-Works)), while
adding a few things fastfetch doesn't do:

- Native EDID display parsing (monitor vendor/model, refresh rate, preferred resolution)
  rather than relying on external tools
- Input-device classification that declines to guess — see
  [Keyboard and mouse classification](#keyboard-and-mouse-classification) below, where
  fastfetch reports a mouse as a keyboard and vice versa on common wireless hardware
- A dedicated `--full` mode with weather, FUSE-mount-aware disk detection, and full
  per-sensor temperature readings, layered on top of faster default modes
- A TOML config engine with CLI-flag/config-file merge logic and `--generate-config` /
  `--write-config` / `--merge-config` helpers

That said, fastfetch has broader hardware/desktop coverage today. As of this writing,
`retch` is missing:

### Hardware

*(All four hardware items are now closed. Brightness and PowerAdapter were added in v0.5.0 —
Linux `brightness` and `power-adapter` fields. Keyboard, Mouse and TPM were added in v0.7.0 —
Linux `keyboard`, `mouse` and `tpm` fields.)*

### GPU / Graphics
- **OpenCL / OpenGL / Vulkan**: Highest supported API versions

### Storage & Filesystems
*(Closed. DiskIO was added in v0.10.0 as the Linux `disk-io` field and extended to Windows
in v0.11.0. **fastfetch reports no DiskIO on Windows at all**, so retch is ahead of it there
rather than at parity.)*

### Network
*(Closed. NetIO was added in v0.10.0 as the Linux `net-io` field and extended to Windows in
v0.11.0. fastfetch does report NetIO on Windows, and pays ~0.59 s for it there.)*

Both report a rate, and retch measures it **across its own collection window** rather than
sleeping for one: fastfetch's `NetIO` module takes 1.00 s where retch's costs nothing
measurable in `--long`. Measured on the same machine, `retch --long` runs in 526 ms against
`fastfetch -c all` at 1.097 s while reporting the same two fields. The trade is that retch's
window varies by mode, so its figure is an average over the run rather than an instantaneous
rate; requesting a field on its own tops the window up to ~100 ms.

### Desktop Environment & UI
- **WMTheme**: Window manager theme
- **Wallpaper**: Current wallpaper file path
- **TerminalTheme**: Terminal foreground/background colors

(LM / login manager was added in v0.5.0 — Linux `login-manager` field.)

### Media
- **Media / Player**: Currently playing song and active music player

If you rely on any of the fields above, fastfetch is the better fit until `retch`
closes the gap — these are tracked in `NOTES.md` §6 in the main repo.

### Keyboard and mouse classification

`retch` and fastfetch both read the kernel's input-device tables, but they disagree about
what to do when those tables are wrong — and on common wireless hardware they are.

A peripheral paired through a Logitech Unifying/Bolt receiver is presented to the kernel
with a **merged** capability set: the receiver synthesizes one descriptor covering every
device class it can carry. Measured on one receiver carrying an MX Keys keyboard and an
MX Master 3 mouse, every kernel-visible signal is identical for the two:

| source | MX Keys (keyboard) | MX Master 3 (mouse) |
|---|---|---|
| `/proc/bus/input/devices` handlers | `sysrq kbd leds mouse6 event26` | `sysrq kbd leds mouse5 event25` |
| `capabilities/rel` | `0x1943` | `0x1943` |
| `capabilities/key` (alphabet block) | present | present |
| udev `ID_INPUT_*` | `POINTINGSTICK` | `POINTINGSTICK` |
| USB HID `bInterfaceProtocol` | `00` | `00` |
| HID report descriptor prologue | `05 01 09 06 a1 01` | `05 01 09 06 a1 01` |

The report descriptor looks authoritative and is not: it declares "Usage: Keyboard" for
both, because it is synthesized by the receiver driver rather than read from the device.

fastfetch 2.66 classifies from these capabilities, so on that hardware it lists the
**MX Master 3 and MX Vertical as keyboards**, the **MX Keys as a mouse**, and repeats the
MX Vertical in both lists — nine "mice" including the keyboard, both Wacom tablet endpoints,
and a phantom PS/2 node.

`retch` classifies **exclusively** — a device is a keyboard, a mouse, or neither, never both:

1. **Keyboard** — a `kbd` handler *and* the full alphabetic key block. The handler alone is
   not enough: power buttons, lid switches, `Video Bus` nodes, PC speakers, HDMI audio nodes,
   vendor hotkey drivers and webcam consumer-control endpoints all register `kbd`.
2. **Mouse** — a `mouseN` handler. Covers mice, touchpads and tablets.
3. **Both** — a merged receiver endpoint. Resolved via the HID++ driver's battery
   `model_name` (`"MX Keys Wireless Keyboard"` / `"Wireless Mouse MX Master 3"`), the one
   place on the system where the device's real class survives.
4. **Still ambiguous** — listed in *neither* field.

Results are de-duplicated by name, since one physical peripheral routinely registers several
evdev nodes under the same name.

Step 4 is a deliberate trade. A paired-but-idle device exposes no battery node, so it is
omitted rather than guessed into the wrong list — the same principle as suppressing
`Users: 0` instead of printing a count that could not be determined. **`retch` will
occasionally show fewer devices than fastfetch; it should not show them under the wrong
heading.** If you would rather see everything the kernel reports, warts included, fastfetch
is the better fit here.

### Cross-platform parity

Separately from the fastfetch gap above, some existing `retch` fields were historically
implemented only on Linux/macOS and returned nothing on Windows. These are being closed as
a distinct "Windows parity" series (native Win32 FFI, no PowerShell spawns). As of v0.6.0,
Windows gained:

- **`domain`** — primary DNS suffix via `GetComputerNameExW` (a workgroup host with no DNS
  domain shows nothing, matching the Linux/macOS `/etc/resolv.conf` behaviour).
- **`terminal-size`** — console viewport size via `GetConsoleScreenBufferInfo`.

## Real-hardware benchmarks

The [Continuous Performance Benchmarks dashboard](https://l1a.github.io/retch/dev/bench/)
tracks runtime on every push to `main`, but those numbers come from GitHub-hosted CI
runners — shared, virtualized, and noisy from run to run. One-off local runs can be
skewed too (e.g. a slow FUSE mount adding hundreds of milliseconds to `statvfs` during
disk detection). Neither is a faithful picture of what you'll see on real hardware.

This section collects `retch` vs `fastfetch` timings measured on **actual physical
machines**, with CPU/OS context per machine so the numbers are meaningful and
reproducible rather than runner-dependent.

### Methodology

- Best-of-N warm runs via [`hyperfine`](https://github.com/sharkdp/hyperfine);
  `just bench-compare` in the repo automates the pairwise comparison.
- Modes compared like-for-like:
  - `retch --short` vs `fastfetch -c none`
  - `retch` (standard) vs `fastfetch` (default)
  - `retch --long` vs `fastfetch -c all`
- No FUSE vaults mounted during the run (unmount cryfs/EncFS first — see `NOTES.md` §9);
  same terminal and shell for both tools.

### Results

Median wall-clock time (lower is better); the **Faster** column names the quicker tool and
by how much. One block per physical machine.

#### AMD Ryzen AI MAX+ 395 — Windows 11 Pro (build 26200), x86_64

Measured July 2026 · hyperfine 1.20.0, 6–8 runs after 2 warmup runs (default `cmd.exe`
shell) · fastfetch 2.65.2 · retch v0.3.50 — **still current as of v0.3.52**; v0.3.51 (tests)
and v0.3.52 (a benchmark-upload tooling fix) made no runtime change, so these figures stand.

| Mode | retch | fastfetch | Faster |
|------|-------|-----------|--------|
| short (`--short` vs `-c none`) | 164 ms | 74 ms | fastfetch, 2.2× |
| standard (default vs default)  | 273 ms | 1348 ms | **retch, 4.9×** |
| long (`--long` vs `-c all`)    | 1554 ms | 1340 ms | roughly tied |

In **standard** mode (the default `retch` invocation) retch is now nearly 5× faster than
fastfetch on this machine, and `--long` is at parity; only `--short` remains behind (a fixed
process-startup margin). This is a large turnaround — earlier releases were slower than
fastfetch across the board.

**What changed:** retch's Windows gap had been process-spawn overhead — several probes each
shelled out to PowerShell (~0.5–1.8 s of interpreter startup apiece), while fastfetch uses
native Win32 APIs and spawns nothing. Since probes run concurrently, each mode's wall-clock
was set by its slowest spawn. Those probes were migrated to native Win32 FFI, one per release:

- **v0.3.44** — `net` default-route lookup (~977 ms → native), cutting `--short` ~1149 → ~163 ms.
- **v0.3.46** — `phys-disk` (`Get-PhysicalDisk`, ~1684 ms) → storage IOCTLs (~210 ms).
- **v0.3.47** — `phys-mem` (`Win32_PhysicalMemory` ×2, ~600 ms) → `GetSystemFirmwareTable` SMBIOS (~152 ms).
- **v0.3.48** — `bluetooth` (~1765 ms) → `bthprops` + SetupAPI (~150 ms). The `bthprops`
  half was itself replaced in **v0.10.2**: it is BR/EDR-only, so it never reported a
  Bluetooth Low Energy peripheral as connected. Connected devices now come from
  `System.Devices.Connected` on each device node via SetupAPI, at no measurable cost.
- **v0.3.49** — `cpu-usage` dropped a serial 200 ms sleep via `GetSystemTimes` window-diffing.
- **v0.3.50** — `camera` (`Get-PnpDevice`, ~1359 ms) → SetupAPI (~155 ms). This was the last
  standard-mode PowerShell pole, so standard mode fell ~1558 → ~273 ms.

Cumulative over the series: short 1149 → 164 ms, **standard 1993 → 273 ms**, long 3462 →
1554 ms. Remaining PowerShell spawns are `--full`-only (`gamepad`) or `--long` (`dns`,
`battery`) — future migration candidates.

#### 13th Gen Intel Core i7-1360P — Fedora Linux 44 (Workstation Edition), x86_64

Measured July 2026 · hyperfine, 10 runs after 3 warmup runs · fastfetch 2.65.2 · retch
v0.4.3 · no FUSE vaults mounted · `just bench-compare`.

| Mode | retch | fastfetch | Faster |
|------|-------|-----------|--------|
| short (`--short` vs `-c none`) | 9.5 ms | 16.7 ms | **retch, 1.8×** |
| standard (default vs default)  | 346 ms | 1095 ms | **retch, 3.2×** |
| long (`--long` vs `-c all`)    | 469 ms | 1097 ms | **retch, 2.3×** |

On Linux — retch's primary target — the concurrent, scoped-thread Rust pipeline is faster
than fastfetch in **every mode**, including `--short`. This is the mirror image of the
Windows machine above, where a fixed process-startup margin still leaves `--short` behind;
here retch leads from the smallest invocation on up. Both figures are each tool's own
default invocation (like-for-like per the methodology above): fastfetch's default and
`-c all` runs both land near ~1.1 s on this machine — a stable, reproducible cost (σ ≈
10 ms), driven substantially by the package-manager enumeration its default config performs
on Fedora — while retch keeps standard mode around ~350 ms and full `--long` diagnostics
under ~500 ms.

_(More real-hardware machine blocks welcome — one `####` block per physical machine, with
CPU/OS context and `just bench-compare` figures.)_

## neofetch

[neofetch](https://github.com/dylanaraps/neofetch) was the original inspiration for
this entire category of tool but the repository is archived and no longer maintained
(last commit July 2024). `retch` (like fastfetch) is a spiritual successor: same "logo beside a field list"
presentation, but with active development, better performance (compiled Rust vs. Bash),
and cross-platform support (Linux, macOS, Windows) rather than Linux/macOS/BSD-only.
If you're still on neofetch, migrating to `retch` or fastfetch gets you the same
familiar output with active maintenance behind it.
