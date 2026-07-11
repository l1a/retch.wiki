# Compared to fastfetch and neofetch

## fastfetch

[fastfetch](https://github.com/fastfetch-cli/fastfetch) is the direct performance
benchmark for `retch` — mature, C-based, and extremely fast. `retch` targets and beats
its runtime (see [Continuous Performance Benchmarks](https://l1a.github.io/retch/dev/bench/))
via a concurrent, Rust-based fetch pipeline (see [How It Works](How-It-Works)), while
adding a few things fastfetch doesn't do:

- Native EDID display parsing (monitor vendor/model, refresh rate, preferred resolution)
  rather than relying on external tools
- A dedicated `--full` mode with weather, FUSE-mount-aware disk detection, and full
  per-sensor temperature readings, layered on top of faster default modes
- A TOML config engine with CLI-flag/config-file merge logic and `--generate-config` /
  `--write-config` / `--merge-config` helpers

That said, fastfetch has broader hardware/desktop coverage today. As of this writing,
`retch` is missing:

### Hardware
- **Brightness**: Monitor brightness level
- **Keyboard**: Connected keyboards
- **Mouse**: Connected mice
- **PowerAdapter**: Charger name and wattage
- **TPM**: Trusted Platform Module device info

### GPU / Graphics
- **OpenCL / OpenGL / Vulkan**: Highest supported API versions

### Storage & Filesystems
- **DiskIO**: Disk I/O throughput

### Network
- **NetIO**: Network I/O throughput

### Desktop Environment & UI
- **WMTheme**: Window manager theme
- **LM**: Login manager (GDM, SDDM, etc.)
- **Wallpaper**: Current wallpaper file path
- **TerminalTheme**: Terminal foreground/background colors

### Media
- **Media / Player**: Currently playing song and active music player

If you rely on any of the fields above, fastfetch is the better fit until `retch`
closes the gap — these are tracked in `NOTES.md` §6 in the main repo.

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

Measured July 2026 · hyperfine 1.20.0, 8 runs after 2 warmup runs (default `cmd.exe`
shell) · fastfetch 2.65.2 · retch v0.3.46.

| Mode | retch | fastfetch | Faster |
|------|-------|-----------|--------|
| short (`--short` vs `-c none`) | 170 ms | 75 ms | fastfetch, 2.3× |
| standard (default vs default)  | 1757 ms | 1336 ms | fastfetch, 1.3× |
| long (`--long` vs `-c all`)    | 3462 ms | 1348 ms | fastfetch, 2.6× |

On Windows retch is currently slower than fastfetch across the board; these figures do not
reflect its Linux performance, where it targets and beats fastfetch (see the CI dashboard
linked above).

**Why retch is slower on Windows (and what's improving):** retch's remaining Windows gap is
process-spawn overhead — several probes each shell out to PowerShell (~0.5–1.8 s of
interpreter startup apiece), while fastfetch uses native Win32 APIs and spawns nothing.
These probes run concurrently, so each mode's wall-clock is set by its slowest spawn. The
migration to native Win32 FFI is under way, one probe per release:

- **v0.3.44** replaced the `net` default-route lookup (was ~977 ms), cutting `--short`
  from ~1149 ms to ~163 ms.
- **v0.3.46** replaced `phys-disk` (`Get-PhysicalDisk`, ~1684 ms) with native storage
  IOCTLs (~210 ms). `phys-disk` was the pole in **standard** mode, so standard dropped
  from ~1993 ms to ~1757 ms. **long** is roughly unchanged because its critical path is
  `bluetooth` (~1765 ms, `--long`-only), which hasn't been migrated yet — the next
  targets are `camera`, `dns`, `phys-mem`, `battery`, and finally `bluetooth`.

_(More real-hardware machine blocks — e.g. a Linux box where retch wins — to be added here.)_

## neofetch

[neofetch](https://github.com/dylanaraps/neofetch) was the original inspiration for
this entire category of tool but the repository is archived and no longer maintained
(last commit July 2024). `retch` (like fastfetch) is a spiritual successor: same "logo beside a field list"
presentation, but with active development, better performance (compiled Rust vs. Bash),
and cross-platform support (Linux, macOS, Windows) rather than Linux/macOS/BSD-only.
If you're still on neofetch, migrating to `retch` or fastfetch gets you the same
familiar output with active maintenance behind it.
