# Troubleshooting

## Search or download fails

libdock uses the site's web pages and a download endpoint; there is no public
API. If the site changes its markup or access rules, search or download can
break until libdock is updated.

- Check that you can open https://componentsearchengine.com in a browser.
- libdock needs Microsoft Edge, Google Chrome or Chromium. If none is found it
  says so; install one or set `LIBDOCK_BROWSER` to its executable.
- The first request starts the browser and can take a few seconds. If the site
  shows a check a person must complete, a browser window opens: finish the check
  there and libdock carries on.
- If a download is refused (HTTP 403) or the browser check is never completed,
  try again later; the site's protection can block repeated requests.
- Open the **Activity log** in the GUI, or run the same command with `--json`,
  and include the message in a bug report.

## "The site only serves model downloads to signed-in accounts"

Models can be downloaded only with a Component Search Engine account. Enter your
email and password in **Settings → Account** (use **Test sign-in** to check
them), or set `LIBDOCK_EMAIL` and `LIBDOCK_PASSWORD` for the command line.

## The update did not install

The update replaces `libdock.exe` itself, so the folder must be writable and the
program must have been started from it. If it fails, download the installer or
archive from the
[Releases page](https://github.com/Hashem6060/libdock/releases) instead. Turn the
startup check off in **Settings → Updates** if you do not want it.

## "model request" parts have nothing to download

Some parts only have a request page on the site. libdock reports this; there
is no archive to import.

## Search stops at 1,000 results

The site serves at most 40 pages per query. Add `--manufacturer` (or the
Manufacturer filter) or a longer search term.

## KiCad does not show `Libdock_Parts`

- Restart KiCad or reopen the project after the first registration.
- In KiCad, open *Preferences → Manage Symbol Libraries* (and Footprint
  Libraries) and check that `Libdock_Parts` is listed under the Global or
  Project tab you expect.
- Make sure Settings points at the KiCad version you actually run. On macOS the
  settings folder is not detected automatically yet (KiCad keeps it in
  `~/Library/Preferences/kicad`); choose it in Settings.
- If you work in a project library, the project's own tables must be used, so
  open the project, not just the file.

## The 3D model is missing in KiCad

- For a global library the model path is absolute: moving the library folder
  breaks it. Re-import (with *replace existing*) after moving.
- For a project library the path uses `${KIPRJMOD}`; open the board from its
  project so KiCad can resolve it.

## A part was skipped

Parts already in the library are skipped. Tick *replace existing parts* in
Settings or pass `--overwrite`.

## Reporting a bug

Open an issue with your libdock version (`libdock --version`), your OS and
KiCad version, and the log text:
https://github.com/Hashem6060/libdock/issues/new/choose
