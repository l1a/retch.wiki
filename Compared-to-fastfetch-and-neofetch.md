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
- **Btrfs**: Btrfs volume info
- **Zpool**: ZFS storage pool info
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

## neofetch

[neofetch](https://github.com/dylanaraps/neofetch) was the original inspiration for
this entire category of tool but the repository is archived and no longer maintained
(last commit July 2024). `retch` (like fastfetch) is a spiritual successor: same "logo beside a field list"
presentation, but with active development, better performance (compiled Rust vs. Bash),
and cross-platform support (Linux, macOS, Windows) rather than Linux/macOS/BSD-only.
If you're still on neofetch, migrating to `retch` or fastfetch gets you the same
familiar output with active maintenance behind it.
