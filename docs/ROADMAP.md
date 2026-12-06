# Roadmap

M0N0LITH-2 is the MONOLITH 2 desktop written in Relic. The language roadmap is in the [Relic repo](https://github.com/DanielMellen-University/Relic/blob/main/docs/ROADMAP.md). When an app here needs something the language or std does not have, that work goes to Relic. Moving the pin is in [Building](BUILDING.md#moving-to-a-newer-relic). The Nov 7 2026 acceptance was at 1.0.53 (`f97ad87`). On Nov 30 2026 the pin moved to `b12bc576` (still labeled 1.0.53, then Relic main), and all 694 tests passed.

## Phase 1: Move in

- [x] Shell moved from Relic with its history (`shell/wm.relic`, `shell/desktop.relic`, `shell_wm` test)
- [x] Relic pinned as a submodule; CI builds it (with the host, `-DRELIC_BUILD_HOST=ON`) and runs the tests on Linux and Windows. Pin at Relic `b12bc576` (still labeled 1.0.53; moved from `f97ad87` on Nov 30 2026). The pin moved six times on Oct 30 2026 alone (1.0.40 to 1.0.45), each in a `Pin Relic` commit that names what it brings. How to move it: [Building](BUILDING.md#moving-to-a-newer-relic)

## Phase 2: Desktop shell

- [x] Window manager, taskbar and Start menu: windows raise, close, drag, resize and minimize (the _ box, or the front window's taskbar button; click the button again to restore); taskbar buttons raise, and on the 640 pixel desktop, past 13 windows the extra ones go behind a +N button with a list; Start menu launches the apps. Tests `shell_wm`, `shell_minimize`, `shell_taskbar_*` and `shell_overflow_*`; on narrow desktops the buttons and the +N button never overlap (Oct 30). See [Windows](apps/WINDOWS.md) and [Taskbar](apps/TASKBAR.md)
- [x] Apps share one in-memory filesystem (`std/vfs` from Relic); Terminal, Files, the Editor and the IDE all use it

## Phase 3: Apps as proof

Closed Nov 7 2026 for the behavior the Linux GUI walkthrough demonstrated, including the Snake slice named on the game box. See [Accepted](#accepted-nov-7-2026). The notes in each entry are what the model tests cover. Passing those tests is not, by itself, a GUI pass, and it does not extend Snake past the slice below. Anything marked parked was not part of the pass.

- [x] Terminal (started: help, clear, history, echo, apps, date, pwd, cd, ls, cat, head, tail, wc, grep, find, sort, uniq, nl, mkdir, touch, write, rm, mv, cp, and `echo text > file` or `>>`, and `!!`; it keeps the last 200 lines of output and wraps to the window. Keys added Oct 31 2026: Up and Down bring back the last 50 commands, Tab completes command, file and folder names, Ctrl+C gives up the line, Ctrl+L clears, Ctrl+V pastes, Ctrl+Backspace removes a word; later the same day, sort, uniq and nl, and a count of lines for head and tail. On Nov 2 2026, quoted words, so a path may have spaces: Tab, ls, find, wc and Ctrl+V put such a name in quotes, and a quote inside a word (don't) is a letter; a cursor in the line (Left, Right, Home, End). On Nov 18 2026, after the pass, `tree`, `du` and `diff`, and `wc` of several files with a total; model tests pass, GUI not walked through. On Nov 22 2026 `grep` searches a folder, or the current folder when the path is left out, and `cp` copies a folder. `cmp`, `stat`, `basename` and `dirname` read files and paths without changing them. `wc` counts the files under a folder. `!text` runs the newest command that starts with that text. `diff` of two folders names files only in one and files whose bytes differ. `tac` prints a file's lines last to first. Model tests pass; the GUI was not walked through. Scrollback came the same day (see below). On Nov 25 2026 `rmdir` removes empty folders only, `rev` prints each line backwards, `cp` and `mv` take several paths before a folder, and `cp /` is refused as a folder into itself instead of copying until the calls run out. Model tests pass; the GUI was not walked through. See [Terminal](apps/TERMINAL.md))
- [x] Text editor (started: edits and saves VFS files with Ctrl+S, or Cmd+S on macOS, and warns first when another app changed the file; Ctrl+Z undo up to 500 steps; Delete; arrows, Home/End and Ctrl+arrow word jumps move the cursor; Shift+arrows and Ctrl+A select; a file opened in Files opens in the next Editor; a big file stays quick; on Oct 31 2026 copy, cut and paste with the desktop's own clipboard, Ctrl+Y redo, Tab and Shift+Tab indents, Return keeping the indent, Home past the leading spaces, Ctrl+Home and Ctrl+End, Page Up and Page Down, Ctrl+Backspace and Ctrl+Delete by word, and Esc dropping a selection; later on Oct 31, Ctrl+L, Ctrl+D, Ctrl+K and Ctrl+J for lines, Ctrl+] and Ctrl+[ for indents, and Ctrl+Shift with the word and file moves to select. On Nov 2 2026 a click moves the cursor and a drag selects, Ctrl+F finds (F3 and Shift+F3 again), Ctrl+H replaces, Ctrl+G goes to a line, and the line keys work on every selected line. On Nov 9 2026 find highlights every match and Ctrl+I toggles case, Ctrl+H can replace one match or all of them (each one undo step), and Ctrl+G accepts a column. On Nov 11 2026 Ctrl+O opens a file by path, with a second Return before discarding unsaved text; model tests pass, GUI not walked through. On Nov 22 2026 Ctrl+F3 finds the word at the cursor. Model tests pass; the GUI was not walked through. See [Editor](apps/EDITOR.md))
- [x] File browser (started: browses the VFS with keys or clicks, folders marked with `/`; a double-click enters a folder once; Backspace goes up with the old folder selected; a long list follows the selected row, and opening a file selects it for the next Editor. Keys added Oct 31 2026: Home and End, Page Up and Page Down, and a letter or digit to jump to the next name starting with it; then Ctrl+Home and Ctrl+End, Left and Right to go up and into folders, and Ctrl+C to copy the selected path; on Nov 2 2026, F2 to rename. On Nov 25 2026 Ctrl+V pastes a copy of the file or folder Ctrl+C copied into the folder shown, Ctrl+D duplicates the selected row, and a taken name gets a free one (`notes copy.txt`, then `notes copy 2.txt`); Cmd+V and Cmd+D on macOS. Model tests pass; the GUI was not walked through. See [Files](apps/FILES.md))
- [x] Drawing app (started Oct 31 2026, Daniel approved: Paint, a 60 by 36 cell canvas with 8 colors, an eraser, brush sizes 1 to 4, fill, line, rectangle and ellipse tools (outline or filled), a color picker (`i`), clear, undo and redo, and save, save as and open as `.paint` text files in the desktop's files; see [Paint](apps/PAINT.md) for the design calls)
- [x] At least one game, for the slice shown on Linux on Nov 7 2026 (see [Snake](apps/SNAKE.md)). Snake launched. Right started it; the head then moved right across two screenshots with no further key (`space to pause`, score 0, best 0). Down turned it, and the head moved down until it stopped on the bottom row with `game over: r to play`, still score 0 best 0. `r` put the head back on the start cells and the line back to `arrows or space to start`. Not exercised in the window: pause, eating, hitting itself, a win, and the best-score file. The `shell_snake*` tests cover those. They do not open SDL, and they do not widen this GUI pass.
- [x] Relic IDE (started Oct 30 2026, Daniel approved with "your design calls": the Editor on a .relic file, Ctrl+R runs the text, saved or not, with an output pane under it, an error shows as `line L: message` and Ctrl+E puts the cursor on that line). Design calls:
  - It is the Editor's state and keys plus two keys, in `wm.relic` like the other apps, so editing, undo, selection and Ctrl+S work the same.
  - A run uses Relic's own `selfhost/interp` inside the desktop, not a separate process (the host has no way to start one). Relic 1.0.44 added the hooks: output goes to a list, a run stops after 200,000 steps (a loop that never ends cannot hang the desktop; `try` does not catch the stop), and named host built-ins are refused.
  - Refused: exit, sleep, graphics and clipboard (the desktop owns the window), and writing, removing, renaming or making files on the real disk. Reading real files and `use std/...` (from Relic's std) work.
  - `use` of the user's own files (approved Oct 30): any other `use` reads the module from the desktop's files, relative to the file being edited, as last saved (only the edited file runs unsaved). A missing module is the usual "cannot find module" error; an error inside one shows its path and line (Relic 1.0.45, `rt.load`).
  - Input (approved Oct 30): `os.read_line` and `os.prompt` pause the run, and the pane ends in an input line with the prompt. While it waits, typing goes to that line (Backspace, Space), Return sends it and the run goes on, Esc stops the run, and Ctrl+R starts it again; Ctrl+S saves (since Oct 31), and the other Editor keys wait until the run ends. The pane shows each prompt and line sent, as a terminal would. The 200,000 steps start again after each line sent, so a program may wait for input as long as it likes but cannot spin between inputs (Relic 1.0.45, `rt.input` and `interp.resume`). Esc goes to the IDE only while a run waits; otherwise it closes menus or quits the desktop as before.
  - The pane shows the last 6 lines (5 and the input line while waiting) and keeps 200. An error inside a std module shows that module's file and line, and Ctrl+E does nothing then.
  - Clicking the error, or the header naming Ctrl+E, jumps to its line (Nov 2 2026). On Nov 9 2026 the jump is to the column as well, and each error row is `file:line:col message`. More than one syntax error is listed. F6 then Enter, or Alt+Down, moves through that list. The pane names the exit code and the milliseconds the run took. While a run waits, the header begins with `[stop]`.
  - Parked, not part of the pass: programs that draw, and a run that goes on in the background while not waiting for input.
  - Decided Oct 31 2026 (approved through CoS): Ctrl+S saves while a run waits for input, and the run keeps waiting; the 200,000 steps start again after each input line, so they are per line, not per run.
  - User docs: [IDE](apps/IDE.md).

## Done after acceptance

- [x] Editor open by path (Nov 11 2026, unparked by the project owner): Ctrl+O (Cmd+O on macOS), absolute or relative VFS paths, errors keeping the buffer, Esc cancelling, and a second Return before discarding unsaved edits. The IDE shares it. Tests `shell_editor_open_path`, `shell_editor_open_refuse`, `shell_editor_open_unsaved` and `shell_ide_open_path`. The GUI was not walked through; this does not extend the Nov 7 GUI pass. See [Editor](apps/EDITOR.md).
- [x] Window maximize (Nov 18 2026, unparked by the project owner): the ^ box left of the _ box, a double-click on the title bar and F11 maximize a window to the desktop above the taskbar and put it back at its old place. A maximized window does not drag or resize, keeps its state through minimize and restore, and comes back maximized from a workspace snapshot. The desktop itself still stays 640 by 480. Tests `shell_maximize`, `shell_maximize_drag`, `shell_maximize_keys` and `shell_workspace_maximized`. The GUI was not walked through; this does not extend the Nov 7 GUI pass. See [Windows](apps/WINDOWS.md).
- [x] Terminal scrollback (Nov 18 2026, unparked by the project owner): Page Up and Page Down (with or without Shift) move through the 200 kept lines a window at a time, Ctrl+Home and Ctrl+End go to the oldest line and back to the prompt, and the mouse wheel scrolls three rows a notch. The last row says how many rows are below, and any other key goes back to the prompt. The scroll is in a workspace snapshot (0 is left out). Tests `shell_terminal_scrollback`, `shell_terminal_scroll_ends`, `shell_terminal_wheel` and `shell_workspace_scroll`. The GUI was not walked through; this does not extend the Nov 7 GUI pass. See [Terminal](apps/TERMINAL.md).
- [x] Files new file and new folder (Nov 21 2026, on the project owner's request for more features): Ctrl+N and Ctrl+Shift+N (Cmd+N and Cmd+Shift+N on macOS) type a name in the title as F2 does, and Return makes an empty file or folder in the folder shown and selects it. A new file is the one the next Editor opens. Tests `shell_files_new` and `shell_ctrl_shift_n`. The GUI was not walked through; this does not extend the Nov 7 GUI pass. See [Files](apps/FILES.md).
- [x] Window snap (Nov 21 2026, on the project owner's request for more features): a title drag let go on the desktop's left or right edge fills that half above the taskbar, on the top edge it maximizes, and dragging a snapped window away gives back its size. The desktop itself still stays 640 by 480. Test `shell_window_snap`. The GUI was not walked through; this does not extend the Nov 7 GUI pass. See [Windows](apps/WINDOWS.md).

- [x] Files name filter. Ctrl+F narrows the current folder by filename substring. Return applies the filter, and Escape or leaving the folder clears it.
- [x] Editor and IDE Save As. F12 writes the current buffer to a new VFS path, confirms an overwrite, and commits the new path with the workspace. Model tests cover the prompt, IDE module resolution, and restart.
- [x] Terminal command selection. Shift with cursor keys selects text for the desktop clipboard or replacement.
- [x] IDE output scrollback. Ctrl+Page Up and Ctrl+Page Down or the mouse wheel browse retained output while keeping the input prompt available. Diagnostic navigation brings the matching output row into view.

## Accepted (Nov 7 2026)

The desktop is a 640 by 480 SDL demo. It is not a bootable operating system, a production desktop, a durable filesystem, or a security sandbox. Relic stays pinned at `b12bc576` unless a later move is needed.

Checked on Linux (Clang 18.1, CMake 3.28, SDL 2.30) from `f76aa2f`. `ctest` reported 183 tests passed. A display-backed walkthrough, with real mouse and keyboard events and screenshots of the SDL window, showed:

- Start opens the eight apps. Snake was also launched from the keyboard (Down, Return).
- Dragging Terminal's title bar moved it. The _ box minimized Notes, and its taskbar button restored the same line. The x box closed Notes. Dragging Clicker's bottom-right corner resized it. With 14 Clicker windows the bar showed +2 and a list of the two without a button.
- Terminal wrote `note.txt` (`echo` with `>`), made `docs`, appended `docs/plan.txt` (`alpha`, then `beta`), and wrote `hello.relic` with a quoted `print`. `ls` and Files showed those names. In Files, Down landed on `note.txt` and Return made the next Editor open `/home/note.txt` with `session-note`. Typing and Ctrl+S saved, and `cat note.txt` in that same Terminal showed the new line. Return on `hello.relic` made the next IDE open that file, and Ctrl+R printed `ide-out`.
- In the IDE, a program that reads a line took `ada` and printed `got ada`. `print(1` showed `line 1: unclosed '('`, and Ctrl+E put the cursor at the start of that line. `while true` with `let y = 1` stopped, the pane said `the program ran too long (200000 steps)`, and the desktop kept running.
- Paint drew a red stroke, Ctrl+S said saved, and a new Paint window opened `/home/picture.paint` with that stroke and status open.
- Snake, same Linux window, timed shots: ready at 17:39:45Z (`arrows or space to start`, score 0, best 0, head at the start cells). Right at 17:39:45.516Z. By 17:39:46.088Z the head was 3 cells right; by 17:39:46.635Z, 4 cells further right, status `space to pause`, score still 0. No key between those two shots. Down at 17:39:46.667Z. The head moved down and, from 17:39:47.875Z, stayed on the bottom row through 17:39:52.277Z with `game over: r to play`, score 0, best 0. `r` at 17:39:52.310Z put the head back on the start cells and the status back to `arrows or space to start` by 17:39:52.777Z. Pause, eating, hitting itself, a win, and the best-score file were not exercised. Clicker went from 1 to 2 to 1 on a click, Space, and Backspace. Notes kept `keep this note` across minimize and restore.
- Escape quit. Files in a new desktop showed only `..` and `welcome.txt`.

Commands and keys not named here were not pressed in the window. The 183 tests still cover them, and they do not open SDL. macOS and Windows GUI were not tried. CI on `f76aa2f` ([run 42250126049](https://github.com/DanielMellen-University/M0N0LITH-2/actions/runs/42250126049)) built and passed the same 183 tests on Ubuntu, macOS and Windows. That run is not a GUI pass.

### Parked (not next work)

- Host mounts
- The desktop following the real window size
- IDE programs that draw, and a run that continues in the background while it is not waiting for input

### Limits that are part of the pass

- The shared files last for one run. Quitting drops them. That was seen: after Escape, a new Files had only `welcome.txt`.
- New windows open at fixed sizes. Resize of a window works. The desktop stays 640 by 480.
- The clipboard is the desktop's own. Since Nov 21 2026 it is saved with a workspace snapshot.
- An IDE run stops after 200,000 steps between inputs. Reading a real file is allowed. The run is not a sandbox.

### What would still block a release

A documented workflow in the list above that fails, a file changed inside one session when nothing wrote it, or a loop that does not stop inside the step budget. A newer Relic, and the parked items, are not that list.

Next work is maintenance of this list, the completed Editor addition above, and the workspace store below. The remaining parked items stay parked.

## Workspace store

The shared vfs can be committed to a directory. `shell/desktop.relic` does that, and the same generation records the open windows: place, Terminal folder and history, Editor and IDE text including unsaved text and bounded undo and redo, Notes, Clicker's count, and Paint's cells with bounded undo and redo, and Snake's board, and the desktop's clipboard. A new process that opens the same directory gets the last committed generation, including a file removed on purpose. A running IDE program is not in it. Window input now gets one snapshot after 2000 ms of idle tick time, without saving buffer text into vfs files. A kill before that snapshot still drops input since the last successful one; continuous input postpones it, and a failed attempt waits for new input.

Model tests `shell_workspace_idle`, `shell_workspace_idle_inputs` and `shell_workspace_idle_failures` pass. The GUI was not walked through; this does not extend the Nov 7 GUI pass.

A torn or corrupt generation does not replace the last one that still parses. The notice says when a save failed or when the load recovered or ignored a file. There is no fsync in Relic 1.0.53, so a power loss is not covered. The rules, the file format and the fault stages are in [Workspace recovery](workspace-recovery.md).

Editor and IDE undo and redo restore from the snapshot, up to 100 steps each and 65,536 characters of changed text per window. Older snapshots start with empty history. Model tests pass; the GUI was not walked through for this addition.

Paint undo and redo restore from the snapshot too (Nov 21 2026): up to 20 canvases each, packed as runs of one color, within 32,768 characters per window. Test `shell_workspace_paint_undo`. Model tests pass; the GUI was not walked through for this addition.

Snake's board restores from the snapshot too (Nov 21 2026): the body, the food, the food seed and whether the game was ready, over or won. A game in play comes back paused, Space goes on, and it then plays out the same as one that never stopped. Older snapshots still open a new game. Test `shell_workspace_snake`. Model tests pass; the GUI was not walked through for this addition.

The clipboard comes back too (Nov 21 2026): it is an optional first `S C` line in the snapshot, up to 65,536 characters, restored when a desktop binds to the workspace. Test `shell_workspace_clipboard`. Model tests pass; the GUI was not walked through for this addition.

This does not reopen the Nov 7 acceptance. That pass saw the files disappear, which is still what happens when no workspace is opened.
