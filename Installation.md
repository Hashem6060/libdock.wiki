# Installation

## Requirements

- **KiCad**. Tested with KiCad 10; the library uses the `.kicad_sym` and `.kicad_mod` formats of KiCad 6 and newer, plus the legacy `.lib`/`.dcm` files.
- **curl** on your `PATH`. Windows 10 and 11 include `curl.exe`; on Linux and
  macOS install it with your package manager if it is missing.

## Download a release

Go to the [Releases page](https://github.com/Hashem6060/libdock/releases) and
download the archive for your system:

| System | File |
| --- | --- |
| Windows (x64) | `libdock-<version>-x86_64-pc-windows-msvc.zip` |
| Linux (x64) | `libdock-<version>-x86_64-unknown-linux-gnu.tar.gz` |
| macOS (Apple silicon) | `libdock-<version>-aarch64-apple-darwin.tar.gz` |

Unpack it anywhere and run `libdock` (`libdock.exe` on Windows). There is no
installer and nothing is written outside the folders listed in
[Library layout](Library-layout-and-KiCad-registration) and the settings folder.

> Windows and macOS may warn about an unsigned program from the internet.
> Binaries are built by the project's public GitHub Actions workflow from the
> tagged source.

## Build from source

You need Rust 1.95 or newer.

```sh
git clone https://github.com/Hashem6060/libdock.git
cd libdock
cargo build --release
```

The binary is `target/release/libdock`. On Linux the GUI needs the usual
windowing libraries (`libxkbcommon`, `libwayland`, GTK 3 for file dialogs).

## Where settings are stored

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\libdock` |
| Linux / macOS | `$XDG_CONFIG_HOME/libdock` or `~/.config/libdock` |

Two small XML files live there: `libraries.xml` and `settings.xml`. Use
`--config-dir` to choose another folder.

## Platform status

libdock is developed and tested on Windows. Linux and macOS builds are compiled
and unit-tested in CI, but the GUI has not been run there yet; please report
what you find.
