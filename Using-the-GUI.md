# Using the GUI

Start `libdock` with no arguments on Windows, or `libdock --gui` on any system.

![libdock window](https://raw.githubusercontent.com/Hashem6060/libdock/main/assets/screenshot.png)

## First run: choose where parts go

Open **Settings** and pick one destination:

- **Global library**: one folder shared by every KiCad project. libdock lists
  it in KiCad's own library tables. 3D model paths are absolute.
- **Project library**: a folder inside one KiCad project (default
  `<project>/libs/libdock`), listed in that project's own tables. 3D model paths
  use `${KIPRJMOD}`, so the project can be moved or shared. Choose the project
  folder; the page tells you whether it found a `.kicad_pro` file.

Other sections:

- **Downloads**: folder for downloaded ZIPs, whether to keep the ZIP, replace
  existing parts, or *download only* (skip the KiCad import).
- **Account** (optional): email and password. Downloads work without an
  account. The password is kept in memory for the session only.
- **Appearance and tools**: dark/light theme and the folder watcher.

Changes apply at once. A bar shows *Unsaved changes* with **Save settings**
and **Revert**.

## Find and import a part

1. Type a part number or family (`STM32F4`, `NE555DR`) and press **Search**.
   The header shows how many parts match.
2. Page with **First / Prev / Next / Last**. Narrow the whole search with
   **Manufacturer**; sort or filter just the current page with **Sort page by**
   and **Show** (all, symbols + footprints, 3D models, complete set).
3. Each card shows the badges **Schematic symbol**, **PCB footprint** and
   **3D model**, and previews of the 3D model and the footprint.
4. Click a picture, the part number or **Details** to see the real footprint
   drawn large from the part's `.kicad_mod` (drag to pan, Ctrl+scroll or +/- to
   zoom) plus the pad count and STEP size. **Esc** or **Back to results** returns
   to the same page.
5. Press **Download**. The ZIP is fetched and imported into your library. A
   model already fetched for the preview is reused, so nothing downloads twice.

The status bar and the collapsible **Activity log** show progress and errors.

## Register the library with KiCad

If KiCad does not list the library yet, a notice offers **Register in KiCad**.
You can also tick *List the library in KiCad's tables after every import* in
Settings. Restart KiCad (or reopen the project) afterwards. Details:
[Library layout and KiCad registration](Library-layout-and-KiCad-registration).

## Import archives downloaded in a browser

In Settings, **Start watching** imports `LIB_*.zip` files that appear in the
downloads folder.
