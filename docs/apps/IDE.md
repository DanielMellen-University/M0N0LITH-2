# IDE

The Editor on a Relic program, plus a way to run it inside the desktop. Its window is 320 by 200, with the program on top and an output pane under it. It opens the same file a new Editor would (the last file opened in Files). Ctrl+S commits the workspace the same way the Editor does. A `use` of one of your files reads the saved vfs text, which is what a new process loads. The run still cannot write the host disk. See [Workspace recovery](../workspace-recovery.md).

The title reads `IDE [status] path  (ctrl+s save, ctrl+r run)`. The IDE has no tabs: it is one buffer, Ctrl+N and Ctrl+F4 do nothing, and Ctrl+Page Up and Ctrl+Page Down browse the output. Every other Editor key works the same way, including undo, selection and the changed-on-disk warning on Ctrl+S (see [the Editor](EDITOR.md)). Opening a file over unsaved text still asks for a second Return, by path and from the recent list alike. Ctrl+R, F5, Ctrl+E, Ctrl+/ and a key typed while a run waits for input cancel that warning too; only a second Ctrl+S with nothing in between overwrites.

F12 saves the buffer to a different VFS path using the Editor's Save As prompt. Changing the filename clears the previous run's output and diagnostics. The next run resolves relative modules from the new path. Finish or stop a run that is waiting for input before using F12.

Ctrl+Shift+O opens the recent documents list the Editor and the IDE share, most recent first, kept over a restart. It takes the whole window, with no output pane under it. Up and Down, the wheel, Return and a click work as in the Editor, including the unsaved-change confirmation, and opening a document clears the previous run's output and diagnostics. While the list is open the run keys wait, as they do at the Ctrl+O prompt. While a run waits for input, Ctrl+Shift+O is ignored with the other Editor keys; stop the run with Esc first. See [Recent documents](EDITOR.md#recent-documents).

## Inline diagnostics

The buffer is syntax-checked as it is typed, before any run and whatever its name, as in the Editor on a `.relic` file: `!` in the gutter and a highlight on every error line, and `!N line:column message` in the title bracket in place of a routine status such as `open` or `edited`. See [Inline diagnostics](EDITOR.md#inline-diagnostics) for the check, its 8-error list, the size cap and which statuses keep the bracket. It is the same list a run reports in the pane, so fixing what the title says is fixing what Ctrl+R would have listed.

The output pane is the last run's and is left alone: editing after a run brings the live marks back beside the old pane, and the run's error line keeps its highlight until the next run. A runtime error in clean syntax has no live marks; its pane row, highlight, Ctrl+E and Alt+Up and Alt+Down are as they were. Those keys go to a run's errors first when there are any, and to the live list when there are none, as before a run. While a run waits for input, typing goes to the program, the title says `waiting for input`, and the input line is not checked.

## Line numbers

The program text is numbered as in the Editor, always on, with the cursor's line marked `>` and a live error line marked `!`; see [Line numbers](EDITOR.md#line-numbers). The output pane under it has no numbers: its header, the run line, the printed lines, the error rows and the input line while a run waits all start at the left edge as before, and a click on them does what it did. The error line's highlight covers the program text on show, right of the gutter, even when that line is scrolled sideways. A click in the gutter selects that program line and dragging from there selects whole lines, except while a run waits for input, when a gutter click does nothing, as any click in the text does. The recent documents list takes the whole window with no numbers and no output pane, as before.

## Find and replace

Ctrl+F finds and Ctrl+H replaces in the program text, exactly as in the Editor, including the prompt cursor, a one-line selection as the starting text, case with Ctrl+I, match counts and `wrapped` in the title, Alt+Return for one match, Return for every match, and one undo step each. See [Find and replace](EDITOR.md#find-and-replace). F3, Shift+F3 and Ctrl+F3 work too, and replace sets the text they look for.

Find and replace do not touch the output pane: its lines, how far it is scrolled, the run's diagnostics and the error highlight stay as they were, and the next Ctrl+R runs the replaced text. The live marks follow the replaced text, as any edit's do. The wheel browses the output while a find or replace prompt is open, and the prompt stays open. Ctrl+Page Up and Ctrl+Page Down, Ctrl+R, F5, Ctrl+Return, Ctrl+Shift+R, F6, Alt+Up, Alt+Down, Ctrl+E and Ctrl+/ end the prompt first and then do what they always do, so none of them runs, comments, jumps or scrolls with the prompt still open under it. Ctrl+Return in the prompt therefore runs the program; it does not add a line.

While a run waits for input, Ctrl+F, Ctrl+H, F3, Shift+F3, Ctrl+F3, Alt+Return, Ctrl+I and Ctrl+G are ignored with the other Editor keys and typing goes to the program. Stop the run with Esc or Ctrl+C first, or let it finish, and find and replace work again.

## Go to line

Ctrl+G goes to a line of the program, or a `line:column`, exactly as in the Editor, including the prompt cursor, paste, the clamp notes in the title (`line 4 (last line)`, `line 2:4 (end of line)`), Shift+Return extending the selection, and Esc restoring the cursor, selection and title. See [Go to line](EDITOR.md#go-to-line).

Go-to does not touch the output pane: its lines, how far it is scrolled, the run's diagnostics and the error highlight stay as they were while the number is typed and after landing, and the live marks do not move. The wheel browses the output while the prompt is open, and the prompt stays open. Ctrl+Page Up and Ctrl+Page Down, Ctrl+R, F5, Ctrl+Return, Ctrl+Shift+R, F6, Alt+Up, Alt+Down, Ctrl+E and Ctrl+/ end the prompt first and then do what they always do, so none of them runs, comments, jumps or scrolls with the prompt still open under it. While a run waits for input, Ctrl+G is ignored with the other Editor keys and digits go to the program; stop the run with Esc or Ctrl+C first, or let it finish, and go-to works again.

## Auto-indent

Return in the program text auto-indents as code does in the Editor: 4 more after a block opener (`if`, `else`, `for`, `while`, `fun`, `try`, `catch`; a one-line `fun f() = ...` gets none) or an unclosed bracket, an `else` or `catch` typed at the body's level taken back to its `if` or `try` by the Space or Return after it, a closing bracket typed alone taken back to its opener's line, and Return on a blank indented line stepping out one level. Ctrl+Return still runs the program; Ctrl+Shift+Return adds a line above at the same indent. While a run waits for input, typing and Return go to the program and nothing is indented or dedented. See [Auto-indent](EDITOR.md#auto-indent).

## Undo and redo

Undo and redo are the Editor's, through the shared code, the comment toggle included: every edit is one step, the last 500 are kept, Ctrl+Z restores the cursor and selection from before the edit and Ctrl+Y or Ctrl+Shift+Z the ones it left, a new edit clears redo, and saving keeps both. See [Undo and redo](EDITOR.md#undo-and-redo). Running, replaying, jumping to an error and browsing the output are not edits and keep redo; the next run uses the text as undo or redo left it. While a run waits for input, Ctrl+Z and Ctrl+Y do nothing to the document and typing goes to the input line, which is not part of document undo; saving while it waits keeps both stacks, and after Esc stops the run Ctrl+Z undoes the last document edit as usual.

## Running

Ctrl+R (or F5, or Ctrl+Return) runs the text in the buffer, saved or not. The program runs in Relic's self-hosted interpreter (`selfhost/interp` from the pinned Relic), inside the desktop: there is no separate process.

- `print` and `eprint` lines go to the output pane. The pane shows up to 6 output lines and keeps the last 200, plus the run line under the header. Page Up and Page Down move by the program lines on show above that pane, not by the rows the pane takes.
- The status becomes `ran`, `error`, `waiting for input` or `stopped`.
- Under the pane's header, a run line says how it ended and how long it took: `-- run exit 0 12ms --` when it finished, `-- stop exit 1 12ms --` when it failed or was cut off at 200,000 steps, `-- run 12ms --` while it waits for input, and `-- stop exit 130 12ms --` when Escape or Ctrl+C stops it. The time is milliseconds from the start of that Ctrl+R.
- A compile error or a runtime error is a row of that pane, `file:line:col message`, the same place Relic's tools report (`file:line:col: error: message`). A file with more than one syntax error lists them, up to 8. The header reads `ctrl+e: line L col C`. Ctrl+E puts the cursor on that column, and so does a click on the error row or on that header. F6 focuses the list: Up and Down move, Enter jumps. Alt+Down and Alt+Up move to the next or previous error and jump. The error's line is highlighted in the editor. An error inside a module the program used names that module's path, and Ctrl+E does nothing then. A click on a printed line that is not an error moves nothing.
- While a run waits for input, the pane's header begins with `[stop]`. Clicking those six characters stops the run, as Escape and Ctrl+C do. The program itself runs between frames, so a loop that has not asked for input cannot be clicked until it stops or waits.
- Ctrl+/ comments out the line the cursor is on, putting `# ` after its leading spaces, or takes a `#` (and the space after it) back off. It is one undo step, and the cursor stays on the same character, including a cursor still in the indent before the `#`. With a selection it does every line the selection is on (not one it only ends at the start of, as after Ctrl+L): if they are all comments already (blank lines aside) it takes the `#` off each, else it puts one on each, in one undo step, and the lines stay selected. A selection of only blank lines changes nothing and is not an undo step.

Ctrl+Page Up and Ctrl+Page Down move through the output one page at a time. Add Shift to jump to the oldest or newest retained lines. The mouse wheel over the IDE moves three lines per notch. The run line shows how many lines are below the visible output. Clicking the plain output header returns to the newest lines.

Jumping to a diagnostic brings its row into view. A waiting program keeps its prompt visible while you browse output. Sending the input, stopping the run, or starting a new run returns the pane to the newest lines.

## Modules

`use std/...` loads Relic's own standard library. Any other `use` reads the module from the desktop's files, relative to the file being edited, as last saved; only the edited file runs unsaved. A missing module gives the usual "cannot find module" error.

## Input

`os.read_line` and `os.prompt` pause the run. The pane's header becomes `[stop] return: send, esc: stop` and its last line is the prompt and what you have typed. A line wider than the window scrolls to keep the cursor in view. Clicking `[stop]` stops the run.

| Input | What it does |
|---|---|
| Typing, Space, Backspace | edit the input line at its cursor |
| Left, Right, Home, End | move the cursor in the input line |
| Ctrl+Left, Ctrl+Right | move it by words |
| Delete, Ctrl+Delete | remove the character, or the word, after the cursor |
| Ctrl+Backspace | removes the word before the cursor |
| Ctrl+K | removes the rest of the line after the cursor |
| Ctrl+U | removes everything before the cursor (all of it at the end) |
| Ctrl+V | adds the first line of the desktop's clipboard to it |
| Return | sends the line, and the run goes on |
| Escape, Ctrl+C | stops the run; the pane shows `stopped` and `-- stop exit 130 …ms --` |
| Ctrl+R, F5, Ctrl+Return | starts the run again from the top |
| Ctrl+Shift+R | starts the run again, feeding it the lines already consumed |

Ctrl+S saves the program and the run keeps waiting; the status reads `saved, waiting for input` (decided Oct 31 2026). Other keys are ignored while the run waits. Escape goes to the IDE while a run waits, and when text is selected (it drops the selection); at any other time it closes menus or quits the desktop as usual.

Ctrl+Shift+R replays the last run: it runs the program again and feeds it the exact input lines that run consumed, blank lines included, with no typing. If the new run waits past those lines, typed lines join the record, so the next replay needs no typing either. Lines the new run does not reach are dropped from the record. With no previous run in this buffer, the pane says `no previous run to replay` and nothing runs.

## Limits

- A run stops after 200,000 steps, and the pane shows `stopped: the program ran too long (200000 steps)`. The count starts again after each line of input, so a program can wait for input as long as it likes but cannot loop forever between inputs. `try` does not catch the stop.
- Some host built-ins are refused: exit, sleep, graphics and clipboard (the desktop owns the window), and writing, removing, renaming or making files on the real disk. Reading real files works.
- Parked with the Nov 7 2026 acceptance, not scheduled: programs that draw, and runs that keep going in the background while not waiting for input.

## In the code

`ide` in `shell/wm.relic`, `_ide_*`, and `shell/ide_diag.relic` for the error list (`file:line:col message`), the jump to a column, parsing the toolchain's `file:line:col: error: message` lines, and the syntax list the live check and a run share. The run uses the hooks Relic 1.0.44 and 1.0.45 added to `selfhost/interp` (`rt.out`, `rt.steps`, `rt.denied`, `rt.load`, `rt.input` and `interp.resume`). Design calls are in [the roadmap](../ROADMAP.md). Tests: `shell_ide_diag` for parsing and navigation, `shell_diag_live` for the live check itself, `shell_ide_diag_live` for it in the IDE, `shell_ide_recent` for the list, `shell_ide_find_replace`, `shell_ide_find_keys`, `shell_ide_find_wheel` and `shell_ide_input_nofind` for find and replace, `shell_ide_goto`, `shell_ide_goto_output`, `shell_ide_goto_keys`, `shell_ide_goto_wheel` and `shell_ide_goto_waiting` for go-to, `shell_ide_undo` for undo and redo, `shell_ide_line_numbers*` for the gutter, the error highlight and the pane, the other `shell_ide*` goldens, `shell_editor_clipboard_ide`, and the Editor's tests, since the IDE shares its keys.
