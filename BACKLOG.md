# M0N0LITH-2 backlog

The desktop milestone covers the SDL shell, the eight apps, and their shared workspace. These additions build on that milestone and use the pinned Relic host.

1. **Save As in Editor and IDE.** Done when a buffer can be saved to a new VFS path, existing targets require confirmation, and later saves and workspace recovery use the new path.
2. **IDE output scrollback.** Done when a user can browse the retained output with the keyboard and mouse and still reach diagnostics and the active input prompt.
3. **Filter names in Files.** Done when typing a substring narrows the current folder's rows, visible files can still be opened, and clearing the filter brings back the folder listing.
4. **Select text in the Terminal prompt.** Done when Shift with cursor keys selects command text, copy and cut work with the desktop clipboard, and typing or pasting replaces the selection.
5. **Open recent documents.** Done when the Editor and IDE offer a short list of recently opened VFS files that survives a restart and uses the unsaved-change confirmation.
6. **Show hidden entries on demand in Files.** Done when a shortcut toggles dot-prefixed names, keeps the selected row when possible, and restores the preference for the window.
7. **Export a VFS file list from Terminal.** Done when one command writes a sorted, relative file manifest for a chosen folder and reports when it cannot write the destination.
8. **Crop a Paint picture.** Done when a rectangular selection can be cropped into the upper left of the canvas and the original picture can be brought back with one Undo.
9. **Search within the Start menu.** Done when keyboard input filters app names, arrow keys move through matches, Return opens the selected app, and Escape clears or closes the menu.
10. **Preview text in Files.** Done when a shortcut shows the selected text file with bounded output and closing the preview returns to the same folder and selection.
11. **Terminal aliases survive a restart.** Done when aliases defined in a Terminal are still defined after a workspace restart.
12. **Files sort cycles name, size, type.** Done when Ctrl+S cycles name, size, type (by extension, then name), and back to name, keeping the selected name.
13. **Notes save to file with Ctrl+S.** Done when Ctrl+S in Notes writes the line to `/home/notes.txt` and the heading says it was saved until the next edit.
14. **Clicker statistics.** Done when pressing `s` in Clicker swaps the second line to show total clicks and peak count, pressing `s` again swaps back, and total and peak survive a workspace restart.
15. **Paint fill whole canvas with `a`.** Done when pressing `a` in Paint fills every cell with the current color (or white with the eraser), as one undo step.
16. **Snake speed setting (keys 1, 2, 3).** Done when pressing 1, 2 or 3 in Snake sets slow, normal or fast speed, shown in the help line, and the setting survives a restart.
17. **Editor word count (Ctrl+Shift+C).** Done when Ctrl+Shift+C in the Editor shows `words N, chars M` in the title until the next edit or cursor move.
18. **Snake wrap mode (`v` toggles).** Done when pressing `v` in Snake toggles wrap mode, where the snake reappears on the opposite edge instead of dying on a wall, and the mode survives a restart.
19. **Files recursive search (Ctrl+Shift+F).** Done when Ctrl+Shift+F in Files opens a search prompt; Return lists every matching file under the current folder with its relative path, and opening a row opens that file.
20. **Terminal shell variables (`set`, `unset`, `env`, `$NAME`).** Done when `set NAME=value` stores a variable, `$NAME` in later commands expands to it, `unset NAME` removes it, and `env` lists them.
21. **IDE replay last run's input (Ctrl+Shift+R).** Done when Ctrl+Shift+R reruns the program feeding it the exact input lines the last run consumed, with no typing.
22. **+N overflow list keyboard navigation.** Done when with the +N list open, Up/Down move a marked row and Return restores that window, and the marked row is drawn highlighted.
