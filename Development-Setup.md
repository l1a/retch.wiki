# Development Setup

To build and contribute to `retch`, ensure you have the following prerequisites installed on your system.

## Prerequisites
- **Rust** (latest stable toolchain)
- **just** (command runner for checking format, running tests, and compiling documentation)
- **mandown** ≥ 1.1.1 (required for generating the manual page via `just man` — `cargo install mandown`)
  - **The version matters, because `just pr` compares your regenerated page against the committed one.** mandown 1.1.1 stopped emitting `.Bl`/`.El` around list items; those are *mdoc* macros and are undefined in `man(7)`, so groff warned twice on every page that carried them. An older mandown re-adds them, so `just man` produces a ~164-line diff and the gate fails — which reads as "my change broke the man page" and is not. Run `cargo install mandown` to update, then regenerate. The rendered output is identical either way; only the warnings differ.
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
| `just aur-check` | Verify `packaging/aur/.SRCINFO` still agrees with its PKGBUILD (offline; run by `just check`) |
| `just aur-srcinfo` | Regenerate `.SRCINFO` with a real `makepkg` in a container (needs podman) |
| `just aur-bump VERSION` | Point the PKGBUILD at a released tag and refresh the checksum |
| `just aur-publish` | Push `packaging/aur` to the AUR (asks before publishing) |
| `just post-release VERSION` | After a release: pin packaging to VERSION and open the next patch, as one gated PR |
| `just copr-check` | Verify `packaging/copr/retch.spec` has not drifted (offline; run by `just check`) |
| `just copr-bump VERSION` | Point the spec at a released tag: bump `Version`, reset `Release`, add a `%changelog` entry |
| `just brew-check` | Verify `packaging/homebrew/retch.rb` has not drifted (offline; run by `just check`) |
| `just brew-bump VERSION` | Point the formula at a released tag and refresh the checksum from the real tarball |
| `just brew-publish` | Push the formula to the tap at `l1a/homebrew-retch` (asks before publishing) |
| `just pr` | Automated Pre-PR gate — see below |
| `just open-pr` | Runs `just pr`, then `gh pr create` if it passes — the only sanctioned way to open a PR |
| `just merge-pr` | Squash-merge, switch to `main`, reset `WIP.md` — see below |

## The AUR recipes, and why `packaging/aur` is generated

`packaging/aur/` holds the **source** of the published AUR package — both `PKGBUILD` and
`.SRCINFO` — not a copy of it. That distinction is the whole point of these recipes.

It used to be a "reference copy" that nothing rendered, nothing published and nothing checked.
It reached **eleven releases** of lag (0.6.12 in-repo against 0.6.23 published), and because
the copy was inert, the *live* AUR PKGBUILD kept two man-page defects long after they were
fixed in the repo — every Arch install got a man page footed `$DATE` / `retch $pkgver`. A copy
that looks authoritative and is not is worse than no copy at all.

### Releasing to the AUR

The tag must already exist, because the checksum comes from the release tarball:

```bash
just aur-bump 0.7.0                          # verifies the tag, rewrites pkgver/pkgrel/sha256,
                                             # regenerates .SRCINFO
git add packaging/aur && git commit -m "aur: update to 0.7.0"
just aur-publish                             # re-verifies, then pushes (asks first)
```

`just aur-publish` refuses before touching the AUR if the pair disagrees, if the declared
checksum does not match the real tarball, or if the AUR is in a maintenance window. It answers
its confirmation prompt from `AUR_CONFIRM`, an interactive terminal, or piped input — so
`AUR_CONFIRM=n just aur-publish` is a safe way to exercise every preflight check without
publishing anything.

### Never hand-edit `.SRCINFO`

It is generated by a real `makepkg --printsrcinfo` running in `archlinux:base-devel` under
podman, because no development host here runs Arch. The AUR reads `.SRCINFO` for metadata
while *building* from the PKGBUILD, so a pair that disagrees does not fail loudly — the AUR
advertises one version and builds another, and the first person to find out is a user whose
install broke.

### The three packaging guards

`packaging/aur/PKGBUILD`, `packaging/copr/retch.spec` and `packaging/homebrew/retch.rb` all
pin the **last released tag** — each carries that tarball's checksum, so none can be bumped
until the tag exists. That means all three are bumped by a human at release time
(`just post-release` does all three together), and each has an offline guard wired into
`just check` so a forgotten bump cannot reach a commit:
`aur_check.py`, `copr_check.py`, `brew_check.py`.

That arrangement exists because the alternative failed: the PKGBUILD was an inert
"reference copy" with no guard and sat **eleven releases** stale while every CI run was
green. `brew_check.py` cross-checks the formula's version against *both* siblings, so the
three are three independent recordings of one fact.

All three guards deliberately treat "trailing `Cargo.toml`" as **normal** and only flag
"ahead" — trailing by a whole release cycle is the repo's resting state, and a guard that
fires there would be deleted within a week.

The expensive halves run in CI: the `aur` job builds with real `makepkg`, `copr` builds the
SRPM twice (once under mock's environment), and `brew` installs from source on a macOS
runner, runs `brew audit --strict`, and inspects the payload.

**What the `brew` job does NOT prove:** it stages the formula in a `brew tap-new` *local*
tap, which bypasses Homebrew 6.0's trust gate for third-party taps. So it verifies the
formula builds, installs and works — not that a user can `brew tap l1a/retch` without
first running `brew trust`. That requirement is a documentation matter, covered in
[Getting Started](Getting-Started). A local tap is still the right thing to test, because
it exercises the formula in the pull request rather than whatever is already published.

`just check` runs `just aur-check`, which compares the two field-by-field including the
expanded `source` URL. That catches the genuinely dangerous shape: a pair that agrees on the
version and disagrees on the **checksum**.

### What each layer actually proves

| layer | proves | needs |
|---|---|---|
| `just aur-check` | the two files agree with each other | nothing (pure Python) |
| `just aur-bump` | the declared checksum matches the real tarball | network |
| CI `aur` job | the PKGBUILD builds, and the packaged man page is correct | GitHub Actions |

**The CI job runs behind a `paths` filter, so "CI was green" is not the same as "CI checked
the packaging."** It looks at a PR only when that PR touches something that can affect
packaging: `packaging/**`, any `*.rs`, `Cargo.toml`/`Cargo.lock`, the flake, the workflow
itself, or — since v0.9.6 — the **`Justfile`**, where the `aur-*` recipes live. That last one
was a real hole rather than a theoretical one: a fix to the `aur-srcinfo` recipe that
regenerated a byte-identical `.SRCINFO` (#203) touched only the `Justfile`, matched no filter
in any workflow, and reported green having never been looked at.

Note what the job does and does not do. It sources the PKGBUILD, verifies the declared
checksum against the real tag tarball, runs `makepkg -s`, and inspects the packaged man page.
It does **not** run `just`, `aur-srcinfo` or `aur-check` — there is no `just` and no podman in
that container. So it proves the committed pair still builds and packages correctly; it does
not execute the recipes that produced them.

There is deliberately no local `aur-verify` recipe (rusticprofile has one) because retch's CI
runs a real `makepkg` and asserts the packaged man page whenever a PR can affect packaging.

## Releasing: the post-tag packaging bump is a normal PR

Both packaging targets pin the last **released** tag — the PKGBUILD carries its tarball's
sha256, the spec's `Source0` is a tag tarball — so neither can be bumped until the tag exists.
The sequence is therefore:

```bash
git tag -a vX && git push origin vX     # CI builds the GitHub Release
just publish                            # crates.io
just post-release X                     # packaging pinned to X, Cargo.toml opened to X+1
just open-pr                            # after reviewing the diff
just aur-publish                        # after it merges
```

COPR needs no manual step: `copr.yml` rebuilds once `packaging/copr` lands on `main`.

> **Releases up to v0.9.10 committed that packaging bump straight to `main`**, on the
> documented belief that a PR was impossible because `just pr` hard-fails once `Cargo.toml`
> equals the last tag. **That belief was wrong**, and it survived five releases and a backlog
> entry without being tested. Step 2 of the gate is an *equality test against the last tag* —
> not "did this PR bump anything" — so a packaging bump passes as long as it also opens the
> next version, which every PR is supposed to do anyway. `just post-release` does both halves
> in one branch. Verified by rewinding a clone to the real post-tag commit and watching all
> eight gate steps pass on what the recipe produced.

## The COPR spec, and the compromises it names

`packaging/copr/retch.spec` is the third packaging target, beside `packaging/aur` and
`packaging/nixpkgs`. It is written for a COPR project with **"Enable internet access during
builds" ON**, so `cargo build` resolves crates.io at build time and there is no vendor
tarball. Two consequences follow, and both are commented in the spec itself:

- **`--locked` is load-bearing.** With network access and no vendoring it is the only thing
  pinning what gets resolved to what was actually tested. `Cargo.lock` is format 4 with 247
  packages. Never drop it.
- **This will not build in koji.** Fedora proper requires offline builds, so shipping there
  would need a vendor tarball as `Source1` **and** `rusqlite`'s `bundled` feature replaced
  with system sqlite. COPR is the endpoint; those are known, named compromises.

`Version:` tracks the **last released tag**, not `Cargo.toml`, because `Source0` is a tag
tarball that has to exist — the same reason `packaging/aur/PKGBUILD`'s `pkgver` does.

### Building it locally without rpmbuild

No development host here has `rpmbuild` or `mock` (`copr-cli` **is** now installed on
irulan, as of 2026-09-01), so the spec is exercised in a container, the same way `.SRCINFO`
is generated:

```bash
podman run --rm -v "$PWD/packaging/copr:/spec:ro,z" fedora:latest bash -c '
  dnf -y install rpm-build rpmdevtools dnf-plugins-core
  rpmdev-setuptree && cp /spec/retch.spec ~/rpmbuild/SPECS/
  spectool -g -R ~/rpmbuild/SPECS/retch.spec
  dnf -y builddep ~/rpmbuild/SPECS/retch.spec
  rpmbuild -ba ~/rpmbuild/SPECS/retch.spec'
```

Note the mount is **`:z`, never `:Z`** — uppercase assigns a fresh private MCS category pair
that would permanently relabel the directory, and this repo lives under a Syncthing folder
whose own container then could not scan it.

### Two traps that are specific to inspecting an RPM

Both cost a debugging cycle here, and both are checkers failing while the package was correct.

- **rpm compresses man pages**, so the packaged path is `usr/share/man/man1/retch.1.gz`. A
  `%files` entry or an assertion naming the uncompressed `retch.1` reports it missing exactly
  when it is present. The spec uses `retch.1*`. This is the `zipman` trap from the `aur` CI
  job in RPM form.
- **The `fedora` container image sets `tsflags=nodocs`**, so `dnf install` of the built
  package silently skips the man page and a check against the installed path reports it
  missing. Read the payload with `rpm2cpio` instead, or install with `--setopt=tsflags=`.

### Build flags: use Fedora's, and let rpm produce debuginfo

The spec exports `RUSTFLAGS="%{build_rustflags}"` — Fedora's own flags, from
`rust-srpm-macros`:

```
-Copt-level=3 -Cdebuginfo=2 -Ccodegen-units=1 -Cstrip=none -Cforce-frame-pointers=yes --cap-lints=warn
```

That buys distro hardening and codegen policy the spec would otherwise ignore, and the
`-Cdebuginfo=2 -Cstrip=none` half is what makes rpm's debuginfo extraction work at all. A
stock Rust release build emits no DWARF, so rpm finds nothing and the build dies on an empty
debuginfo package — which is why an earlier version of this spec used
`%global debug_package %{nil}` plus a hand-written `strip`. Both are gone.

**This does not ship a debug build**, which is the natural worry and the wrong one.
`-Copt-level=3` is in the same flag set; rpm moves the symbols out into `retch-debuginfo`
and `retch-debugsource` and strips the binary in the main package. Verified after the
change: `file` reports the shipped `/usr/bin/retch` as `stripped`, with zero `.debug_info`
sections, and the main package is *smaller* than the hand-stripped one was.

`rust-packaging`'s `%cargo_prep` / `%cargo_build` are deliberately **not** used. They assume
Fedora's offline, vendored-dependency workflow and write a cargo config with `offline =
true`, which fights the network-enabled build this spec is designed around. They are also
not installed on the development hosts here — only `rust-srpm-macros` is, so `%{cargo_prep}`
expands to nothing and would fail silently. Take the flags, not the machinery.

The two rpmlint errors that remain are spelling false-positives on `fastfetch` and
`neofetch`, which are the actual project names.

### Rebuilding COPR: why the trigger is the packaging commit, not the release

`.github/workflows/copr.yml` rebuilds the COPR package on a push to `main` that touches
`packaging/copr/**` or `.copr/**`. The obvious alternative — rebuild when a GitHub release is
published — is **wrong here**, and it is worth understanding why before anyone "fixes" it.

The spec pins `Version:` and a `Source0` tarball checksum to the last *released* tag, so it
can only be bumped after that tag exists:

| step | what the spec says |
|---|---|
| tag `vX` pushed | the **previous** version |
| release workflow runs, release published | the **previous** version |
| packaging bump committed to `main` | **`vX`** |

A release- or tag-triggered rebuild fires on the first two rows and rebuilds the version COPR
already has. The commit on the third row is the event that actually means "there is something
new to build".

`.copr/**` is in the filter as well, because the Makefile there is what *generates* the SRPM
— a change to it alters the build without touching the spec. That is the same hole that was
closed by adding `Justfile` to `packaging.yml`'s filter.

### One-off setup, and why an uploaded SRPM cannot auto-rebuild

A package first built from an uploaded `.src.rpm` has `source_type='upload'` and
`auto_rebuild: False`. There is no source for COPR to re-fetch, so no webhook and no
`build-package` can act on it. Convert it once:

```
copr-cli edit-package-scm kentobias/retch --name retch \
  --clone-url https://github.com/l1a/retch.git \
  --commit main --method make_srpm --webhook-rebuild off
```

**Two flags are easy to get wrong here, and both were wrong in the first version of this
page.** It is `--method make_srpm`, not `--type` — `--type` selects the *versioning tool*
and only accepts `git` or `svn`. And **no `--subdir`**: COPR runs `.copr/Makefile` from the
repository root, and that Makefile refers to `packaging/copr/retch.spec` relative to the
root, so pointing COPR at a subdirectory breaks it. Check `copr-cli edit-package-scm --help`
rather than trusting a remembered invocation.

`make_srpm` runs `.copr/Makefile`, which fetches `Source0` and builds the SRPM explicitly,
rather than relying on `rpkg`'s handling of remote sources. `--webhook-rebuild off` is
deliberate: the rebuild is driven by GitHub Actions on a path filter, and leaving COPR's own
webhook on as well would double-trigger and rebuild on every unrelated push.

### COPR runs the Makefile inside MOCK, and a container does not reproduce that

This cost a failed build. `.copr/Makefile` originally ran `rpmdev-setuptree` and copied the
spec into `$(HOME)/rpmbuild/SPECS`. That is correct in a plain container — and wrong on COPR,
because **mock redefines rpm's `%{_topdir}` to `/builddir/build`**, so the directory never
existed and the build died with `cp: cannot create regular file
'/builddir/rpmbuild/SPECS/': No such file or directory`.

The local test had been described as "exactly what COPR runs". It was exactly the *command*
and not the *environment*, and the environment held the only difference that mattered.

The Makefile now depends on neither `%{_topdir}` nor `$(HOME)` — it passes `_sourcedir` and
`_srcrpmdir` explicitly with `--define`, so nothing can relocate them.

**Test it both ways.** The second run is the one with diagnostic value:

```bash
# happy path -- catches a Makefile that hardcodes /builddir/build, which would work on
# COPR and break every development box
podman run --rm -v "$PWD:/src:ro,z" fedora:latest bash -c '
  dnf -y install make rpm-build rpmdevtools
  cp -r /src /work && cd /work && mkdir -p /tmp/out
  make -f .copr/Makefile srpm outdir=/tmp/out'

# mock's environment -- BOTH variables, in a FRESH container
podman run --rm -v "$PWD:/src:ro,z" fedora:latest bash -c '
  dnf -y install make rpm-build rpmdevtools
  cp -r /src /work && cd /work && rm -rf .copr-sources
  mkdir -p /builddir /tmp/out
  export HOME=/builddir
  echo "%_topdir /builddir/build" > /builddir/.rpmmacros
  make -f .copr/Makefile srpm outdir=/tmp/out'
```

> **Corrected 2026-09-01 (v0.9.10) — the version of this recipe published here until now
> could not fail.** It set `%_topdir` alone, leaving `HOME=/root`. Under those conditions the
> **pre-fix Makefile passes**: `rpmdev-setuptree` simply builds its tree wherever `_topdir`
> points, and the copy into `$(HOME)/rpmbuild/SPECS` still succeeds. Reproducing the real
> failure needs **`HOME=/builddir` as well**, because `/builddir/rpmbuild/SPECS` is the path
> the error message actually names. It also needs a **fresh container**: reusing one lets the
> happy-path run leave `/root/rpmbuild` behind for the second run to find, which hides the
> failure a second way.
>
> Verified by reconstructing the pre-fix Makefile from commit `a606bbe` and watching it die
> with the exact production message, then confirming the current one passes under the
> identical condition. A regression test nobody has watched fail is not yet a regression test.

**Since v0.9.10 this runs in CI**, so it is no longer something to remember to do by hand —
see the layers table below.

### The drift guard: `just copr-check` and the `copr` CI job

`Version:` is bumped by a human, at release time, in a separate commit. Until v0.9.10 nothing
checked the result — which is the exact construct, and the exact missing guard, that let
`packaging/aur/PKGBUILD` sit **eleven releases** stale while CI stayed green. `just check` now
runs `scripts/copr_check.py`, which asserts five things, all offline:

1. `Version:` equals `packaging/aur/PKGBUILD`'s `pkgver`. Both record the last released tag,
   so a disagreement means one of them was not bumped. This is the load-bearing check.
2. `Version:` is not **ahead** of `Cargo.toml`. One-sided deliberately: the spec trails by a
   whole release cycle by design, and a guard that fired on the normal state would be deleted.
3. The newest `%changelog` entry matches `Version:`-`Release:`. rpm does not care, so it
   drifts silently — and the changelog is what a user reads to see what they installed.
4. `Source0` still refers to `%{version}` rather than a hardcoded number, which would decouple
   the tarball from `Version:` while leaving both fields looking correct.
5. `cargo build` still passes `--locked`. With internet-enabled COPR builds and no vendor
   tarball it is the only thing pinning resolution; before this it was a comment saying
   "Never drop it", which is not a guard.

It **parses** the spec rather than calling `rpmspec`, for two reasons: `rpmspec` does not
exist on Windows or macOS, where `just check` is expected to run, and it *expands macros* —
which would make a hardcoded `Source0` and a `%{version}` one indistinguishable, deleting
check 4 entirely.

### What each layer actually proves (COPR)

| layer | proves | needs |
|---|---|---|
| `just copr-check` | the spec is internally consistent and agrees with the AUR pair | nothing (pure Python) |
| `just copr-bump` | the tag being pinned actually exists | network |
| CI `copr` job | the SRPM builds, in a plain environment **and** under mock's | GitHub Actions |
| COPR itself | the RPM builds, `%check` passes, on 4 chroots | a packaging commit on `main` |

The CI job deliberately builds the **SRPM**, not the RPM: COPR already does the full
~6-minute build on every packaging commit, so what CI adds is a signal *before* merge, which
is the thing COPR cannot give.

**`.copr/**` is in `packaging.yml`'s `pull_request` paths filter as of v0.9.10, and its
absence was a real hole.** `copr.yml` watches `.copr/**`, but only on *push to main* — so a
PR touching only `.copr/Makefile` was verified by nothing at all. That is how the v0.9.9 bug
described above reached `main` and failed on COPR rather than in CI. It is the same hole
v0.9.6 closed for the `Justfile`, one directory over.

### Install paths: use the macros, and check the convention against the population

The spec installs to `%{bash_completions_dir}`, `%{zsh_completions_dir}` and
`%{fish_completions_dir}` rather than hardcoded paths, so a future Fedora relocation is
followed automatically. All three directories are owned by `filesystem`.

Naming is where a small sample misleads. `ripgrep`, `fd-find` and `bat` all install
`<cmd>.bash`, which makes a bare `retch` look wrong. Across the whole directory it is the
reverse: **1382 completion files, only 10 use a `.bash` suffix** — `git`, `dnf`,
`systemctl`, `ssh`, `flatpak` and `chezmoi` all use the bare command name, and
bash-completion's loader accepts either form. All 69 files in `zsh/site-functions` are
`_`-prefixed, and fish uses `<cmd>.fish`. Check the population, not three packages.

### Optional runtime dependencies

Every external binary retch probes is optional — a missing one makes the field absent, never
an error — so none is a hard `Requires`. They are split between `Recommends` (light:
`chafa`, `curl`, `iproute`, `dmidecode`) and `Suggests` (the desktop stack), because dnf
installs `Recommends` by default and dragging NetworkManager, bluez and xrandr onto a server
install would be obnoxious. Establish these with `dnf repoquery`, not from memory: `xrandr`
is its own package rather than part of `xorg-x11-server-utils`, **`wireless-tools` no longer
exists in Fedora 44** (so `iwgetid` is not listed), and `zpool` is not packaged in Fedora at
all.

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

**It takes a command NAME, never a path** (v0.9.4). Passing a path made the helper write the
completion script *over the binary it was asked to read*. The output path is
`directory / pattern.format(bin=binary)`, and `Path("/dest") / "/abs/path"` discards the left
operand -- so an absolute argument relocated every write onto the path itself. Worse, `--from-path`
runs `[binary]`, so a path *worked for the read* and only broke the write: generation succeeded and
then destroyed its own input, exit 0, nothing printed. It is now refused before any file is written.
Use `just install-completions`, or `python3 scripts/install_completions.py retch --from-path`.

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

  **A local upload used to rewrite the whole of `dev/bench/data.js`** — the gh-pages commit
  showed `1 insertion / ~22k deletions`, and the next CI run showed the inverse. That was
  cosmetic (the dashboard parses either form) but it buried each upload's one real change in a
  whole-file diff. Fixed in v0.9.11: the script now serialises the file exactly as
  `github-action-benchmark` does. If you ever touch that serialisation, all three details
  matter — `indent=2`, `ensure_ascii=False` (JavaScript does not escape non-ASCII and Python's
  default does), and **no trailing newline**. Verify by round-tripping a CI-written `data.js`
  and comparing sha256; three of the four plausible combinations do not reproduce it.
