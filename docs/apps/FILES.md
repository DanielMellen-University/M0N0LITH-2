# Files

A file browser over the desktop's filesystem, the same one the Terminal, the Editor and the IDE use. A new Files window opens `/home`. A rename, a new file or folder, a paste or a duplicate, or a delete is committed with the workspace when one is open. A failed commit replaces the title line until the next key, and the desktop notice stays up. See [Workspace recovery](../workspace-recovery.md).

## What it shows

The first line is `Files: ` and the current folder. In a narrow window the start of the path gives way to `...`, so the end of it, the folder you are in, stays readable. Below it is one row per entry, with `..` first everywhere but `/`. Folders end in `/`. The selected row starts with `> `. Names that start with a dot are not shown; Ctrl+H shows them, and pressing it again hides them.

A long list scrolls just far enough to keep the selected row in view; the title line always stays.

## Keys and clicks

| Input | What it does |
|---|---|
| Up, Down | move the selection |
| Home, End | the first or last row; with Ctrl the same, as in the Editor |
| Page Up, Page Down | as many rows as the window shows less one, so one row stays in view; they stop at the first and last row |
| Mouse wheel over the window | moves the selection a row a notch, as Up and Down do, without bringing the window to the front; it gives up a Delete question, and does nothing while a name is typed |
| A letter or digit | the next name that starts with it, in any case, going round to the top (never `..`) |
| Return, Ctrl+Down | opens the selected row (Ctrl+Down as Cmd+Down in the Finder) |
| Ctrl+F | filters names in the current folder. Type part of a name (case does not matter), use Up or Down to move through the matches, and press Return to keep the filter. Ctrl+F edits it again; Esc or changing folders clears it |
| Ctrl+Shift+F | searches below the folder shown, in every folder under it. Type part of a name or a path (case does not matter), and press Return to list every matching file with its relative path, such as `sub/deep.txt`. Return on a result sets it as the file the next Editor opens. Esc or changing folders clears the search; with no matches the title says `no matches: text`. Hidden files follow the Ctrl+H setting |
| Ctrl+H | shows the dot-prefixed names, or hides them again; the selected name stays selected when it is still listed |
| Ctrl+P | shows the first ten lines of the selected text file, the title reading `Preview: name`; a folder, `..`, or a file that is not text says so in the title instead. Esc or Ctrl+P again closes it, and any other key closes it and acts as usual; the filter, sort and selection are untouched |
| Ctrl+Return | opens the selected file in a new Editor in front, or Paint when it is a `.paint` picture; a folder or `..` stays put |
| Ctrl+Shift+Return | opens the selected file in a new IDE in front; a `.paint` picture still opens in Paint, and a folder or `..` stays put |
| F2 | renames the selected row: the title reads `rename: name_` with its name to edit (Backspace, Ctrl+Backspace, Ctrl+U, Ctrl+V), Return renames it in the same folder and Esc, a click in the window, or another key such as an arrow gives up (that key then does what it does). A name too long for the title shows its end, `rename: ...end_`. Not over a name that is there (`already there: name`), and not to a name with a `/` |
| Ctrl+N | a new empty file in the folder shown: the title reads `new file: _`, and the name is typed and edited as for F2. Return makes it, selects its row, and makes it the file the next Editor opens. Not over a name that is there (`already there: name`), and not a name that is empty, `.`, `..` or has a `/` (`not made: not a name`). Esc, a click in the window, or another key gives up, as for F2. Cmd+N on macOS |
| Ctrl+Shift+N | a new empty folder, the same way (`new folder: _`), with its row selected. Cmd+Shift+N on macOS |
| Backspace, Left or Ctrl+Up | goes up a folder (Ctrl+Up as Cmd+Up in the Finder), with the folder you were in selected, so going back down is one key (Right) |
| Delete | asks first, in the title (`Delete notes.txt? Delete again`, a long name cut with `...`); a second Delete removes the file, or the folder if it is empty (a folder with anything in it says `not empty`), and any other key, Escape, or a click, gives up. `..` cannot be removed. After a removal the selection stays on its line, now the next name (the one before when it was the last) |
| Ctrl+C | copies the selected row's full path, such as `/home/docs/plan.txt`, to the desktop's clipboard, to paste into the Terminal or Notes; on `..` it copies nothing |
| Ctrl+V | pastes a copy of the file or folder whose full path is on the clipboard (what Ctrl+C copied here) into the folder shown, and selects the new row; a folder comes with everything in it and the original stays. When the name is taken, as when pasting back into the same folder, the copy gets a free name: `notes copy.txt`, then `notes copy 2.txt` and on (the words go before the last dot; a folder, or a name like `.profile`, gets them at the end: `docs copy`). The title says why when nothing is pasted: `no path to paste` (the clipboard does not start with `/`), `not found: name`, or `not into itself: name` (a folder into itself or a folder inside it, `/` included). Cmd+V on macOS |
| Ctrl+X | copies the selected row's full path as Ctrl+C does, and marks it to move: Ctrl+V in Files then moves the file or folder into the folder shown under its own name and selects it, and the clipboard holds its new path (so another Ctrl+V pastes a copy). It does not move into the folder it is already in (`already here: name`), over a name that is there (`already there: name`), or a folder into itself. A Ctrl+C, or anything else copied after it, makes Ctrl+V copy again. The file the next Editor opens goes along |
| Ctrl+D | duplicates the selected file or folder in the folder shown under a free name, as a paste onto a taken name does (`notes copy.txt`), and selects the copy. The clipboard is left as it is. On `..`, or on a row another app changed since the last draw, it does nothing. Cmd+D on macOS |
| Right | goes into the selected folder, as in a folder tree; on a file or `..` it does nothing |
| / | goes to the root folder `/`, with the folder the way back goes through selected (`home` from `/home/docs`); at `/` it does nothing |
| ~ | goes to `/home` the same way (`docs` selected when you were in `/home/docs/old`), as `~` is in the Terminal; so `~` does not jump to a name starting with it |
| Ctrl+I | the selected row's name, size in characters or how many items a folder has, in the title; on `..`, the folder above |
| Ctrl+Shift+C | copies just the selected row's name to the clipboard, not the whole path; on `..` it copies nothing |
| Ctrl+T | opens a new Terminal in the folder shown, in front |
| Ctrl+S | cycles the sort: by size, largest first (a folder's size is how many items it has, a file's is its characters), then by type (the extension after the last dot; names with no extension sort first, then by extension, then by name), then back to the usual order by name; the title reads `Files (size):` or `Files (type):`, keeping the selected name |
| Ctrl+L | go to a folder: the title reads `go to: path_` with the folder shown, to edit as for F2. Return goes there (`~` is `/home`, a name without `/` is in the folder shown). Not a path that is missing (`not found: path`) or not a folder (`not a folder: name`). Esc, a click, or another key gives up, as for F2 |
| F5 | how many items are in the folder shown, not counting `..`, in the title (`3 items`) |
| Alt+Left, Alt+Right | goes back or forward through the folders this window has opened, as a browser does; a folder that is no longer there is skipped past; at either end the key does nothing |
| Click a row | selects and opens it |

Opening a folder enters it. Opening `..` is the same as Backspace. Opening a file does not show it: it sets the file the next Editor window opens. Renaming that file, or its folder, here or with `mv` in the Terminal, takes it along.

A row opens on a single click, and the second press of a double-click is ignored, so double-clicking a folder enters it once instead of also opening whatever row lands under the pointer.

## When another app changes things

Files reads the folder again on every frame and every key, so it follows changes made in the Terminal or the Editor.

- If the selected entry is gone, the selection goes back to the first row, and a Return pressed right then opens nothing, so it never opens a row you did not pick.
- If the folder itself is removed or moved, Files goes to the nearest folder above it that still exists, with the first row selected.
- A click on a row that changed since the window was last drawn, or after a resize, is ignored until the next frame shows what is really there. Keys are not affected.

## In the code

`files_app` in `shell/wm.relic`, `_files_*`. The folder flags come from `vfs.entries` (Relic 1.0.42), so a big folder is read once per frame. Left, Right and Ctrl+C reuse `_files_up`, `_files_open` and `_files_full`, so they behave as Backspace, Return and the Editor's path do. Ctrl+V and Ctrl+D both go through `_files_copy_in`, which picks a free name with `_copy_name` and copies with `_copy_path`, the same copy the Terminal's `cp` uses (a folder copy that fails part way is removed). A paste, a duplicate and a new file or folder all end in `_files_added`, which commits the workspace and selects the new row. Tests: the `shell_files_*` goldens (see [the test list](../TESTING.md)).

## Filtering names

Ctrl+F searches for a substring in file and folder names, ignoring case. The rows update as you type. Ctrl+V pastes the clipboard’s first line, Ctrl+Backspace removes a word, and Ctrl+U clears the query. Return applies the filter and Ctrl+F edits it again. The parent row stays available. F5 shows the filtered count and the folder’s total.

Esc or leaving the folder clears the filter. A workspace saves the selected name’s position in the full list so the same entry stays selected after restarting.

## Previewing a text file

Ctrl+P shows the first ten lines of the selected text file, the title reading `Preview: name`. A file counts as text when every character is a tab, newline, carriage return, or printable; anything else is not text, and a folder, `..`, or a file that is not text says so in the title instead. The preview is transient: it is not saved with the workspace. Esc or Ctrl+P again closes it, and any other key closes it and acts as usual, so the filter, sort and selection are untouched.
