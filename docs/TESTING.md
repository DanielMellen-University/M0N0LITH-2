# Tests

Every test is a Relic program in `tests/` that drives `shell/wm.relic` with fake clicks, keys and graphics events and prints what happened. None of them needs SDL.

## Running them

After building Relic (see [Building](BUILDING.md)):

```
cmake -S . -B build
ctest --test-dir build -C Release --output-on-failure
```

One test: `ctest --test-dir build -C Release -R golden_shell_ide`. Or run it straight from the `tests` folder, which is where the runner starts it: `cd tests && ../relic/build/relic shell_ide.relic`.

## How they are checked

CMake finds every `tests/*.relic` and adds it as `golden_<name>`. `tools/run_golden.cmake` runs it from `tests/`, and it passes when it exits with 0 and its standard output matches `<name>.out` exactly (Windows line endings are ignored). A test with no `.out` file must print nothing. One more test, `check_shell`, runs `relic check` on `wm.relic`, `workspace.relic`, `desktop.relic` and `ide_diag.relic`, which catches syntax errors and undefined names in the drawing code no test runs. That is 1,013 tests in all (1,010 golden programs, `check_shell`,
`workspace_restart` and `workspace_kill`), and CI runs them on Linux,
macOS and Windows. The 50 `shell_workspace_*` golden programs, `workspace_restart`, and `workspace_kill` cover the store. `workspace_restart` runs four relic processes against one directory. `workspace_kill` kills a process after it has written a partial and before it publishes.

None of them opens the SDL window. A passing run does not prove what the desktop draws. The Linux GUI pass, and what it did not try, is in the [roadmap](ROADMAP.md#accepted-nov-7-2026).

`shell_fuzz`, `shell_apps_fuzz` and `shell_events_fuzz` use fixed seeds, so their output is the same on every run. `shell_fuzz` checks the window model's invariants after every random step on two desktop sizes; `shell_apps_fuzz` sends random commands from two Terminals while Files and the Editor work on the same filesystem.

## Adding or changing one

Write `tests/shell_<topic>.relic`, run it, read its output, and save that as `tests/shell_<topic>.out` once it is right. To change an expected output on purpose, do the same and read the diff before committing. Add it to the list below.

## The list

### Windows and the Start menu

| Test | What it covers |
|---|---|
| `shell_wm` | drives wm.relic with fake clicks and keys; output must match shell_wm.out |
| `shell_lifecycle` | window ids, focus and tab order through lifecycle changes |
| `shell_minimize` | minimize and restore from the taskbar and the _ box |
| `shell_window_snap` | a title drag let go on the left or right edge snaps to that half, on the top edge maximizes (and the ^ box puts back the place before the drag); dragging away gives back the size; right to left directly; outside the desktop, on the taskbar, short of the edge and a click only do not snap; a resized snapped window keeps its size; a maximized snapped window goes back to its half |
| `shell_maximize` | the ^ box maximizes to the desktop above the taskbar and puts the window back; maximize and unmaximize called twice; a maximized window minimized and restored; a place fitted to a smaller desktop; the title leaving room for three boxes |
| `shell_maximize_drag` | a double-click on the title maximizes and puts back; a maximized window's title and corner do not drag it; a double-click in the text stays the app's; maximizing ends a drag that was going |
| `shell_maximize_keys` | F11 maximizes and puts back the window with focus and no app sees it; nothing with no window; a minimized window is skipped |
| `shell_close_focus` | closing a focused window gives focus to the next window down, closing another leaves focus alone, closing the last leaves none |
| `shell_start_menu` | the Start button opens and closes the menu; Up, Down and Return on the open menu |
| `shell_start_search` | typing in the open Start menu filters the apps by name, case-insensitive; Up, Down and Return move through the matches only; Backspace edits the query, Escape clears it first and then closes the menu, a click launches the matched app, reopening starts the search empty, and with no match the keys do nothing and the menu stays open |
| `shell_menu_all_rows` | every Start menu row launches its app, in the documented order, with the first row marked on each open |
| `shell_menu_focus` | keyboard focus while the Start menu or the +N list is open |
| `shell_menu_edges` | Start menu row and taskbar hit boundaries |
| `shell_drag_resize` | dragging and resizing keep windows reachable |
| `shell_resize_offset` | resizing follows the point grabbed in the handle |
| `shell_resize_handle` | presses just left of or above the resize handle go to the app, presses on its corners start a resize that keeps the top-left corner |
| `shell_launch_small` | cascaded windows fit a small desktop |
| `shell_launch_sizes` | each of the eight apps opens at its documented size on a desktop big enough to fit it |
| `shell_cascade_gaps` | a new window does not open on top of another after closes |
| `shell_missed_release` | a lost mouse-up does not leave a drag running |
| `shell_outside_click` | presses outside the desktop do not hit its controls |
| `shell_title` | window titles fit beside the title bar buttons |
| `shell_escape` | Escape closes the Start menu or +N list before it quits, and gives up a find, a line number or a name once |

### Taskbar

| Test | What it covers |
|---|---|
| `shell_many_windows` | windows cascade and wrap, taskbar tabs shrink to fit |
| `shell_taskbar_overflow` | the +N button and hidden-windows list at 14 to 300 windows |
| `shell_taskbar_narrow` | taskbar tabs and the +N button on narrow desktops and with many windows |
| `shell_overflow_edges` | overflow threshold and list row boundaries |
| `shell_overflow_lifecycle` | focus and stacking as windows change with the list open |
| `shell_taskbar_focus_swap` | the focused hidden window takes the last shown tab, and picking the displaced window from the list gives it a button again |
| `shell_overflow_close_fit` | closing windows with the list open keeps it open while they overflow, and removes the +N button and the list once they all fit |
| `shell_overflow_short` | the hidden-windows list on a short desktop: fewer rows per column, a new column to the left, picking a second-column row |
| `shell_overflow_all_minimized` | overflow tabs and restore when no window is focused |
| `shell_overflow_limit` | the last visible row and the 200-row list limit |
| `shell_overflow_titles` | empty, long and non-ASCII window names in overflow |
| `shell_overflow_speed` | the hidden-windows list stays quick at 300 windows |
| `shell_overflow_keys` | Up, Down and Return with the +N list open move the marked row and restore it, going round at the ends; a click still picks its own row and marks it, and opening the list again starts at the first row |

### Input events

| Test | What it covers |
|---|---|
| `shell_input` | graphics events turned into keys and clicks (ctrl+s, text, the mouse) |
| `shell_event_keys` | named keys, modifiers and ignored events |
| `shell_altgr` | AltGr (Ctrl+Alt) typing is text, not Ctrl+S |
| `shell_cmd_keys` | Cmd with a letter acts like Ctrl (Cmd+S, Cmd+Z, Cmd+A on macOS) |
| `shell_ctrl_shift_n` | Ctrl+Shift+N and Cmd+Shift+N come as `ctrl+shift+n`, and Ctrl+N alone stays `ctrl+n` |
| `shell_held_keys` | repeated key_down events from held keys, and key_up |
| `shell_window_cycle` | Ctrl+Tab brings the lowest visible window to the front and goes round, skips minimized ones, does nothing with no windows, and no app sees the key; Ctrl+Shift+Tab going the other way and undoing a Ctrl+Tab; Ctrl+W closing the window with focus and leaving a minimized one; Ctrl+M minimizing it; Ctrl+1 to Ctrl+9 picking a window by its taskbar place |
| `shell_window_digits` | Ctrl+9 picks by launch order after stacking changes and restores a minimized ninth window; Ctrl+0 changes nothing |
| `shell_mouse_buttons` | left and right mouse buttons during a drag |
| `shell_ctrl_shift_z` | Ctrl+Shift+Z and Cmd+Shift+Z come as ctrl+shift+z and redo in the Editor, the IDE and Paint as Ctrl+Y does; in Notes it is still Ctrl+Z |
| `shell_ctrl_shift_letters` | Ctrl+Shift+C, Ctrl+Shift+S and Ctrl+Shift+T reach the apps as those keys, including with Cmd+Shift on macOS |

### Drawing and clipping

| Test | What it covers |
|---|---|
| `shell_clip` | text cut to the window, Files scrolling to the selection |
| `shell_render_modes` | clipping and row selection for plain and tail apps |

### Clicker and Notes

| Test | What it covers |
|---|---|
| `shell_small_apps` | Editor, Notes and Clicker |
| `shell_clicker_edges` | rapid input and Clicker state after reopening; Return counts, Backspace and `-` take one off down to 0, Ctrl+C copies the number; Delete setting the count back to 0; + and = adding one |
| `shell_app_focus` | Notes and Clicker state across focus and window controls |
| `shell_notes_resize` | Notes text clipping and edits across resizes |
| `shell_notes_cursor` | Notes: Left, Right, Home, End and word jumps move the cursor, Delete, typing, Backspace, Ctrl+Backspace, Ctrl+Delete, Ctrl+K and Ctrl+U at it, and Ctrl+Z bringing back the whole line; a long line keeps the cursor in view |
| `shell_notes_input_edges` | single-line input and reopening Notes; Ctrl+Z bringing a cleared line back, or taking a paste back, one step |
| `shell_notes_two_windows` | Notes: two windows keep their own lines; typing in one leaves the other alone |
| `shell_notes_empty_clipboard` | Notes: Ctrl+X or Ctrl+C on an empty line leaves the clipboard as it was |
| `shell_notes_paste_empty_undo` | Notes: pasting an empty clipboard at the start, middle or end keeps the cursor and one-step undo |
| `shell_notes_noop_delete_undo` | Notes: Ctrl+U, Ctrl+Backspace, Ctrl+Delete, Ctrl+K and Ctrl+X removing nothing preserve the one-step undo |
| `shell_clicker_two_windows` | Clicker: two windows count on their own, and undoing one leaves the other alone |
| `shell_clicker_title_click` | Clicker: a click on its title bar or on the empty desktop counts nothing; only a click inside the window does |
| `shell_notes_ctrl_a_e` | Notes: Ctrl+A and Ctrl+E go to the start and the end of the line as Home and End do, on an empty line and pressed twice, and typing goes in there |
| `shell_notes_ctrl_b_f` | Notes: Ctrl+B and Ctrl+F move the cursor a character as Left and Right do, stop at the start and the end, and typing goes in at the cursor |
| `shell_notes_ctrl_d` | Notes: Ctrl+D removes the character after the cursor as Delete does; nothing on an empty line or at the end |
| `shell_notes_ctrl_h` | Notes: Ctrl+H removes the character before the cursor as Backspace does, at the end and in the middle; nothing at the start or on an empty line |
| `shell_notes_ctrl_t` | Notes: Ctrl+T swaps the characters around the cursor, the last two at the end; nothing on an empty line, with one character or at the start |
| `shell_clicker_arrows` | Clicker: Up adds one and Down takes one off, stopping at 0 |
| `shell_clicker_page` | Clicker: Page Up adds ten and Page Down takes ten off, stopping at 0 from a count under ten |
| `shell_clicker_paste` | Clicker: Ctrl+V sets the count to a whole number on the clipboard, spaces around it allowed, and Ctrl+Z right after brings the old count back once; a word, a minus, a fraction, ten digits and two numbers leave it alone |
| `shell_notes_ctrl_y` | Notes: Ctrl+Y puts back what Ctrl+K or Ctrl+U last removed, at the cursor, and Ctrl+Z takes it out; with nothing removed yet it does nothing |
| `shell_clicker_ctrl_x` | Clicker: Ctrl+X copies the count and starts it again from 0, and Ctrl+Z next brings it back; the copy pastes back with Ctrl+V; Ctrl+X at 0 copies 0 and leaves nothing to undo |

| `shell_clicker_digits` | Clicker digit keys type the count, up to 9 digits, and Ctrl+Z right after brings the old count back |

| `shell_clicker_digit_backspace` | Clicker Backspace while typing a number drops the last digit; after another key it still takes one off the count |

| `shell_notes_overtype` | Notes Insert types over the character after the cursor; the heading shows OVR |

| `shell_notes_quotes` | Notes Ctrl+Shift+Q wraps the line in quotes, or takes a matching pair off |
| `shell_notes_save` | Notes: Ctrl+S writes the line to `/home/notes.txt` and the heading says it was saved until the next edit; saving again overwrites it, an empty line still creates the file, and the file reads back from the Terminal |

| `shell_clicker_digits_copy` | Clicker Ctrl+C copies the count typed with the digit keys, and Ctrl+V can set it back after a Delete |
| `shell_clicker_stats` | Clicker: s swaps the second line to the total clicks and peak count, and again back; digit typing and Ctrl+V raise the peak without adding to the total; Delete and Ctrl+X reset the count but keep the total and peak; two windows keep their own stats; the total and peak survive a workspace restart, and a snapshot without them restores both as 0 |

### Terminal

| Test | What it covers |
|---|---|
| `shell_terminal` | Terminal commands: extra spaces, folders, redirects, errors, `wc`, `cp` (a file or a folder, to a name or into a folder, not over a name that is there) and `head`; `cat` with several files; `tail` and `grep`; `find` |
| `shell_terminal_history` | the Terminal keeps its last 200 lines; `!N` runs command N of history again, and says when there is none |
| `shell_terminal_recall` | Up and Down through earlier commands, the line being typed kept, blanks and repeats not kept, editing a recalled line, the last 50, and `history` listing them numbered |
| `shell_terminal_keys` | Ctrl+C gives up the line (shown with ^C, not run or kept, ends a recall), Ctrl+L empties the output and keeps the line, Ctrl+Backspace takes off the last word there and in Notes, Ctrl+U empties the line, `!!` runs the command before (or says there is none) |
| `shell_terminal_complete` | Tab: command names, names in the current folder and in a typed one (absolute, `..`, `.`), a folder gets `/`, several go as far as they agree or are listed, nothing for no match or a missing folder; every command `help` lists completes to itself, or is listed with the longer command it starts (`rm` and `rmdir`); a name with a space goes in quotes, and a word begun with a quote completes from inside it |
| `shell_terminal_errors` | Terminal error messages (mv, mkdir, cat, paths through a file), and mv taking the Terminal along with the folder it is in; rm, mkdir, touch and ls with several paths; mv with several paths and no folder last |
| `shell_terminal_touch` | touch preserves existing entries and creates empty files |
| `shell_terminal_write` | write replaces content and handles empty text |
| `shell_terminal_cat_blank` | cat preserves blank lines in files |
| `shell_terminal_cat_big` | cat of a 100,000-line file stays quick |
| `shell_terminal_extra_words` | clear, apps, date and pwd reject extra words |
| `shell_cmd_workspace` | `workspace` says persistence is off without a store, and arguments or options print usage |
| `shell_workspace_command` | workspace status before the first commit, after two saves with its backup, a held store and its reason, notices, and no extra generation beyond the ordinary Terminal snapshot |
| `shell_terminal_dash_paths` | write and echo > refuse paths starting with - |
| `shell_terminal_why` | errors name the missing folder or the part that is a file |
| `shell_terminal_slash` | a path ending in / must be a folder |
| `shell_terminal_redirect` | echo redirects and missing destinations |
| `shell_terminal_selection` | prompt selection by character, word and line, shared clipboard, replacement, cancellation and wrapping |
| `shell_terminal_cursor` | Left, Right, Home and End move the cursor in the line, stopping at its ends; typing, Backspace, Tab and Ctrl+V at it; Return runs the whole line; Up and Ctrl+C put it back at the end; Ctrl+Left and Ctrl+Right by words, Delete and Ctrl+Delete, Ctrl+A, Ctrl+E and Ctrl+K; a click on the line, wrapped too, puts the cursor there and one on the output does nothing; Ctrl+U taking what is before the cursor |
| `shell_terminal_quotes` | quoted words keep their spaces for touch, cat, wc, mkdir, mv, cd, cp, rm and echo >; the other quote inside, a quote inside a word as a letter, an empty quoted word, a quote left open, and a quoted > that is not a redirect; ls, find and wc quoting a name with a space; grep and find with a quoted phrase; Ctrl+V putting a path with a space in quotes |
| `shell_terminal_redirect_errors` | failed redirects and output after clear |
| `shell_terminal_edges` | Terminal path and input boundaries; `sort`, `uniq` and `nl` (an empty file, a last line with no newline), and the line count of `head` and `tail` |
| `shell_terminal_root` | root and normalized path operations |
| `shell_terminal_stale` | Terminal recovers when its current folder is removed |
| `shell_terminal_ls` | Terminal packs directory listings to the window width |
| `shell_terminal_wrap` | Terminal wraps long lines to the window width |
| `shell_terminal_frame` | Terminal builds only the rows that fit, matching a full wrap |
| `shell_terminal_scrollback` | Page Up and Page Down (and with Shift) scroll the output a page at a time with a rows-below note, stop at the oldest row and at the prompt; typing goes back to the prompt; a click while scrolled does nothing; wrapped rows scroll one at a time; nothing scrolls when all fits |
| `shell_terminal_scroll_ends` | Ctrl+Home goes to the oldest kept line and Ctrl+End back to the prompt, leaving the typed line and its cursor; the top after more than 200 lines is the oldest still kept |
| `shell_terminal_wheel` | the wheel scrolls the Terminal under the pointer three rows a notch, or the focused one before a pointer is seen; focus does not move; Notes, the desktop, the taskbar and a minimized Terminal take nothing |
| `shell_terminal_ctrl_backspace_midline` | Ctrl+Backspace in the middle of the line takes off the word before the cursor and keeps the rest; trailing spaces and punctuation after a word go with it |
| `shell_terminal_ctrl_l_cursor` | Ctrl+L in the middle of the line empties the output and keeps the line and the cursor where they were |
| `shell_terminal_recall_edit_down` | editing a recalled line and pressing Down gives back the line being typed, not the edit; Up again gives the newest command |
| `shell_terminal_bang_spaces` | `!!` and `!N` with spaces around them still run, shown as the command resolved; a number out of history is not kept, a longer one is not a bang number and runs as an unknown command |
| `shell_terminal_unknown_kept` | a command that fails is still kept, so `!!` runs it again and it fails again, kept once |
| `shell_terminal_recall_spacing` | the repeat check is on the exact line, so a command with an extra space is kept as a different line |
| `shell_terminal_tab_empty` | Tab on an empty or whitespace-only line changes nothing and lists nothing |
| `shell_terminal_ignored_keys` | Escape, Shift+arrows, Ctrl+W, Alt+Backspace and F1 do nothing in the Terminal, at the end or in the middle of the line |
| `shell_terminal_paste_empty` | Ctrl+V with an empty clipboard pastes nothing and leaves the cursor where it was |
| `shell_help` | Terminal help and app names match the available commands and apps; every command line of help is checked, not only the first three |
| `shell_date` | the date command and its UTC format |
| `shell_terminal_history_words` | history rejects a word that is not a count and a second word, while history itself still lists every kept command numbered |
| `shell_terminal_help_words` | help with words gives each one's usage line or says it is not a command, and help alone prints the full help |
| `shell_terminal_echo_bare` | echo with no text, or an empty quoted word, prints an empty line |
| `shell_terminal_echo_escapes` | echo -e turns backslash codes such as \n and \t into a newline or a tab, as Unix echo -e |
| `shell_terminal_cp_folder_collision` | cp into a folder that already holds the name refuses and leaves it untouched |
| `shell_terminal_mv_folder_into` | mv moves a folder inside a folder, and refuses when the folder already holds that name |
| `shell_terminal_mv_many` | mv of several files, a quoted name and a folder into the folder named last; errors for a missing path, a name already there and a folder into itself do not stop the rest; a last word that is missing or a file moves nothing; usage and an option; a Terminal in a folder moved goes with it |
| `shell_terminal_multipath_errors` | rm, mkdir and touch with several paths keep going after an error for one |
| `shell_terminal_sort_uniq_nl_errors` | sort, uniq and nl on a path ending in /, and nl on a missing file |
| `shell_terminal_head_tail_counts` | head and tail counts: tail 0, leading zeros, over six digits, a word with a letter read as a second file, a dash word refused as an unknown option, and two missing files |
| `shell_terminal_head_tail_n` | head and tail -n set the count of lines, and a trailing number is still a count when -n is left out |
| `shell_terminal_head_tail_chars` | head and tail -c keep that many characters from the start or the end, as Unix head -c and tail -c |
| `shell_terminal_head_tail_zero_paths` | head and tail with count 0 report missing files, paths through files, trailing slashes on files and folders, and print nothing from an existing file |
| `shell_terminal_head_end` | head of a short file prints the same lines as cat and tail, including a blank line in the file and a file that is only a newline, and no blank line after a final newline |
| `shell_terminal_head_verbose` | head -v and tail -v always print the path header, even for one file |
| `shell_terminal_head_quiet` | head -q and tail -q never print the path header, as Unix head -q and tail -q |
| `shell_terminal_tail_from` | tail -n +N starts at line N, as Unix tail -n +N |
| `shell_terminal_head_drop` | head -n -N drops the last N lines, as Unix head -n -N |
| `shell_terminal_test_file` | test -e, -f and -d print 1 or 0 for a path that is there, a file, or a folder, and [ does the same |
| `shell_terminal_test_string` | test = and != compare two words, as Unix test |
| `shell_terminal_test_empty` | test -z and -n print 1 or 0 for an empty word or a word with text, as Unix test |
| `shell_terminal_complete_list` | when Tab cannot add more, the list marks a folder with / and quotes a name that has a space |
| `shell_terminal_wc_counts` | wc counts newlines, space-separated words and characters, including a last line with no newline |
| `shell_terminal_cd_home` | cd with no path returns to /home, cd . stays, and cd .. from / stays at / |
| `shell_terminal_ls_file` | ls of a file prints its base name, a quoted path keeps a space in the name, an unquoted space makes two paths that are each looked for, and a missing path is named |
| `shell_terminal_echo_words` | a > that is not the redirect is text, and echo refuses to write into a folder |
| `shell_terminal_append_new` | echo >> creates a missing file and then appends another line |
| `shell_terminal_mv_keep` | mv refuses to replace a file that is already there and leaves both unchanged |
| `shell_terminal_mv_force` | mv -f replaces a file that is already there, and still refuses a folder |
| `shell_terminal_mv_verbose` | mv -v names each move, as Unix mv -v |
| `shell_terminal_mv_noclobber` | mv -n leaves a name that is already there, as Unix mv -n, and still wins if -f is also there |
| `shell_terminal_cp_bytes` | cp copies the exact bytes, adds no newline, and will not write over that copy |
| `shell_terminal_cp_force` | cp -f replaces a file that is already there, and still refuses a folder |
| `shell_terminal_cp_dir` | cp copies a folder and what is in it, including into another folder and an empty folder; it refuses a name that is already there, a copy into itself, a missing source and a missing parent |
| `shell_terminal_cp_root` | cp of `/`, or of `..` from a folder under it, is a folder into itself: refused at once, and nothing is made |
| `shell_terminal_cp_many` | cp of several files, a quoted name and a folder into the folder named last; errors for a missing path, a name already there and a folder into itself do not stop the rest; a last word that is missing, a file or a path through a file copies nothing; usage and an option |
| `shell_terminal_cp_verbose` | cp -v names each copy, as Unix cp -v |
| `shell_terminal_rm_full` | rm refuses a folder that is not empty, then removes it once it is empty |
| `shell_terminal_rmdir` | rmdir removes empty folders, several in turn and a quoted name; a file, a folder with something in it, a missing path and a path through a file are errors that do not stop the rest; usage, an unknown option, `.` moving the Terminal up, and `/` and `..` refused as not empty |
| `shell_terminal_rmdir_parents` | rmdir -p also removes each empty folder above the path, and stops at the first that is not empty |
| `shell_terminal_rmdir_verbose` | rmdir -v names each folder removed, as Unix rmdir -v |
| `shell_terminal_mkdir_deep` | mkdir creates missing parent folders, and a second time says the folder is already there |
| `shell_terminal_mkdir_verbose` | mkdir -v names each folder that was made |
| `shell_terminal_mkdir_parents` | mkdir -p is silent when a folder is already there, and still refuses a file |
| `shell_terminal_grep_dir` | grep of a folder, and grep with no path, searches the files under it and names each file; a file is still just its lines, and named when a second path follows; a missing path, a file with / and an unknown option are errors |
| `shell_terminal_grep_dot` | grep matches characters as written: a dot is not a pattern, and case counts |
| `shell_terminal_tree` | tree of the current folder, a path, an empty folder, `..`, and a file; quoted names; two missing paths are two errors; a missing path, a file with `/` and an option are errors |
| `shell_terminal_manifest` | manifest writes the files under a folder, one relative path a line, sorted, nested folders included, and the file itself when it was already there; a missing folder, a file for a folder, a folder or a missing parent for the file, and an empty folder are covered |
| `shell_terminal_du` | du of the current folder, a path, a file and an empty folder, sizes lined up and quoted names; two missing paths are two errors; a missing path, a file with `/` and an unknown option are errors |
| `shell_terminal_du_summary` | du -s prints only the total for each path, not a line for each name in a folder |
| `shell_terminal_du_all` | du -a also lists the names under each folder, as Unix du -a |
| `shell_terminal_du_human` | du -h prints sizes in K, M and G, as Unix du -h |
| `shell_terminal_du_total` | du -c prints a grand total after the paths, as Unix du -c |
| `shell_terminal_du_depth` | du -d lists names only to that depth, as Unix du -d |
| `shell_terminal_diff` | diff of a changed, added and removed line both ways, the same file, an empty file, a quoted name and a moved line; usage, missing, folder and unknown option errors; two long files that differ all through give the first difference, one change in a long file is still found |
| `shell_terminal_diff_quiet` | diff -q says only whether two files or folders differ, not the lines |
| `shell_terminal_diff_ignore` | diff -i ignores letter case when comparing lines, as Unix diff -i |
| `shell_terminal_diff_space` | diff -w ignores whitespace when comparing lines, as Unix diff -w |
| `shell_terminal_diff_unified` | diff -u prints a unified diff with 3 lines of context, as Unix diff -u |
| `shell_terminal_diff_blank` | diff -B ignores blank lines when comparing, as Unix diff -B |
| `shell_terminal_diff_dir` | diff of two folders names a file only in one and a file whose bytes differ, and says the lines are the same when every file matches; one folder and one file is still an error |
| `shell_terminal_wc_dir` | wc of a folder counts every file under it and prints a total, including an empty folder and a folder named with /; one file has no total; a missing path does not stop the rest |
| `shell_terminal_wc_many` | wc of several files with a total, a quoted name, a folder among the paths, errors that do not stop the rest, no total when nothing was counted, and the usage |
| `shell_terminal_find_own` | find matches an entry's own name, shows a folder with a slash, and does not match text only in a parent path |
| `shell_terminal_find_ignore` | find -i ignores letter case in the name |
| `shell_terminal_find_type` | find -type f keeps only files and -type d only folders |
| `shell_terminal_find_maxdepth` | find -maxdepth N only looks N levels under the start folder |
| `shell_terminal_find_mindepth` | find -mindepth N skips names shallower than N |
| `shell_terminal_find_empty` | find -empty keeps only empty files and folders, as Unix find -empty |
| `shell_terminal_find_path` | find -path matches the text against the path, not only the name, as Unix find -path |
| `shell_terminal_find_size` | find -size keeps files of that many characters, +N larger and -N smaller, as Unix find -size |
| `shell_terminal_history_keep` | history keeps the last 50 commands, the oldest falls off, and !1 runs whatever is now first |
| `shell_terminal_bang_prefix` | !text runs the newest command that starts with that text; a miss is not kept; !! and !N are unchanged; a bare ! is an unknown command and is kept |
| `shell_terminal_bang_zero` | !0 is not in history, and !001 runs command 1 |
| `shell_terminal_case_kept` | Echo is unknown, it is kept, and !! runs that same failure again without keeping it twice |
| `shell_terminal_two` | two Terminals share the files and each keeps its own folder |
| `shell_terminal_clear_past` | clear empties the screen and leaves the remembered commands, including clear itself |
| `shell_terminal_cat_mix` | cat reports a folder and still prints a file named after it |
| `shell_terminal_wc_tab` | wc treats a tab as a break between words |
| `shell_terminal_sort_file` | sort orders by character, digits before letters, and does not change the file |
| `shell_terminal_uniq_case` | uniq drops only a line equal to the one just before it, so A and a both stay |
| `shell_terminal_nl_blank` | nl numbers a blank line |
| `shell_terminal_basename` | basename and dirname read the path as written, including `/`, a relative name, a quoted space and a missing file; an option is refused |
| `shell_terminal_basename_all` | basename -a prints the name of each path, and a suffix still applies when -a is left out |
| `shell_terminal_basename_suffix_flag` | basename -s takes that suffix off each path, as Unix basename -s |
| `shell_terminal_basename_rel` | basename and dirname of a relative path, `..`, a repeated slash and a trailing slash |
| `shell_terminal_tac` | tac prints lines last to first, including a blank line in the file, a final newline that is not an extra line, an empty file and a file that is only a newline; a folder, a missing file and an option are errors |
| `shell_terminal_tac_sep` | tac -s splits on that separator instead of a newline, as GNU tac -s |
| `shell_terminal_rev` | rev reverses each line, keeping the lines in order: a blank line, a final newline, a last line with no newline, characters past ASCII, an empty file, a file that is only a newline and a quoted name; the file is unchanged; two paths print both; a folder, a missing file, a trailing slash, no path and an option are errors |
| `shell_terminal_cd_stay` | cd of a file says it is not a folder and stays put |
| `shell_terminal_cmp` | cmp says the lines are the same or names the first line that differs, including a file that ends first; a folder, a missing file, a trailing slash and an option are errors, and the files stay as they were |
| `shell_terminal_cmp_bytes` | cmp -l lists each differing byte, its place from 1 and both values in octal, and names the shorter file when one ends first |
| `shell_terminal_cmp_silent` | cmp -s prints nothing when the files are the same, and only that they differ when they are not |
| `shell_terminal_cmp_limit` | cmp -n compares at most that many characters, as Unix cmp -n |
| `shell_terminal_cmp_skip` | cmp -i skips that many characters of each file first, as Unix cmp -i |
| `shell_terminal_stat` | stat says a file's length and how many names a folder holds, including an empty folder and `/`; a missing path, a trailing slash and an option are errors |
| `shell_terminal_stat_terse` | stat -t is a short line, as Unix stat -t |
| `shell_terminal_stat_format` | stat -c prints a format line, as GNU stat -c |
| `shell_terminal_recall_dups` | a command repeated immediately is kept once, and the same command later is kept again |
| `shell_terminal_up_none` | Up and Down with an empty history leave the line being typed |
| `shell_terminal_delete_end` | Delete at the end of the Terminal line changes nothing, and in the middle removes the next character |
| `shell_terminal_word_ends` | Ctrl+Right at the end of the line and Ctrl+Left at the start leave the cursor there |
| `shell_terminal_quote_open` | a quote left open runs nothing and names the missing quote |
| `shell_terminal_write_join` | write joins the words after the path, needs a path, and a path with no words writes a blank line |
| `shell_terminal_paste_line` | Ctrl+V in the Terminal pastes only the first line of the clipboard |
| `shell_terminal_ls_dot` | ls . lists the current folder and ls .. lists the parent |
| `shell_terminal_root_ls` | cd / then pwd prints /, and ls shows home and tmp |
| `shell_cmd_dirname_several` | dirname with several paths prints the folder of each in turn, with `/`, a quoted path and a trailing slash; no path is a usage error |
| `shell_cmd_basename_suffix` | basename with a suffix takes it off the name's end, not when it is the whole name or not there; a quoted suffix with a space; three words is a usage error |
| `shell_cmd_stat_several` | stat with several paths puts each path, quoted when it has a space, before its line; a missing path or a file with a slash after it is an error and the rest still print; one path keeps the plain line |
| `shell_cmd_tac_several` | tac with several files reverses each one in turn, in the order given; a missing file or a folder among them is an error and the rest still print |
| `shell_cmd_rev_several` | rev with several files reverses each one's lines in turn; a missing file, a trailing slash or a folder among them is an error and the rest still print |
| `shell_cmd_sort_several` | sort with several files sorts all their lines together, capitals first; a missing file is reported before the sorted lines; the same file twice gives each line twice |
| `shell_cmd_nl_several` | nl with several files numbers on from one file to the next; a missing file or a folder among them is an error and the numbers go on after it |
| `shell_cmd_ls_several` | ls with several paths lists each folder after a line with its path and a colon, quoted when it has a space; a file is its name, an empty folder only the line, and a missing path or a file with a slash is an error that does not stop the rest |
| `shell_cmd_tree_several` | tree with several paths draws one tree after another, each with its own count; a file is its name and a missing path an error between them |
| `shell_cmd_find_folder` | find with a folder looks only under it and shows paths starting with the folder as written, `/` and a trailing slash included; a file, a missing folder and an option are errors, and three words is a usage error |
| `shell_cmd_grep_several` | grep with several paths names the file before each line found, quoted when it has a space; a file and a folder mixed; a missing path and a file with a slash are errors that do not stop the rest |
| `shell_cmd_history_count` | history with a count shows only the newest commands, keeping their numbers; 0 shows none, a count past the list shows all; a word that is not a count, an option and two words are errors |
| `shell_cmd_seq` | seq counts from 1 or from a first number up to the last, one a line; first past last prints nothing; a huge last is quick and keeps the end; words that are not digits and four numbers are errors |
| `shell_cmd_realpath` | realpath gives the path from / of a file or folder, working out `.`, `..`, a repeated slash and a quoted space, several paths one line each; a missing path, a file with a slash and an option are errors |
| `shell_terminal_realpath_missing` | realpath -m still prints a path that is not there, and -e is the default that it must be |
| `shell_terminal_realpath_quiet` | realpath -q prints nothing for a path that is wrong, as Unix realpath -q |
| `shell_cmd_type` | type says of each word whether it is a Terminal command, `type` included; `!!` and a made-up word are not; no word is a usage error |
| `shell_cmd_head_tail_several` | head and tail with several files put a `==> path <==` line before each, quoted when it has a space; the count goes for all; a missing file is an error under its line; a count over six digits is an error and a lone number is a path |
| `shell_cmd_cd_back` | cd - goes back to the folder before and prints it, and again goes forth; none before, a folder since removed, a `cd .` that changes nothing, a second word and `--` |
| `shell_cmd_help_command` | help with a command's name gives its usage line, several names one line each, a made-up name is not a command; every command help lists has a usage line |
| `shell_cmd_du_several` | du with several paths counts each in turn, a folder after a line with its name and its own total, a file as its count and name; a missing path does not stop the rest |
| `shell_terminal_ctrl_b_f` | Ctrl+B and Ctrl+F move the cursor back and forward a character as Left and Right do, stopping at the start and the end, and typing goes in where the cursor is |
| `shell_terminal_ctrl_p_n` | Ctrl+P and Ctrl+N go back and forth through earlier commands as Up and Down do, stop at the oldest, give back the line being typed, and mix with Up |
| `shell_terminal_ctrl_d` | Ctrl+D removes the character after the cursor as Delete does; nothing on an empty line or at the end of the line |
| `shell_terminal_ctrl_h` | Ctrl+H removes the character before the cursor as Backspace does: at the end, in the middle, and nothing at the start or on an empty line |
| `shell_terminal_ctrl_t` | Ctrl+T swaps the characters around the cursor and moves past them, the last two at the end of the line, a character past ASCII whole; nothing on an empty line, one character, or at the start |
| `shell_terminal_ctrl_y` | Ctrl+Y puts back what Ctrl+K or Ctrl+U last took, at the cursor and more than once; nothing before anything was taken; a Ctrl+K at the end takes nothing and keeps the last; it stays after Return |
| `shell_cmd_fold` | fold cuts each line into pieces of at most the width, 80 when left out, keeping a blank line, and several files one after another with a last number as the width; a width of 0, an option, a missing file and a folder are errors, and a missing file does not stop the rest |
| `shell_cmd_expand` | expand turns each tab into spaces up to the next 8-character stop, at the start, mid-line, right on a stop and after a character past ASCII; several files with errors between; a last number sets the stops, and 0 is an error; the file is unchanged |
| `shell_terminal_expand_tabs` | expand -t sets how far apart the tab stops are, and a trailing number still does when -t is left out |
| `shell_terminal_expand_initial` | expand -i only converts tabs before the first non-blank, as Unix expand -i |
| `shell_cmd_expr` | expr adds, takes away, multiplies, divides toward zero and gives the remainder of two whole numbers; the biggest product; division by zero, a long number, a word that is not a number, another sign and a sum not split into words are errors |
| `shell_cmd_cal` | cal shows a month with weeks from Sunday: leap Februaries in 2024 and 2000 and not in 1900, September 1752 with no gap, and this month with no words; a month or year out of range and a year alone are errors |
| `shell_terminal_cal_year` | cal -y prints all twelve months of a year, one after another |
| `shell_terminal_cal_monday` | cal -m starts each week on Monday, as Unix cal -m |
| `shell_terminal_cal_three` | cal -3 prints the previous month, this one, and the next, as Unix cal -3 |
| `shell_terminal_complete_help` | Tab after help or type completes a command name, lists the choices when several start the same, and after another command still completes a file name |
| `shell_terminal_bang_last` | a word that is only !$ becomes the last word of the command before, quoted when it has a space, and is kept that way in history; with nothing before it is an error; !$ inside a word is text |
| `shell_terminal_tilde` | a path that is ~ or starts with ~/ is from /home for cd, mkdir, touch, ls, cat and realpath; ./~ names a file called ~, and ~x is an ordinary name |
| `shell_terminal_factor` | factor prints the prime factors of each number, smallest first; 0 and 1 have none; a prime is its own; a word that is not a whole number of up to 9 digits is refused and the rest still print |
| `shell_terminal_look` | look prints the lines that start with the text, from one file or several in turn; a line with the text later on is left out; a missing file or a folder is an error and the rest still print |
| `shell_terminal_look_ignore` | look -i ignores letter case at the start of the line |
| `shell_terminal_word_counts` | the words each command takes beyond paths, as the Terminal page lists them: several names for help and type, several numbers for factor, three words for expr, a month and year for cal, paths after the text for look; a word too many for the rest (a third path for cmp) is a usage line |
| `shell_terminal_tr` | tr changes each character of the first word to the one at its place in the second, the last one when the second is shorter; the file stays as it was; several files in turn, an error for one does not stop the rest |
| `shell_terminal_bang_back` | !-N runs the command N back again, shown as it runs (!-1 is the one before); too far back, or !-0, is not in history; a long run of digits is not a history number |
| `shell_terminal_caret` | ^old^new runs the command before with the first old changed to new, shown as it runs; a closing ^ is fine and new may be empty; no command before, or old not in it, says so; ^ alone or with an empty old is an unknown command |
| `shell_terminal_file` | file says what each path is: a folder, an empty file, or text and its count of lines (a last line without a newline counts); a missing path is an error and the rest still print |
| `shell_terminal_file_brief` | file -b prints only the kind, without the path, as Unix file -b |
| `shell_terminal_file_mime` | file -i prints a MIME type, as Unix file -i |
| `shell_terminal_seq_step` | seq first step last counts from first in steps up to last, as Unix seq does; a step of 0 is an error; first past last prints nothing; a long run keeps its end, still on the steps |
| `shell_terminal_fmt` | fmt fills each paragraph with words up to the width (75 when left out), one space between words; blank lines stay between paragraphs; a long word has its own line; the file is unchanged; several files one after another with a last number as the width; a bad width, a missing file or a folder is an error, and a missing file does not stop the rest |
| `shell_terminal_fmt_width` | fmt -w sets the line width, and a trailing number still does when -w is left out |
| `shell_terminal_fmt_split` | fmt -s wraps each input line on its own and does not join short lines, as GNU fmt -s |
| `shell_terminal_ctrl_r` | Ctrl+R searches back through the remembered commands as text is typed; Ctrl+R again finds an older one; Backspace shortens the text; Return runs the one found; another key puts it on the line to edit; Ctrl+C, Ctrl+G or Esc gives up and leaves the line as it was |
| `shell_terminal_expr_compare` | expr compares two whole numbers with = != < <= > or >=, giving 1 when it holds and 0 when not; another word between them is an error that names the ops |
| `shell_terminal_base64` | base64 writes a file's UTF-8 bytes in base64, padded with =, 76 characters a line, as GNU base64; an empty file gives nothing; several files in turn, an error for one does not stop the rest |
| `shell_terminal_base64_wrap` | base64 -w wraps at that many characters a line, 76 when left out, and 0 is one line |
| `shell_terminal_base64_decode` | base64 -d decodes a file written by base64, as GNU base64 -d |
| `shell_terminal_sum` | sum gives the BSD checksum of a file's bytes and its count of 1024-byte blocks, then its path, as GNU sum; an empty file is 00000 and 0 blocks; a 3000-byte file is 3 blocks; several files in turn |
| `shell_terminal_sum_sysv` | sum -s is the SysV checksum and 512-byte blocks; -r is the BSD one and the default |
| `shell_terminal_cksum` | cksum gives the POSIX CRC of a file's bytes, its count of bytes and its path, as Unix cksum, for ASCII, accented and emoji text and a 3000-byte file; an empty file is 4294967295 0; several files in turn |
| `shell_terminal_date_format` | date +format fills in %Y %m %d %H %M %S, %F and %T from the time date shows, %Z as UTC and %% as %; other text and an unknown % stay; a word without + is an error |
| `shell_terminal_printf` | printf fills %s with words and %d with whole numbers, %% is % and \\n a new line; words left over go through the format again, missing ones are empty or 0; a word that is not a number for %d is an error |
| `shell_terminal_bang_words` | !^ is the first word after the command before and !* all of them, as !$ is its last, in quotes when they have a space; none before, or no word for !^, says so; !* of a lone command is nothing |
| `shell_terminal_bang_in_line` | !! as a word of a longer line is the whole command before, as in bash (echo !! again); with no command before it says so; !! alone still runs the one before |
| `shell_terminal_xxd` | xxd shows a file's bytes as xxd does: the offset, 16 bytes in hex in pairs, then the bytes as text with a dot outside printable ASCII; a short last line keeps the text in its column; an empty file shows nothing; several files in turn |
| `shell_terminal_xxd_cols` | xxd -c prints that many bytes a line, 16 when left out, and keeps the text in its column |
| `shell_terminal_xxd_len` | xxd -l stops after that many bytes, and still uses -c for the width of each line |
| `shell_terminal_xxd_group` | xxd -g groups that many bytes in the hex, 2 when left out, and 0 leaves no spaces |
| `shell_terminal_xxd_plain` | xxd -p prints plain hex with no offsets or text, as xxd -p |
| `shell_terminal_xxd_upper` | xxd -u prints hex in capitals, as xxd -u |
| `shell_terminal_xxd_skip` | xxd -s skips that many bytes first, as xxd -s |
| `shell_terminal_xxd_reverse` | xxd -r turns a hex dump back into the file's text, as xxd -r |
| `shell_terminal_join` | join puts together the lines of two files with the same first word, the word then the rest of each, in the first file's order; a word in two lines of the second gives two lines; lines without a match are left out; a missing file is an error |
| `shell_terminal_join_sep` | join -t joins on that field separator, a space when left out |
| `shell_terminal_join_unpair` | join -a 1 or -a 2 also prints lines with no pair from that file, as Unix join -a |
| `shell_terminal_join_only` | join -v 1 or -v 2 prints only the lines with no pair from that file, as Unix join -v |
| `shell_terminal_join_ignore` | join -i ignores letter case when matching the join field, as Unix join -i |
| `shell_terminal_join_field` | join -1 and -2 join on that field of the first or second file, as Unix join -1 and -2 |
| `shell_terminal_split` | split cuts a file into pieces of so many lines (1000 when left out) as xaa, xab and on in the current folder, replacing files of those names; a bad count, a folder in the way or a missing file is an error and writes nothing |
| `shell_terminal_split_lines` | split -l sets how many lines go in each piece, and a trailing number still does when -l is left out |
| `shell_terminal_split_numeric` | split -d numbers the pieces x00, x01 and on, as Unix split -d |
| `shell_terminal_split_chars` | split -b cuts the file every so many characters, as head -c counts them |
| `shell_terminal_split_suffix` | split -a sets the length of the suffix, 2 when left out, as Unix split -a |
| `shell_terminal_paste` | paste puts the lines of the files side by side, a tab between them shown as spaces to the next stop of 8; a file that ran out gives an empty part; a missing file shows nothing but its error |
| `shell_terminal_comm` | comm compares two sorted files: lines only in the first, then one tab stop in for lines only in the second, two for lines in both; a missing file is an error |
| `shell_terminal_pushd` | pushd goes to a folder and keeps the one it left, popd goes back to the one kept last, dirs shows the current folder then the kept ones, newest first, in quotes with a space; pushd alone swaps with the last kept; errors say why and change nothing |
| `shell_terminal_printf_bases` | printf %x and %o write a whole number in hex and octal, %X in hex with capitals (zero-filled too), %i as %d, %c the first character of a word; a word that is not a number is an error, and a missing one is 0 or empty |
| `shell_terminal_tr_ranges` | tr takes ranges such as a-z and A-Z, as Unix tr; a - at the start or the end of a word is itself; a range going backwards is an error |
| `shell_terminal_tsort` | tsort reads pairs of words and puts them in an order that keeps every pair, the word seen first going first when several are free; a word paired with itself is just there; an odd number of words or a loop is an error |
| `shell_terminal_od` | od shows a file's bytes as Unix od: octal offsets, two-byte numbers in octal low byte first, a repeated line as *, then the size; an odd byte count pads the last number; an empty file is just 0000000 |
| `shell_terminal_od_len` | od -N stops after that many bytes, and the last line is that length |
| `shell_terminal_od_addr` | od -A prints offsets in decimal, hex or not at all, and octal when left out |
| `shell_terminal_od_type` | od -t prints bytes as octal, hex or decimal of 1 or 2 bytes, as Unix od -t |
| `shell_terminal_od_verbose` | od -v prints every line, even a repeat, as Unix od -v |
| `shell_terminal_od_skip` | od -j skips that many bytes first, as Unix od -j |
| `shell_terminal_od_width` | od -w prints that many bytes a line, 16 when left out, as Unix od -w |
| `shell_terminal_alias` | alias name=words makes the name stand for those words as the first word of a line, once; alias alone lists them by name, alias name shows one; a quoted first word is not an alias; a bad name is refused |
| `shell_terminal_unalias` | unalias takes away aliases, several at once; a name that is not an alias says so and the rest still go; the command is unknown again after |
| `shell_terminal_vars` | set NAME=value stores a variable, $NAME in later commands expands to it, unset NAME removes it, and env lists them; a quoted $NAME does not expand, and neither does a $ that is not followed by a valid name; the words an alias puts in are not expanded again; a bad name is refused and stores nothing; expansion works in a file path argument |
| `shell_terminal_type_alias` | type says a name is an alias, and for what, before saying it is a command, since the alias is what runs; after unalias it is a command again |
| `shell_terminal_type_all` | type -a also names the command when a name is an alias |
| `shell_terminal_complete_alias` | Tab completes an alias name as the first word and after type, as a command name; after unalias it completes only alias names; help still takes only command names |
| `shell_terminal_exit` | exit closes the Terminal window it is typed in, and the window below gets the keys; a word after it is an error and closes nothing |
| `shell_terminal_expr_text` | expr length, substr and index work on text as GNU expr: the length, a piece from a place for a count, and where the first of some characters comes, 0 for none; a wrong count of words gives that form's usage |
| `shell_terminal_open` | open shows a file in a new window in front: a .paint picture in Paint, anything else in the Editor; a missing file or a folder is an error and opens nothing |
| `shell_terminal_md5sum` | md5sum gives the MD5 of each file's bytes in hex, two spaces and the path, as GNU md5sum, for an empty file, ASCII, accented and emoji text, and files of 55, 56, 64 and 3000 bytes across blocks; a missing file does not stop the rest |
| `shell_terminal_md5sum_check` | md5sum -c checks each path in a list of HASH and path lines, as GNU md5sum -c |
| `shell_terminal_md5sum_quiet` | md5sum -q with -c prints only the lines that failed, as GNU md5sum --quiet |
| `shell_terminal_sha1sum` | sha1sum gives the SHA-1 of each file's bytes in hex, two spaces and the path, as GNU sha1sum, for an empty file, ASCII, accented and emoji text, and files of 55, 56, 64 and 3000 bytes across blocks; a missing file does not stop the rest |
| `shell_terminal_sha1sum_check` | sha1sum -c checks each path in a list of HASH and path lines, as GNU sha1sum -c |
| `shell_terminal_sha256sum` | sha256sum gives the SHA-256 of each file's bytes in hex, two spaces and the path, as GNU sha256sum, for an empty file, ASCII, accented and emoji text, and files of 55, 56, 64 and 3000 bytes across blocks; a missing file does not stop the rest |
| `shell_terminal_sha256sum_check` | sha256sum -c checks each path in a list of HASH and path lines, as GNU sha256sum -c |
| `shell_terminal_cut` | cut keeps the characters in a list of places, ranges and open ranges from each line of each file, whole characters for an accented letter; a list starting with - is an unknown option; 0, a backward range or not a list is an error, and a missing file does not stop the rest |
| `shell_terminal_cut_chars` | cut -c keeps the characters in that list, and a bare list still does when -c is left out |
| `shell_terminal_cut_fields` | cut -d and -f keep those fields, a tab when -d is left out, as Unix cut |
| `shell_terminal_cut_s` | cut -s leaves out lines that do not have the separator, as Unix cut -s |
| `shell_terminal_column` | column lines up the words of each line in columns as wide as their widest word, two spaces apart, as column -t, counting an accented letter once and leaving out blank lines; an empty file gives nothing, and a missing file does not stop the rest |
| `shell_terminal_column_sep` | column -s splits on that separator instead of spaces, and -t is the table layout column already uses |
| `shell_terminal_numfmt` | numfmt shows numbers of bytes as numfmt --to=iec does, in K, M, G and T rounded up with one decimal under 10, as GNU numfmt gives them; a word that is not a whole number, or one over 14 digits, is an error that does not stop the rest |
| `shell_terminal_numfmt_si` | numfmt -S uses groups of 1000 and k, M, G, as SI units |
| `shell_terminal_printf_width` | printf takes a width after the %, with - for the left and 0 for zeros on numbers, as Unix printf, counting an accented letter once; %05s and a % with nothing after it stay as they are |
| `shell_terminal_sha224sum` | sha224sum gives the SHA-224 of each file's bytes in hex, two spaces and the path, as GNU sha224sum, for an empty file, ASCII, accented and emoji text, and files of 55, 56, 64 and 3000 bytes across blocks; a missing file does not stop the rest |
| `shell_terminal_sha224sum_check` | sha224sum -c checks each path in a list of HASH and path lines, as GNU sha224sum -c |
| `shell_terminal_base32` | base32 writes each file's UTF-8 bytes in base32, padded with =, 76 characters a line, as GNU base32, for every length of a last group of bytes and for accented and emoji text; an empty file gives nothing, and a missing file does not stop the rest |
| `shell_terminal_base32_wrap` | base32 -w wraps at that many characters a line, 76 when left out, and 0 is one line |
| `shell_terminal_base32_decode` | base32 -d decodes a file written by base32, as GNU base32 -d |
| `shell_terminal_unlink` | unlink removes one file and the folder stays; a folder, empty or not, a missing file, a file written as a folder and a second word are errors |
| `shell_terminal_tr_classes` | tr takes the classes [:lower:], [:upper:], [:digit:], [:alpha:], [:alnum:] and [:blank:] in ASCII order as GNU tr, so [:lower:] to [:upper:] makes capitals, mixed with characters and ranges; an unknown class is an error, and [: with no :] is plain characters |
| `shell_terminal_tr_delete` | tr -d drops every character of the set, as Unix tr -d, and leaves the file as it was |
| `shell_terminal_tr_squeeze` | tr -s turns each run of a character in the set into one, as Unix tr -s, and leaves the file as it was |
| `shell_terminal_tr_complement` | tr -c complements the set, as Unix tr -c; with -d it keeps only that set |
| `shell_terminal_printf_b` | printf %b takes the next word with its \n and \\ worked out, as GNU printf %b, where %s keeps them as typed; a width works with it and any other backslash stays |

| `shell_terminal_strings` | strings prints each file's runs of 4 or more printable ASCII characters, one a line, as Unix strings; a shorter run, a tab or anything past ASCII is a break; a missing file does not stop the rest, and a folder is an error |
| `shell_terminal_strings_min` | strings -n prints runs of at least that many printable ASCII characters, 4 when left out |
| `shell_terminal_strings_offset` | strings -t prints the byte offset of each run, as Unix strings -t |
| `shell_terminal_strings_name` | strings -f names the file on each line, as Unix strings -f |

| `shell_terminal_unexpand` | unexpand turns leading spaces into tabs at every 8 columns, or at a last word of digits as the stop, as Unix unexpand without -a; a shorter group stays spaces; a missing file does not stop the rest |
| `shell_terminal_unexpand_tabs` | unexpand -t sets how far apart the tab stops are, and a trailing number still does when -t is left out |
| `shell_terminal_unexpand_all` | unexpand -a also turns spaces after the first word into tabs, as Unix unexpand -a |

| `shell_terminal_dos2unix` | dos2unix rewrites CR+LF and a lone CR to a newline in place; a file that already uses newlines is left as it is; a missing file does not stop the rest, and a folder is an error |

| `shell_terminal_unix2dos` | unix2dos rewrites each newline to CR+LF in place; a file already in that form is left as it is; a missing file does not stop the rest, and a folder is an error |

| `shell_terminal_yes` | yes prints y, or a given word, until the Terminal's 200 kept lines are full, so the command line itself falls off; a second word is an error |

| `shell_terminal_uname` | uname prints M0N0LITH-2; -s is the same, -n the hostname, -m relic, and -a all fields; a word or an unknown option is an error |
| `shell_terminal_uname_extra` | uname -r is the release, -v the version, -p the processor, and -o the operating system, as Unix uname |

| `shell_terminal_whoami` | whoami prints home, the user of the /home folder; a word after it is an error |

| `shell_terminal_hostname` | hostname prints m0n0lith; a word after it is an error |

| `shell_terminal_which` | which prints each name that is a command or an alias; a name that is not one is an error and the rest still print |
| `shell_terminal_which_all` | which -a lists an alias and a command when a name is both |

| `shell_terminal_mktemp` | mktemp makes an empty /tmp/tmp.0001, then the next free number, and prints the path; a name already there is skipped; a word after it is an error |
| `shell_terminal_mktemp_dir` | mktemp -d makes a folder with the next free name in /tmp, as Unix mktemp -d |
| `shell_terminal_mktemp_path` | mktemp -p makes the name in that folder, as Unix mktemp -p |

| `shell_terminal_truncate` | truncate sets a file to a count of characters, cutting the end or adding spaces; with no count it becomes empty; a missing file is made, and a folder is an error |
| `shell_terminal_truncate_size` | truncate -s sets the file to that many characters, and a trailing count still does when -s is left out |
| `shell_terminal_truncate_no_create` | truncate -c does not make a missing file, as Unix truncate -c |

| `shell_terminal_wc_flags` | wc -l, -w and -c keep only those counts, together or one at a time, as Unix wc; with none, all three still print, and a total uses the same columns |
| `shell_terminal_wc_longest` | wc -L prints the longest line, and a total is the longest of the files, as Unix wc -L |

| `shell_terminal_uniq_flags` | uniq -c prefixes each line with how many times it repeated, -d keeps only repeated lines and -u only the ones that appeared once, as Unix uniq |
| `shell_terminal_uniq_ignore` | uniq -i treats lines that differ only in letter case as the same |
| `shell_terminal_uniq_skip` | uniq -s skips the first so many characters when comparing, as Unix uniq -s |
| `shell_terminal_uniq_fields` | uniq -f skips the first so many fields when comparing, as Unix uniq -f |
| `shell_terminal_uniq_width` | uniq -w compares at most so many characters, as Unix uniq -w |

| `shell_terminal_sort_flags` | sort -r reverses the order, -n orders by a leading whole number, and -u leaves out a line the same as the one just before it, after the sort, as Unix sort |
| `shell_terminal_sort_fold` | sort -f ignores letter case, and with -u two lines that differ only in case count as the same |
| `shell_terminal_sort_blanks` | sort -b ignores leading spaces and tabs when ordering the lines |
| `shell_terminal_sort_key` | sort -k sorts by that field, as Unix sort -k |
| `shell_terminal_sort_sep` | sort -t splits fields on that separator when -k picks a field, as Unix sort -t |
| `shell_terminal_sort_human` | sort -h orders by a leading size in K, M or G, as Unix sort -h |
| `shell_terminal_sort_check` | sort -c checks that the lines are already in order, and names the first that is not, as Unix sort -c |
| `shell_terminal_sort_out` | sort -o writes the sorted lines to that file, as Unix sort -o |
| `shell_terminal_sort_version` | sort -V orders by version numbers in the text, as Unix sort -V |

| `shell_terminal_grep_flags` | grep -i ignores case, -v keeps the lines that do not have the text, -c prints how many lines matched, and -n numbers them, as Unix grep |
| `shell_terminal_grep_list` | grep -l names only the files that have a match, once each, and is silent when none do |
| `shell_terminal_grep_without` | grep -L names only the files that have no match |
| `shell_terminal_grep_word` | grep -w keeps a match only when it is a whole word, not part of a longer one |
| `shell_terminal_grep_line` | grep -x keeps a match only when the whole line is the text |
| `shell_terminal_grep_only` | grep -o prints only the matching text, once for each time it appears on a line, as Unix grep -o |
| `shell_terminal_grep_max` | grep -m stops after that many matching lines, as Unix grep -m |
| `shell_terminal_grep_after` | grep -A also prints the N lines after each match, as Unix grep -A |
| `shell_terminal_grep_before` | grep -B also prints the N lines before each match, as Unix grep -B |
| `shell_terminal_grep_context` | grep -C prints the N lines before and after each match, as Unix grep -C |
| `shell_terminal_grep_with_name` | grep -H always names the file, even when only one is searched, as Unix grep -H |
| `shell_terminal_grep_no_name` | grep -h never names the file, even with several paths or a folder, as Unix grep -h |
| `shell_terminal_grep_quiet` | grep -q prints nothing, as Unix grep -q |

| `shell_terminal_ls_flags` | ls -1 prints one name a line, and -l prints the size in characters, or how many names a folder has, then the name, one a line |
| `shell_terminal_ls_reverse` | ls -r lists a folder in the opposite order, including with -1 and -l |
| `shell_terminal_ls_size` | ls -S lists the largest first, and -Sr the smallest first |
| `shell_terminal_ls_all` | ls -a also lists ./ and ../, including at / where there is no ../ |
| `shell_terminal_ls_dir` | ls -d lists a folder itself, not the names in it |
| `shell_terminal_ls_recursive` | ls -R lists each folder under those paths too, as Unix ls -R |
| `shell_terminal_ls_quote` | ls -Q puts every name in double quotes, as Unix ls -Q |
| `shell_terminal_ls_human` | ls -h prints sizes in K, M and G with -l, as Unix ls -h |
| `shell_terminal_ls_ignore` | ls -I leaves out names that contain the text, as Unix ls -I |

| `shell_terminal_rm_flags` | rm -f is silent when a path is missing, and -r removes a folder and everything in it; / is never removed |
| `shell_terminal_rm_verbose` | rm -v names each path removed, as Unix rm -v |

| `shell_terminal_seq_flags` | seq -s puts a word between the numbers on one line, and -w pads them with zeros to the width of the last, as Unix seq |
| `shell_terminal_seq_format` | seq -f prints each number in a format, as Unix seq -f |

| `shell_terminal_cat_flags` | cat -n numbers the lines of each file from 1, and -s keeps only one blank line in a run of them, as Unix cat |
| `shell_terminal_cat_nonblank` | cat -b numbers only the lines that have text, and still wins if -n is also there |
| `shell_terminal_cat_ends` | cat -E puts $ at the end of each line, blank ones too, and goes with -n |
| `shell_terminal_cat_tabs` | cat -T shows a tab as ^I, as Unix cat -T |
| `shell_terminal_cat_vis` | cat -v shows non-printing characters as ^ and M- forms, as Unix cat -v |
| `shell_terminal_cat_all` | cat -A is -vET together, as Unix cat -A |

| `shell_terminal_fold_s` | fold -s breaks a line at the last space in a piece when there is one, as Unix fold -s; without it a line is still cut at the width |
| `shell_terminal_fold_width` | fold -w sets the line width, and a trailing number still does when -w is left out |

| `shell_terminal_history_c` | history -c drops the commands already kept, including itself, so the next history lists only that later history |

| `shell_terminal_unalias_a` | unalias -a takes every alias away; a name that is not one is still an error |

| `shell_terminal_dirs_c` | dirs -c drops the kept folders and leaves the current one, so a later dirs shows only it; popd then has nothing kept |

| `shell_terminal_date_names` | date +%a %A %b %B %y %w and %u fill in the weekday, the month and the year's last two digits, as GNU date, and 1970-01-01 is a Thursday |

| `shell_terminal_comm_flags` | comm -1, -2 and -3 hide the column of lines only in the first file, only in the second, or in both, as Unix comm |
| `shell_terminal_comm_ignore` | comm -i ignores letter case when comparing lines, as Unix comm -i |

| `shell_terminal_nl_v` | nl -v starts the numbers at a given count, and later files go on from there, as Unix nl -v |
| `shell_terminal_nl_sep` | nl -s puts that text between the number and the line, two spaces when left out |
| `shell_terminal_nl_width` | nl -w sets the width of the number, 3 when left out |
| `shell_terminal_nl_body` | nl -b t numbers only non-blank lines, and -b a numbers every line, as Unix nl -b |
| `shell_terminal_nl_incr` | nl -i is the increment between numbers, 1 when left out, as Unix nl -i |

| `shell_terminal_tree_flags` | tree -d lists only folders, and -L stops after so many levels, as Unix tree |
| `shell_terminal_tree_full` | tree -f prefixes each name with the path from the start folder, as Unix tree -f |
| `shell_terminal_tree_size` | tree -s prints the size in characters of each name, as Unix tree -s |
| `shell_terminal_tree_plain` | tree -i prints names without indenting, as Unix tree -i |
| `shell_terminal_tree_pattern` | tree -P keeps only names that contain the text, and the folders that hold them, as Unix tree -P |

| `shell_terminal_paste_d` | paste -d puts those characters between columns, cycling through the word, as Unix paste -d |
| `shell_terminal_paste_serial` | paste -s joins each file's lines into one line, as Unix paste -s |

| `shell_terminal_touch_c` | touch -c is silent when a path is not there, and does not make a file; an existing file still stays |


### Files

| Test | What it covers |
|---|---|
| `shell_files_filter` | Matching, opening, query editing, navigation, counts, folder changes, and an empty filtered root |
| `shell_files_search_recursive` | Files Ctrl+Shift+F searches below the folder shown: Return lists every matching file with its relative path, opening one sets it as the file the next Editor opens, no matches shows a note and stays in the folder, Esc or changing folders clears the search, and hidden files follow Ctrl+H |
| `shell_files_recent` | opening a file in Files, opening one in a new IDE, and the Terminal `open` note recent documents; folders, `.paint` pictures, a file made in Files and a missing file do not |
| `shell_recent_rename` | a Files rename and a Terminal folder move take recent entries with them in place, a refused move changes nothing, and a rename past the store path limit drops the entry |
| `shell_files_click` | clicking rows in Files |
| `shell_files_back` | Backspace and ".." select the folder you came from |
| `shell_files_double_click` | the second click of a double-click is ignored |
| `shell_files_boundaries` | root, empty folders, unusual names and reopening Files |
| `shell_files_long_names` | clipped names open the full path and deleted selections do not open replacements |
| `shell_files_title` | Files keeps the end of a long folder path in its title |
| `shell_files_keys` | Home, End, and a letter or digit going to the next name with it (any case, round, never `..`), the root, an empty folder, Page Up and Page Down by a window of rows less one, Ctrl+Home and Ctrl+End, Left going up a folder and Right going into the selected one only; Ctrl+C copying the selected path; Delete asking, removing a file or an empty folder (not one with files in it, not `..`) and keeping the selection on its line; a long name cut in the question |
| `shell_files_hidden` | clicks below the visible Files rows do nothing |
| `shell_files_stale` | Files when another app removed the selected file |
| `shell_files_ancestor` | Files and Terminal recover after an ancestor folder moves |
| `shell_files_selection` | Files keeps its selection across directory changes |
| `shell_files_changed_click` | Files ignores a click on rows changed since drawing |
| `shell_files_new` | Ctrl+N makes an empty file and Ctrl+Shift+N an empty folder in the folder shown, selected, the file picked for the next Editor; not over a name that is there, not an empty, `.`, `..` or / name; Esc, another key and a click give up; Backspace and Ctrl+U edit the name |
| `shell_files_rename` | F2 renames a file or a folder (with what is in it) and keeps it selected; not over a name that is there, not to a name with /, Esc, the same name and ..; a long name showing its end, a click or another key giving up a rename, a click a Delete question; the next Editor's file follows a rename or a Terminal mv |
| `shell_files_resize_click` | Files waits for a redraw after a resize before accepting a row click |
| `shell_files_up_down` | Up and Down move one row at a time and stop at the first and last row |
| `shell_files_wheel` | the wheel moves the Files selection a row a notch both ways and stops at the ends, leaves focus on the window in front, gives up a Delete question, and does nothing while renaming |
| `shell_files_scroll` | a long list scrolls just far enough to keep the selected row in view, the title stays first, and Home shows the first rows again |
| `shell_files_open_editor` | opening a file sets the next Editor's file without leaving the folder, and entering a folder leaves that file alone |
| `shell_files_rename_edit` | F2 rename editing: Ctrl+Backspace drops the last word, Ctrl+U clears, Backspace on empty does nothing, Space inserts, Ctrl+V pastes the clipboard line |
| `shell_files_rename_reject` | F2 rename refusals: an empty, dot, or dotdot name, a name that only differs by spaces, and a file removed meanwhile |
| `shell_files_delete_empty` | Delete removes an empty folder and keeps the selection on its line, next name or the one before for the last row |
| `shell_files_copy_file` | Ctrl+C copies a file's full path, to paste into Notes |
| `shell_files_click_scrolled` | a click on a visible row of a scrolled list opens the row shown there |
| `shell_files_jump_symbol` | jump-to-letter works for a name starting with a symbol, going round to the top |
| `shell_files_delete_esc` | Escape gives up a Delete question without removing the file, and a second Escape is not taken |
| `shell_files_empty_root` | an empty root has no rows, and letters, arrows, Delete, F2 and Return change nothing |
| `shell_files_delete_gone` | a second Delete after the file is already gone does not remove the row that took its place |
| `shell_files_two_windows` | two Files windows keep their own folders, and Down in one leaves the other alone |
| `shell_files_hidden_two` | two Files windows keep their own hidden setting |
| `shell_files_copy_dir` | Ctrl+C on a folder copies its path with no slash, and on .. it copies nothing |
| `shell_files_paste` | Ctrl+V pastes a copy of the file, and then the folder with what is in it, that Ctrl+C copied into the folder shown and selects it; the originals stay; a folder pastes at `/` |
| `shell_files_paste_refused` | Ctrl+V pastes nothing and says why for an empty clipboard, text that is not a path, a missing path, a folder into itself or one inside it, and `/`; the next key puts the title back |
| `shell_files_paste_free_name` | Ctrl+V onto a name that is taken pastes `x copy.txt`, then `x copy 2.txt`, and `b copy` for a folder; a name with no dot, one starting with a dot (shown with Ctrl+H first) and one with two dots; a copy of a copy; a freed name is used again |
| `shell_files_duplicate` | Ctrl+D duplicates a file, a copy and a folder with what is in it under a free name and selects the copy; nothing on `..` or on a row removed since the last draw; the clipboard is not set |
| `shell_files_right_stay` | Right enters a folder and does nothing on a file or on .. |
| `shell_files_left_root` | Left at / does not move |
| `shell_files_f2_up` | F2 on .. does not start a rename |
| `shell_files_rename_dir` | renaming a folder keeps what is inside it and leaves that folder selected |
| `shell_files_delete_jump` | a letter gives up a Delete question and jumps to that name, and the file stays |
| `shell_files_page_ends` | Page Up on the first row and Page Down on the last row stay there |
| `shell_files_jump_same` | the only name starting with a letter stays selected when that letter is pressed again |
| `shell_files_sees_new` | a file written by another app shows up on the next draw, and the selection stays on its name |
| `shell_files_sorted` | names are shown in order, with .. first |
| `shell_files_dotfile` | a name that starts with a dot is hidden until Ctrl+H shows it |
| `shell_files_preview` | Ctrl+P shows the first ten lines of the selected text file (long lines cut to the window), Esc or Ctrl+P again closes it and any other key closes it and acts as usual, and a folder, `..`, or a file that is not text says so in the title instead; the filter, sort and selection are untouched |
| `shell_files_show_hidden` | Ctrl+H shows the dot-prefixed names and again hides them, keeping the selected row while it is listed, with `Files (hidden):` in the title (also with size sort), and F5 counting the folder as shown |
| `shell_files_delete_last` | deleting the last row leaves the selection on the row before it |
| `shell_files_rename_title_click` | a click on the title gives up a rename and does not open a row |
| `shell_files_note_next` | the already-there note from a rename clears on the next key |
| `shell_files_slash_root` | / goes to the root with the folder the way back goes through selected, from deep down and from /tmp; at the root it does nothing |
| `shell_files_tilde_home` | ~ goes to /home from /tmp, and from inside /home with the folder the way back goes through selected; in /home it does nothing, even with a name starting with ~ |
| `shell_files_cut_move` | Ctrl+X then Ctrl+V moves a file and a folder into the folder shown and selects it, and a second Ctrl+V pastes a copy; not in the same folder, over a name or a folder into itself; Ctrl+C after Ctrl+X makes Ctrl+V copy |
| `shell_files_ctrl_up_down` | Files: Ctrl+Up goes up a folder with the one left selected, and Ctrl+Down opens the selected row, as Cmd+Up and Cmd+Down in the Finder; Ctrl+Up at the root does nothing |

| `shell_files_alt_history` | Files Alt+Left and Alt+Right go back and forward through the folders this window has opened |

| `shell_files_ctrl_i` | Files Ctrl+I shows the selected row's size or folder count in the title |

| `shell_files_ctrl_shift_c` | Files Ctrl+Shift+C copies just the selected row's name, not the whole path |

| `shell_files_ctrl_t` | Files Ctrl+T opens a new Terminal in the folder shown |

| `shell_files_ctrl_s` | Files Ctrl+S sorts the folder by size, largest first, then by type, and again goes back to the usual order |

| `shell_files_sort_type` | Files Ctrl+S by type: names with no extension sort first, then by extension, then by name; folders group first by name, equal extensions break ties by name, and the selected name stays across all three modes |

| `shell_files_ctrl_l` | Files Ctrl+L goes to a folder path typed in the title |

| `shell_files_ctrl_return` | Files Ctrl+Return opens the selected file in a new Editor, or Paint for a .paint picture |

| `shell_files_ctrl_shift_return` | Files Ctrl+Shift+Return opens the selected file in a new IDE, or Paint for a .paint picture |

| `shell_files_f5` | Files F5 shows how many items are in the folder, not counting .., in the title |

### Editor

| Test | What it covers |
|---|---|
| `shell_clipboard` | Ctrl+C, Ctrl+X and Ctrl+V in the Editor and the IDE (no selection, over a selection, one undo step each), and the first line pasted into Notes, the Terminal and an IDE run waiting for input; Notes copying and cutting its whole line |
| `shell_clipboard_keep` | Copying or cutting with nothing selected leaves the clipboard and the undo stack alone, and pasting an empty clipboard is no edit |
| `shell_editor_clipboard_ide` | Text copied in the Editor pastes in full into the IDE buffer, in one undo step |
| `shell_editor_paste_undo` | Pasting over a selection and cutting several lines are each one undo step, undone and redone whole |
| `shell_editor_redo_after_save` | Saving does not clear undo or redo: a save writes the undone text and Ctrl+Y still redoes it |
| `shell_editor_save_newfile_warn` | A new file saved once is then guarded like any other file against changes by another app |
| `shell_editor_find` | Ctrl+F and Return select the next match after the cursor and go round, case counts, not found, Esc and other keys stop finding, in the IDE too; F3 and Shift+F3 again, both ways round; a selection on one line as the text to find, replaced by typing; Ctrl+H replacing every match in one undo step, with nothing, not found, Esc halfway, and starting with a selection; Return with no text waits; a long text showing its end; a click giving up a find or a line number |
| `shell_editor_find_marks` | every match is highlighted; Ctrl+I toggles case so `two` finds `Two`, and an edit clears the highlights |
| `shell_editor_find_word` | Ctrl+F3 finds the word at the cursor or a one-line selection, highlights matches, uses the word before a space, and does nothing on a leading space, with the match count and wrap in the title; the IDE uses it |
| `shell_editor_find_count` | find, F3 and Shift+F3 say which match, how many, and `wrapped` when the search went round, for one match, no match, and case off |
| `shell_editor_find_case_label` | with case off, find, replace and with prompts say `(any)` when they open, in the Editor and the IDE |
| `shell_editor_find_prompt_cursor` | the find and replace prompts have a cursor: Left, Right, Home and End move it, typing and Backspace work there, the document does not move, and Left first edits a seeded selection |
| `shell_editor_find_prompt_words` | Ctrl+Left, Ctrl+Right, Delete, Ctrl+Backspace, Ctrl+Delete, Ctrl+K and Ctrl+U work on the prompt text at its cursor, never on the document |
| `shell_editor_find_prompt_long` | a long find text keeps its end in the title while typing there and follows the prompt cursor back into the text |
| `shell_editor_find_prompt_paste` | Ctrl+V pastes the clipboard's first line at the prompt cursor, replaces a fresh seeded selection as typing and Space do, and pastes in the with prompt |
| `shell_editor_find_goto` | Ctrl+G ends find or replace first, and Ctrl+F and Ctrl+H end go-to, so no prompt is left open under another; the IDE shares this |
| `shell_editor_goto` | Ctrl+G and a number go to the start of that line, the last past the end, 0 as 1, and the title says when it clamped; digits only, Esc and other keys give up, empty Return waits, a selection goes |
| `shell_editor_goto_prompt_cursor` | the go-to prompt has a cursor: Left, Right, Home and End move it, typing and Backspace work there, a colon typed in the middle splits line from column, and the document does not move; the IDE shares it |
| `shell_editor_goto_prompt_words` | Ctrl+Left, Ctrl+Right, Delete, Ctrl+Backspace, Ctrl+Delete, Ctrl+K and Ctrl+U work on the go-to prompt at its cursor, never on the document; the IDE shares it |
| `shell_editor_goto_paste` | Ctrl+V pastes the clipboard's first line into go-to at the prompt cursor, keeping only digits and one colon that make a valid line:column within the 7-digit caps, never into the document; the IDE shares it |
| `shell_editor_goto_invalid` | letters, Space, a second colon and a colon first are not taken in go-to, Return with nothing or only a column waits, and fixing it then goes there; the IDE shares it |
| `shell_editor_goto_escape` | Esc gives up go-to and restores the title, cursor and selection exactly, a second Esc drops the selection; the IDE shares it |
| `shell_editor_goto_select` | Shift+Return in go-to extends the selection to the line, from the cursor or the far end, plain Return drops it, a Shift+Return event reaches the prompt and is a plain Return elsewhere; the IDE shares it |
| `shell_editor_goto_big` | go-to a line near the end of 5,000 lines stays quick, a huge number lands on the last line, and a column far along a long line lands right; the IDE shares the scan |
| `shell_editor_goto_edges` | go-to in an empty file, a trailing newline's empty last line, blank lines, and a column counting characters past ASCII; the IDE shares it |
| `shell_editor_goto_click` | a click gives up go-to and puts the cursor where it clicked; a click on the IDE output pane gives it up and moves nothing there |
| `shell_editor_goto_prompts` | Ctrl+O, F12, Ctrl+Shift+O, Ctrl+F and Ctrl+H end go-to first and open their own prompt, and F3 and Ctrl+F3 find with the go-to gone |
| `shell_editor_goto_undo` | go-to is not an edit: no undo step, redo kept, Ctrl+Z after it undoes the last real edit; the IDE shares it |
| `shell_editor_goto_title` | the go-to prompt and its clamp note in a narrow title, prompt first, then the file name |
| `shell_editor_line_numbers` | line numbers a logical line, the cursor's marked `>`, an empty file, a trailing newline and blank lines |
| `shell_editor_line_numbers_width` | the gutter is as wide as the last line at 9, 10, 99, 100, 999 and 1000 lines, wherever the cursor is |
| `shell_editor_line_numbers_big` | four and five digit numbers, Ctrl+G landing on the number shown |
| `shell_editor_line_numbers_long` | a long line scrolls in the columns left of the gutter, a click counts from the first character shown, and a selection box clears the number |
| `shell_editor_line_numbers_find` | find highlights and a selection are boxed over the text, right of the gutter |
| `shell_editor_line_numbers_find_long` | find highlights on a scrolled long line: only the match on show is boxed |
| `shell_editor_line_numbers_click` | a gutter click selects the line at any click count, the margin goes to its start, and a text click counts from right of the gutter |
| `shell_editor_line_numbers_drag` | dragging from the gutter selects whole lines down and up, and a text drag into the gutter goes to the first character shown |
| `shell_editor_line_numbers_narrow` | at the minimum width a five-digit file shows its number and two columns, and a six-digit total one column |
| `shell_editor_line_numbers_tiny` | under the minimum width the label drops its space, then its leading digits, keeping a column of text; text set from outside renumbers |
| `shell_editor_line_numbers_edit` | Return, kill line, undo and redo renumber at once, and the gutter narrows when the file drops a digit |
| `shell_editor_line_numbers_prompts` | find, go-to and open prompts leave the numbers, and a gutter click gives go-to up and selects, but not the modal open prompt |
| `shell_editor_line_numbers_windows` | each Editor and IDE window has its own gutter width, and the other apps have none |
| `shell_editor_line_numbers_scroll` | paging and selecting through a longer file keep the numbers on their lines |
| `shell_editor_goto_col` | Ctrl+G with `line:column` lands on that character, a column past the end clamps and the title says the actual column and why, column 0 is the first, both clamping together, and a bare line number stays on column 1 |
| `shell_editor_indent` | Return keeps leading spaces up to the cursor, the IDE adds a level after a block line but not after `fun f() = ...`, undo |
| `shell_editor_auto_indent_blocks` | Return adds a level after every block opener in the IDE and in the Editor on a .relic file; a plain Editor file only keeps its indent |
| `shell_editor_auto_indent_fun` | a one-line fun (defaults and a return hint included) gets no level; an `=` or bracket in a comment or string, a comment line, and lookalike names do not count |
| `shell_editor_auto_indent_else` | else and catch at the body's level dedent to their match on Return or Space (else if, catch e, nested, past a loop); lined up, stray and elsewhere stay; one undo step |
| `shell_editor_auto_indent_brackets` | Return after an unclosed bracket adds a level; a closing bracket alone on its line dedents to the opener's line, one undo step |
| `shell_editor_auto_indent_blank` | Return on a blank indented line steps out one level and leaves it clean, tabs and part levels included, in the Editor too |
| `shell_editor_auto_indent_split` | a mid-line split keeps the level, splitting after a block keyword adds none, Return over a selection (whole line, part, several lines) in one undo step |
| `shell_editor_auto_indent_tabs` | tabs kept as one indent unit by Return, Backspace, Shift+Tab, Ctrl+[ and Home; Tab still types spaces |
| `shell_editor_auto_indent_insert` | Ctrl+Return below gets the auto-indent, Ctrl+Shift+Return above keeps the indent, Ctrl+Return in the IDE runs |
| `shell_editor_auto_indent_prompts` | Return in find, go-to, open and replace prompts does the prompt's work, document and undo untouched |
| `shell_ide_auto_indent_waiting` | while a run waits, else, a space, a closer and Return go to the program; auto-indent after it ends |
| `shell_editor_auto_indent_undo` | every auto-indent and dedent is one undo step, redo restoring the cursor |
| `shell_editor_auto_indent_overtype` | overtype Return still auto-indents; overtype typing does not dedent |
| `shell_editor_auto_indent_paste` | a paste is verbatim, not re-indented, over a selection too, one undo step |
| `shell_editor_word_keys` | Ctrl+Home and Ctrl+End go to the start and end of the file and drop the selection; Ctrl+Backspace and Ctrl+Delete remove a word, the selection, or nothing at the ends; Home stops after the leading spaces, then goes to the very start; Page Up and Page Down by the shown lines less one, Shift selecting; Ctrl+L selecting lines, from a selection made upwards too; Ctrl+D copying a line or the selected lines, and Ctrl+K removing them, each one undo, and only the selected line after Ctrl+L, the copy staying selected; Ctrl+J joining lines, or all the selected ones; Ctrl+] and Ctrl+[ indenting and taking it off, on the selected lines too; Ctrl+Up and Ctrl+Down moving a line or the selected lines |
| `shell_editor_tab` | Tab types spaces to the next multiple of 4, over a selection, one undo step, in the IDE too; Shift+Tab takes an indent off and keeps the cursor on its character; Backspace in leading whitespace goes back one indent unit, elsewhere one character |
| `shell_editor_title` | Editor title keeps the tab name and the status in view, the save hint going first |
| `shell_editor_tabs` | Ctrl+N opens an untitled tab, Ctrl+Page Up and Ctrl+Page Down switch going round, Ctrl+Shift+Page Up and Ctrl+Shift+Page Down move the tab and stop at the ends, each tab keeping its buffer, cursor, selection, undo, dirty state and find text; the Cmd forms come through the Cmd mapping |
| `shell_editor_tabs_click` | a click on the strip switches, on the active tab's x closes (asking first when unsaved, a second click confirming, a click elsewhere disarming), on a +N goes to the nearest hidden tab; the rest of the title and a double-click press do nothing |
| `shell_editor_tabs_strip` | the strip: active tab bracketed with an x, a * for unsaved, folders shown when names collide, untitled tabs numbered, long names cut, +N at either end with the active tab always shown, a long status keeping the title |
| `shell_editor_tabs_close` | a clean tab closes at once, an unsaved one asks and a second Ctrl+F4 discards, any other key, a click or Esc disarms, the next tab shows (the previous at the end), and the last tab leaves a fresh untitled one |
| `shell_editor_tabs_untitled` | Ctrl+S on an untitled tab asks where to save, Save As onto another tab's file is refused, a pristine untitled tab is reused by an open, and a relative open from an untitled tab starts at /home |
| `shell_editor_tabs_ide` | the IDE has no tabs: its title keeps the path, Ctrl+N and Ctrl+F4 do nothing, Ctrl+Page Up and Ctrl+Page Down browse the output, and opening over unsaved text still asks, by path and from the recent list |
| `shell_editor_tabs_limit` | at 32 tabs Ctrl+N and opening another file say `tab limit: 32` and change nothing, opening a file already in a tab still goes to it, and closing one makes room |
| `shell_editor_tabs_prompts` | the open and recent prompts are modal for the tab keys; a find or go-to prompt ends first and the find stays with its tab; a strip click ends a find prompt and switches |
| `shell_editor_tabs_state` | a tab keeps its view, overtype and word count, and the changed-on-disk warning is the saving tab's own, cancelled by switching away and back |
| `shell_editor_diag` | a `.relic` file is checked as it is typed: `!N line:column message` in the title, `!` in the gutter and the line highlighted, fixing, undo and redo updating it, one check a text however many frames or edits before it, and clean or run-time-only errors gaining no marks |
| `shell_editor_diag_files` | a text file and an untitled tab are not checked, Save As to `.relic` turns the check on and to a plain name off, and `relic.txt` is plain text |
| `shell_editor_diag_many` | several live errors marked at once, the title counting them and reading the cursor line's, Alt+Down and Alt+Up stepping round, Ctrl+E to the first, the list stopping at 8, and the keys doing nothing when clean |
| `shell_editor_diag_tabs` | live diagnostics are per tab: switching shows a tab's own marks without checking again, and editing one tab leaves another's list alone |
| `shell_editor_diag_big` | at 65,536 characters a `.relic` file is still checked; past it the title says `too large to check` with no marks or navigation, valid or broken |
| `shell_editor_diag_prompts` | a find prompt and its result, a go-to landing and the word count keep the title over a live error while the gutter mark stays; closing the prompt or editing brings the message back, and Alt+Down ends a prompt and jumps |
| `shell_editor_open_path` | Ctrl+O and Cmd+O, absolute and relative paths, normalization and spaces, the Files load into a new tab, the new save name and changed-on-disk warning, empty and long prompts, opening a file already in a tab switches instead of reloading, and `/home` for an unnamed buffer |
| `shell_editor_open_refuse` | missing files, folders, trailing slashes and paths through files leave text, filename, cursor, selection, disk baseline and both histories intact; Esc restores status, modal keys and clicks cannot edit, and the next Editor's filename stays |
| `shell_editor_open_unsaved` | opening with unsaved text discards nothing: the file opens in a new tab, the unsaved tab is kept as it stands, a file already in a tab is switched to and not reloaded, and a refused target changes only the status |
| `shell_editor_save_as` | F12, path editing and validation, existing-file confirmation, keeping the buffer, and saving to the new name |
| `shell_editor_open_status` | Editor status on opening: open, new file, or why not |
| `shell_editor_recent_record` | opening in the Editor and the IDE notes one shared recent list, most recent first, reopening moves a path to the front without a duplicate, and refusals and Esc note nothing |
| `shell_editor_recent_cap` | the recent list keeps the newest eight, reopening a kept path reorders without dropping another, and a newline name or a path past 240 characters opens without being noted |
| `shell_editor_recent_save_as` | Save As notes the new path in the Editor and the IDE, an existing target only after confirmation, refused destinations and a same-path Ctrl+S note nothing |
| `shell_editor_recent_open` | Ctrl+Shift+O and Cmd+Shift+O open the modal recent list in the Editor and the IDE, typing and shortcuts wait, Esc and the same key close it and restore the status, and the marked row starts past the current file |
| `shell_editor_recent_lines` | the recent list replaces the text rows, the marked row has `> ` and the highlight, a long path keeps its file name, a short window shows the rows around the marked one, and an empty list says so |
| `shell_editor_recent_keys` | Up and Down move the marked recent row and wrap, Home, End, Page Up and Page Down move further, and an empty list takes the keys |
| `shell_editor_recent_return` | Return goes to the marked recent document's tab as it stands, moves it to the front, goes back and forth, does not reload the current file, and does nothing on an empty list |
| `shell_editor_recent_unsaved` | opening from the recent list with unsaved text discards nothing: Return goes to the tab, a document not in a tab opens a new one, and an untitled draft stays |
| `shell_editor_recent_missing` | a deleted recent document or one replaced by a folder is refused and dropped from the list, unsaved text is kept, and dropping the last row leaves an empty list |
| `shell_editor_recent_click` | a click on a recent row goes to its tab, unsaved text or not; a double-click press and a title or below-list click do nothing |
| `shell_editor_recent_wheel` | the wheel moves the marked recent row in the Editor and the IDE, stops at the ends, opens anyway over unsaved text, does not switch tabs outside the list, and scrolls IDE output again there |
| `shell_editor_stale` | Editor reports a file removed before opening |
| `shell_editor_edges` | Editor empty buffers, line edges and failed saves |
| `shell_editor_disk_changed` | Ctrl+S warns once when another app changed the file |
| `shell_editor_disk_warn_keys` | Ctrl+S warns again when a cursor move or selection key comes between the warning and the next save |
| `shell_editor_disk_click` | a click or a drag between the warning and the next Ctrl+S makes that save warn again, and a second Ctrl+S with nothing in between still overwrites |
| `shell_editor_undo` | Ctrl+Z undoes edits one step at a time, up to 500, and Ctrl+Y redoes them until the next edit |
| `shell_editor_undo_typing` | typing, Return, Tab, a bracket and overtype undo and redo with the selection they replaced, whichever way round it ran; overtyping a character with itself is not an edit |
| `shell_editor_undo_paste_cut` | multi-line paste and cut are one step each and undo reselects; copy, pasting a selection over itself and an empty paste are not edits and keep redo |
| `shell_editor_undo_delete` | Backspace, Delete, word deletes and line deletes undo and redo with cursor and selection restored; deleting nothing keeps redo |
| `shell_editor_undo_indent` | indent, dedent and the IDE comment toggle, one line or selected lines, undo and redo with the selection restored; no Editor comment toggle, and dedenting nothing or commenting blank lines keeps redo |
| `shell_editor_undo_case` | case, quotes, sort and trim undo and redo with the selection they leave; no selection or nothing to change is not an edit |
| `shell_editor_undo_lines` | duplicate, move, join, transpose and insert line undo and redo; moving past an equal line and swapping equal characters are not edits |
| `shell_editor_undo_replace` | replace one and replace all are one step each in the Editor and the IDE; Ctrl+Z in the prompt ends it and undoes, and replacing with itself or finding nothing keeps redo |
| `shell_editor_undo_redo_rules` | a new edit clears redo; moving, selecting, find, go-to, word count, case toggle, bracket jump, copy, save and a drag selection keep it, and redo restores the edit's cursor |
| `shell_editor_undo_dirty` | undoing to the saved text is clean and the tab loses its *, redoing away is unsaved, for a saved file and an untitled tab; opening asks nothing either way; Save, Save As and the changed-on-disk overwrite keep both stacks |
| `shell_editor_undo_prompts` | find, replace, go-to, open and Save As prompt edits and the recent list add no step and keep redo; Ctrl+Z in a find or go-to prompt ends it and undoes, in the modal prompts it does nothing, and opening clears history |
| `shell_editor_undo_depth` | typing and Backspace are one step a press, a long paste is one step, the last 500 steps are kept, and undo and redo past the ends say so |
| `shell_editor_undo_highlights` | undo and redo clear find highlights and a word count |
| `shell_editor_undo_windows` | each Editor and IDE window has its own stacks, even on the same file |
| `shell_editor_save_status` | Editor status through save, undo and redo: saved again with nothing new, undone, redone, and nothing to undo or redo past the end |
| `shell_editor_escape` | Esc drops a selection in the Editor and the IDE and is taken, with none it is not; the IDE stops a waiting run first |
| `shell_editor_select` | Shift+arrows and Ctrl+A select; typing and Backspace replace the selection |
| `shell_editor_click` | a click puts the cursor on the character clicked (the `_` not counted), at the end past a line's end, from what shows of a line cut on the left; the title, a click below the text, the IDE's pane and a waiting run do nothing; press and drag selects, above and below the text too; a double-click selects a word, a triple-click the line; in the IDE a click on the error or its header goes to its line; a key during a drag ends it |
| `shell_editor_cursor` | arrows, Home, End and Ctrl+arrow word jumps move the cursor, and which keys Ctrl and Shift together give |
| `shell_editor_delete` | Delete removes the next character or the selection; Ctrl+Z puts it back |
| `shell_editor_long_line` | long-line clipping, ignored movement and saving the full buffer |
| `shell_editor_replaced` | saving after a file is removed or replaced by a folder |
| `shell_editor_backspace_join` | Backspace at a line start joins it to the line before, at the file start it does nothing, and one Ctrl+Z puts the lines back |
| `shell_editor_word_across_lines` | Ctrl+Right and Ctrl+Left word jumps cross newlines and punctuation, and stay put at the ends of the file |
| `shell_editor_up_down_column` | Up and Down keep the column, go to the end of a shorter line, and do not remember the column when returning to a longer line; Up on the first line goes to its start, Down on the last line to its end |
| `shell_editor_shift_end_page` | Shift+End selects to the line end, a plain End drops the selection, and Shift+Page Up selects a page up |
| `shell_editor_replace_overlap` | Ctrl+H replaces non-overlapping matches in one pass, and a replacement containing the text does not get replaced again |
| `shell_editor_find_prev_selection` | Shift+F3 finds the match before the selection start and goes round to the last match, and before the cursor with no selection |
| `shell_editor_goto_leading_zeros` | Ctrl+G takes leading zeros in the line number and at most 7 digits, so a huge number lands on the last line |
| `shell_editor_type_over_multiline` | Typing, Return and Backspace over a selection spanning lines replace the whole selection |
| `shell_big_file` | the Editor on a file of thousands of lines stays quick |
| `shell_last_lines` | Editor line splitting at empty and trailing newline boundaries |
| `shell_last_lines_long` | the Editor on a 200,000-character line stays quick |
| `shell_editor_join_end` | Ctrl+J at the end of the file is not an edit |
| `shell_editor_move_ends` | Ctrl+Up on the first line and Ctrl+Down on the last line are not edits |
| `shell_editor_kill_only` | Ctrl+K removes the only line, and one Ctrl+Z puts it back |
| `shell_editor_dup_twice` | Ctrl+D again copies the copy |
| `shell_editor_home_twice` | Home goes to the first character after the indent, and Home again goes to the start |
| `shell_editor_word_hyphen` | a hyphen is not part of a word, so Ctrl+Left stops on each side of it |
| `shell_editor_word_unicode` | a character past ASCII is part of a word |
| `shell_editor_tab_stops` | Tab inserts spaces to the next multiple of 4 |
| `shell_editor_dedent_none` | Shift+Tab at column 0 is not an edit |
| `shell_editor_indent_empty` | Ctrl+] on an empty line inserts four spaces |
| `shell_editor_indent_blanks` | Ctrl+] with a selection skips empty lines and indents the others in one undo step |
| `shell_editor_replace_empty` | replacing with nothing removes every match, in one undo step |
| `shell_editor_replace_one` | Alt+Return replaces the next match, says how many are left and when it wrapped, one undo step each, Esc keeps the result, and Return still replaces every match in one step; with case off both kinds of case are replaced, and a replacement that contains the text is not replaced again |
| `shell_editor_replace_all_cursor` | replace all lands past the first replacement, clears the selection, undoes and redoes as one step, sets the last find, and no match leaves text, cursor, selection and undo alone |
| `shell_editor_replace_same` | replacing a text with itself is not an edit and says unchanged, Alt+Return still moves on, and Cat to cat with case off is a change |
| `shell_editor_replace_selection` | a one-line selection seeds replace and Alt+Return replaces it first, replace all is the whole document, a multiline selection does not seed, and find from a selection goes to the next match |
| `shell_editor_replace_case` | case is exact by default, Ctrl+I toggles it before or during either prompt, and the replacement is used exactly as typed with no case carried over |
| `shell_editor_f3_none` | F3 and Shift+F3 with no text found yet change nothing |
| `shell_editor_escape_sel` | Escape drops a selection and is taken, and with no selection it is not taken |
| `shell_editor_paste_all` | pasting in the Editor keeps every line of the clipboard |
| `shell_editor_two_buffers` | two Editor windows undo on their own |
| `shell_editor_save_fresh` | Ctrl+S creates a file that was not there |
| `shell_editor_save_noparent` | Ctrl+S says the folder is missing and writes nothing |
| `shell_editor_backspace_start` | Backspace at the start of the file is not an edit |
| `shell_editor_delete_end` | Delete at the end of the file is not an edit |
| `shell_editor_page_top` | Page Up on the first line stays at its start |
| `shell_editor_line_grow` | Ctrl+L twice takes in the next line as well |
| `shell_editor_word_start` | Ctrl+Backspace at the start of the file removes nothing |
| `shell_editor_join_space` | Ctrl+J turns the next line's newline and indent into one space |
| `shell_editor_move_undo` | Ctrl+Down moves the line and one Ctrl+Z puts it back |
| `shell_editor_case` | Ctrl+U puts the selection in capitals, then back in small letters, one undo step each with the selection kept; nothing with no selection or no letters; only A to Z change |
| `shell_editor_bracket` | Ctrl+B goes to the matching bracket forward and back, round, square and curly, nested pairs counted, from the bracket before the cursor too; no bracket or no match keeps the cursor and says so; a far match is quick |
| `shell_editor_transpose` | Ctrl+T swaps the characters around the cursor and moves past them, the last two at the end of a line; never a newline; nothing with a selection; one undo each |

### IDE

| Test | What it covers |
|---|---|
| `shell_ide` | IDE: run with Ctrl+R, output pane, an error as `file:line:col message` and Ctrl+E on that column, stopped loops, refused host calls, `use` of desktop files, input lines, Ctrl+Backspace there, Esc or Ctrl+C to stop, F5 like Ctrl+R; Ctrl+Return running like Ctrl+R; the input line's cursor (Left, Right, Home, End, Delete), Return sending the whole line, word keys and Ctrl+K, a wide line keeping the cursor in view |
| `shell_ide_comment` | Ctrl+/ puts `# ` in after the leading spaces and takes it (or a bare `#`) out, the cursor staying on its character, one undo step each; the Editor ignores it; with a selection, every line it is on in one step, not the line after a Ctrl+L |
| `shell_ide_comment_indent` | uncommenting keeps a cursor that is still in the indent on that space, and a cursor on a later character stays on it |
| `shell_ide_comment_blank` | a selection of only blank lines is not an undo step and does not mark the buffer edited; a blank line with no selection still gets a comment |
| `shell_ide_diag` | parsing toolchain errors (`file:line:col: error: message`, warnings, a Windows path) into `file:line:col message`, and the cursor index for a line and column |
| `shell_diag_live` | the live check in `ide_diag`: which buffers are checked, the size cap, the shared syntax list, and the title summary picking the cursor line's error |
| `shell_ide_diag_live` | live diagnostics in the IDE before any run and on a `.txt` name, Ctrl+E and Alt+Down to them, the pane left alone while editing, a run reporting the same error, a runtime error in clean syntax keeping its pane and jump, and a waiting run's input not checked |
| `shell_ide_error_click` | IDE: a click on the error row or on the pane header goes to the error's line and column, as Ctrl+E does; a click on a plain output line moves nothing |
| `shell_ide_errors` | two syntax errors are listed as `file:line:col message`; a click, Alt+Down, or F6 then Enter jumps to that line and column; the run line shows exit 1, exit 0, and exit 130 with the elapsed milliseconds |
| `shell_ide_input_paste` | IDE input: Ctrl+V adds the first line of the clipboard only, and with an empty clipboard it adds nothing |
| `shell_ide_denied` | IDE: refused host calls beyond exit and writing: sleeping, removing, renaming and making folders, and opening a graphics window; a refused remove leaves the file, a refused make_dir makes nothing |
| `shell_ide_module_saved` | IDE: a `use` of another file reads it as last saved; an unsaved edit in another window changes nothing until it is saved |
| `shell_ide_jump` | IDE: a runtime error and a syntax error jump to the column, the error line is highlighted, a module error does not move the cursor, and clicking `[stop]` ends a waiting run while a click past it does not |
| `shell_ide_syntax_jump` | IDE: Ctrl+E goes to a syntax error's column too, and after a good run, when there is no error, Ctrl+E moves nothing |
| `shell_ide_module_error` | an error inside a module the program used shows that module's path and line, and Ctrl+E leaves the cursor where it was |
| `shell_ide_page_pane` | Page Down moves by the editor rows above the output pane, and Page Up comes back |
| `shell_ide_disk_keys` | Ctrl+R, F5, Ctrl+E, Ctrl+/ and a key typed while a run waits cancel the changed-on-disk warning; two Ctrl+S presses with nothing between them still overwrite |
| `shell_ide_empty_run` | an empty buffer runs and prints nothing |
| `shell_ide_rerun` | a second run replaces the output of the first |
| `shell_ide_input_u` | Ctrl+U in the input line removes what is before the cursor and keeps the rest |
| `shell_ide_input_k` | Ctrl+K in the input line removes what is after the cursor |
| `shell_ide_stop_esc` | Escape stops a run that is waiting for input |
| `shell_ide_stop_c` | Ctrl+C stops a run that is waiting for input |
| `shell_ide_restart_wait` | Ctrl+R while waiting starts again and does not send the line being typed |
| `shell_ide_input_blank` | Return with nothing typed sends an empty line, the pane keeps it, and the program sees length 0 |
| `shell_ide_input_nofind` | while a run waits, Ctrl+F, Ctrl+H, F3, Shift+F3, Ctrl+F3, Alt+Return, Ctrl+I and Ctrl+G open no prompt and touch neither text nor input; find works again after |
| `shell_ide_find_replace` | IDE find and replace while not running leave output, scroll and diagnostics alone, undo and redo, the next run uses the new text, and a selection seeds replace one |
| `shell_ide_find_keys` | IDE run, error, comment, scroll and focus keys end a find or replace prompt first, then act, never under the open prompt |
| `shell_ide_find_wheel` | the wheel scrolls IDE output during find or replace and the prompt stays; an open prompt keeps the wheel |
| `shell_ide_syntax_stop` | a syntax error is reported and the following line does not run |
| `shell_ide_runtime_keep` | lines printed before a runtime error stay in the pane |
| `shell_ide_hash_text` | a # inside a string is not a comment, and Ctrl+/ comments that whole line |
| `shell_ide_error_top` | Ctrl+E on an error in line 1 puts the cursor on that column |
| `shell_ide_math` | use std/math loads Relic's math and abs runs |
| `shell_ide_input_home` | Home and End move the cursor in the input line |
| `shell_ide_input_word` | Ctrl+Left in the input line moves to the start of the word |
| `shell_ide_click_out` | a click on a plain output line does not move the cursor |
| `shell_ide_title` | a wide IDE title names Ctrl+R as well as Ctrl+S |
| `shell_ide_fun_tight` | fun f()=1, with no spaces around =, is a one-line fun and gets no extra level |
| `shell_ide_comment_mix` | a selection that is not all comments gets a comment on every line, including one already commented |
| `shell_ide_input_del` | Delete in the input line removes the character after the cursor |
| `shell_ide_eprint` | print and eprint both show, in the order they ran |
| `shell_ide_div_zero` | dividing by zero is an error and names its line |
| `shell_ide_comment_undo` | commenting a line is one undo step |
| `shell_ide_undo` | the IDE shares undo and redo, comment included; running and error jumps keep redo, and while a run waits for input Ctrl+Z and Ctrl+Y never touch the document |
| `shell_ide_line_numbers` | the program text is numbered and the output pane is not, the error highlight clears the gutter, and a gutter click selects a program line |
| `shell_ide_line_numbers_waiting` | while a run waits the input line has no number and a gutter click does nothing; the recent list has no numbers and they come back |
| `shell_ide_line_numbers_long` | an error highlight on a scrolled long line, a gutter click selecting the whole logical line, and a key ending a gutter drag |
| `shell_ide_unsaved` | Ctrl+R runs the buffer, not the older text saved in the file |
| `shell_ide_scrollback` | Output paging, wheel routing, active input, resize, diagnostics, and the 200-line retention limit |
| `shell_ide_save_as` | Save As clears old diagnostics, relative imports follow the new path, and the prompt waits until the program stops requesting input |
| `shell_ide_open_path` | shared path prompt and confirmation, IDE shortcuts stay modal, Esc keeps the buffer and errors, a successful open clears output and diagnostics, relative opens, refusals, and Ctrl+O while waiting for input |
| `shell_ide_recent` | the IDE recent list takes the whole window with no output pane, run keys wait while it is open, opening clears output and diagnostics, unsaved text asks, and a waiting run keeps Ctrl+Shift+O |
| `shell_ide_goto` | Ctrl+G in the IDE goes to that line of the program |
| `shell_ide_goto_output` | IDE go-to moves only the program cursor: output, scroll, diagnostics and the error highlight stay as they were, while typing and after landing, clamped or not |
| `shell_ide_goto_keys` | IDE run, error, comment, scroll and focus keys end a go-to prompt first, then act, never under the open prompt |
| `shell_ide_goto_wheel` | the wheel scrolls IDE output during go-to and the prompt stays with its number and cursor, so Return still goes there |
| `shell_ide_goto_waiting` | while a run waits, Ctrl+G opens no prompt and digits and a colon go to the program; go-to works again after the run ends |

### Uplink

| Test | What it covers |
|---|---|
| `uplink_packet` | packet encode/decode round trip with exact big-endian header bytes |
| `uplink_packet_wrap` | sequence wraparound at 65535 and header fields at their extremes |
| `uplink_packet_seq` | seq_after and seq_before across the wrap and at half the range |
| `uplink_packet_acked` | acked reads the ack and its 32-bit bitfield, across the wrap |
| `uplink_packet_ack_bit` | ack_bit sets bits for received packets and ignores the rest |
| `uplink_packet_payload` | empty and binary payloads, NUL and 255 included, round trip exactly |
| `uplink_packet_errors` | out-of-range fields and short packets fail naming the call |
| `uplink_packet_large` | a 1000-byte payload round trips with its header |
| `shell_ide_replay_syntax` | replay after a syntax-error run runs again instead of saying no previous run |
| `shell_ide_replay_spaces` | replay feeds a consumed line with its spaces exactly |
| `shell_ide_replay_partial` | Ctrl+Shift+R while typing does not send the half-typed line |
| `shell_ide_replay_error` | a run that read a line then errored replays that line and errors again |
| `shell_ide_replay_extra` | lines typed after a replay are recorded, so the next replay needs no typing |
| `shell_ide_replay_fewer` | input lines the replayed run does not reach are dropped from the record |
| `shell_ide_replay_waiting` | Ctrl+Shift+R while waiting replays the lines consumed so far and waits for the next |
| `shell_ide_replay_no_input` | a previous run that consumed no input replays straight through |
| `shell_ide_replay_none` | Ctrl+Shift+R before any run shows a clear message and does not run |
| `shell_ide_replay_lines` | replay feeds every consumed line in order, blank lines included |
| `shell_ide_replay` | Ctrl+Shift+R reruns with the exact input line the last run consumed, no typing |

| `shell_editor_sort_lines` | Editor Ctrl+Shift+S puts the selected lines in order, or the whole file when there is no selection |

| `shell_editor_trim_lines` | Editor Ctrl+Shift+T takes trailing spaces off the selected lines, or the whole file when there is no selection |

| `shell_editor_overtype` | Editor Insert types over the character at the cursor; the title shows OVR; Insert again goes back to inserting |

| `shell_editor_row_col` | Editor Ctrl+Shift+G shows the cursor's line and column in the title, counting from 1 |

| `shell_editor_bracket_select` | Editor Ctrl+Shift+B selects from the bracket at the cursor through the one that matches it |

| `shell_editor_quotes` | Editor Ctrl+Shift+Q wraps the selection in quotes, or takes a matching pair off |

| `shell_editor_kill_eol` | Editor Ctrl+Shift+K removes the rest of the line after the cursor, keeping the newline |

| `shell_editor_insert_line` | Editor Ctrl+Return adds a new line under this one, with the same leading spaces, without splitting the line |

| `shell_editor_insert_line_above` | Editor Ctrl+Shift+Return adds a new line above this one, with the same leading spaces, without splitting the line |

| `shell_editor_dup_sel` | Editor Ctrl+Shift+D puts a copy of the selection right after it, and the copy is selected |

| `shell_editor_select_word` | Editor Ctrl+Shift+W selects the word at the cursor, or the one just before it |

| `shell_editor_insert_line_pos` | Editor Ctrl+Shift+G after Ctrl+Return or Ctrl+Shift+Return shows the new line's number |

| `shell_editor_word_count` | Editor Ctrl+Shift+C shows the whole file's word and character count in the title until the next edit or cursor move |

### Paint

| Test | What it covers |
|---|---|
| `shell_paint_edges` | Paint: a key while a stroke or shape is held ends it, so Ctrl+Z then a move draws nothing back; `c` on a blank canvas is not an undo step; Ctrl+V, Ctrl+Backspace and Ctrl+U while typing a name, a long name showing its end, and a click giving up the name |
| `shell_paint` | Paint: a drag with no gaps, the fill tool (side by side only, no-op fills, undo), the line, rectangle and ellipse tools, outline and filled (the shape follows the drag, its end stays on the canvas, one undo step, brush size), save as (a typed name, `.paint` added, whole paths, Esc, no name, a folder, a file that is not a picture, a folder that is not there), swatches and keys, brush sizes (also with [ and ]), the eraser, undo, redo and clear, a stroke off the canvas and back, boxes cut to the window, save and open again from Files, a file that is not a picture, another size, a failed save; the i color picker (the tool before comes back, no undo step); x swapping back to the color before |
| `shell_paint_default_file` | Paint: after Files opens a file that is not a picture, a new Paint window falls back to /home/picture.paint as a new file |
| `shell_paint_unknown_digits` | Paint: digits outside 0 to 8 in a picture file read as white, while valid digits keep their colors |
| `shell_paint_equal_size` | Paint: = grows the brush like + and ], stopping at size 4 |
| `shell_paint_brush_centering` | Paint: a size 2 brush dot covers its cell and the ones right and below, a size 4 dot one up and left and two right and below |
| `shell_paint_undo_cap` | Paint: undo keeps at most 20 steps |
| `shell_paint_large_picture` | Paint: a picture bigger than the canvas opens with only the part that fits |
| `shell_paint_pick_white` | Paint: the picker on a white cell picks the eraser, with the tool before back and no undo step |
| `shell_paint_line_thick` | Paint: a line with a bigger brush is that many cells thick, still one undo step |
| `shell_paint_flip` | h mirrors the picture left to right and v top to bottom, Shift works the same, each one undo step that Ctrl+Z and Ctrl+Y take back and redo; a blank canvas mirrored is not a change |
| `shell_paint_crop` | k picks the crop tool, the first click sets a corner and the status line says so, the second crops the rectangle into the upper left, one Undo brings the picture back, Esc gives up the corner, a crop of the whole canvas is not an undo step, and the tool survives a restart |
| `shell_paint_shift` | the arrow keys move the picture one cell, what goes off one side coming back on the other, through the desktop too; one undo step a press; a blank canvas is not changed |
| `shell_paint_shift_ten` | Shift with an arrow key moves the picture ten cells, wrapping round, through the desktop too; one undo step a press, Ctrl+Z puts it back, and a blank canvas is not changed |

| `shell_paint_turn` | Paint t turns the picture a half turn, one undo step; a picture the same both ways is not a change |

| `shell_paint_invert` | Paint p swaps the paper and the ink (white and black); other colors stay, and a picture with only other colors is not a change |

| `shell_paint_fill_all` | Paint: a fills every cell with the current color, white with the eraser, as one undo step that Ctrl+Z takes back and Ctrl+Y puts back; a canvas already all that color, and an eraser fill on a blank canvas, is not a change; Ctrl+S writes the filled picture; the tool, color and brush size stay |

### Snake

| Test | What it covers |
|---|---|
| `shell_snake` | Snake: no move before a key, the beat, no turning back, two turns in one step, pause without catching up (Space or P), no move while another window is focused, eating and growing, speed, the wall, its own body, keys after the end, a new game (R or Return), the best score saved in the files and read back (junk reads as 0); N starting a new game mid-game or paused |
| `shell_snake_wrap` | Snake: v toggles wrap mode, named in the help line; crossing each of the four edges wraps to the opposite edge; wrapping into its own body still ends the game; v does not start a ready game; N keeps wrap mode; food eaten across a wrap still grows the snake and scores; wrap survives a restart and wrap off writes no field; old snapshots open with wrap off and a bad wrap value rejects the generation |
| `shell_snake_speed_floor` | Snake: at score 20 the step interval stays at its 70 ms floor, with no move at 69 ms and one move at 70 ms |
| `shell_snake_speed` | Snake: keys 1, 2 and 3 set slow, normal and fast speed (220, 150 and 90 ms a step, no step before the beat and one step on it); the help line names slow and fast; the keys do not start a ready game; a change mid-game takes effect at the next step; N keeps the speed; the speed survives a restart and normal speed writes no field; old snapshots open as normal and a bad speed rejects the generation |
| `shell_snake_win` | Snake: eating the last free cell fills the board and wins, with no food left and the win help line |
| `shell_snake_lowercase_wasd` | Snake: lowercase w, a, s, d turn like the arrows, and a turn straight back is ignored |
| `shell_snake_best_empty` | Snake: an empty best-score file reads as 0, a padded number as that number |
| `shell_snake_minimized` | Snake: a minimized window does not move, and the beat restarts on return instead of catching up |

### Workspace

| Test | What it covers |
|---|---|
| `shell_workspace_idle` | first tick and 1999 ms write nothing, 2000 ms writes once; new input restarts the interval; a fresh desktop restores unsaved Editor text with the vfs file unchanged; explicit saves clear pending input; disabled workspaces and other desktops do not write |
| `shell_workspace_idle_inputs` | Notes and IDE typing, Paint keys and held strokes, clicks, drags, wheel and Escape trigger idle snapshots; unused mouse motion does not postpone them; release and Terminal commands clear pending input; Snake still ticks without causing snapshots |
| `shell_workspace_idle_failures` | a fault or held store fails once with its notice and waits for new input; releasing a hold does not retry by itself; failed Ctrl+S does not trigger an idle retry; reopening keeps the previous unsaved buffer and original vfs file |
| `shell_workspace_damaged` | truncated, invalid and checksum failures and newer uncommitted files are renamed with exact bytes; notices append and clear; old valid generations and partials are removed; the four highest damaged ids survive; damaged names never install or hold a store or count toward the name cap, but reserve ids; held stores keep every byte |
| `shell_workspace_clipboard` | the clipboard comes back after a restart with its windows and with none, special characters kept; 65,536 characters kept and longer text left out while the snapshot is still written; old snapshots leave the clipboard alone |
| `shell_workspace_recent_format` | the `S R` recent-documents line alone, after the clipboard and before windows, eight paths at the cap, old snapshots with none, and malformed forms (too many, duplicates, bad paths, empty, bad escapes, out of order) rejecting the generation |
| `shell_workspace_recent` | recent documents are written with the snapshot and come back on bind, with the Editor windows and with none |
| `shell_workspace_recent_old` | a snapshot from before the list seeds it from restored Editor and IDE windows, front first, skipping unsaved and missing files, and the seeded list is written from then on |
| `shell_workspace_recent_restart` | end to end: Ctrl+Shift+O after a restart offers the documents opened before it, a restored unsaved IDE buffer still asks, and both the IDE and the Editor open from the list |
| `shell_workspace_tabs` | Editor tabs are written with the snapshot and come back: every tab's buffer, cursor, selection, undo, dirty state and find text, the active tab, and an untitled draft; a one-tab Editor writes no tabs field |
| `shell_workspace_tabs_old` | a snapshot from before tabs restores as one tab and its IDE has none; a tabs field restores the inactive tabs around an untitled active one |
| `shell_workspace_tabs_format` | the tabs field at the cap and malformed forms (bad place, the active file repeated, duplicates, bad paths, cursor or mark past the text, a disk baseline that disagrees, too many tabs, a tabs field on the IDE) rejecting the generation |
| `shell_workspace_paint_undo` | Paint undo and redo canvases match a window that never restarted; the 20 step cap, the 32,768 character budget dropping oldest undo then oldest redo, and old snapshots starting empty |
| `shell_workspace_files_filter` | Restoring the selected match to the full directory listing |
| `shell_workspace_files_hidden` | a Files window showing hidden names keeps that preference after a restart, and a filtered selection is saved in the listing as shown |
| `shell_workspace_save_as` | Save As commits the new file and path in the same generation, Ctrl+S works after restart, and pending destinations are transient |
| `shell_workspace_scroll` | Terminal scroll comes back after a restart, including the rows-below note; at the prompt the field is left out; a hand-written scroll is restored and a bad one rejects the generation |
| `shell_workspace_terminal_aliases` | Terminal aliases come back after a restart, listed and run; unalias and redefinition persist; empty aliases write no field; a snapshot from before the feature loads with none; a corrupt alias line rejects the generation and the older one loads; a value with spaces and `=` survives |
| `shell_workspace_snake` | Snake's board after restart: ready stays ready, a game in play comes back paused with the same body, food, score and seed and then plays step for step like the window that never stopped; over and won boards come back as they were; old snapshots open a new game |
| `shell_workspace_undo` | Editor and IDE undo and redo match uninterrupted edits and cursor/selection placement after restart; newest-step and shared text caps, old snapshots, and mismatched steps that clear history without changing text |
| `shell_workspace_undo_cursor` | each step's cursor and selection survive a restart in the Editor and the IDE; a step packed by an older build unpacks and undoes with no selection, and malformed cursor fields are rejected |
| `shell_workspace_line_numbers` | a restored Editor and IDE number their text as before a restart, with nothing about the gutter stored |
| `shell_workspace_byte_limit` | a Unicode image below the character caps but above the byte cap fails before writing; pointer, META and the recoverable files stay unchanged |
| `shell_workspace_session_order` | file records after a session are rejected even with a valid checksum; files and windows recover together; unsorted file records before the session remain legal |
| `shell_workspace_escapes` | all control escapes, spaces, backslashes and Unicode roundtrip; raw controls, raw directory spaces and noncanonical escapes reject the whole image; an unstorable vfs name cannot replace the commit |
| `shell_workspace_io_publication` | test-only I/O adapter checks partial and staged readback mismatches, failed generation and pointer renames, and uncertain pointer readbacks; META stays unchanged and reopening follows the actual pointer |
| `shell_workspace_io_open` | unlistable directory, file, file parent and invalid paths preserve the vfs and disable persistence; saves fail; reopening and empty-path opt-out clear the failure |
| `shell_workspace_environment` | eight isolated process environments pin explicit and empty overrides, HOME and USERPROFILE precedence and empty fallbacks, directory creation, no-store notice, disabled saves, and reopening from a prior store |
| `shell_workspace_notices` | boot notice survives successful saves; the latest failure, metadata warning or damaged move notice is appended after a pipe and replaced or cleared by the next save; fault clearing, retry ids and reopening |
| `shell_workspace_release` | all hold kinds preserve every byte through failed saves and release; the next save keeps the new and installed generations, renames bad or uncommitted files as damaged, and retains unknown names |
| `shell_workspace_ids` | partial, truncated, wrong-version and uncommitted files and pointer-only or META-only ids reserve numbers; retry skips its leftover, prunes staged files, keeps the installed backup and renames damaged or uncommitted files |
| `shell_workspace_tokens` | malformed pointer and META spellings, leading zeros, unknown generation names, nine-digit maximum and exhausted ids; ambiguous metadata never promotes a newer image |
| `shell_workspace_io_caps` | inclusive byte, text, path, entry and generation-name limits; size checks precede reads; pointer and META read limits; growth after the size check cannot bypass the UTF-8 byte cap |
| `shell_workspace_session_schema` | all eight app schemas, the optional first `S C` clipboard line (alone, with `S -`, with windows; not after a window, twice, empty, with a raw space, a bad escape or over 65,536), missing/extra/duplicate fields, bad values, packed-line limits, optional Editor/IDE history with strict record shape, numbers, lengths and shared caps, optional Paint history with strict canvas runs, step count and size cap, Snake's optional four-field board with strict cells, adjacency, food, state and seed, invalid headers (a window flag past 3) and checksum framing; 64 windows accepted, 65 rejected; invalid sessions recover files and windows atomically |
| `shell_workspace_maximized` | a maximized window is written at its old place with flag 2 (3 when also minimized), comes back maximized at the new desktop's size, and goes back to that place |
| `shell_workspace_recovery_apps` | nine recovery paths restore all seven apps, places and minimized state; Terminal output/history/draft/cursors, Files selection, unsaved Editor/IDE names and text, Notes, Clicker and Paint fields; first-frame rendering and empty undo/redo |
| `shell_workspace_defaults` | no store means no host files; an empty directory is the first run; one save writes `g1.m2ws`; reopening drops a memory-only change; `workspace_open("")` stops committing; workspace goldens use private temporary working directories, removed even on failure |
| `shell_workspace_roundtrip` | Terminal create, append and remove, a quoted name, Files rename, Editor save, IDE run, then a reopen; Notes and Clicker do not come back |
| `shell_workspace_files_paste` | Files' Ctrl+V and Ctrl+D sent as Ctrl and Cmd key events each commit, and a reopen of the store reads the pasted file and the duplicated folders back |
| `shell_workspace_find` | the Editor and IDE last find, its highlights and a case-insensitive search come back; a find still being typed does not; a query over 4,096 characters is left out; a bad find field rejects the generation |
| `shell_workspace_replace_find` | replace sets the last find, it comes back after a restart and F3 finds what is left; a replace prompt still open is not stored |
| `shell_workspace_faults` | each fault stage keeps the previous generation and says so; the Editor does not say `saved` |
| `shell_workspace_missing` | a readable pointer whose generation file is absent says missing and recovers the newest older image; a newer file or a partial is named and not installed; with nothing older, defaults; META is not rewritten and does not choose |
| `shell_workspace_meta` | a readable pointer ignores a garbage, CR, directory, or disagreeing META and does not rewrite it; the next save writes a fresh META, replacing an empty directory left in its place |
| `shell_workspace_corrupt` | hand-written wrong version, truncated, extra, `..`, duplicate, missing parent, CR, bad escape, NUL, bad pointers, a number that is text, an empty image, an uncommitted generation, a partial, too many names, a too-long path |
| `shell_workspace_chain` | a corrupt commit does not install a newer uncommitted file; partial or full-uncommitted then a retry keeps the previous commit through a later corruption; a torn pointer with `META` keeps that commit and ignores a newer file; a torn pointer with two files and no `META` holds; a wrong version and too many names are not overwritten; a failed open is not `saved`; an empty path is; IDE Ctrl+S persists and a fault does not say saved |
| `workspace_restart` | the same session across two processes, then a torn pointer and a fourth process; a private temporary store is removed after success |
| `shell_workspace_checksum` | a bound desktop saves and reloads a 20,000-emoji vfs file into a fresh desktop; compensating two-character edits and a swap are invalid and recover the older files and window with a visible notice |
| `shell_workspace_session` | a bound desktop restores windows, places, Terminal cwd and history, unsaved Editor text, Notes, Clicker, Paint cells, and an IDE buffer; a partial fault keeps the previous snapshot; a changed byte and a wrong version are not installed; a truncated commit falls back to the older one |
| `shell_workspace_ide_restore` | first restored IDE frame renders; every app has its init fields; diagnostics, Ctrl+E column, error-row click and highlight return; ordinary output, module errors and older line-only snapshots restore safely |
| `workspace_kill` | a second process is killed after writing a partial; the third process still has the committed file and window; the private temporary store is removed after success |

### Shared filesystem and fuzzing

| Test | What it covers |
|---|---|
| `shell_shared_desktops` | shared filesystem and Editor path across desktop maps |
| `shell_fuzz` | random input against the window model, checking invariants each step |
| `shell_apps_fuzz` | random Terminal commands with Files and Editor on the same filesystem |
| `shell_events_fuzz` | random input for all eight apps (their keys, find, replace, go-to, the Editor line keys, Files rename and the Terminal line keys among them, double and triple clicks, drags, clock ticks, Escape): nothing fails, lines fit, boxes stay in the window, and the Editor and IDE cursor and selection stay in their text |
