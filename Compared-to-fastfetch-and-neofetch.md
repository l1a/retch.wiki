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

Measured July 2026 · hyperfine 1.20.0, 10 runs (5 for `-c all`) after 3 warmup runs ·
fastfetch 2.65.2 · retch v0.3.43.

| Mode | retch | fastfetch | Faster |
|------|-------|-----------|--------|
| short (`--short` vs `-c none`) | 1149 ms | 56 ms | fastfetch, 20.6× |
| standard (default vs default)  | 1937 ms | 1327 ms | fastfetch, 1.5× |
| long (`--long` vs `-c all`)    | 3514 ms | 1321 ms | fastfetch, 2.7× |

> ⚠️ **Windows performance is a known issue under active investigation.** On this machine
> retch is slower than fastfetch in every mode, and `--short` (~1.15 s) is far above its
> <100 ms design target (`NOTES.md` §4). The overhead is a steady ~1 s fixed cost present
> even in `--short`, consistent with per-probe PowerShell process spawns in the Windows
> disk/memory collectors. This does **not** reflect retch's Linux performance — on Linux
> retch targets and beats fastfetch (see the CI dashboard linked above). A Windows
> profiling/fix pass is tracked in `NOTES.md`.

_(More real-hardware machine blocks — e.g. a Linux box where retch wins — to be added here.)_

## neofetch

[neofetch](https://github.com/dylanaraps/neofetch) was the original inspiration for
this entire category of tool but the repository is archived and no longer maintained
(last commit July 2024). `retch` (like fastfetch) is a spiritual successor: same "logo beside a field list"
presentation, but with active development, better performance (compiled Rust vs. Bash),
and cross-platform support (Linux, macOS, Windows) rather than Linux/macOS/BSD-only.
If you're still on neofetch, migrating to `retch` or fastfetch gets you the same
familiar output with active maintenance behind it.
