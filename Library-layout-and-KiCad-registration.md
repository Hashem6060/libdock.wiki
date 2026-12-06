# Library layout and KiCad registration

## Files written

```
<library-dir>/
├── Libdock_Parts.kicad_sym      # KiCad 6+ symbols
├── Libdock_Parts.lib            # legacy symbols
├── Libdock_Parts.dcm            # legacy symbol descriptions
├── Libdock_Parts.pretty/        # footprints (*.kicad_mod)
└── Libdock_Parts.3dshapes/      # 3D models (*.stp)
```

`<library-dir>` defaults to `Documents/KiCad/libdock` (global) or
`<project>/libs/libdock` (project). In KiCad the library appears as
`Libdock_Parts`, for example `Libdock_Parts:NE555DR`.

## What an import does

1. Reads the downloaded `LIB_*.zip` (waits until the browser has finished
   writing it) and extracts only what it needs: the `.epw` metadata, the
   `3D/*.stp` model, and the `KiCad/` symbol and footprint files.
2. Creates the `.pretty` and `.3dshapes` folders.
3. Copies the model into `Libdock_Parts.3dshapes`.
4. Rewrites the `(model ...)` path in the footprint so KiCad finds the model:
   an absolute path for the global library, `${KIPRJMOD}/...` for a project
   library. Position, scale and rotation lines are left alone.
5. Merges the symbol into `Libdock_Parts.kicad_sym` (and the legacy `.lib` and
   `.dcm`). A part that is already in the library is skipped unless you choose
   to overwrite.
6. Removes the extracted staging files. Only the ZIP stays (if kept).

A download that contains only 3D models and no `.epw` is reported as
*3D Model Only* and left in the downloads folder.

## Registration

KiCad only shows a library once it is listed in a library table:

- **Global library**: `sym-lib-table` and `fp-lib-table` in KiCad's settings
  folder (`%APPDATA%\kicad\<version>` on Windows, `~/.config/kicad/<version>`
  on Linux). The newest version folder is used unless you choose one in
  Settings.
- **Project library**: the two tables inside the project folder.

libdock only ever adds or updates the single `Libdock_Parts` entry. Before it
first changes an existing table it copies it to `<table>.libdock.bak`. It
creates the library files first, so KiCad never sees an entry pointing at
something that does not exist. Running it again changes nothing.

Restart KiCad (or reopen the project) to see changes to the tables.

To undo: remove the `Libdock_Parts` line from the table, or restore the
`.libdock.bak` copy.
