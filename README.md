# M0N0LITH-2

[![CI](https://github.com/DanielMellen-University/M0N0LITH-2/actions/workflows/ci.yml/badge.svg)](https://github.com/DanielMellen-University/M0N0LITH-2/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

M0N0LITH-2 is a small desktop environment written in
[Relic](https://github.com/DanielMellen-University/Relic), a programming
language built from scratch in the companion repo. The window manager,
taskbar, Start menu and all eight apps are Relic programs. Only the
drawing layer touches SDL2.

It runs in a 640 by 480 window. It is not a bootable OS and not a
sandbox: it is a working desktop, small enough to read, with a test
suite that drives the whole window model without opening a window.
Language changes go to the Relic repo; desktop and app changes go here.

## Status and limits

Accepted on Linux on Nov 7 2026 for the behavior the GUI walkthrough
showed on all eight apps; the [roadmap](docs/ROADMAP.md) names that
slice exactly, including what was not exercised in the window (for
Snake: pause, eating, hitting itself and a win, which the model tests
cover instead). Work since then is covered by model tests and is
marked as not walked through in the GUI where that is the case.

Known limits, stated plainly:

- The desktop is fixed at 640 by 480 and does not follow the real
  window size.
- Files live in the shared in-memory filesystem. The workspace
  directory keeps them between runs, but there is no fsync, so a power
  loss is not covered.
- An IDE run stops after 200,000 steps between inputs and cannot
  change files on the real disk, but it can read real files. It is not
  a sandbox.
- The macOS and Windows GUI were not tried; CI builds and tests the
  model there.
- Host mounts are parked, not scheduled.
- Snake's help line can clip when the speed and wrap lines are both on.

The Relic pin is `b12bc576` (still labeled 1.0.53). What is accepted
and what is parked is in the [roadmap](docs/ROADMAP.md).

## Contents

- [Highlights](#highlights)
- [Demo](#demo)
- [The eight apps](#the-eight-apps)
- [How it fits together](#how-it-fits-together)
- [Layout](#layout)
- [Quick start: build and test](#quick-start-build-and-test)
- [Run the desktop](#run-the-desktop)
- [Workspace](#workspace)
- [Status and limits](#status-and-limits)
- [Docs](#docs)
- [License](#license)

## Highlights

- **Written in its own language.** The shell and apps are Relic source
  (`shell/wm.relic` is most of it). Relic itself, including its
  compiler and standard library, lives in the
  [Relic repo](https://github.com/DanielMellen-University/Relic) and is
  pinned here as a submodule.
- **The model draws nothing.** Windows, the taskbar, the Start menu and
  every app are plain data and functions. Input goes in as clicks and
  keys; text rows and colored boxes come out. That split is why 1,010
  test programs can drive the desktop with fake input and compare
  their printed output, with no SDL and no display.
- **One shared filesystem.** Terminal, Files, Editor, IDE, Paint and
  Snake's best score all read and write one in-memory filesystem, so a
  file written in the Terminal opens in the Editor. A workspace
  directory keeps the files and the open windows between runs, with
  crash rules spelled out in [Workspace recovery](docs/workspace-recovery.md).
- **A real editor and IDE.** Tabs, find and replace with highlighted
  matches, go to line, undo and redo, live syntax errors in the
  gutter, and Ctrl+R to run a Relic program in an output pane with
  input, an error list and a step limit.
- **Checked on three systems.** CI builds the pinned Relic and runs
  all 1,013 tests on Linux, macOS and Windows.

## Demo

Recorded from a clean checkout on Dec 26 2026: the pinned Relic built,
a short program driving the desktop model (launching apps, typing in
the Terminal, moving Snake on the clock), and a test run.
The desktop window itself needs SDL2; screenshots from the real window
are under [Find, replace, and errors](#find-replace-and-errors).

![Terminal recording: driving the desktop model and running the tests](docs/demo.svg)

## The eight apps

Start menu order. Every app can have several windows open at once.

| App | What it does | Page |
|---|---|---|
| Clicker | A click counter with keyboard entry and undo | [Small apps](docs/apps/SMALL_APPS.md) |
| Notes | A one-line note with a cursor and the desktop clipboard | [Small apps](docs/apps/SMALL_APPS.md) |
| Terminal | About 80 shell commands on the shared files, with history, completion, quotes and redirection | [Terminal](docs/apps/TERMINAL.md) |
| Files | Browses the shared files; rename, copy, duplicate, filter, sort | [Files](docs/apps/FILES.md) |
| Editor | Tabs, find and replace, go to line, live syntax errors, undo and redo | [Editor](docs/apps/EDITOR.md) |
| IDE | The Editor plus Ctrl+R to run Relic, with input and an error list | [IDE](docs/apps/IDE.md) |
| Paint | Draws on a cell canvas; saves `.paint` files the desktop can reopen | [Paint](docs/apps/PAINT.md) |
| Snake | The game, on the clock, only while its window has focus; best score kept in the shared files | [Snake](docs/apps/SNAKE.md) |

Windows drag, resize, snap to a half, maximize and minimize. Taskbar
buttons shrink as windows open, and past 13 windows on the 640 pixel
bar the extra ones go behind a +N button with a list. See
[Windows and the Start menu](docs/apps/WINDOWS.md) and
[Taskbar](docs/apps/TASKBAR.md).

## How it fits together

```mermaid
flowchart TD
    sdl["SDL2 window<br/>mouse and keyboard events"]
    desktop["shell/desktop.relic<br/>event loop and drawing, the only SDL file"]
    wm["shell/wm.relic<br/>window model, taskbar, Start menu, eight apps"]
    ws["shell/workspace.relic<br/>workspace store: generations on disk"]
    vfs["shared in-memory filesystem<br/>std/vfs from Relic"]
    ide["Relic self-hosted interpreter<br/>relic/selfhost, runs IDE programs"]
    relic["relic/ submodule, pinned<br/>the relic program, std/ and selfhost/"]
    tests["tests/*.relic<br/>1,010 programs driving the model, no SDL"]
    sdl --> desktop
    desktop -->|"clicks, keys, ticks"| wm
    wm -->|"text rows and boxes"| desktop
    wm --> vfs
    wm --> ide
    desktop --> ws
    ws --> vfs
    relic --> desktop
    tests --> wm
```

The split that matters is the middle one: `wm.relic` never draws, so
the tests need no window, and `desktop.relic` is a thin layer that
turns SDL events into model input and model output into pixels.
[Architecture](docs/ARCHITECTURE.md) has the full picture.

## Layout

| Path | What is in it |
|---|---|
| `shell/wm.relic` | The desktop model: windows, taskbar, Start menu and the eight apps. No drawing, runs without SDL |
| `shell/desktop.relic` | Draws the model with `std/graphics` and runs the event loop. The only file that needs SDL |
| `shell/workspace.relic` | Commits the shared files and open windows to a directory of generations |
| `shell/ide_diag.relic` | Live syntax diagnostics shared by the Editor and the IDE |
| `tests/` | 1,010 Relic programs that drive the model with fake clicks and keys; each output must match its `.out` file |
| `tools/` | The golden test runner and the workspace restart and kill checks |
| `relic/` | Relic, pinned as a git submodule |
| `docs/` | Architecture, shell internals, keys, building, tests, roadmap, and one page per app in `docs/apps/` |
| `CONTRIBUTING.md` | How changes are made here |

## How it depends on Relic

Relic is a git submodule at `relic/`, pinned to one commit, now
`b12bc576` (still labeled 1.0.53). Building that commit gives the
`relic` program that runs the shell and the tests, and the shell reads
`std/` and `selfhost/` from that checkout. When the desktop needs
something the language or standard library lacks, the change lands in
Relic first and this repo moves its pin after. Moving the pin is its
own commit; [Building](docs/BUILDING.md#moving-to-a-newer-relic) has
the steps.

## Quick start: build and test

Needs a C compiler, a C++17 compiler (for Relic's host) and CMake 3.16 or newer.

```
git clone --recurse-submodules https://github.com/DanielMellen-University/M0N0LITH-2
cd M0N0LITH-2
cmake -S relic -B relic/build -DCMAKE_BUILD_TYPE=Release -DRELIC_BUILD_HOST=ON
cmake --build relic/build --config Release
cmake -S . -B build
ctest --test-dir build -C Release --output-on-failure
```

Already cloned without submodules? Run `git submodule update --init`.

`-DRELIC_BUILD_HOST=ON` matters. Since Relic 1.0.7 the default Relic build is C only and makes `relicc` (the compiler to C), not the `relic` program the tests and `relic check` use. The flag builds the C++ host that provides `relic`.

CMake discovers every `tests/*.relic` program and compares its
standard output with the matching `.out` file (or empty output if
there is no `.out`). With `relic check` on the four shell files and
the two workspace process checks, that is 1,013 tests in all. CI runs
the same steps on Linux, macOS and Windows.

These commands were run as written on a clean checkout on Dec 26 2026
(Linux, GCC, CMake): the pinned Relic built, and the [demo](#demo) above is
recorded from that checkout. More in
[Building](docs/BUILDING.md) and [Tests](docs/TESTING.md).

## Run the desktop

The desktop needs Relic built with SDL2 (`apt install libsdl2-dev`, `brew install sdl2`, or vcpkg on Windows). `-DRELIC_SDL=ON` turns on the C++ host too, so `relic` gets built:

```
cmake -S relic -B relic/build-sdl -DCMAKE_BUILD_TYPE=Release -DRELIC_SDL=ON
cmake --build relic/build-sdl --config Release
relic/build-sdl/relic shell/desktop.relic
```

With Visual Studio the program is `relic\build-sdl\Release\relic.exe`.

Checked on Nov 7 2026 on Linux with SDL 2.30, on a real display,
with the mouse and the keyboard: Start, the taskbar (including +N),
drag, resize, minimize and close, and all eight apps, for the
behavior named in the [roadmap](docs/ROADMAP.md). A Nov 9 2026 check
on the same kind of display used an isolated workspace directory and
saw files and an IDE program survive a new process, and a failed or
cut-short save keep the last good files. The macOS and Windows GUI
were not tried. The model tests are not that check. Details in
[Building](docs/BUILDING.md) and
[Workspace recovery](docs/workspace-recovery.md).

### Using it

The short version. Every key and click is in
[Keyboard and mouse](docs/KEYS.md), and each app page has the rest.

- **Windows:** click Start, pick an app. Drag a title bar to move, the
  bottom-right corner to resize; the _ box minimizes, the x box
  closes (Ctrl+W too), F11 maximizes. Ctrl+Tab goes round the
  windows. See [Windows and the Start menu](docs/apps/WINDOWS.md).
- **Taskbar:** a button brings its window to the front, or minimizes
  it if it is already there. From the 14th window on, the extra ones
  go behind a +N button with a list. See [Taskbar](docs/apps/TASKBAR.md).
- **Terminal:** about 80 commands on the shared files (`help` lists
  them), with `echo text > path` and `>>`, history recall, quotes for
  paths with spaces, and a cursor in the line. See
  [Terminal](docs/apps/TERMINAL.md).
- **Files:** click or arrow to a row; Backspace goes up a folder,
  F2 renames, Ctrl+N makes a file, Delete twice removes, Ctrl+F
  filters. Opening a file picks it for the next Editor or IDE window.
  See [Files](docs/apps/FILES.md).
- **Editor:** tabs, line numbers, live syntax errors for `.relic`
  files, find and replace, go to line, undo and redo, Ctrl+S to save
  (it warns once if another app changed the file). See
  [Editor](docs/apps/EDITOR.md).
- **IDE:** the Editor plus Ctrl+R to run the program in an output
  pane, with input, an error list, and Ctrl+E to jump to an error.
  Runs stop after 200,000 steps between inputs. See
  [IDE](docs/apps/IDE.md).
- **Paint:** drag to draw; `1` to `8` pick a color, `e` the eraser,
  `f` fills, `l`, `r` and `o` draw shapes, Ctrl+S saves a `.paint`
  file. See [Paint](docs/apps/PAINT.md).
- **Snake:** arrows or W A S D start and turn, Space pauses, R plays
  again. It moves only while its window is focused. See
  [Snake](docs/apps/SNAKE.md).
- **Clicker and Notes:** a counter and a one-line note, both with
  keyboard entry, the desktop clipboard and undo. See
  [Clicker and Notes](docs/apps/SMALL_APPS.md).

On macOS, Cmd with a letter works as Ctrl with it. Escape closes the
Start menu or the +N list, gives up a find or a name being typed,
stops an IDE run that waits for input, drops a selection, and
otherwise quits.

## Workspace

Quitting writes the shared files and the open windows to `$HOME/.m0n0lith2/workspace` (or `$USERPROFILE/.m0n0lith2/workspace` when `HOME` is unset). Set `M0N0LITH_WORKSPACE` to another directory, or to an empty value to keep nothing between runs.

The next start opens the same windows in the same places. That includes Terminal's folder, output, command history, and how far that output is scrolled; the folder Files was in; every Editor tab and the IDE text, including text not yet saved with Ctrl+S and an untitled draft, and the last find in each; Notes' line; Clicker's count; Paint's picture, including a stroke not yet saved, and its undo; and Snake's board and best score. A Snake game that was moving comes back paused, so press Space to go on.

A save that is cut off keeps the previous snapshot. A workspace file that is cut short, no longer matches its checksum, or is a newer version than this desktop understands is not opened as if it were whole. The screen says so. A newer version is left on disk until you release it. When an older snapshot still reads, that one comes back. When nothing does, you get the first-run files, which are `/home`, `/tmp`, and `/home/welcome.txt`, and no windows.

Undo and redo come back too, in the Editor and IDE (up to 100 steps) and in Paint (up to 20). The clipboard comes back as well, up to 65,536 characters, and so does the list of the eight most recently opened documents, even with no Editor window open. Not kept: an IDE program that was still running. Letters you typed after the last snapshot are written when you quit, and also when a file is saved, a Terminal command finishes, or a window is moved or closed. A kill before that keeps the last snapshot, not those letters. There is no fsync, so pulling the power is not covered. The rules are in [Workspace recovery](docs/workspace-recovery.md).

## Find, replace, and errors

Ctrl+F highlights every match on screen, in the Editor and the IDE, and the title says which match is selected, how many there are, and `wrapped` when the search went round an end. The prompt has a cursor of its own, as the open prompt does, and a one-line selection seeds it. Ctrl+I toggles case, so `two` also marks `Two`; the prompt says `(any)` while case is off. F3 and Shift+F3 move to the next and previous match, with the same count in the title. The shots below were taken on Linux (SDL 2.30) under Xvfb, from the same drawing the desktop uses.

![Find highlights every match, with case off](docs/images/editor-find.png)

Ctrl+H asks for the text and what replaces it. Alt+Return replaces the selected or next match, says how many are left, and is one undo step; the matches still left stay highlighted. Return replaces every match in the whole document, also one undo step, and lands the cursor just past the first replacement. The replacement is used exactly as typed, with no case carried over, and replacing a text with itself is not an edit. In the IDE, find and replace leave the output pane, its scroll and the diagnostics alone, and they wait while a run waits for input.

![One match replaced, the next still highlighted](docs/images/editor-replace.png)

Ctrl+G goes to a line, and `12:4` goes to that column. The prompt has a cursor of its own, as the find prompt does, and paste keeps only the digits and colon that make a valid `line:column`. The title says where the cursor landed and when it clamped, `line 4 (last line)` or `line 2:4 (end of line)`, with 0 as the first line or column. Shift+Return extends the selection to the line instead of dropping it, and Esc puts the cursor, selection and title back as they were. In the IDE go-to leaves the output pane alone and waits while a run waits for input, as find and replace do. When a program fails to compile, or errors while it runs, the IDE lists the errors. The selected row is highlighted. A click, Ctrl+E, or Enter after F6 jumps to that line and column. Alt+Down and Alt+Up move through the list. The line under the header is the exit code and the milliseconds since Ctrl+R.

![Two compile errors and the stop line](docs/images/ide-errors.png)

## Docs

- [Architecture](docs/ARCHITECTURE.md): how the pieces fit together
- [How the shell is put together](docs/SHELL.md): the model's functions and what an app is
- [Keyboard and mouse](docs/KEYS.md)
- The parts: [Windows and the Start menu](docs/apps/WINDOWS.md), [Taskbar](docs/apps/TASKBAR.md), [Terminal](docs/apps/TERMINAL.md), [Files](docs/apps/FILES.md), [Editor](docs/apps/EDITOR.md), [IDE](docs/apps/IDE.md), [Paint](docs/apps/PAINT.md), [Snake](docs/apps/SNAKE.md), [Clicker and Notes](docs/apps/SMALL_APPS.md)
- [Building and running](docs/BUILDING.md) and [Tests](docs/TESTING.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing](CONTRIBUTING.md)
- Relic language docs: [Relic/docs](https://github.com/DanielMellen-University/Relic/tree/main/docs)

## License

MIT. See [LICENSE](LICENSE).
