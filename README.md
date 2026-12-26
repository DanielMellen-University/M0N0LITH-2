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

> Status: a 640 by 480 SDL demo, accepted on Linux on Nov 7 2026 for the behavior the walkthrough showed on all eight apps. For Snake that shown slice is launch, the board, clock-driven movement, one turn, a wall (`game over`, score 0, best 0), and `r` starting again. Pause, eating, hitting itself, and a win were not exercised in the window. Not a bootable OS or a sandbox. The shell started inside the Relic repo during its M11 milestone and moved here with its history in Relic 1.0.1. It has a window model with drag, resize, snap to a half, maximize and minimize, a taskbar with a +N button for windows that do not fit, a Start menu, and eight apps: Clicker, Notes, Terminal, Files, Editor, IDE, Paint and Snake. Those file apps share one in-memory filesystem (`std/vfs` from Relic), and Snake keeps its best score there. The desktop commits that filesystem, and the open windows, to a workspace directory so a new process sees them again; the crash rules and the limits are in [Workspace recovery](docs/workspace-recovery.md). The IDE is the Editor plus Ctrl+R to run a Relic program in an output pane, with input, `use` of your own files and Ctrl+E to jump to an error. The Relic pin is `b12bc576` (still labeled 1.0.53; current Relic main as of Nov 30 2026). What is accepted, and what is parked, is in the [roadmap](docs/ROADMAP.md).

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

```
  shell/
  wm.relic        desktop model: windows, taskbar, Start menu, the apps. No drawing, runs without SDL
  workspace.relic commits the shared vfs and the open windows to a directory of generations
  desktop.relic   draws the model with std/graphics and runs the event loop
tests/
  shell_*.relic   programs that drive wm.relic with fake clicks and keys; each one's output must match its .out file
tools/
  run_golden.cmake  golden test runner (Relic's, cut down to what these tests use)
relic/            Relic, pinned as a git submodule
  docs/
  SHELL.md       the model, the input calls, what an app is
  workspace-recovery.md  the store format, crash rules and fault stages
  ARCHITECTURE.md  how the desktop, Relic and the self-hosted interpreter fit together
  KEYS.md        every key and click
  BUILDING.md    build, test, run, and moving the Relic pin
  TESTING.md     how the tests work, and the list of them by area
  ROADMAP.md     what is done and what is next, with the design calls
  apps/          one page per part: WINDOWS, TASKBAR, TERMINAL, FILES, EDITOR, IDE, PAINT, SNAKE, SMALL_APPS
CONTRIBUTING.md  how changes are made here
```

## How it depends on Relic

Relic is a git submodule at `relic/`, pinned to one commit, now `b12bc576` (still labeled 1.0.53). Building that commit gives the `relic` program, and its `std/` folder comes with it. To move to a newer Relic, check out the new commit inside `relic/`, run the tests, and commit the submodule change.

## Build and test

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

CMake discovers every `tests/*.relic` program and compares its standard output with the matching `.out` file (or empty output if there is no `.out`). It also runs `relic check` on the four shell files, 1013 tests in all. CI runs the same steps on Linux and Windows. More in [Building](docs/BUILDING.md) and [Tests](docs/TESTING.md).

## Run the desktop

The desktop needs Relic built with SDL2 (`apt install libsdl2-dev`, `brew install sdl2`, or vcpkg on Windows). `-DRELIC_SDL=ON` turns on the C++ host too, so `relic` gets built:

```
cmake -S relic -B relic/build-sdl -DCMAKE_BUILD_TYPE=Release -DRELIC_SDL=ON
cmake --build relic/build-sdl --config Release
relic/build-sdl/relic shell/desktop.relic
```

With Visual Studio the program is `relic\build-sdl\Release\relic.exe`.

Checked on Nov 7 2026 on Linux with SDL 2.30, on a real display, with the mouse and the keyboard: Start, the taskbar (including +N), drag, resize, minimize and close, and all eight apps, for the behavior named in the [roadmap](docs/ROADMAP.md). Snake moved right on the clock after one Right, Down turned it, it stopped on the bottom row with `game over: r to play` at score 0 best 0, and `r` restored `arrows or space to start` at the start cells. Pause, eating, hitting itself, and a win were not part of that GUI pass. Terminal, Files and the Editor shared one file inside the session; the IDE ran, read a line, showed an error and stopped a loop at 200,000 steps; Paint saved a picture and opened it again; quitting dropped the files. That pass had no workspace. On Nov 9 2026, on the same kind of Linux display (SDL 2.30), a later check used an isolated workspace directory: Terminal created and appended a file, Files renamed and deleted, the Editor saved, and the IDE saved with Ctrl+S and, after a new process, opened that same file and ran it. A failed save showed a notice and did not say saved. An interrupted partial and a truncated committed generation showed their notices and did not replace the last good files. Notes text and window layout are not part of that store. The Muse acceptance note is a specification and was not marked passed. macOS and Windows GUI were not tried. There is no fsync. The model tests are not that check. See [Building](docs/BUILDING.md) and [Workspace recovery](docs/workspace-recovery.md).

### Using it

- **Windows:** click Start, pick an app. Drag a title bar to move a window and its bottom-right corner to resize it; the _ box minimizes and the x box closes (Ctrl+W closes the window with focus). Ctrl+Tab and Ctrl+Shift+Tab go round the windows. New windows cascade from the top left. See [Windows and the Start menu](docs/apps/WINDOWS.md).
- **Taskbar:** a button brings its window to the front, or minimizes it if it is already there. Buttons shrink as windows open; from the 14th window on the 640 pixel bar, the extra ones go behind a +N button with a list. See [Taskbar](docs/apps/TASKBAR.md).
- **Terminal:** `help`, `clear`, `history`, `echo`, `apps`, `date`, `workspace`, `pwd`, `cd`, `ls`, `cat`, `head`, `tail`, `wc`, `grep`, `find`, `sort`, `uniq`, `nl`, `tree`, `du`, `diff`, `mkdir`, `touch`, `write`, `rm`, `rmdir`, `mv`, `cp`, `cmp`, `stat`, `tac`, `rev`, `basename`, `dirname`, `seq`, `realpath`, `type`, `fold`, `expand`, `expr`, `cal`, `factor`, `look`, `tr`, `file`, `fmt`, `base64`, `sum`, `cksum`, `printf`, `xxd`, `join`, `split`, `paste`, `comm`, `pushd`, `popd`, `dirs`, `tsort`, `od`, `alias`, `unalias`, `exit`, `open`, `md5sum`, `sha1sum`, `sha256sum`, `cut`, `column`, `numfmt`, `sha224sum`, `base32`, `unlink`, `strings` , `unexpand` , `dos2unix` , `unix2dos` , `yes` , `uname` , `whoami` , `hostname` , `which` , `mktemp` and `truncate` on the shared files (`head` and `tail` take a count of lines, `cat`, `ls`, `grep` and others take several paths, and `cp` and `mv` take several paths before a folder), plus `echo text > path` and `>>`, and `!!`, `!N`, `!-N` and `!text` for an earlier command (`^old^new` fixes the last one). Quotes keep the spaces in a path (`cat "my notes.txt"`), and the line has a cursor (Left, Right, Home, End, or a click). Hold Shift to select text for copy, cut, or replacement. See [Terminal](docs/apps/TERMINAL.md).
- **Files:** click a row, or use Up, Down and Return; Backspace or Left goes up a folder and Right goes into one; a letter jumps to the next name starting with it; Ctrl+C copies the selected path and Ctrl+V pastes a copy of that file or folder, Ctrl+D duplicates the selected row, F2 renames, Ctrl+N makes a file and Ctrl+Shift+N a folder, and Delete pressed twice removes a file or empty folder; Alt+Left and Alt+Right go back and forward through folders this window has opened. Ctrl+I shows the selected row's size or folder count in the title. Ctrl+Shift+C copies just the selected name. Ctrl+T opens a Terminal in the folder shown. Ctrl+S sorts by size, and again goes back. Ctrl+L goes to a folder path you type. F5 shows how many items are in the folder. Ctrl+F filters the current folder by name. Opening a file picks it for the next Editor or IDE window, or Paint for a `.paint` file; Ctrl+Return opens it in a new Editor or Paint now, and Ctrl+Shift+Return in a new IDE. See [Files](docs/apps/FILES.md).
- **Editor:** line numbers in a gutter, always on, the cursor's line marked `>` and a gutter click selecting that line; a `.relic` file is syntax-checked as it is typed, error lines marked `!` in the gutter and highlighted, `!N line:column message` in the title, Alt+Down and Alt+Up stepping through the errors and Ctrl+E to the first, with no run and plain text and untitled tabs left alone; a click, arrows, Home, End and Ctrl+arrow move; Shift or a drag selects, a double-click selects a word, Ctrl+A selects all; Ctrl+F finds (every match highlighted, the title says which match and when it wrapped, F3 and Shift+F3 again, Ctrl+I toggles case, and the prompt has its own cursor), Ctrl+H replaces one match or all of them in the whole document, and Ctrl+G goes to a line or a `line:column` (the prompt has its own cursor, the title says when it clamped to the first or last line or the end of a line, and Shift+Return extends the selection there), Ctrl+Shift+G shows the cursor's line and column; Ctrl+Shift+B selects to the matching bracket; Ctrl+Shift+Q wraps the selection in quotes; Ctrl+D copies a line, Ctrl+Shift+D the selection, Ctrl+Shift+W selects the word at the cursor, Ctrl+K removes it, Ctrl+Shift+K the rest of the line, and Ctrl+J joins the next one on, Ctrl+Up and Ctrl+Down move it, and Ctrl+] and Ctrl+[ indent it (or every selected line), Ctrl+Shift+S sorts those lines, Ctrl+Shift+T takes trailing spaces off; Insert types over the character at the cursor; Return auto-indents (in code, 4 more after a block opener or an unclosed bracket, an `else` or `catch` dedented to its match, a blank line stepping out), Ctrl+Return adds a line under this one with that indent, Ctrl+Shift+Return above it at the same indent; Ctrl+Z undoes up to 500 edits and Ctrl+Y or Ctrl+Shift+Z redoes them, every edit one step, with the cursor and selection restored each way and saving keeping both; tabs in the title strip keep several files open in one window, each with its own buffer, cursor, selection, undo, find and live diagnostics, a `*` for unsaved text and `+N` for the ones that do not fit (Ctrl+N a new untitled tab, Ctrl+Page Up and Ctrl+Page Down switch, Ctrl+Shift+Page Up and Ctrl+Shift+Page Down move the tab, Ctrl+F4 closes it asking first when unsaved, and a click on a tab or its `x` does the same); Ctrl+O opens a path in a new tab, or goes to its tab, so unsaved edits are never discarded; Ctrl+Shift+O lists the recently opened files, shared with the IDE and kept over a restart, and Return or a click opens one the same way; Ctrl+S saves and warns once if another app changed the file. F12 saves under a different path. See [Editor](docs/apps/EDITOR.md).
- **IDE:** the Editor, line numbers and live syntax diagnostics included (its buffer checked as it is typed, whatever its name) and the output pane unnumbered, including Ctrl+F find, Ctrl+H replace, Ctrl+G go to line and Ctrl+Z and Ctrl+Y undo and redo (the Ctrl+/ comment toggle included) in the program text, plus Ctrl+R (or F5, or Ctrl+Return) to run the program in an output pane. Compile errors and runtime errors are a list: a click, Ctrl+E, or Enter on the focused row jumps to that line and column. Ctrl+Page Up and Ctrl+Page Down browse the pane’s retained output. The pane says whether the run finished or stopped, the exit code, and how many milliseconds it took. An input line appears when the program reads one (Return sends, Escape stops). Runs stop after 200,000 steps between inputs and cannot change files on the real disk. See [IDE](docs/apps/IDE.md).
- **Paint:** drag on the canvas to draw; swatches or `1` to `8` pick a color, `e` the eraser, `+` and `-` the brush size, `f` fills, `l`, `r` and `o` draw lines, rectangles and ellipses (`R` and `O` filled), `i` picks a color from the canvas, `c` clears, `t` turns the picture a half turn, `p` swaps paper and ink, Ctrl+Z undoes, Ctrl+S saves a `.paint` file and `n` saves it as a name you type. See [Paint](docs/apps/PAINT.md).
- **Snake:** arrows or W A S D start and turn, Space pauses, R plays again; it moves only while its window is focused, and the best score is saved in `/home/snake-best.txt`. See [Snake](docs/apps/SNAKE.md).
- **Clicker and Notes:** a click counter (Space or Return counts, Backspace takes one off, Delete starts again, digit keys type the count, Backspace drops the last digit, and Ctrl+Z right after brings the count back) and a one-line note with a cursor (Insert types over a character, Ctrl+Shift+Q wraps the line in quotes) (Ctrl+C, Ctrl+X and Ctrl+V with the desktop clipboard, Ctrl+Z for the last clear). See [Clicker and Notes](docs/apps/SMALL_APPS.md).

On macOS, Cmd with a letter works as Ctrl with it. Escape closes the Start menu or the +N list, gives up a find or a name being typed, stops an IDE run that waits for input, drops a selection, and otherwise quits. All the keys are in [Keyboard and mouse](docs/KEYS.md).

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
