# Troubleshooting

## `phys-mem` / `phys-disk` fields are empty or missing

On Linux, `phys-mem` reads DMI memory tables and requires root:

```bash
sudo retch
```

Without root, the field is silently omitted rather than erroring — this is expected,
not a bug. On Windows, `phys-mem` uses `Win32_PhysicalMemory` and `phys-disk` uses
`Get-PhysicalDisk`, both via PowerShell — make sure `powershell.exe` is on `PATH`.

## `weather` field is missing or slow

`weather` requires network access (Open-Meteo for forecast data, ipinfo.io for
IP-based auto-location if `weather_location` isn't set) and has a ~4s timeout. It's
shown in `--full` mode only by default — it won't appear in standard, `--short`, or
`--long` output even with network access. Set `weather_location` in config (city name,
ZIP code, or `lat,lon`) to skip the IP geolocation round-trip.

## `domain-search` field is empty

`domain-search` queries `resolvectl status` (systemd-resolved) for per-interface DNS
search domains. On systems without systemd-resolved (or where it isn't managing DNS),
this field will be empty. It's shown in `--full` mode only.

## Logo doesn't appear when output is piped or redirected

This is intentional, not a bug: the logo is automatically suppressed whenever stdout
is not a terminal (e.g. `retch | bat`, `retch > file.txt`, or when running inside a
script). This avoids dumping raw terminal graphics escape sequences into a file or
another program's input. Set `show_logo = true` in config has no effect on this
behavior — the piping check always wins.

## macOS: binary is quarantined / won't run after download

Prebuilt macOS release binaries are not yet code-signed or notarized (tracked as
future work). If macOS blocks the binary after downloading a release asset directly:

```bash
xattr -dr com.apple.quarantine /path/to/retch
```

This isn't needed when installing via `cargo install retch-cli`, `nix run
github:l1a/retch`, or building from source — only for binaries downloaded directly
from a GitHub Release.

## AUR install fails with "account registration disabled"

New account registrations on the Arch User Repository are temporarily suspended by
Arch Linux (upstream AUR issue, not `retch`-specific). This blocks first-time package
maintainers, not installation via an existing AUR helper. If `yay -S retch` /
`paru -S retch` themselves fail, build and install locally instead:

```bash
git clone https://github.com/l1a/retch.git
cd retch/packaging/aur
makepkg -si
```

## Local benchmarks look slower than expected

If you have FUSE-mounted volumes (e.g. `cryfs`, `EncFS` vaults), disk detection can
be skewed by slow `statvfs` calls on those mounts. Standard, `--short`, and `--long`
modes already skip `fuse.*` mounts to avoid this; only `--full` mode probes them.
Unmount FUSE volumes before benchmarking, or discount runs where they're mounted.
