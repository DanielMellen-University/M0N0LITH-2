# Editor

A text editor for files in the desktop's filesystem. A new Editor window opens the file last opened in Files, or `/home/welcome.txt` if none was. Ctrl+O opens a file by a typed path in the same window (Cmd+O on macOS). Ctrl+S writes the vfs and, when a workspace is open, commits it. The status stays off `saved` when that commit fails. Text that was not saved is still in the desktop's snapshot, and comes back if that window was open at the last snapshot or at quit. Undo and redo come back within the snapshot limits, in both the Editor and the IDE. See [Workspace recovery](../workspace-recovery.md).

## The title line

`Editor [status] path  (ctrl+s save)`, or `Editor [status] OVR path` while Insert overtype is on. The status comes first because a window is often too narrow for the whole line. When it does not fit, the Ctrl+S hint goes first, then the start of the path gives way to `...` so the file name stays in view.

The status is one of:

- `open`, `new file` (the file does not exist yet; Ctrl+S makes it), or why it cannot be opened or saved, such as `is a folder`, `not a folder: /home/notes.txt` or `no folder: /home/missing`
- `edited`, `undone`, `redone` or `saved` after those actions, and `nothing to undo` or `nothing to redo` when there is nothing left to undo or redo
- `changed on disk: ctrl+s again` (see below)

## Line numbers

Every line of text has its number in a gutter at the left of the window, always on; there is no toggle. The number is the logical line, counting from 1: an empty file is line 1, a trailing newline makes an empty last line, and blank lines count. The title line has no number. The cursor's line is marked with `>` after its number where the others have `|`, as in `2> beta`, and its number is drawn in blue where the others are gray.

The gutter is as wide as the last line's number, so it does not change as the cursor moves through the file. It grows by a column when the file gains a digit, at 10, 100 and 1000 lines, and narrows again when an edit or an undo drops it back; the text shifts by that column. The text is cut to the columns left of the gutter, and a long line scrolls sideways in those columns while the gutter stays put. At the minimum window width, 9 columns, a five-digit file still shows its whole number and two columns of text; narrower than that, the label drops the space after the separator first, then its leading digits, keeping the separator and a column of text.

A click in the gutter selects that whole line, with its newline, as Ctrl+L and a triple-click do, at any click count; dragging from the gutter selects whole lines, down or up. A click in the margin left of the gutter goes to the start of the line, as it did before the gutter, and a click in the text counts characters from right of the gutter. The selection, the find highlights and, in the IDE, the error line are drawn over the text, never over the numbers. The recent documents list, which takes the whole window, has no numbers; they come back when it closes. The find, replace, go-to and open prompts live in the title and leave the numbers as they are.

## Keys

| Input | What it does |
|---|---|
| Typing, Return | insert at the cursor, replacing any selection |
| Insert | types over the character at the cursor, adding at the end of the line; the title shows `OVR`. Insert again goes back to inserting. A selection is still replaced, and Return still starts a new line |
| Backspace | removes the selection, or the character before the cursor; in a line's leading whitespace, one indent unit back (a Tab, an auto-indent, or a tab character) |
| Delete | removes the selection, or the character after the cursor |
| Left, Right, Up, Down | move the cursor. Up and Down keep the column, or go to the end of a shorter line. With a selection, Left and Right go to its start or end |
| Home, End | Home goes to the first character after the line's leading whitespace, and from there to the very start; End goes to the end of the line |
| Ctrl+Left, Ctrl+Right | the start of the word before the cursor, or the end of the word after it. Letters, digits, `_` and anything past ASCII count as word characters |
| Ctrl+Home, Ctrl+End | the start or end of the file |
| Page Up, Page Down | as many lines up or down as the window shows less one, so one stays in view; with Shift they select |
| Ctrl+Backspace, Ctrl+Delete | removes the selection, or back to where Ctrl+Left goes, or on to where Ctrl+Right goes |
| Shift with an arrow, Home, End, Page Up or Page Down | selects from the cursor |
| Ctrl+Shift+Left, Ctrl+Shift+Right | selects to where Ctrl+Left or Ctrl+Right would go |
| Ctrl+Shift+Home, Ctrl+Shift+End | selects to the start or the end of the file |
| Return | a new line that starts with the same whitespace as the one before (up to the cursor); in code, 4 more after a block opener or an unclosed bracket, and one level less from a blank indented line. See [Auto-indent](#auto-indent) |
| Ctrl+Return | a new line under this one, with the auto-indent a Return at the end of the line would give, and the cursor on it, as one undo step. In the IDE, Ctrl+Return still runs the program |
| Ctrl+Shift+Return | a new line above this one, with the same leading whitespace, and the cursor on it, as one undo step |
| Tab | spaces to the next multiple of 4 columns (Relic's indent), in place of any selection (to indent the selected lines, Ctrl+]); never a tab character |
| Shift+Tab, Ctrl+[ | takes one indent unit off the line (spaces back to the multiple of 4 before, or a tab); the cursor stays on its character. With a selection, every line it is on, in one undo step, the lines staying selected |
| Ctrl+] | puts 4 spaces at the start of the line, wherever the cursor is in it; the cursor stays on its character. With a selection, every line it is on but empty ones, in one undo step, the lines staying selected |
| Ctrl+A | selects everything |
| Ctrl+L | selects the cursor's line with its newline; pressed again it takes in the next line too. With a selection, it takes in every line the selection is on, whichever way it was made |
| Ctrl+D | puts a copy of the cursor's line, or of every line the selection is on (not a line it only ends at the start of, as after Ctrl+L), under it; the cursor goes to the same column in the copy, and a selection moves onto the copy, so Ctrl+D again copies it again. One Ctrl+Z takes it back |
| Ctrl+Shift+D | puts a copy of the selection right after it, as one undo step, and the copy is selected. With no selection it does nothing (Ctrl+D still copies the line) |
| Ctrl+Shift+W | selects the word at the cursor, or the one just before it when the cursor is at the end of the word. With no word there, the title says `no word` |
| Ctrl+J | joins the next line onto the cursor's: the newline and the next line's leading spaces become one space (none when either side is empty), and the cursor goes to the join. With a selection on several lines, they all become one that way, in one undo step, and it stays selected |
| Ctrl+T | swaps the character before the cursor with the one at it and moves past them, as in a shell (`teh` with the cursor on `h` becomes `the`); at the end of a line it swaps the last two. A newline is never swapped, so at the start of a line or on a one-character line it does nothing, as it does with a selection. Each swap is one undo |
| Ctrl+B | goes to the bracket that matches the one at the cursor, or else the one just before it: round, square or curly, counting the pairs in between (in strings and comments too; it reads plain text). The cursor lands on the match and any selection is dropped. With no bracket there, or no match, the title says `no bracket to match` and the cursor stays. A match 200,000 characters away is still quick |
| Ctrl+Shift+B | selects from the bracket at the cursor, or the one just before it, through the one that matches it. With no match, the title says `no bracket to match`, as for Ctrl+B |
| Ctrl+U | the selection in capitals, or in small letters when its letters are all capitals already (A to Z; other characters stay as they are), as one undo step, and it stays selected. With no selection it does nothing |
| Ctrl+Shift+Q | wraps the selection in quotes, or takes a matching pair of quotes off, as one undo step, and it stays selected. With no selection it does nothing |
| Ctrl+Shift+S | puts the selected lines in order, or the whole file when there is no selection, as one undo step, and they stay selected. Already in order is not an edit |
| Ctrl+Shift+T | takes trailing spaces off the selected lines, or the whole file when there is no selection, as one undo step, and they stay selected. Already clean is not an edit |
| Ctrl+Up, Ctrl+Down | moves the cursor's line above the line before it, or below the line after it, the cursor going with it (Alt+Up and Alt+Down in VS Code); with a selection, the lines it is on move together and stay selected; one Ctrl+Z puts it back |
| Ctrl+K | removes the cursor's line, or every line the selection is on (as for Ctrl+D), with its newline (the last line takes the newline before it); the cursor goes to the start of what came after. One Ctrl+Z puts it back |
| Ctrl+Shift+K | removes the rest of the line after the cursor, keeping the newline, as one undo step. Already at the end of the line, or with a selection, it does nothing (Ctrl+K still removes the whole line, or the selected lines) |
| Esc | drops the selection; with none, Esc quits the desktop as usual |
| Ctrl+C, Ctrl+X | copies, or cuts, the selection to the desktop's clipboard (nothing without a selection) |
| Ctrl+V | pastes the clipboard at the cursor, over any selection; a cut and a paste are one undo step each |
| Ctrl+Z | undoes the last edit, restoring the cursor and selection from before it. See [Undo and redo](#undo-and-redo) |
| Ctrl+Y, Ctrl+Shift+Z | does again what Ctrl+Z undid, newest first, restoring the cursor and selection the edit left, until the next edit (Cmd+Shift+Z on macOS). In Notes and the Clicker, which have no redo, Ctrl+Shift+Z is Ctrl+Z |
| Ctrl+S | saves |
| Ctrl+O | opens a path prompt: type a VFS path, Backspace edits, Return opens, Esc cancels. Unsaved text needs Return again on the same path |
| Ctrl+Shift+O | opens the recent documents list: Up, Down, Home, End, Page Up and Page Down move the marked row, Return or a click opens it, Esc or Ctrl+Shift+O again closes the list. Unsaved text needs Return again, or a second click on the same row |
| Ctrl+F | finds: type the text (the title shows `find: text_`), and Return selects the next match after the cursor, going round to the start. The title says which match and how many, `find: text (2/5)`, or `find: text (wrapped 1/5)` when it went round; `(not found)` when it is nowhere, leaving the cursor and selection as they were. With no text yet, Return waits for some. Every match on screen is highlighted, and highlights stay until the next edit. See [Find and replace](#find-and-replace) |
| Ctrl+H | replaces: type the text (`replace: text_`), Return, then what goes in its place (`with: text_`). Return replaces every match in the whole document, in one undo step; the title says `replaced N`, `not found: text`, or `unchanged: text` when the replacement is the text itself, and the cursor lands just past the first replacement. Alt+Return replaces only the selected or next match, also one undo step, and says how many are left, as in `replaced 1, 2 left`; another Alt+Return does the one after. See [Find and replace](#find-and-replace) |
| Ctrl+G | goes to a line: type its number (`line: N_`, digits only, at most 7), and Return puts the cursor at its start; a colon and a column (`line: N:C_`) land on that character. The title says where it landed, and when that is not what was typed, why, as in `line 4 (last line)`. Shift+Return extends the selection there. Esc, another key or a click gives up. See [Go to line](#go-to-line) |
| Ctrl+Shift+G | the cursor's line and column in the title (`line 3, column 1`), counting from 1 |
| Ctrl+Shift+C | the whole file's word and character count in the title (`words 3, chars 13`), until the next edit or cursor move |
| Ctrl+I | toggles whether find and replace count case. Outside a prompt the title says `case: any` or `case: exact` |
| F3, Shift+F3 | the last text found or replaced again: the next match, or with Shift the one before (both go round, and the title says `wrapped` when they do); `not found: text` when it is gone, leaving the cursor and selection as they were |
| Ctrl+F3 | the word at the cursor, or the selection when it stays on one line, becomes the text to find. Every match is highlighted, the next one is selected, and the title says which match it is, as Ctrl+F does. A space uses the word just before it. On a space at the start of the text, the title says `find: nothing` |

On macOS, Cmd with a letter works as Ctrl with it.

A click on a line of text puts the cursor at the character clicked, or at the end of the line when the click is past it, and drops the selection. Pressing and dragging selects from where you pressed to the pointer; above or below the text it goes to the first or last line shown. A double-click selects the word under the pointer (word characters as for Ctrl+Left and Ctrl+Right), and a triple-click the whole line with its newline, as Ctrl+L does. A click in the line-number gutter selects the whole line the same way, and dragging from there selects whole lines. A click on the title line does nothing. In the IDE a click on the output pane does nothing, and nor does any click while a run waits for input.

The selection is drawn as a light blue box behind its text.

## Auto-indent

Return starts the new line with the whitespace the line before starts with, up to the cursor, tabs included. That is the whole rule in a plain Editor file. In code, meaning the IDE and the Editor on a `.relic` file, there is more:

- After a line that opens a block (`if`, `else`, `for`, `while`, `fun`, `try`, `catch`), the new line gets 4 more spaces, so it goes inside the block. A one-line function (`fun f() = ...`, with or without spaces around the `=`, a default or a return hint included) opens no block and gets none. An `=` or a block word in a comment or a string does not count.
- After a line that leaves a bracket open (`(`, `[`, `{`), the new line gets 4 more. A closing bracket typed alone on its line is taken back to the line that opened it.
- An `else` or `catch` typed at the body's level is taken back to its `if` or `try` when Space or Return follows it, so `else if` and `catch e` line up as they are typed. One already lined up, or with no match above, stays where it is, and typing a longer word (`elsewhere`) never moves.
- Return on a blank indented line steps out one level and leaves the blank line clean, which is how a block is left. Repeated, it steps out again.
- Splitting a line in the middle keeps its level; splitting right after a block keyword (`else` before ` if x`) adds none, since the rest of the header is not the body. Return over a selection replaces it with the new line at the selection's indent.

The indent unit is 4 spaces, as Tab and Ctrl+] use. A tab already in the file is kept as one unit (Backspace and Shift+Tab take it back in one press) and no new tab is typed; Relic itself rejects tabs, so this is for other files the Editor opens. Each auto-indent or dedent is part of the key that caused it, so one Ctrl+Z takes it back. A paste is verbatim and is not re-indented, overtype typing does not dedent, and Return in a find, replace, go-to or open prompt does the prompt's work instead. The matching `if`, `try` or bracket is looked for up to 500 lines above.

## Find and replace

Ctrl+F and Ctrl+H work the same in the Editor and the IDE. The prompt is in the title and has its own cursor, shown as `_`, as the open and Save As prompts do. Left, Right, Home and End move it; Ctrl+Left and Ctrl+Right move by words; typing, Space and Ctrl+V (the clipboard's first line) insert at it; Backspace, Delete, Ctrl+Backspace, Ctrl+Delete and Ctrl+K remove text around it; Ctrl+U clears it. None of those keys touches the document while the prompt is open. A text too long for the title keeps its end in view while typing there, `find: ...end_`, and follows the prompt cursor when it moves back into the text. Esc, a click, or any other key stops the prompt, and that key then does what it always does; Ctrl+G, Ctrl+O, F12 and Ctrl+Shift+O end it first and then open their own prompt or list. In the IDE the run, error and comment keys do the same (see [the IDE](IDE.md)).

With a selection on one line, Ctrl+F and Ctrl+H start with it as the text, ready for Return, and typing, Space or pasting replaces it, as in a selected find box. Moving the prompt cursor or Backspace edits it instead. A selection across lines does not seed the prompt. Find from a selection goes to the next match after it, not the selected one, unless that is the only match, when it wraps back to it and says so. Alt+Return replaces the selected match first when the selection is exactly a match. Replace all always covers the whole document, never just the selection, and clears the selection; a search or replacement is one line, so replace never changes the number of lines. Matches do not overlap: `aa` in `aaaa` is two matches. A replacement that contains the search text is not replaced again in the same pass, though those new matches count in the `left` number after Alt+Return.

Case counts by default. Ctrl+I toggles it, before or during a prompt; the prompt then says `find (any):`, `replace (any):` or `with (any):`, and `two` matches `Two`. Outside a prompt the title says `case: any` or `case: exact`. The replacement is used exactly as typed: with case off, replacing `cat` with `dog` turns `Cat` into `dog`, not `Dog`. Replacing a text with itself is not an edit and adds no undo step; the title says `unchanged: text`, and Alt+Return still moves on to the next match. With case off, `Cat` to `cat` is a real change.

Return in a find prompt stays in the prompt, so Return again finds the next match and typing edits the search. Esc restores the title from before the prompt and keeps the selected match, so typing then replaces it. Alt+Return stays in the replace prompt too, and Esc or a click after it keeps the `replaced 1, ...` result in the title. Replace, one or all, sets the last find, so F3 and Shift+F3 look for that text afterwards, including after a restart; a prompt still being typed is not kept. Each replace is one undo step, and Ctrl+Y redoes it. The IDE's output pane, its scroll and its diagnostics are not touched by find or replace; the next run uses the new text. While an IDE run waits for input, Ctrl+F, Ctrl+H, F3, Shift+F3, Ctrl+F3 and Alt+Return are ignored with the other Editor keys; stop the run with Esc first.

## Go to line

Ctrl+G works the same in the Editor and the IDE. The prompt is in the title, `line: N_`, and has its own cursor, shown as `_`, as the find prompt does. Left, Right, Home and End move it; Ctrl+Left and Ctrl+Right move by the line and column parts; typing inserts there; Backspace, Delete, Ctrl+Backspace, Ctrl+Delete and Ctrl+K remove around it; Ctrl+U clears it; Ctrl+V pastes the clipboard's first line, keeping only the digits and colon that make a valid `line:column`. None of those keys touches the document while the prompt is open, and neither do letters, Space, a second colon or a colon first, which are not taken. Return with nothing, or with only a column, waits for a line number, as Ctrl+F waits for text.

Return puts the cursor at the start of the line, or on the column after a colon, counting from 1 in both; a colon with no column is column 1, and leading zeros are fine. At most 7 digits in each part. The title then says where the cursor landed, `line N` or `line N:C`. When that is not what was typed it says why: `line 1 (first line)` for 0, `line 4 (last line)` past the end, `line 2:4 (end of line)` for a column past the line, and both notes together when both clamp. An empty file is line 1, a trailing newline makes an empty last line, and a column counts characters, including ones past ASCII. Going to a line is not an edit: it adds no undo step and does not clear redo, and a line near the end of a file of thousands of lines is still quick.

Plain Return drops any selection. Shift+Return extends it instead, as Shift with a movement key does: from the cursor when there is no selection, and from the far end when there is one. Esc gives up and restores the title from before the prompt, with the cursor and selection exactly as they were; a second Esc then drops the selection as usual. A click or any other key gives up too, and that key or click then does what it always does; Ctrl+F, Ctrl+H, Ctrl+O, F12 and Ctrl+Shift+O end the prompt first and open their own. In the IDE the output pane, its scroll and its diagnostics are left alone, the wheel browses output while the prompt is open, and the run, error and comment keys end it first (see [the IDE](IDE.md)). While an IDE run waits for input, Ctrl+G is ignored and typing goes to the program.

## Undo and redo

Every edit to the document is undoable and redoable, in the Editor and, through the shared code, in the IDE: typing (a bracket included; no closing pair is added), Return, Tab, overtype, paste, cut, Backspace and Delete on a character, a selection, an indent or a newline, the word deletes, indent and dedent, the IDE comment toggle, case, quotes, duplicate line or selection, move line or lines, join lines, transpose, insert line above or below, kill line and kill to end of line, sort lines, trim trailing spaces, and replace one and replace all. Each is one step, however much text it moved, except typing and Backspace and Delete, which are one step a press. The last 500 steps are kept; past that the oldest is dropped. A step stores only the part that changed, not a copy of the file, so undo stays cheap on a big file.

Ctrl+Z restores the text and the cursor and selection exactly as they were before the edit, whichever way round the selection ran, so undoing typing or a paste over a selection reselects what it replaced. Ctrl+Y and Ctrl+Shift+Z redo newest first and restore the cursor and selection the edit left, even if the cursor moved, a find or go-to landed elsewhere, or the file was saved in between. A new edit clears redo. Moving, selecting (a drag selects only; it never moves text), finding, going to a line, copying, counting words and saving do not. Undo and redo clear find highlights and a word count, as an edit does, and past the ends they say `nothing to undo` or `nothing to redo` and leave the cursor alone.

Changing nothing is not an edit and keeps redo: typing or pasting a selection's own text over it, overtyping a character with itself, swapping equal characters, moving a line past an equal one, replacing a text with itself, sorting lines already in order, trimming lines already clean, commenting blank lines alone, and deleting where there is nothing to delete. The cursor still lands where the key would have left it.

Saving and Save As keep both stacks, as does the changed-on-disk warning and the save that overwrites it. Unsaved follows the text: undoing back to the saved text is clean, so opening another file asks nothing, and redoing away from it asks again. A new file undone to empty is clean the same way. Opening a file, by path or from the recent list, clears both stacks; undo cannot reach the previous file. A failed open keeps them. Each window has its own stacks, even on the same file.

Prompt text is not document text. Editing a find, replace, go-to, open or Save As prompt, or moving in the recent list, adds no step and clears no redo. Ctrl+Z and Ctrl+Y in the modal open, Save As and recent prompts do nothing to the document. In a find or go-to prompt they end the prompt first and then undo or redo the last document edit, as any other key ends those prompts and then does what it always does.

A workspace snapshot keeps the newest 100 undo steps and 100 redo steps per window, with at most 65,536 characters of removed plus added text across both, and each step's cursor and selection. Older undo steps go first when the text cap is exceeded, then older redo steps. Older snapshots without history start with empty stacks, and a step from before the cursor was kept undoes to the end of the text it puts back, with no selection. A restored step that does not match the buffer clears both stacks, keeps the text, and says `nothing to undo` or `nothing to redo`.

Added Nov 20 2026. The model tests pass; the GUI was not walked through.

## Opening by path

Ctrl+O asks `open: path_` on the title line, in the Editor and the IDE. It starts empty. An absolute path starts at `/`; a relative one starts in the edited file's folder, or `/home` when the buffer has no filename. `.` and `..`, repeated slashes and backslashes follow `std/paths`. Spaces are part of the path; do not add quotes. A final slash on a file is refused as `not a folder: path`.

Backspace edits the end, Ctrl+Backspace removes a word, Ctrl+U clears, and Ctrl+V pastes the clipboard's first line. Return on an empty prompt waits. A long path keeps its end in view. Other Editor and IDE shortcuts wait until the prompt closes. A click leaves the buffer and cursor alone.

Return opens an existing file. A missing path says `no such file: path`; a directory says `path is a folder`. The prompt stays open to correct it. Neither failure changes the buffer, filename, cursor, selection, undo or redo. Esc cancels and restores the previous status too, keeping the selection.

Text different from the last read or save is unsaved, including an undo after saving. In a new buffer with no saved file, any nonempty text is unsaved. Opening then says `unsaved: return again`. Press Return again on the unchanged path to discard those edits and open. Any intervening key or click cancels that confirmation, even editing the path back to the same name. A held Return cannot confirm it. The path is checked again on confirmation; if it disappeared or became a folder, nothing is discarded. Esc keeps the edits. Reloading the current path follows the same rule.

A successful open uses the same buffer load as a new Editor opened from Files: the cursor starts at the end, selection, undo, redo and search highlights clear, and Ctrl+S uses the new filename and disk baseline. Undo cannot reach the previous file. The file chosen in Files for the next window stays as it was. The IDE also clears the previous run's output and diagnostics. While a run waits for input, Ctrl+O waits like the other Editor keys; stop the run with Esc first. An open prompt and its confirmation are not restored from a workspace snapshot. The last text found is, and so is whether its matches were still highlighted, and whether case counts. F3 works after a restart. A text longer than 4,096 characters is left out of the snapshot. A find or a replace that was still being typed is not kept.

Added Nov 11 2026. The model tests cover this behavior; the GUI was not walked through.

## Recent documents

Ctrl+Shift+O (Cmd+Shift+O on macOS) replaces the text with a short list of recently opened files, most recent first, at most eight. The Editor and the IDE share the one list. A document is noted when it is opened in the Editor or the IDE, opened in Files or with the Terminal's `open`, or saved under a new name with F12. Opening it again moves it to the front; it is never listed twice. A folder, a `.paint` picture opened for Paint, a file made in Files, and a file saved with Ctrl+S that was never opened are not noted. Renaming or moving a file, or its folder, in Files or the Terminal takes its entry with it.

The marked row starts on the newest document that is not already in this window, so Return goes back to the file before this one. Up and Down move it and go round at the ends; Home, End, Page Up and Page Down move further, and the wheel moves it a row a notch. Return, or a click on a row, opens that document in this window with the same load as a typed path. The list is modal, as the Ctrl+O prompt is: typing and other shortcuts wait, Esc or Ctrl+Shift+O again closes it and restores the status, and the buffer, cursor and selection are untouched while it is open. With no documents yet, the list says `(no recent documents)` and Return does nothing.

Unsaved text uses the same confirmation as Ctrl+O: the first Return or click says `unsaved: return again`, and a second Return, or a second click on the same row, discards the edits and opens. A held Return and the second press of a double-click do not confirm. Moving the marked row, any other key, or a click elsewhere disarms the confirmation, and Esc keeps the edits. A document that was deleted, or replaced by a folder, is refused with the same status a typed path gives and dropped from the list; unsaved text is kept, because the target is checked before the confirmation.

The list is kept in the workspace snapshot, so it survives a restart, with or without an Editor window open. It is written when the snapshot is: on quit, after a pause in input, and with the other snapshot events. A snapshot from before the list seeds it from the Editor and IDE windows it restores. A path the store cannot hold, such as one past 240 characters or with a newline in a name, still opens; it is just not noted. See [Workspace recovery](../workspace-recovery.md).

## Saving and other apps

Ctrl+S writes the whole buffer to the file. If the save fails, the status says why and the buffer stays as it was, so you can try again.

The Terminal, Files and the IDE can change the same file while the Editor has it open. The Editor remembers the file as it last read or saved it. If the file on disk is different when you press Ctrl+S, it writes nothing and shows `changed on disk: ctrl+s again`. A second Ctrl+S right after overwrites; any other key, or a click or a drag, in between cancels that. A file removed meanwhile is simply written again.

F12 saves the buffer as another file. Type an absolute VFS path or a path relative to the current file's folder, or to `/home` when the buffer has no filename. Left, Right, Home and End move in the path, Delete and Backspace edit, Ctrl+Backspace removes a word, Ctrl+U clears, and Ctrl+V pastes the clipboard's first line. Return saves and Esc cancels. A folder or missing parent leaves the prompt open so you can correct the path.

If the destination already exists, the title asks for a second Return. A held Return, an intervening key or click, or a change to the destination's contents requires a new confirmation. The current file can be saved in one step when its contents still match the last read or save. After Save As, Ctrl+S uses the new path, and the buffer keeps its cursor, selection, undo and redo. With a workspace open, the new path and file are committed together.

## Long text

Only the lines that fit the window are built each frame, so a file of thousands of lines, or a single line of 200,000 characters, stays quick. Numbering the lines does not split the whole file each frame either: where the lines start is kept for the text it was built from and rebuilt when the text changes. A line wider than the columns left of the gutter is cut at its edge; the line with the cursor scrolls sideways to keep the cursor in view, and the gutter does not scroll with it. The cursor is drawn as `_`.

## In the code

`editor` in `shell/wm.relic`, `_editor_*`. The IDE reuses all of it. Every document edit goes through `_editor_change`, the line keys and the IDE comment toggle included, so each is one undo step with the cursor and selection before and after it; `_editor_key` seals the step with where the key left them. Tests: the `shell_editor_*` goldens, including the `shell_editor_recent_*` and `shell_editor_line_numbers*` ones, `shell_small_apps`, `shell_big_file` and `shell_last_lines*` (see [the test list](../TESTING.md)).

The clipboard is the desktop's own, one for all its windows, not the system's: what the Editor or the IDE copies, Notes, the Terminal and an IDE run waiting for input can paste (its first line). With a workspace open it is saved with the window snapshot and comes back after a restart, up to 65,536 characters (see [Workspace recovery](../workspace-recovery.md)).
