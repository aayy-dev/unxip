# scripts

## `xcinstall`

Self-contained Bash wrapper (macOS Bash 3.2 compatible) for installing Xcode `.aea` and `.xip` archives into `/Applications/Xcode-<label>.app`, managing the `/Applications/Xcode.app` symlink, clearing quarantine when needed, and optionally activating command line tools.

- Detects archive format by magic bytes (`AEA1` for `.aea`, `xar!` for `.xip`).
- Uses `archiveutil extractXcodeAEA` for `.aea` archives by default (cloning quarantined `.aea` files via APFS `cp -c` to skip quarantine propagation), with an opt-in `--skip-verify` flag that streams `aea decrypt | aa extract` using the leaf key in the archive header (skips Apple certificate chain trust verification).
- Uses `unxip` for `.xip` archives (with optional `--system-xip` fallback to `/usr/bin/xip --expand`).
- Stores saved defaults directly inside the script via `--set-default`, `--show-defaults`, and `--reset-defaults` (no external config file).

### Usage

```sh
# Install interactively
./scripts/xcinstall ~/Downloads/Xcode_27.3.xip

# Save preferred defaults once
./scripts/xcinstall --set-default --label auto --existing rename --symlink --activate

# Unattended install (fails early if any required flag is missing)
./scripts/xcinstall ~/Downloads/Xcode_27.4.aea --non-interactive
```

Run `./scripts/xcinstall --help` for the full list of options.
