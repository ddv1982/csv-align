# CSV Align

![Rust 2024](https://img.shields.io/badge/Rust-2024-b7410e?style=flat-square)
![Tauri 2.11](https://img.shields.io/badge/Tauri-2.11-ffc131?style=flat-square)
![React 19](https://img.shields.io/badge/React-19-61dafb?style=flat-square)
![TypeScript 6.0](https://img.shields.io/badge/TypeScript-6.0-3178c6?style=flat-square)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff?style=flat-square)

CSV Align is a desktop and web app for comparing two CSV files side by side.

It is designed for practical reconciliation work: matching rows by selected keys, comparing chosen columns in a controlled order, highlighting differences clearly, and exporting the results.

## Core features

- Load two local CSV files
- Auto-detect headers and column types
- Select key columns for row matching
- Pair comparison columns manually in left/right order
- Save and load pair-order selections for repeat work
- Auto-pair confident comparison columns when reliable matches are available
- Review matches, mismatches, missing rows, ignored rows, and duplicate keys
- Filter results and export the final comparison to CSV or HTML
- Save and load comparison snapshots when you need to reopen a finished result set
- Run as either a local web app or a native desktop app

## Install

Desktop builds are published on the GitHub Releases page:

- [Releases](https://github.com/ddv1982/csv-align/releases)

### macOS

Download the `.dmg` for your Mac from the latest release:

- Apple Silicon: `aarch64` / ARM64
- Intel: `x86_64`

Open the `.dmg` and drag CSV Align into Applications.

### Linux

Linux builds require a distro with **WebKitGTK 4.1**. When building from
source on Debian or Ubuntu, install `libdbus-1-dev` alongside the usual Tauri
prerequisites.

Enable the repository once per machine:

```bash
bash <(curl -fsSL https://github.com/ddv1982/csv-align/releases/latest/download/install-apt-repo.sh)
```

The setup script downloads the repository setup package to a temporary file, verifies it against a GPG-signed SHA256 sidecar from the release, installs the CSV Align archive keyring and APT source configuration, then removes the temporary files.

Refresh APT metadata:

```bash
sudo apt update
```

Install CSV Align:

```bash
sudo apt install csv-align
```

After the repository is enabled, use normal `sudo apt update` and `sudo apt install csv-align` commands for installs and updates. CSV Align can also be installed by searching for “CSV Align” in GNOME Software or Ubuntu Software after package/AppStream metadata has refreshed.

The standalone `.AppImage`, `.deb`, and `.rpm` release assets remain available as direct-download fallback options. Use the `.rpm` package on RPM-based distributions such as Fedora, RHEL-compatible, and openSUSE systems that provide WebKitGTK 4.1.

## Quick start

### Prerequisites

- Rust 1.92+ (minimum supported version, tested with locked dependencies)
- Node.js 22+
- npm

### Run the web app locally

1. Clone the repository:

   ```bash
   git clone https://github.com/ddv1982/csv-align.git
   cd csv-align
   ```

2. Install frontend dependencies:

   ```bash
   cd frontend
   npm install
   cd ..
   ```

3. Build the frontend:

   ```bash
   cd frontend && npm run build
   cd ..
   ```

4. Start the local server:

   ```bash
   cargo run
   ```

5. Open `http://127.0.0.1:3001`

### Run the desktop app locally

Make sure you have already installed the frontend dependencies with `cd frontend && npm install`.

Install the Tauri CLI first:

```bash
cargo install tauri-cli --locked --version "2.13.0"
```

```bash
cargo tauri dev
```

## How it works

1. Load File A and File B.
2. Choose matching key columns.
3. Choose comparison columns manually or use auto-pair when confident matches are available.
4. Run the comparison.
5. Review the results and export if needed.

### Saved work

- **Pair-order files** save the selected key and comparison-column order for the currently loaded CSV pair. Load them while configuring a new comparison to reuse a known column order.
- **Comparison snapshots** save a completed result set. Loading a snapshot opens the Results step in read-only mode so the saved rows, summary, mappings, and file labels stay consistent. Use **Reset** to start a new editable comparison after reviewing a snapshot.

## Auto-pairing

Auto-pairing is intentionally conservative. It helps fill in confident one-to-one comparison matches, but it does not force weak guesses.

See [docs/auto-pairing.md](docs/auto-pairing.md).

## Build and test

If you want the frontend dev server for UI work, run `cd frontend && npm run dev`. The main local app flow above uses the built frontend served by the Rust app.

### Tests

```bash
# Run these commands from the repository root.
# Core Rust tests
cargo test

# Desktop wrapper tests
cargo test --manifest-path src-tauri/Cargo.toml

# Frontend tests
npm --prefix frontend test

# Minimum supported Rust version (install with rustup if needed)
cargo +1.92.0 test --locked
cargo +1.92.0 test --locked --manifest-path src-tauri/Cargo.toml
```

### Dependency security

Dependabot groups routine updates weekly. The Dependency Audit workflow scans
the npm and both Cargo lockfiles on dependency pull requests and every Monday.
Repository maintainers can subscribe to **Watch → Custom → Security alerts**
and enable the Dependabot email digest in their GitHub notification settings.

[RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543.html)
remains visible in the Cargo audit summaries. CSV Align uses `chrono` to parse
user-supplied date formats stored in comparison configurations. Removing it
requires a compatible parser and an audit of existing saved formats. The Tauri
lockfile also records it as an optional dependency of `serde_with`.

### Production builds

```bash
# Run these commands from the repository root.
# Frontend build
npm --prefix frontend run build

# Rust backend build
cargo build --release

# Desktop build
cargo tauri build
```

Desktop bundles are written to `src-tauri/target/release/bundle/`.

## Project structure

```text
csv-align/
├── src/          # Shared Rust backend and comparison logic
├── src-tauri/    # Native desktop wrapper
├── frontend/     # React + TypeScript UI
├── tests/        # Rust integration/regression tests for public workflows and APIs
├── docs/         # Supporting documentation
└── samples/      # Example CSV files
```

Top-level `tests/` is for public Rust integration coverage; frontend Vitest files stay colocated under `frontend/src/`.

## Documentation

- [Project wiki](https://github.com/ddv1982/csv-align/wiki)
- [Auto-pairing](docs/auto-pairing.md)
- [Release workflow](docs/releasing.md)
- [Changelog](CHANGELOG.md)

## Notes for maintainers

Documentation-only updates do **not** require a version bump or a tagged release. They can be committed and pushed directly to `main`.

For real releases, keep the documented version-bearing files in sync and validate them with `python3 scripts/check_release_metadata.py` before tagging. The documented release flow now expects the Rust, Tauri, and frontend validation suite to pass before artifacts are published. Release commits should follow the repo's Conventional Commit convention, for example `chore(release): v2.1.4`.

## License

Licensed under the [MIT License](LICENSE).
