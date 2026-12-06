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
| `src/web.rs` | Website client (search, part detail, download) on top of `curl` |
| `src/zipio.rs` | Archive staging and extraction |
| `src/pipeline.rs` | The import: staging → library folders → model path rewrite |
| `src/merge.rs` | Merging symbol fragments into the library files |
| `src/kicad.rs` | KiCad table detection, registration and backups |
| `src/config.rs` | Settings, destinations, `libraries.xml` / `settings.xml` |
| `src/watcher.rs` | Folder watcher |
| `src/gui.rs`, `src/gui/` | egui application |
| `src/footprint.rs`, `src/preview.rs` | Footprint drawing and preview images |

## Branding assets

`assets/logo.svg` is the source. `python assets/build_assets.py` (needs
`pip install pymupdf`) regenerates the PNG icons, `libdock.ico`, the README
banner and the social preview. The accent color is amber `#F59E0B`.

## Releasing

1. Move *Unreleased* in `CHANGELOG.md` under a new version heading.
2. Bump `version` in `Cargo.toml`; commit.
3. `git tag -a vX.Y.Z -m "libdock X.Y.Z" && git push origin main vX.Y.Z`.

The `Release` workflow builds the three platform archives and attaches them to
a GitHub Release with generated notes.

See also [CONTRIBUTING.md](https://github.com/Hashem6060/libdock/blob/main/CONTRIBUTING.md).
