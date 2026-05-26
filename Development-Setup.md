# Development Setup

To build and contribute to `retch`, ensure you have the following prerequisites installed on your system.

## Prerequisites
- **Rust** (latest stable toolchain)
- **just** (command runner for checking format, running tests, and compiling documentation)
- **pandoc** (required for generating the manual pages via `just man`)
- **hyperfine** (optional, required for local CLI execution speed benchmarking)

## Local Setup
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/l1a/retch.git
   cd retch
   ```
2. **Build the Project:**
   ```bash
   cargo build --release
   ```
3. **Run Code Quality Checks:**
   Before committing or opening a pull request, always run:
   ```bash
   just check
   ```
   This executes code formatting checks and clippy warning lints.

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
