# Development

## Build and check

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

CI runs exactly this on Linux, Windows and macOS for every push and pull
request. Tests must not use the network or the real KiCad configuration.

## Source map

| File | Role |
| --- | --- |
| `src/main.rs` | Command-line parsing and mode selection |
| `src/web.rs` | Website client (search, part detail, download); every request goes through `browser.rs` |
| `src/browser.rs` | Embedded Chromium-family browser driven over the DevTools Protocol; passes the site's Cloudflare check and runs requests from inside the page |
| `src/update.rs` | Update check and Windows self-update from GitHub releases |
| `src/zipio.rs` | Archive staging and extraction |
| `src/pipeline.rs` | The import: staging → library folders → model path rewrite |
| `src/merge.rs` | Merging symbol fragments into the library files |
| `src/kicad.rs` | KiCad table detection, registration and backups |
| `src/config.rs` | Settings, destinations, `libraries.xml` / `settings.xml` |
| `src/watcher.rs` | Folder watcher |
| `src/library.rs` | Reads back the parts in a library folder |
| `src/gui.rs` | GUI state, background threads, shortcuts, window layout |
| `src/gui/theme.rs` | Palette (dark/light), fonts, icons, egui style |
| `src/gui/widgets.rs` | Buttons, tabs, chips, cards, skeletons, progress ring, toasts |
| `src/gui/*_view.rs`, `chrome.rs` | The screens, the top and status bars (`update_view.rs`: update notice and the Updates settings) |
| `installer/libdock.iss` | Inno Setup script for the Windows installer |
| `src/footprint.rs`, `src/preview.rs` | Footprint drawing and preview images |

## Look and feel

Colors come from the palette in `src/gui/theme.rs`; never hard-code a color in a
screen, read `p()` so both themes keep working. Use the widgets in
`src/gui/widgets.rs` instead of raw egui buttons so hover animation and sizing
stay consistent. Fonts and icons are subsets embedded from `assets/fonts`
(`assets/fonts/README.md` explains how to add an icon).

## Branding assets

`assets/logo.svg` is the source. `python assets/build_assets.py` (needs
`pip install pymupdf`) regenerates the PNG icons, `libdock.ico`, the README
banner and the social preview. The accent color is amber `#F59E0B`.

## Releasing

1. Move *Unreleased* in `CHANGELOG.md` under a new version heading.
2. Bump `version` in `Cargo.toml`, run `cargo build` so `Cargo.lock` follows;
   commit both.
3. `git tag -a vX.Y.Z -m "libdock X.Y.Z" && git push origin main vX.Y.Z`.

The `Release` workflow fails if the tag and `Cargo.toml` disagree. It builds the
three platform archives and the Windows installer and attaches them to a GitHub
Release with generated notes. Running copies find the release through the
*latest release* on GitHub, and the Windows self-update downloads the asset
ending in `x86_64-pc-windows-msvc.zip`, so keep that name. The version must be
higher than the previous release, otherwise installed copies do not see it.

See also [CONTRIBUTING.md](https://github.com/Hashem6060/libdock/blob/main/CONTRIBUTING.md).
