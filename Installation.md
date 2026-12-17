# Installation

## Requirements

- **KiCad**. Tested with KiCad 10; the library uses the `.kicad_sym` and `.kicad_mod` formats of KiCad 6 and newer, plus the legacy `.lib`/`.dcm` files.
- **A Chromium-based browser**: Microsoft Edge (included with Windows 10 and 11),
  Google Chrome or Chromium. libdock starts it in the background to reach the
  catalogue site, which blocks ordinary programs with a Cloudflare check. Set
  `LIBDOCK_BROWSER` to the browser's executable to choose a specific one.
- **A free Component Search Engine account** to download models (searching and
  previews of results work without one). Enter it in Settings.

## Download a release

Go to the [Releases page](https://github.com/Hashem6060/libdock/releases) and
download the file for your system:

| System | File |
| --- | --- |
| Windows (x64), installer | `libdock-<version>-setup.exe` |
| Windows (x64), portable | `libdock-<version>-x86_64-pc-windows-msvc.zip` |
| Linux (x64) | `libdock-<version>-x86_64-unknown-linux-gnu.tar.gz` |
| macOS (Apple silicon) | `libdock-<version>-aarch64-apple-darwin.tar.gz` |

The Windows installer installs for your user only (no administrator rights) into
`%LOCALAPPDATA%\Programs\libdock`, adds a Start menu entry and an uninstaller.
The archives just need unpacking anywhere; run `libdock` (`libdock.exe` on
Windows). Nothing is written outside the folders listed in
[Library layout](Library-layout-and-KiCad-registration) and the settings folder.

> Windows and macOS may warn about an unsigned program from the internet.
> Binaries are built by the project's public GitHub Actions workflow from the
> tagged source.

## Updates

When the GUI starts, libdock asks GitHub whether a newer release exists (switch
this off in **Settings → Updates**) and shows a notice at the top of the window.
On Windows, **Update now** downloads the release, replaces `libdock.exe` and
offers **Restart now**; run from a folder you can write to (the installer's
folder qualifies). On Linux and macOS the notice links to the release page.
From a terminal: `libdock --check-update`, then `libdock --update`.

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
