# How the shell is put together

Four files in `shell/`:

- `wm.relic` is the model: windows, the taskbar, the Start menu and the eight apps (Clicker, Notes, Terminal, Files, Editor, IDE, Paint and Snake, in Start menu order). It draws nothing, so the tests run it without SDL.
- `desktop.relic` draws the model with `std/graphics` and runs the event loop. It is the only file that needs SDL.
- `workspace.relic` commits the shared files and the open windows to a directory of generations, and reads them back. The format and crash rules are in [Workspace recovery](workspace-recovery.md).
- `ide_diag.relic` is the live syntax diagnostics the Editor and the IDE share.

## The model

`new_desktop(width, height, apps)` gives a map with `windows` (running apps, the last one on top), `apps` (what Start can launch), `menu_open`, `overflow_open` (the hidden-windows list below), `drag`, `pointer` (the last `[x, y]` `handle` saw from the mouse, or `none`) and `clicks` (1, or the `clicks` count of the `mouse_down` that `handle` is passing on, so 2 for the second press of a double-click). A window is `{id, app, state, x, y, width, height, minimized, restore_to}`; `restore_to` is `none`, or the `[x, y, width, height]` a maximized window goes back to. `state` belongs to the app.

Input goes in through these calls, or through `handle(d, e)`, which takes one `graphics.next_event()` map and calls the right one:

| Call | What it does |
|---|---|
| `click(d, x, y)` | a press: Start, a tab, a window's x, _ or ^ box, its title (starts a move), its corner (starts a resize), or the app inside. Gives a word for what it hit: `launch`, `start`, `overflow`, `tab`, `minimize`, `maximize`, `unmaximize`, `bar`, `close`, `title`, `resize`, `app`, `desktop` |
| `motion(d, x, y)` | moves or resizes the window being dragged, if any, or passes the pointer to an app with `on_drag` after a press in it (Paint draws, the Editor and the IDE select) |
| `tick(d, ms)` | the clock for the focused window's app, if it has `on_tick` (Snake), and a window snapshot after 2000 ms without new window input when a workspace is open and this desktop is bound |
| `wheel(d, dy)` | a wheel turn (`dy` notches, up positive) for the top window under `pointer`, or the focused one before any pointer is seen, if its app has `on_wheel` (Terminal, Files, Editor, IDE). It does not raise the window. True if an app took it |
| `release(d)` | ends a drag |
| `dismiss(d)` | Escape: closes the Start menu and the hidden-windows list, or else passes Escape to the focused window's `on_escape` if its app has one (the IDE stops a run waiting for input). True if something took it; desktop.relic quits on an Escape that nothing took, unless the key is held down and repeating |
| `maximize(d, id)`, `unmaximize(d, id)`, `toggle_maximize(d, id)` | fill the desktop above the taskbar with a window, keeping its place, and put it back there (fitted to the desktop); `is_maximized(w)` says which. A `click` with `clicks` 2 on a title bar toggles it, and a maximized window's title and corner start no drag. `maximize_box(w)` is the ^ box left of the _ box |
| `key(d, name)` | a key for the window on top, except `ctrl+tab`, which brings the lowest window that is not minimized to the front, `ctrl+shift+tab`, which sends the one on top to the bottom, `ctrl+w` and `ctrl+m`, which close or minimize the one on top, `f11`, which maximizes it or puts it back, and `ctrl+1` to `ctrl+9`, which bring the window of that taskbar button to the front. Typed text comes one character at a time, with `space` for the space bar. Named keys are `return` (the keypad's Enter too), `backspace`, `tab`, `delete`, `up`, `down`, `left`, `right`, `home`, `end`, `pageup`, `pagedown`, `f2`, `f3`, `f5`, `f6` and `f11`. Ctrl with any key is `ctrl+` and the key's name (`ctrl+s` save, `ctrl+z` undo, `ctrl+a` select all, `ctrl+left` and `ctrl+right` word jumps, `ctrl+r` and `ctrl+e` in the IDE). Shift with an arrow, Home, End, Tab, Page Up or Page Down is `shift+left` and so on, and Ctrl and Shift with Left, Right, Home, End or Tab is `ctrl+shift+left` and so on. `key_of_event` gives Cmd (the `gui` field, the Windows or Super key elsewhere) with a letter as `ctrl+` and the letter, so Cmd+S saves on macOS, and Ctrl+Alt (AltGr) typing stays text |

Launch fits the initial window to the desktop, and moving it keeps 40 pixels of the title bar on screen to grab (beside the _ and x boxes when it is off the left edge). Resizing limits its right and bottom edges to the desktop and taskbar where the minimum size permits. A moved window can extend beyond those edges; resizing does not move its top-left corner.

## The taskbar

Every window has a tab in launch order (`tabs(d)`). Tabs are `tab_width` (90) pixels wide while they fit, then shrink together down to `min_tab` (40, four letters of the name). `tab_box(d, i)` is the box of shown tab `i`.

When even `min_tab` tabs would run off the bar (more than 13 windows on a 640 pixel desktop), `tab_capacity(d)` tabs are shown (12 there, since the button needs room too) and the rest are hidden behind a button at the right end of the bar:

- `shown_tabs(d)` is the tabs that get a button: the first ones in launch order. If the focused window is not among them it takes the place of the last one, so the focused window always has a tab. `hidden_tabs(d)` is the others, in launch order.
- `overflow_box(d)` is the `+N` button (`overflow_label(d)` is its text), or `none` when every window has a tab. It is 40 pixels wide, wider from 1,000 windows on so the label fits. Pressing it toggles `d.overflow_open` and gives `overflow`.
- On a bar too narrow for one `min_tab` tab beside the button (under about 150 pixels), the one shown tab gets the room that is left, so it never overlaps the button; its label is cut to what fits, or empty.
- While the list is open, `overflow_item_box(d, i)` is the row for `hidden_tabs(d)[i]`. It stacks upward from the bar at the right edge, like the Start menu, and starts a new column to the left when it reaches the top of the desktop. Pressing a row restores that window and brings it to the front (so it gets a tab) and gives `tab`. Rows are drawn and take presses up to `overflow_shown(d)`, which is what fits across the desktop (200 at 640 by 480).
- Any other press closes the list and then does what it normally does. Closing windows until everything fits removes the button and the list.

## An app

An app is a map: `name`, `width`, `height`, `init()`, `lines(state)`, `on_click(state, x, y)` and `on_key(state, key)`. `lines` gives the text rows. `visible_lines(w)` cuts them to what fits the window, which is what `desktop.relic` draws, so no text leaves its window. Optional fields change how rows are chosen and what else the app takes:

- `tail: true` and `pinned: n` for an app you type into at the end (Terminal, Editor, IDE, Notes): the first `n` lines stay, then the last ones that fit. Before it asks an app of this kind for `lines`, `visible_lines` puts the window's `rows` and `cols` in the app's state; Editor builds only `rows` lines of a big file, and Terminal wraps its output to `cols` and builds only the last `rows` rows.
- `marks(state)` for highlighted text (the selection in the Editor and the IDE): `[line, from, to]` in the lines `lines` gave. `mark_boxes(w)` turns them into `[x, y, w, h]` boxes for the lines the last `visible_lines(w)` showed, and `desktop.relic` draws them behind the text. `visible_lines` also keeps which of the app's lines it showed in `state.shown_lines`, which the Editor reads to turn a click into a place in the text.
- a line-number gutter (the Editor and the IDE): the state holds `gutter`, one label a line `lines` gave, `""` for a row with no number (the title, the IDE's output pane, the recent list) and a label like `"  2> "` for a line of text, the `>` marking the cursor's line. `gutter_lines(w)` gives the labels for the lines the last `visible_lines(w)` showed, in the same order, and `desktop.relic` draws each label at the left of its row and the text right of it. The text rows are cut to the columns left of the gutter, marks are counted in text columns and `mark_boxes` and `error_boxes` move their boxes over by the gutter, and a click counts characters from right of it. An app with no gutter gives `[]` from `gutter_lines` and its rows and marks are where they were.
- `selected(state)` for a list (Files): the title line stays and the list scrolls just far enough to show the selected line. `visible_lines` puts the window's `cols` in its state too, and Files shortens a long folder path in its title to fit. (Every app's state gets `cols`; Paint uses it to fit its save-as prompt.)
- `on_escape(state)` for an app that takes Escape (the Editor and the IDE while text is selected or a find, replace or line number is typed, the IDE during a run, Paint while a name is typed, and Files during a rename): `dismiss(d)` calls it for the focused window once no menu or list was open to close, and it gives true when it used the key. The IDE uses it to stop a run that waits for input; any other time it gives false and Escape quits as before.
- `on_drag(state, x, y)` for an app you draw or select in (Paint, the Editor and the IDE): after a press inside the window's content, `motion(d, x, y)` passes the pointer to it, in content coordinates, until `release(d)`.
- `on_wheel(state, dy)` for an app that scrolls with the mouse wheel (Terminal, three rows a notch; Files, the selection a row a notch; the IDE, its output three lines a notch; the Editor and the IDE, the marked recent document a row a notch while that list is open).
- `on_tick(state, ms)` for an app that moves on its own (Snake): `tick(d, ms)` passes the clock in milliseconds to the focused window's app; `desktop.relic` calls it every frame with `graphics.ticks()`, and tests pass their own times.
- `paint(state)` for an app that draws more than text (Paint, Snake): `[x, y, w, h, r, g, b]` boxes in content coordinates. `paint_boxes(w)` cuts them to the window's content and moves them to desktop coordinates, and `desktop.relic` draws them under the text.

Terminal, Files, the Editor, the IDE, Paint and Snake's best score work on one in-memory filesystem (`std/vfs`), so a change in one shows in the others. An app has to cope with that: a folder or file can be gone between two frames. Editor keeps the text it last read or saved (`disk`), a tab each, and warns before a Ctrl+S would overwrite a change another app made (a second Ctrl+S in a row writes). The active tab lives in the window state in the usual fields; the other tabs are maps with the same fields in `state.tabs`, with `state.tab_at` naming the active one. The IDE state has no `tabs`.

When a workspace is open, each of those changes is also committed to a directory of generation files. The desktop's snapshot includes the open windows. `workspace_open` is not called by the tests unless a test asks for it, so their files still last one process, and a test that does not bind a desktop does not store windows. The desktop opens the default directory. What survives a crash, and what does not, is in [Workspace recovery](workspace-recovery.md).

Files opens a row on a single click and ignores the second press of a double-click (`_click_in` puts `d.clicks` in every app's state before `on_click`; the Editor and the IDE select a word on 2 and a line on 3), so double-clicking a folder enters it once. Files remembers the last row content and available row count when drawn. Once it has been drawn, a row click after a directory change or resize is ignored until the next draw supplies the current layout; keyboard navigation refreshes the directory independently. Opening a file in Files sets the path used by the next Editor window. The filesystem and that path are module-level state, shared even across desktop maps created in the same process.

## Tests

CMake discovers every `tests/*.relic` program; each drives `wm.relic` and prints what happened, and its standard output must match the `.out` file next to it (or be empty if that file is absent). CTest also runs `relic check` on all four shell files (`check_shell`). How to run one, add one or change an expected output, and the list of all of them by area, are in [Tests](TESTING.md).

## Words

The code says tab (`tabs`, `tab_box`, `shown_tabs`) for what the user docs call a taskbar button, and the +N button's list is the hidden-windows list (`overflow_*`). The user-facing pages are [Windows](apps/WINDOWS.md), [Taskbar](apps/TASKBAR.md) and the other app pages in `docs/apps/`.
