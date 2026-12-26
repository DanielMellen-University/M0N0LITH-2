# Architecture

M0N0LITH-2 is four Relic files in `shell/` and a pinned Relic. This
page is the map; [How the shell is put together](SHELL.md) has the
details of the model's functions.

```mermaid
flowchart TD
    sdl["SDL2 window<br/>graphics events"]
    desktop["shell/desktop.relic<br/>opens the window, runs the event loop, draws"]
    wm["shell/wm.relic<br/>the model and the eight apps"]
    ws["shell/workspace.relic<br/>commits files and windows to a directory"]
    diag["shell/ide_diag.relic<br/>live syntax diagnostics"]
    relic["relic/ pinned submodule<br/>the relic program, std/ and selfhost/"]
    sdl --> desktop
    desktop -->|"wm.handle, wm.dismiss"| wm
    wm -->|"boxes and visible_lines"| desktop
    wm -->|"use std/vfs, std/strings, std/paths"| relic
    wm -->|"use selfhost lexer, parser, interp"| relic
    desktop --> ws
    wm --> diag
```

## The shell files

- `shell/wm.relic` is the whole desktop as data: the windows, the taskbar, the Start menu, and the eight apps. It never draws: Paint and Snake give their canvas and board as colored boxes through their app's `paint` call, which `paint_boxes` turns into desktop coordinates for desktop.relic to fill. Input goes in as `click`, `motion`, `release`, `key` and `dismiss`, or as raw graphics events through `handle`. Output comes out as boxes (`tab_box`, `close_box`, `menu_item_box` and so on) and the text rows each window shows (`visible_lines`). This is what the tests drive, with no SDL and no window.
- `shell/workspace.relic` is the store: it commits the shared vfs and the open windows as generations in a directory, and reads the last good one back. [Workspace recovery](workspace-recovery.md) has the format and the fault stages.
- `shell/ide_diag.relic` holds the live syntax diagnostics the Editor and the IDE share, so both mark error lines the same way.
- `shell/desktop.relic` is about two hundred lines. It opens a 640 by 480 window with `std/graphics`, reads events, hands them to `wm.handle` (Escape goes to `wm.dismiss`, and quits when nothing took it), and draws the model about 60 times a second. It is the only file that needs SDL, and no test runs it; `relic check` covers it.

## Apps

An app is a map of functions (`init`, `lines`, `on_click`, `on_key` and some optional ones), and a window holds the app and its own `state` map. The model calls the app; the app never calls the model. Keys go the same way: `wm.key` keeps the window keys for itself (Ctrl+Tab, Ctrl+Shift+Tab, Ctrl+W, Ctrl+M, Ctrl+1 to Ctrl+9) and hands every other key to the app of the window with focus. So an app has no idea where it is drawn, and the same app can have any number of windows.

## Shared state

Two things in `wm.relic` are module-level, so every window and even every desktop map in the same process shares them:

- `_shell_fs`, one in-memory filesystem from Relic's `std/vfs`. Terminal, Files, the Editor, the IDE, Paint and Snake's best score all read and write it, so a change in one shows in the others, and each app checks again what is there rather than trusting what it saw last frame. Host mounts are parked with the Nov 7 2026 acceptance, not scheduled. `shell/desktop.relic` also opens a workspace directory and commits that vfs, together with the open windows, so a new process sees the committed files and those windows. The format and the crash rules are in [Workspace recovery](workspace-recovery.md). A test that never calls `workspace_open` still drops the files at the end of the process. A test that opens a store but does not bind a desktop still stores files only.
- `_shell_open`, the path the next Editor or IDE window opens (or Paint, when it ends in `.paint`). Files sets it.

## The IDE's runs

The IDE runs Relic programs with Relic's own self-hosted interpreter: `wm.relic` loads `relic/selfhost/lexer`, `parser` and `interp` with `use`, so the program runs inside the desktop process, between two frames. The runtime map has hooks that the IDE fills in (Relic 1.0.44 and 1.0.45): `out` collects printed lines, `steps` caps the work per run or per input line, `denied` names host built-ins to refuse, `load` reads `use`d modules from the shared filesystem, and `input` with `interp.resume` lets a run stop for a line of input and continue after it. See [the IDE](apps/IDE.md).

## Relic

`relic/` is a git submodule pinned to one Relic commit (`b12bc576`, still labeled 1.0.53, now). The `relic` program built from it runs everything, and the shell's `use std/...` and `use ../relic/selfhost/...` lines read files from that checkout. When the shell needs something the language or std lacks, the change goes into Relic first, and this repo moves its pin after it lands. See [Building](BUILDING.md#moving-to-a-newer-relic).
