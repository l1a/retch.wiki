# Development Setup

To build and contribute to `retch`, ensure you have the following prerequisites installed on your system.

## Prerequisites
- **Rust** (latest stable toolchain)
- **just** (command runner for checking format, running tests, and compiling documentation)
- **mandown** (required for generating the manual page via `just man` — `cargo install mandown`)
- **hyperfine** (optional, required for local CLI execution speed benchmarking)

## Nix / NixOS Setup

If you use Nix, all prerequisites are provided automatically via the flake devShell:

```bash
git clone https://github.com/l1a/retch.git
cd retch
nix develop
```

This drops you into a shell with `cargo`, `rustc`, `rust-analyzer`, `just`, `mandown`, `hyperfine`, and `python3` available. Skip to [Common Just Recipes](#common-just-recipes) once inside.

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
| `just man` | Regenerate `docs/retch.1` from `docs/retch.1.md` via mandown |
| `just install` | Install from this checkout: binary + man page + completions |
| `just install-tag VERSION` | Install a **released tag** — binary, completions and man page all *from that tag* |
| `just install-man` | Install the man page to the XDG man directory |
| `just install-completions` | Generate and install completions for six shells |
| `just standard-check` | Verify the vendored install helpers still meet the shared cross-repo standard |
| `just install-hooks` | Install git hooks (included in `just setup`) |
| `just publish-check` | Verify packaging and dry-run publish for crates.io |
| `just publish` | Publish both crates to crates.io (sysinfo first, then CLI) |
| `just pr` | Automated Pre-PR gate — see below |
| `just open-pr` | Runs `just pr`, then `gh pr create` if it passes — the only sanctioned way to open a PR |
| `just merge-pr` | Squash-merge, switch to `main`, reset `WIP.md` — see below |

## The install recipes, and the shared standard

`just install` installs three things, and the dependency chain is the point: **`cargo install` on
its own replaces only the binary**, leaving the man page and completions at whatever version last
ran their recipe. A machine in this project's fleet was found running a current binary beside a man
page eleven releases old, with nothing reporting it.

Use **`just install-tag 0.6.20`** to install a release. It makes all three artefacts agree, which a
hand-typed `cargo install --git --tag` does not:

| artefact | source |
|---|---|
| binary | `cargo install --git --tag` — never `--path` |
| completions | **the installed binary**, so they cannot disagree with its CLI |
| man page | **the tag itself** (`git show v<version>:docs/retch.1`), not your working tree |

It deliberately does *not* depend on `install-man`/`install-completions`, which work from the
checkout — reusing them would pair a tag's binary with the worktree's man page.

### Where completions actually go, and why two of these are non-obvious

`scripts/install_completions.py` writes six shells' completions to XDG locations, with two
exceptions that are measured rather than assumed:

- **nushell on Windows reads only `%APPDATA%\nushell\autoload`** -- one entry -- and never
  `~/.config/nushell/autoload`, whatever `XDG_CONFIG_HOME` says. Until v0.6.20 the helper wrote to
  the XDG path, printed the path it had written, and delivered nothing.
- **PowerShell on Windows** loads `$PROFILE`, which lives under `Documents\PowerShell` and can be
  moved by OneDrive folder redirection. The helper still writes the XDG path but now reports it as
  `NOT ACTIVE` there rather than implying it will be read.

**zsh is checked, not claimed.** zsh reads completion functions only from directories on `fpath`,
and `~/.local/share/zsh/site-functions` is not on it by default on any distribution — so the helper
asks an *interactive* zsh and, if the directory is absent, prints the `fpath+=(…)` line to add. A
non-interactive zsh sources neither `.zshrc` nor anything it includes, so asking one returns the
built-in default and gives the wrong answer just as confidently.

### The cross-repo standard

`scripts/install_completions.py`, `scripts/install_man.py` and `templates/justfile-common.just` are
**vendored byte-identically** in `retch`, `rusticprofile` and `etr`. The Justfile carries the common
recipes between `# >>> COMMON (template v2)` and `# <<< COMMON`, with project facts (`BINS`,
`MAN_PAGES`) in a `PROJECT` header above.

Python rather than shell recipes is *this* repo's contribution to the standard (v0.6.16): it needs
no `sh`, no `cygpath`, no coreutils and nothing from Git's `usr\bin` on Windows.

**`just standard-check` runs the helpers' own `--self-test`, and `just check` depends on it.** It is
not a text diff — three separate repositories cannot diff each other's files, and a diff would pass
happily on a repo that never adopted the standard. The self-tests assert the invariants directly,
including the Windows nushell path that was wrong here for months.

**Editing inside the markers means changing the standard**: edit the template and the helpers, bump
their versions, and propagate to the sibling repos in their own PRs.

## Opening a Pull Request

Never call `gh pr create` directly. Always use:

```bash
just open-pr
```

(any args are forwarded to `gh pr create`). This runs the automated Pre-PR gate
(`just pr`) first and only calls `gh pr create` if it passes. `gh` has no hook
mechanism of its own, so this Justfile recipe is the one enforcement point that works
regardless of which tool — human shell, Claude Code, or any other agent — is driving.

`just pr` (run on its own before each subsequent push to an open PR, not just once)
checks you're on a feature branch (not `main`), that `Cargo.toml`'s version has
been bumped past the last tag, that `NOTES.md`'s "Current State" header matches,
regenerates and diffs the man page, verifies `Cargo.lock` is committed, runs
`just check` and `cargo test`, then prints a manual checklist (README, NOTES.md
release log, wiki, tldr page) that you confirm before it reports the gate passed. See
[AGENTS.md](https://github.com/l1a/retch/blob/main/AGENTS.md) in the main repo for the
full checklist this automates.

After a PR is merged, run:

```bash
just merge-pr
```

This squash-merges via `gh`, switches to `main`, pulls (which also fires the
`post-merge` benchmark-upload hook — see [Running Benchmarks](#running-benchmarks)
below), deletes the local feature branch, and resets `WIP.md` for the next session.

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
