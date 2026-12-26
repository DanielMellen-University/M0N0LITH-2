# Keyboard and mouse reference

Every key and click the desktop and its apps act on, checked against `shell/wm.relic` and `shell/desktop.relic`. Keys go to the window on top. On macOS, Cmd with a letter works as Ctrl with it (Cmd+O, Cmd+S, Cmd+Z, Cmd+Y, Cmd+A, Cmd+C, Cmd+X, Cmd+V, Cmd+R, Cmd+E, Cmd+L, which selects a line in the Editor and clears the Terminal, Cmd+U, Cmd+D, Cmd+K, Cmd+J, and Cmd+W and Cmd+M for the window with focus). With any other key (Home, Backspace, Tab, the arrows) it is Ctrl on every system: only Cmd with a letter is read as Ctrl. AltGr (Ctrl+Alt) characters are typed as text, not read as shortcuts.

## Contents

- [Desktop](#desktop)
- [Clicker](#clicker)
- [Notes](#notes)
- [Terminal](#terminal)
- [Files](#files)
- [Editor](#editor)
- [IDE](#ide)
- [Paint](#paint)
- [Snake](#snake)

## Desktop

| Input | What it does |
|---|---|
| Click Start | opens the Start menu, or closes it |
| Click a Start menu row | launches that app |
| Up, Down, Return (menu open) | move the marked row of the Start menu, going round at the ends, and launch it; the first row is marked each time it opens |
| Typing (menu open) | searches the Start menu: only the apps whose name holds what was typed stay, case-insensitive |
| Backspace (menu open) | edits the search |
| Drag a title bar | moves the window (not a maximized one) |
| Let go of a title drag on the desktop's left or right edge | snaps the window to that half of the desktop; on the top edge it maximizes; dragging a snapped window away gives back its size |
| Double-click a title bar | maximizes the window, or puts a maximized one back |
| Drag the bottom-right corner | resizes the window (not a maximized one) |
| Click the _ box | minimizes the window |
| Click the ^ box | maximizes the window to the desktop above the taskbar; on a maximized window (the box shows v) puts it back where it was |
| Click the x box | closes the window |
| Click a taskbar button | brings its window to the front, or minimizes it if it is already in front |
| Click the +N button | opens or closes the list of windows without a taskbar button |
| Click a row of the +N list | restores that window and brings it to the front |
| Up, Down, Return (+N list open) | move the marked row of the +N list, going round at the ends, and restore it; the first row is marked each time it opens |
| Ctrl+Tab | brings the lowest window that is not minimized to the front; again and again goes round them |
| Ctrl+Shift+Tab | the other way: the window with focus goes to the bottom, so it undoes a Ctrl+Tab |
| Ctrl+W | closes the window with focus, as its x box does |
| Ctrl+M | minimizes the window with focus, as its _ box does |
| F11 | maximizes the window with focus, or puts it back, as its ^ box does |
| Ctrl+1 to Ctrl+9 | brings the window of that taskbar button (counting in the order opened) to the front, restoring it if minimized |
| Escape | clears a typed Start menu search first, then closes the Start menu or the +N list; else gives up what the window on top is asking for (an open path, find, replace or line number in the Editor or the IDE, a name in Paint or Files, a delete question in Files), stops an IDE run that waits for input, or drops a selection in the Editor or the IDE; else quits the desktop (the in-memory files are lost). A held, repeating Escape does not quit |

## Clicker

| Input | What it does |
|---|---|
| Click inside, Space, Return or + (or =) | adds one to the count |
| Backspace or - | takes one off, not below 0 |
| Up, Down | adds one, or takes one off (not below 0) |
| Page Up, Page Down | adds ten, or takes ten off (not below 0) |
| Delete | sets the count back to 0 |
| Ctrl+X | copies the count as Ctrl+C does and sets it back to 0 |
| Ctrl+Z | right after a Delete, a Ctrl+X, a Ctrl+V, or a number typed with the digit keys, brings the count back (once) |
| Ctrl+C | copies the count, as a number, to the clipboard |
| Ctrl+V | sets the count to the whole number (up to 9 digits) on the first line of the clipboard; anything else is left alone. Ctrl+Z right after brings the count before it back |
| 0 to 9 | types the count, up to 9 digits; Backspace drops the last digit; Ctrl+Z right after brings the old count back |
| s | swaps the second line between the plain text and the total clicks and peak count |

## Notes

| Input | What it does |
|---|---|
| Typing | adds to the one line of text at the cursor |
| Insert | types over the character after the cursor; the heading reads `Type something (OVR):`. Insert again goes back to inserting |
| Left, Right, Home, End, Ctrl+Left, Ctrl+Right | move the cursor (Ctrl+B and Ctrl+F too, a character, and Ctrl+A and Ctrl+E, to the start and the end, as in the Terminal) |
| Delete, Ctrl+D | removes the character after the cursor; Ctrl+D on an empty line does nothing (it does not close the window) |
| Ctrl+Delete | removes the word after the cursor |
| Ctrl+K | removes the rest of the line after the cursor |
| Ctrl+Y | puts back what Ctrl+K or Ctrl+U last removed, at the cursor (not kept with a workspace); Ctrl+Z takes it out |
| Ctrl+T | swaps the character before the cursor with the one at it and moves past them; at the end of the line, swaps the last two |
| Ctrl+Shift+Q | wraps the line in quotes, or takes a matching pair off |
| Ctrl+S | writes the line to `/home/notes.txt`, with a trailing newline even when the line is empty, and the heading reads `Type something (saved):` until the next edit; if the write fails the heading reads `Type something (save failed):` |
| Ctrl+S | cycles the sort: by size, largest first (a folder's size is how many items it has, a file's is its characters), then by type (the extension after the last dot; names with no extension sort first, then by extension, then by name), then back to the usual order by name; the title reads `Files (size):` or `Files (type):`, keeping the selected name |
| Ctrl+L | go to a folder: the title reads `go to: path_` with the folder shown, to edit as for F2. Return goes there (`~` is `/home`, a name without `/` is in the folder shown). Not a path that is missing (`not found: path`) or not a folder (`not a folder: name`). Esc, a click, or another key gives up, as for F2 |
| F5 | how many items are in the folder shown, not counting `..`, in the title (`3 items`) |
| Backspace, Ctrl+H | removes the character before the cursor |
| Ctrl+C, Ctrl+X | copies, or cuts, the whole line to the clipboard |
| Ctrl+Backspace | removes the word before the cursor |
| Ctrl+U | removes everything before the cursor (all of it at the end) |
| Ctrl+Z | brings back the line from before the last Ctrl+U, Ctrl+X, Ctrl+Backspace, Ctrl+Delete, Ctrl+K, Ctrl+Y or Ctrl+V; again puts it back |
| Ctrl+V | adds the first line of the clipboard; a path with a space that is there goes in quotes |

## Terminal

| Input | What it does |
|---|---|
| Typing | inserts at the cursor, replacing any selection |
| Click the line being typed | puts the cursor there |
| Left, Right, Home, End | move the cursor in the line (Ctrl+B, Ctrl+F, Ctrl+A and Ctrl+E too, as in a shell). With a selection, Left and Right go to its start or end |
| Shift+Left, Shift+Right, Shift+Home, Shift+End | select text in the command line. Ctrl+Shift+Left and Ctrl+Shift+Right select by word |
| Ctrl+X | cuts the selected text to the desktop clipboard |
| Esc | clears the selection without changing the command |
| Ctrl+K | removes the rest of the line after the cursor |
| Ctrl+Y | puts back what Ctrl+K or Ctrl+U last removed, at the cursor (not kept over a restart) |
| Ctrl+T | swaps the character before the cursor with the one at it and moves past them; at the end of the line, swaps the last two |
| Ctrl+Left, Ctrl+Right | move the cursor by words |
| Delete, Ctrl+D | removes the selection or the character after the cursor; Ctrl+D on an empty line does nothing (it does not close the window) |
| Ctrl+Delete | removes the selection or deletes to the end of the next word |
| Backspace, Ctrl+H | removes the selection or the character before the cursor |
| Return | runs the command; `!!` runs the one before again, `!N` command N of `history`, `!-N` the command N back, `^old^new` the one before with `old` changed to `new`, and `!$`, `!^` and `!*` are the last word of the one before, its first word after the command, and all of them; `!!` in a longer line is the whole command before |
| Ctrl+V | pastes the first line of the clipboard at the cursor, replacing any selection |
| Up, Down | the command before, or after, from the last 50 run; Down past the newest gives back the line being typed. Ctrl+P and Ctrl+N do the same, as in a shell |
| Ctrl+C | copies the selection, or interrupts the command line with ^C when the selection is empty |
| Ctrl+R | searches back through the remembered commands: type some text and the line shows `search: text_` and the newest command with it in. Ctrl+R again finds an older one, Backspace shortens the text, Return runs the one found, another key puts it on the line to edit, and Ctrl+C, Ctrl+G or Esc gives up with the line as it was |
| Ctrl+Backspace | removes the selection or the word before the cursor |
| Ctrl+L | empties the output, like `clear`, without changing the command or its selection |
| Ctrl+U | removes everything before the cursor, as in a shell (all of it at the end) |
| Tab | completes a command or alias name (after `help` or `type` too, and an alias after `unalias`), or a file or folder name (in quotes when it has a space); lists the choices when it cannot add more |
| Page Up, Page Down (or with Shift) | scroll the kept output back or forward a window at a time; any other key goes back to the prompt |
| Ctrl+Home, Ctrl+End | scroll to the oldest kept output, or back to the prompt |
| Mouse wheel over the window | scrolls the output three rows a notch, without bringing the window to the front |

The commands are in [the Terminal doc](apps/TERMINAL.md).

## Files

| Input | What it does |
|---|---|
| Click a row | selects and opens it: a folder is entered, a file is set as the one the next Editor opens. The second click of a double-click is ignored |
| Up, Down | move the selection |
| Home, End (or with Ctrl) | the first or last row |
| Page Up, Page Down | a window of rows up or down, stopping at the ends |
| Mouse wheel over the window | moves the selection a row a notch, without bringing the window to the front; nothing while a name is typed |
| A letter or digit | the next name that starts with it, any case, going round |
| Return, Ctrl+Down | opens the selected row |
| Ctrl+F | filters names in the current folder. Type part of a name (case does not matter), use Up or Down to move through the matches, and press Return to keep the filter. Ctrl+F edits it again; Esc or changing folders clears it |
| Ctrl+Shift+F | searches below the folder shown: type part of a name or a path (case does not matter), Return lists every matching file with its relative path, Esc or changing folders clears it; hidden files follow Ctrl+H |
| Ctrl+H | shows the dot-prefixed names, or hides them again; the selected name stays selected when it is still listed, and the title reads `Files (hidden):` while they are shown |
| Ctrl+P | shows the first ten lines of the selected text file, the title reading `Preview: name`; a folder, `..`, or a file that is not text says so in the title instead. Esc or Ctrl+P again closes it, and any other key closes it and acts as usual; the filter, sort and selection are untouched |
| Ctrl+Return | opens the selected file in a new Editor in front, or Paint when it is a `.paint` picture; a folder or `..` stays put |
| Ctrl+Shift+Return | opens the selected file in a new IDE in front; a `.paint` picture still opens in Paint, and a folder or `..` stays put |
| F2 | renames the selected row: type the name, Return renames, Esc, a click or another key gives up |
| Ctrl+N (Cmd+N on macOS) | a new empty file in the folder shown: type the name, Return makes it and selects it, and the next Editor opens it; Esc, a click or another key gives up |
| Ctrl+Shift+N (Cmd+Shift+N) | a new empty folder there, the same way |
| Backspace, Left or Ctrl+Up | goes up a folder, with the folder you were in selected |
| Right | goes into the selected folder (a file or `..` stays put) |
| / | goes to the root folder, with the folder the way back goes through selected |
| ~ | goes to `/home` the same way, as `~` is in the Terminal |
| Alt+Left, Alt+Right | goes back or forward through the folders this window has opened; a folder that is no longer there is skipped past; at either end the key does nothing |
| Ctrl+I | the selected row's name, size in characters or how many items a folder has, in the title; on `..`, the folder above |
| Ctrl+Shift+C | copies just the selected row's name to the clipboard, not the whole path; on `..` it copies nothing |
| Ctrl+T | opens a new Terminal in the folder shown, in front |
| Ctrl+C | copies the selected row's full path to the clipboard (not for `..`) |
| Ctrl+X | the same, and the next Ctrl+V in Files moves the file or folder instead of copying it |
| Ctrl+V | pastes a copy of the file or folder whose path is on the clipboard into the folder shown and selects it; a name that is taken becomes `name copy.txt`, then `name copy 2.txt`; not a folder into itself |
| Ctrl+D | duplicates the selected file or folder in the same folder under a free name (`name copy.txt`) and selects it; not on `..` |
| Delete, Delete | removes the selected file or empty folder: the first asks in the title, the second removes, any other key gives up |

## Editor

| Input | What it does |
|---|---|
| Click a line of text | puts the cursor there (at the line's end past it) and drops the selection. Characters count from right of the line-number gutter |
| Press and drag over text | selects from the press to the pointer |
| Double-click, triple-click | selects the word, or the line with its newline |
| Click the line-number gutter | selects that whole line with its newline, at any click count. The numbers are always on, the cursor's line marked `>` and a live syntax error line marked `!`; there is no toggle |
| Press in the gutter and drag | selects whole lines, down or up |
| Click the margin left of the gutter | puts the cursor at the start of the line |
| Typing, Return | insert at the cursor, replacing any selection |
| Insert | types over the character at the cursor, adding at the end of the line; the title shows `OVR`. Insert again goes back to inserting. A selection is still replaced, and Return still starts a new line |
| Backspace | removes the selection, or the character before the cursor; in a line's leading spaces, back to the multiple of 4 before (one Tab) |
| Delete | removes the selection, or the character after the cursor |
| Left, Right, Up, Down | move the cursor; with a selection, Left and Right go to its start or end |
| Home, End | the first character after the leading spaces (Home again: the very start), or the end of the line |
| Ctrl+Left, Ctrl+Right | the start of the word before, or the end of the word after |
| Ctrl+Home, Ctrl+End | the start or end of the file |
| Page Up, Page Down | a window of lines less one, up or down. In the IDE that window is the program above the output pane |
| Ctrl+Backspace, Ctrl+Delete | removes the selection, or the word before or after the cursor |
| Shift with an arrow, Home, End, Page Up or Page Down | selects from the cursor |
| Ctrl+Shift+Left, Ctrl+Shift+Right, Ctrl+Shift+Home, Ctrl+Shift+End | selects to the word before or after, or to the start or end of the file |
| Return | a new line with the same leading whitespace; in code (the IDE, or the Editor on a `.relic` file) 4 more after a block opener or an unclosed bracket, one level less from a blank indented line, and an `else` or `catch` at the body's level taken back to its match. A closing bracket typed alone on its line, or the Space after such an `else` or `catch`, dedents the same way |
| Ctrl+Return | a new line under this one, with the auto-indent of a Return at the line's end, and the cursor on it, as one undo step. In the IDE, Ctrl+Return still runs the program |
| Ctrl+Shift+Return | a new line above this one, with the same leading whitespace, and the cursor on it, as one undo step |
| Tab | spaces to the next multiple of 4 columns, in place of any selection (Ctrl+] indents the selected lines instead) |
| Shift+Tab, Ctrl+[ | takes one indent unit (spaces to the multiple of 4 before, or a tab) off the line, or off every selected line |
| Ctrl+] | puts one indent (4 spaces) at the start of the line, wherever the cursor is, or of every selected line but empty ones |
| Ctrl+A | selects everything |
| Ctrl+L | selects the line with its newline; again adds the next line |
| Ctrl+D | puts a copy of the line, or of the selected lines, under it |
| Ctrl+Shift+D | puts a copy of the selection right after it, as one undo step, and the copy is selected. With no selection it does nothing (Ctrl+D still copies the line) |
| Ctrl+Shift+W | selects the word at the cursor, or the one just before it when the cursor is at the end of the word. With no word there, the title says `no word` |
| Ctrl+K | removes the line, or the selected lines, with the newline |
| Ctrl+Shift+K | removes the rest of the line after the cursor, keeping the newline, as one undo step. Already at the end of the line, or with a selection, it does nothing (Ctrl+K still removes the whole line, or the selected lines) |
| Ctrl+J | joins the next line onto this one with a space, or all the selected lines into one |
| Ctrl+T | swaps the character before the cursor with the one at it and moves past them, or the last two at the end of a line; it does not swap a newline, and does nothing with a selection |
| Ctrl+B | goes to the bracket that matches the one at the cursor, or the one just before it: `(`, `[` or a curly one, counting the pairs in between |
| Ctrl+Shift+B | selects from the bracket at the cursor, or the one just before it, through the one that matches it. With no match, the title says `no bracket to match`, as for Ctrl+B |
| Ctrl+U | puts the selected letters A to Z in capitals, or in small letters when they are all capitals already; one undo step, and the selection stays |
| Ctrl+Shift+Q | wraps the selection in quotes, or takes a matching pair of quotes off, as one undo step, and it stays selected. With no selection it does nothing |
| F12 | saves the buffer as another file in the Editor or IDE. Type the VFS path, press Return to save, and press Return again to confirm replacing an existing file if prompted. Esc cancels |
| Ctrl+Shift+S | puts the selected lines in order, or the whole file when there is no selection, as one undo step, and they stay selected. Already in order is not an edit |
| Ctrl+Shift+T | takes trailing spaces off the selected lines, or the whole file when there is no selection, as one undo step, and they stay selected. Already clean is not an edit |
| Ctrl+Up, Ctrl+Down | moves the line, or the selected lines, above the one before or below the one after |
| Ctrl+C, Ctrl+X | copies, or cuts, the selection to the desktop's clipboard (shared by all windows, not the system's) |
| Ctrl+V | pastes it, over any selection |
| Ctrl+Z | undoes the last edit, up to 500, restoring the cursor and selection from before it. Every edit is one step (a paste, cut, word delete, multi-line indent, comment, duplicate, move, sort, trim, join, case, quotes or replace included), except typing and Backspace and Delete, one a press. Changing nothing is not an edit. In a find or go-to prompt it ends the prompt first, then undoes; in the open, Save As and recent prompts it does nothing |
| Ctrl+Y, Ctrl+Shift+Z | redoes what Ctrl+Z undid, newest first, restoring the cursor and selection the edit left; a new edit ends it, and moving, finding, going to a line, copying and saving do not |
| Ctrl+O | open by path: absolute, or relative to the edited file's folder (`/home` with no filename). Backspace edits, Ctrl+Backspace a word, Ctrl+U clears, Ctrl+V pastes the first line, Return opens, Esc cancels. In the Editor the file opens in a new tab, or goes to its tab; in the IDE, unsaved text requires Return again on the unchanged path and any intervening key or click disarms it. Missing files and folders keep every buffer. Other app shortcuts and text clicks wait while the prompt is open |
| Ctrl+Shift+O | recent documents, most recent first, shared by the Editor and the IDE and kept over a restart. Up, Down, Home, End, Page Up and Page Down move the marked row (Up and Down go round), the wheel moves it a row a notch, Return or a click opens it, and Esc or Ctrl+Shift+O again closes the list. In the Editor it goes to the document's tab or opens a new one; in the IDE, unsaved text requires Return again, or a second click on the same row, and moving, another key or a click elsewhere disarms it. A document that is gone is refused and dropped from the list |
| Ctrl+N | a new untitled tab after the active one, in the Editor only (Cmd+N on macOS); Ctrl+S on it asks where to save. At 32 tabs it says `tab limit: 32` |
| Ctrl+Page Down, Ctrl+Page Up | the next or previous Editor tab, going round (Cmd+Page Down and Cmd+Page Up on macOS). In the IDE these browse the output. A click on a tab in the title strip switches to it, and a click on a `+N` goes to the nearest hidden tab |
| Ctrl+Shift+Page Down, Ctrl+Shift+Page Up | moves the active Editor tab one place, stopping at the ends |
| Ctrl+F4 | closes the active Editor tab (Cmd+F4 on macOS), as a click on its `x` does. Unsaved text asks first (`unsaved: close again`); a second Ctrl+F4 discards it, any other key, a click or Esc gives up. The last tab leaves a fresh untitled one |
| Ctrl+S | saves the active tab. On an untitled tab it asks where, as F12 does. If another app changed the file since it was opened or saved, the first Ctrl+S warns and writes nothing, and a second one right after overwrites. Any other key, or a click, a drag or a tab switch, cancels that |
| Ctrl+F | find: type the text, Return selects the next match after the cursor (going round to the start, and the title says which match, how many, and `wrapped` when it went round); every match on screen is highlighted. The prompt has a cursor: Left, Right, Home, End and Ctrl+Left, Ctrl+Right move it, typing, Space and Ctrl+V insert there, Backspace, Delete, Ctrl+Backspace, Ctrl+Delete and Ctrl+K remove around it, Ctrl+U clears it. Esc, a click or another key stops, and that key then does what it always does. With a selection on one line it starts with that, and typing replaces it |
| Ctrl+I | toggles case for find and replace, before or during the prompt (`case: any` or `case: exact`; the prompt title says `(any)`). The replacement is used exactly as typed, with no case carried over |
| F3, Shift+F3 | finds the last text found or replaced again, the next or the one before, with the match count and `wrapped` in the title |
| Ctrl+F3 | the word at the cursor (or a one-line selection) becomes the find text; matches are highlighted and the title says which match is selected |
| Ctrl+G | go to a line, or `line:column` after a colon: type the number (digits only, at most 7 in each part, leading zeros fine), and Return puts the cursor there, dropping any selection; Shift+Return extends the selection there instead. The prompt has a cursor: Left, Right, Home, End and Ctrl+Left, Ctrl+Right move it, typing and Ctrl+V (digits and one colon only) insert there, Backspace, Delete, Ctrl+Backspace, Ctrl+Delete and Ctrl+K remove around it, Ctrl+U clears it. Letters, Space and a second colon are not taken, and Return with nothing waits. The title says where it landed and when it clamped, as in `line 4 (last line)` or `line 2:4 (end of line)`; 0 is the first line or column. Esc restores the cursor, selection and title; a click or another key gives up and then does what it always does |
| Ctrl+Shift+G | the cursor's line and column in the title (`line 3, column 1`), counting from 1 |
| Ctrl+Shift+C | the whole file's word and character count in the title (`words 3, chars 13`), until the next edit or cursor move |
| Ctrl+H | replace: the text, Return, what goes in its place, with the same prompt cursor as Ctrl+F. Return replaces every match in the whole document, Alt+Return the selected or next one and says how many are left; each is one undo step, and replacing the text with itself is not an edit. Starts with a selection on one line, as Ctrl+F does |
| Alt+Down, Alt+Up | in a `.relic` file, the next or previous live syntax error, going round at the ends, cursor on its column; the title reads `!N line:column message` and the error lines are marked `!` in the gutter as you type, with no run. With no live error they do nothing |
| Ctrl+E | in a `.relic` file, the first live syntax error. With none it does nothing |

## IDE

Every Editor key, plus:

| Input | What it does |
|---|---|
| Ctrl+Page Up, Ctrl+Page Down | pages through the retained IDE output, including while a program waits for input |
| Ctrl+Shift+Page Up, Ctrl+Shift+Page Down | jumps to the oldest or newest retained output |
| Mouse wheel over the IDE | scrolls output three lines a notch; over the recent documents list it moves the marked row a row a notch |
| Ctrl+R, F5, Ctrl+Return | runs the program in the buffer, saved or not. While a run waits for input, it starts the run again |
| Ctrl+Shift+R | runs the program again, feeding it the exact input lines the last run consumed, with no typing. With no previous run, the pane says `no previous run to replay` |
| Ctrl+E, a click on an error row or the header, or Enter on the focused error | puts the cursor on that error's line and column. The error line stays highlighted. F6 focuses the list (Up and Down move, Enter jumps). Alt+Down and Alt+Up move to the next or previous error and jump. An error in another file does not move the cursor. With no run error, Ctrl+E and Alt+Down and Alt+Up go to the live syntax errors instead, which are marked as you type before any run |
| Click `[stop]` | while a run waits for input, stops it. A click past those six characters does not |
| Ctrl+/ | comments the line out with `# ` after its leading spaces, or takes the `#` back off; with a selection, every line it is on; one undo step |
| Ctrl+Z, Ctrl+Y, Ctrl+Shift+Z | undo and redo as in the Editor, comment included; running and jumping to an error keep redo, and while a run waits for input they do nothing to the document |
| Ctrl+F, Ctrl+H, F3, Shift+F3, Ctrl+F3, Alt+Return | find and replace in the program text, as in the Editor; the output pane, its scroll and the run's diagnostics are left alone (the live marks follow the text), and the wheel browses output while the prompt is open. Ctrl+R, F5, Ctrl+Return, Ctrl+Shift+R, Ctrl+Page Up, Ctrl+Page Down, F6, Alt+Up, Alt+Down, Ctrl+E and Ctrl+/ end the prompt first, then act |
| Ctrl+G | go to a line or `line:column` in the program text, as in the Editor, Shift+Return extending the selection; the output pane, its scroll and the run's diagnostics are left alone, and the wheel browses output while the prompt is open. The same IDE keys as for find end the prompt first, then act |
| Click the line-number gutter | selects that program line, as in the Editor; the output pane has no numbers, and while a run waits for input a gutter click does nothing |

While a run waits for input:

| Input | What it does |
|---|---|
| Typing, Space, Backspace | edit the input line at its cursor |
| Left, Right, Home, End | move the cursor in the input line |
| Ctrl+Left, Ctrl+Right | move it by words |
| Delete, Ctrl+Delete | remove the character, or the word, after the cursor |
| Ctrl+Backspace | removes the word before the cursor |
| Ctrl+K | removes the rest of the line after the cursor |
| Ctrl+U | removes everything before the cursor (all of it at the end) |
| Ctrl+V | adds the first line of the clipboard |
| Return | sends the line, and the run goes on |
| Escape, Ctrl+C | stops the run |
| Ctrl+S | saves the program; the run keeps waiting |
| Ctrl+Shift+R | starts the run again, feeding it the lines already consumed; a half-typed line is not sent |
| Ctrl+F, Ctrl+H, F3, Shift+F3, Ctrl+F3, Alt+Return, Ctrl+I, Ctrl+G | ignored; no find, replace or go-to prompt opens while the run waits, and digits go to the program |
| Other keys | ignored until the run ends |

## Paint

| Input | What it does |
|---|---|
| Press and drag on the canvas | draws with the brush; off the canvas the stroke pauses |
| Click a swatch | picks that color, or the eraser (the last one) |
| 1 to 8 | black, red, orange, yellow, green, blue, purple, brown |
| e or 0 | the eraser |
| x | swaps to the color picked before, and back (the eraser at first) |
| + or = or ], - or [ | brush size 1 to 4 cells |
| f, b | the fill tool (a click fills the area of one color), and back to the brush |
| i | the color picker: the next click on the canvas takes its color, then the tool before comes back |
| l, r, o | the line, rectangle and ellipse tools: press at one end or corner, drag to the other |
| R, O | the filled rectangle and filled ellipse |
| k | the crop tool: the first click sets one corner, the next crops the rectangle between the corners into the upper left; Esc gives up the corner |
| c | clears the canvas |
| a | fills every cell with the current color, white with the eraser; a canvas already all that color is not a change |
| h, v | mirrors the picture left to right, or top to bottom |
| t | turns the picture a half turn |
| p | swaps the paper and the ink (white and black); other colors stay |
| Left, Right, Up, Down | moves the picture one cell that way; what goes off one side comes back on the other |
| Ctrl+Z | undoes the last stroke, fill, shape, clear, mirror, turn, invert or move, up to 20 |
| Ctrl+Y, Ctrl+Shift+Z | redoes what Ctrl+Z undid, until the next change |
| Ctrl+S | saves the picture |
| n | save as: type a name on the status line, Return saves, Backspace deletes, Ctrl+Backspace a word, Ctrl+U all of it, Ctrl+V pastes, Esc or a click gives up |

With Shift or Caps Lock a letter works as its small one (`F` is the fill tool), except `R` and `O`, which are the filled shapes.

## Snake

| Input | What it does |
|---|---|
| Arrows or W, A, S, D | start the game and turn the snake (not straight back) |
| 1, 2, 3 | slow, normal and fast speed (220, 150 and 90 ms a step) |
| Space or P | pauses and goes on; also starts a game |
| R or Return | plays again after a game ends |
| N | a new game at any time, giving up the one going on |
| V | toggles wrap mode: the snake reappears on the opposite edge instead of dying on a wall |

The letters work the same with Shift or Caps Lock.
