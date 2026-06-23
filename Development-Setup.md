# Development Setup

To build and contribute to `retch`, ensure you have the following prerequisites installed on your system.

## Prerequisites
- **Rust** (latest stable toolchain)
- **just** (command runner for checking format, running tests, and compiling documentation)
- **pandoc** (required for generating the manual pages via `just man`)
- **hyperfine** (optional, required for local CLI execution speed benchmarking)

## Nix / NixOS Setup

If you use Nix, all prerequisites are provided automatically via the flake devShell:

```bash
git clone https://github.com/l1a/retch.git
cd retch
nix develop
```

This drops you into a shell with `cargo`, `rustc`, `rust-analyzer`, `just`, `pandoc`, `hyperfine`, and `python3` available. Skip to [Common Just Recipes](#common-just-recipes) once inside.

## Local Setup
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/l1a/retch.git
   cd retch
   ```
2. **Run one-time repo setup** (installs git hooks):
   ```bash
   just setup
   ```
   This installs the `post-merge` hook that automatically uploads local benchmark results to the dashboard whenever you merge into `main`. Only needs to be run once per clone.
3. **Build the Project:**
   ```bash
   cargo build --release
   ```

## Common Just Recipes

| Recipe | Description |
|---|---|
| `just dev` | Full development cycle: setup → fmt → lint → test → build |
| `just check` | Strict fmt + clippy checks (same as CI) |
| `just fmt` | Auto-format code with `cargo fmt` |
| `just lint` | Run clippy with `-D warnings` |
| `just test` | Run all tests |
| `just build` | Build release binary |
| `just clean` | Remove build artifacts |
| `just audit` | Run `cargo audit` for known security advisories |
| `just man` | Regenerate `docs/retch.1` from `docs/retch.1.md` via pandoc |
| `just install` | Build and install the binary + man page system-wide |
| `just install-hooks` | Install git hooks (included in `just setup`) |
| `just publish-check` | Verify packaging and dry-run publish for crates.io |
| `just publish` | Publish both crates to crates.io (sysinfo first, then CLI) |

Before committing or opening a pull request, always run:
```bash
just check
```

## Running Benchmarks

- Run Criterion micro-benchmarks:
  ```bash
  just bench
  ```
- Benchmark the CLI execution speed:
  ```bash
  just bench-cli
  ```
- Compare retch against other fetchers (e.g. `fastfetch`, `neofetch`):
  ```bash
  just bench-compare
  ```
- Upload local benchmark results to the gh-pages performance dashboard:
  ```bash
  just bench-upload
  ```
  This requires `hyperfine` and `gh` (GitHub CLI) to be authenticated. It is also run automatically after merging into `main` if you have run `just setup`. On Windows, run from Git Bash; native cmd/PowerShell are not supported for this recipe.
