# M0N0LITH-2 backlog

The desktop milestone covers the SDL shell, the eight apps, and their shared workspace. These additions build on that milestone and use the pinned Relic host.

1. **Save As in Editor and IDE (done, #68).** Done when a buffer can be saved to a new VFS path, existing targets require confirmation, and later saves and workspace recovery use the new path.
2. **IDE output scrollback (done, #70).** Done when a user can browse the retained output with the keyboard and mouse and still reach diagnostics and the active input prompt.
3. **Filter names in Files (done, #69).** Done when typing a substring narrows the current folder's rows, visible files can still be opened, and clearing the filter brings back the folder listing.
4. **Select text in the Terminal prompt (done, #71).** Done when Shift with cursor keys selects command text, copy and cut work with the desktop clipboard, and typing or pasting replaces the selection.
5. **Open recent documents (done, #92).** Done when the Editor and IDE offer a short list of recently opened VFS files that survives a restart and uses the unsaved-change confirmation.
6. **Show hidden entries on demand in Files (done, #72).** Done when a shortcut toggles dot-prefixed names, keeps the selected row when possible, and restores the preference for the window.
7. **Export a VFS file list from Terminal (done, #73).** Done when one command writes a sorted, relative file manifest for a chosen folder and reports when it cannot write the destination.
8. **Crop a Paint picture (done, #74).** Done when a rectangular selection can be cropped into the upper left of the canvas and the original picture can be brought back with one Undo.
9. **Search within the Start menu (done, #76).** Done when keyboard input filters app names, arrow keys move through matches, Return opens the selected app, and Escape clears or closes the menu.
10. **Preview text in Files (done, #77).** Done when a shortcut shows the selected text file with bounded output and closing the preview returns to the same folder and selection.
11. **Terminal aliases survive a restart (done, #80).** Done when aliases defined in a Terminal are still defined after a workspace restart.
12. **Files sort cycles name, size, type (done, #81).** Done when Ctrl+S cycles name, size, type (by extension, then name), and back to name, keeping the selected name.
13. **Notes save to file with Ctrl+S (done, #82).** Done when Ctrl+S in Notes writes the line to `/home/notes.txt` and the heading says it was saved until the next edit.
14. **Clicker statistics (done, #83).** Done when pressing `s` in Clicker swaps the second line to show total clicks and peak count, pressing `s` again swaps back, and total and peak survive a workspace restart.
15. **Paint fill whole canvas with `a` (done, #79).** Done when pressing `a` in Paint fills every cell with the current color (or white with the eraser), as one undo step.
16. **Snake speed setting (keys 1, 2, 3) (done, #78).** Done when pressing 1, 2 or 3 in Snake sets slow, normal or fast speed, shown in the help line, and the setting survives a restart.
17. **Editor word count (Ctrl+Shift+C) (done, #84).** Done when Ctrl+Shift+C in the Editor shows `words N, chars M` in the title until the next edit or cursor move.
18. **Snake wrap mode (`v` toggles) (done, #85).** Done when pressing `v` in Snake toggles wrap mode, where the snake reappears on the opposite edge instead of dying on a wall, and the mode survives a restart.
19. **Files recursive search (Ctrl+Shift+F) (done, #86).** Done when Ctrl+Shift+F in Files opens a search prompt; Return lists every matching file under the current folder with its relative path, and opening a row opens that file.
20. **Terminal shell variables (`set`, `unset`, `env`, `$NAME`) (done, #87).** Done when `set NAME=value` stores a variable, `$NAME` in later commands expands to it, `unset NAME` removes it, and `env` lists them.
21. **IDE replay last run's input (Ctrl+Shift+R) (done, #90).** Done when Ctrl+Shift+R reruns the program feeding it the exact input lines the last run consumed, with no typing.
22. **+N overflow list keyboard navigation (done, #88).** Done when with the +N list open, Up/Down move a marked row and Return restores that window, and the marked row is drawn highlighted.
23. **Find and replace in Editor and IDE (done, #93).** Done when Ctrl+F and Ctrl+H work in both with a prompt cursor, match counts and wrap in the title, case handling, replace one and replace all as one undo step each, and the IDE output pane is left alone while no run is waiting.
24. **Go to line in Editor and IDE (done, #94).** Done when Ctrl+G works in both with a prompt cursor, line and line:column forms, clamp notes in the title, invalid input waiting in the prompt, Esc restoring cursor and selection, Shift+Return extending the selection, and the IDE output pane left alone while no run is waiting.
25. **Undo and redo cover every edit in Editor and IDE (done, #95).** Done when every document edit is one undo step (typing and deletes one a press, the last 500 kept), undo and redo restore the cursor and selection, changing nothing is not an edit and keeps redo, a new edit clears redo while moving, finding, going to a line and saving keep it, dirty follows the text after undo to the saved state, prompt edits stay out of document undo, and the IDE shares all of it, comment toggle and waiting input line included.
26. **Line numbers in Editor and IDE (done, #96).** Done when every logical line is numbered in a gutter that is always on, as wide as the last line's number, with the cursor's line marked, the text cut to the columns left of it, selection, find and error marks clear of the numbers, a gutter click selecting the line, and the IDE output pane and recent list unnumbered.
27. **Auto-indent in Editor and IDE (done, #97).** Done when Return keeps the line's whitespace and, in code, adds a level after a block opener or an unclosed bracket (a one-line fun getting none), an else or catch at the body's level dedents to its match, a closing bracket alone on its line dedents to its opener, Return on a blank indented line steps out a level, tabs in a file are one indent unit, every indent or dedent is one undo step, and prompts and a waiting IDE run are untouched.
28. **Tabs in the Editor (done, #98).** Done when one Editor window keeps several files open in a tab strip in the title, each tab with its own buffer, path, cursor, selection, undo, dirty marker and find state, switching by click and keyboard, opening a file or a recent document into its tab or a new one with no duplicates, a new untitled tab, closing a tab asking first when unsaved, overflow behind +N, and the tabs surviving a restart in a backward-compatible snapshot; the IDE unchanged.

29. **Inline Relic diagnostics in the Editor (done, #99).** Done when a `.relic` file in the Editor, and the IDE buffer whatever its name, is syntax-checked as it is typed with the list a run reports, error lines marked `!` in the gutter and highlighted, `!N line:column message` in the title, Alt+Down and Alt+Up stepping through the errors and Ctrl+E to the first, plain text and untitled tabs left alone, each tab with its own diagnostics, a size cap past which the title says `too large to check`, and the IDE output pane left as the last run's.

## Uplink: rollback netcode demo

Uplink is a top-down arena shooter for 2 to 4 players over the network, written in Relic. It uses peer-to-peer rollback netcode (GGPO style) over UDP with our own reliability and sequencing layer. Item 1, UDP sockets in Relic's standard library, is tracked in the Relic repo backlog. M0N0LITH-2 pins Relic as a submodule, so the pin moves to a Relic version with UDP before Uplink networking starts. Numbering below follows the plan, so item 2 is first here.

2. **Design doc (done, #91).** Plain-English explanation of rollback, input delay and the packet format. Done when the design doc explains one rollback in pictures or steps.
3. **Packet format (done, #91).** Header with sequence number, ack and ack bitfield. Done when encoding then decoding a packet round-trips.
4. **Reliability and sequencing layer.** Resends unacked packets, drops duplicates, tracks order. Done when with dropped packets, all inputs still arrive, and duplicates are ignored.
5. **Deterministic arena simulation.** Fixed tick, fixed-point positions, seeded random numbers. Done when the same inputs give identical state on every run.
6. **Arena gameplay.** Movement, shooting, hit detection and score for 2 to 4 players. Done when players move, shoot and score hits in a local game.
7. **State save and load.** Snapshot of the whole game state for each frame. Done when save then load restores positions, bullets and scores exactly.
8. **Input delay.** Holds local input a few frames so remote input has time to arrive. Done when local input applies after the set delay, and the delay is adjustable.
9. **Rollback and resimulation.** Rewinds to the frame of a late input and replays forward. Done when a late input gives the same state as if it had arrived on time.
10. **2-player peer-to-peer session.** Two peers exchange inputs and stay in sync. Done when two processes stay in sync with simulated delay.
11. **3 and 4 player sessions.** Mesh of peers, rollback when any peer's input is late. Done when four processes stay in sync.
12. **Lag and packet-loss simulator.** Adds chosen delay, jitter and loss to packets. Done when demo settings show the game staying playable under lag and loss.
13. **Desync detection.** Peers swap state checksums and report mismatches. Done when a forced mismatch is reported.
14. **Rollback stats overlay.** Shows ping, rollback frames and input delay on screen. Done when the overlay numbers change as the simulator settings change.
15. **Docs and demo.** README, controls, demo steps. Done when a new reader can start a 2-player game from the README.
