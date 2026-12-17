# Using the GUI

Start `libdock` with no arguments on Windows, or `libdock --gui` on any system.

![Search results](https://raw.githubusercontent.com/Hashem6060/libdock/main/assets/screenshot.png)

The window has three tabs: **Search**, **Library** and **Settings**. The chip at
the top right shows where parts are saved and whether KiCad lists the library;
click it to change that. The sun/moon button switches between the dark and
light theme, and the keyboard button lists the shortcuts.

## First run: choose where parts go

On first launch a welcome screen offers **Choose where parts are saved**. In
**Settings** pick one destination:

- **Global library**: one folder shared by every KiCad project. libdock lists
  it in KiCad's own library tables. 3D model paths are absolute.
- **Project library**: a folder inside one KiCad project (default
  `<project>/libs/libdock`), listed in that project's own tables. 3D model paths
  use `${KIPRJMOD}`, so the project can be moved or shared. Choose the project
  folder; the page tells you whether it found a `.kicad_pro` file.

Other sections:

- **Downloads**: folder for downloaded ZIPs, whether to keep the ZIP, replace
  existing parts, or *download only* (skip the KiCad import).
- **Account**: your free Component Search Engine email and password, needed to
  download models (searching works without them). **Test sign-in** checks them.
  The email is saved with the settings; the password is kept in memory for the
  session only.
- **Updates**: whether libdock looks for a new version at startup, a **Check
  now** button and the installed version.
- **Appearance and tools**: theme, list or grid results, the shortcut list and
  the folder watcher.

Changes apply at once. A bar shows *Unsaved changes* with **Save settings**
and **Revert**. The theme and the list/grid choice are saved with the rest.

## Updates

When a newer release exists, a notice appears under the top bar: **Update now**
(Windows) downloads and installs it and then offers **Restart now**; **What's
new** opens the release page; **Later** hides the notice. On Linux and macOS the
button opens the release page instead.

## Find and import a part

1. Type a part number or family (`STM32F4`, `NE555DR`) and press **Enter**.
   `Ctrl+K` focuses the box from anywhere. On an empty screen, the example
   chips start a search for you.
2. The header shows how many parts match. Page with the arrows (or
   `Alt+←` / `Alt+→`). Narrow the whole search with **Manufacturer**; sort or
   filter just the current page with **Sort** and the chips (all, symbols +
   footprints, 3D models, complete set). Switch between **list** and **grid**
   with the toggle at the right.
3. Each card shows the badges **Symbol**, **Footprint** and **3D model**, and
   previews of the 3D model and the footprint. Parts you already have are
   marked **In library**.
4. Click a picture, the part number or **Details** for the detail screen: the
   real footprint drawn large from the part's `.kicad_mod` (drag to pan,
   `Ctrl`+scroll or the +/− buttons to zoom), the 3D picture, the pad count and
   the STEP size. `Esc` or **Back to results** returns to the same page.
5. Press **Download** (or `Ctrl+Enter` on the detail screen). A ring shows the
   import is running; when it finishes a notification appears with a shortcut
   to the library folder. A model already fetched for the preview is reused, so
   nothing downloads twice.

The status bar and the collapsible **Activity log** show progress and errors.
If a search fails, the screen offers **Try again** and **Show log**.

![Part details](https://raw.githubusercontent.com/Hashem6060/libdock/main/assets/screenshot-detail.png)

## Your library

The **Library** tab lists every part in the library folder with its
manufacturer, description and whether the footprint and a 3D model are present.
Click a row (or its arrow) to see the footprint drawn from the library's own
file, its name, pad count, file location and when it was imported. **Open
folder** opens the library in your file manager; **Refresh** reads it again
(it also refreshes after every import).

![Library tab](https://raw.githubusercontent.com/Hashem6060/libdock/main/assets/screenshot-library.png)

## Register the library with KiCad

If KiCad does not list the library yet, a notice offers **Register in KiCad**.
You can also tick *List the library in KiCad's tables after every import* in
Settings. Restart KiCad (or reopen the project) afterwards. Details:
[Library layout and KiCad registration](Library-layout-and-KiCad-registration).

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+K` | Focus the search box |
| `Ctrl+1`, `Ctrl+2`, `Ctrl+3` | Search, Library, Settings |
| `Ctrl+,` | Settings |
| `Alt+←`, `Alt+→` | Previous or next page of results |
| `Esc` | Back from the part details |
| `Ctrl+Enter` | Download the part that is open |
| `F1` | Show or hide the shortcut list |

On macOS use `⌘` instead of `Ctrl`.

## Import archives downloaded in a browser

In Settings, **Start watching** imports `LIB_*.zip` files that appear in the
downloads folder.
