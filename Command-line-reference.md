# Command line reference

```
libdock [OPTIONS] [ZIP ...]
```

With one or more ZIP paths the archives are imported once and the program
exits. With no arguments, Windows opens the GUI; other systems start the folder
watcher.

## Website commands

| Option | Meaning |
| --- | --- |
| `--search <TERM>` | Search the catalogue; results include a ref for each part. |
| `--page <N>` | Result page to show (25 per page, default 1). |
| `--limit <N>` | Maximum results shown (default 20). |
| `--manufacturer <NAME>` | Only this manufacturer (names appear in the JSON output). |
| `--part <REF>` | Show part metadata and the catalogue's part ID. |
| `--download <REF>` | Download the model ZIP and import it into KiCad (needs an account: see below). |
| `--no-import` | With `--download`, save the ZIP only. |
| `--json` | Machine-readable output. |

A `REF` is any of: a `/part-view/...` URL, `PART_NUMBER|MANUFACTURER`, a bare
part number, or a numeric part ID. The site serves at most 40 pages (1,000
results) per query; narrow with `--manufacturer` or a longer term.

## Library options

| Option | Meaning |
| --- | --- |
| `--library-dir <DIR>` | Global library folder. |
| `--project <DIR>` | Save into `<DIR>/libs/libdock` of a KiCad project; model paths use `${KIPRJMOD}`. |
| `--register` | List the library in KiCad's tables after importing. Opt-in on the command line. |
| `--overwrite` | Replace parts that already exist. |
| `--downloads-dir <DIR>` | Folder for downloaded ZIPs and the one the watcher monitors. |

## Updates

| Option | Meaning |
| --- | --- |
| `--check-update` | Check GitHub for a newer release and show what is new. |
| `--update` | Install the newest release (Windows). Elsewhere it shows the download page. |

## Settings and modes

| Option | Meaning |
| --- | --- |
| `--config-dir <DIR>` | Folder holding `libraries.xml` and `settings.xml`. |
| `--save-config` | Write the effective settings and exit. |
| `--no-instructions` | Set `ShowInstruction` to 0 in the saved settings. |
| `--gui` | Open the GUI. |
| `--watch` | Run the headless folder watcher. |
| `--interval <SECONDS>` | Watcher poll interval (default 2). |
| `--version`, `--help` | Version and usage. |

## Environment variables

| Variable | Meaning |
| --- | --- |
| `LIBDOCK_BASE_URL` | Alternative site address (must start with `http`). |
| `LIBDOCK_MAX_DOWNLOAD_MB` | Raise or lower the maximum accepted download size. |
| `LIBDOCK_EMAIL`, `LIBDOCK_PASSWORD` | Sign-in for `--download`; the site serves model downloads only to signed-in accounts. |
| `LIBDOCK_BROWSER` | Path of the Chromium-based browser (Edge, Chrome, Chromium) to use for website requests. |

## Examples

```sh
libdock --search STM32 --json
libdock --search STM32 --manufacturer STMicroelectronics --page 2
libdock --part "/part-view/NE555DR/Texas%20Instruments" --json
libdock --download NE555DR
libdock --download NE555DR --project "C:\Projects\My Board" --register
libdock LIB_NE555DR.zip
libdock --downloads-dir ~/Downloads --interval 2 --watch
```
