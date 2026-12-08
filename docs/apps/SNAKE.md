# Snake

The game. Its window is 210 by 170: a score line, a help line, and a board of 24 by 16 cells, each 8 pixels square.

## Playing

- An arrow key or W, A, S, D starts the game and turns the snake. It cannot turn straight back. Two turns pressed within one step both count, one step each, so a quick U-turn works. Capital letters (Shift or Caps Lock) work the same.
- The snake moves one cell a step: every 150 ms at first, 5 ms quicker for each food eaten, down to 70 ms.
- Keys 1, 2 and 3 set slow, normal and fast speed: 220 ms, 150 ms and 90 ms a step at first, each 5 ms quicker for each food eaten, down to 70 ms. The keys work in a ready, paused or playing game and never start one. The help line names the speed when it is not normal, and the setting survives a restart.
- Eating the red food makes it one cell longer. New food goes on a free cell.
- Running into a wall or into itself ends the game, with the snake left where it was, unless wrap mode is on. Filling the whole board wins.
- V toggles wrap mode: the snake reappears on the opposite edge instead of dying on a wall, and the help line says `wrap` while it is on. Wrapping into its own body still ends the game. A new game keeps the mode, and it survives a restart.
- Space or P pauses and goes on (either also starts a new game). R or Return starts again after a game ends, and N starts a new game at any time, giving up the one going on (its score still counts for the best if it beat it).
- The best score is saved in `/home/snake-best.txt` in the desktop's files (one whole number) whenever it is beaten, and read when a Snake window opens and when a new game starts, so two Snake windows share it. A file that holds no whole number counts as 0. With a workspace open, that file is committed with the other files. The score line's second row becomes the save failure when the commit fails. Without a workspace it is still gone when the process ends.
- With a workspace open, the board is in the window snapshot too: the snake, the food and the score come back in a new process. A game that was moving comes back paused (`paused: space to go on`), and a game that was over or won comes back that way. Turns pressed since the last step are not kept. See [Workspace recovery](../workspace-recovery.md).

The score line reads `Snake  score N  best M`. The help line says what to press next.

## Design calls

- The game moves only on the clock of its own window: `desktop.relic` calls `wm.tick(d, graphics.ticks())` every frame, and only the focused window's app gets it. Another window on top, or a minimized Snake, pauses it without a key.
- After a pause or a slow frame the beat starts again instead of catching up, so the snake never jumps several cells at once.
- Food comes from a small seeded generator mixed with the clock when a game starts, so a test can replay a game exactly.
- Walls end the game when wrap mode is off; with wrap on, the snake reappears on the opposite edge instead.
- Parked with the Nov 7 2026 acceptance, not scheduled: levels or obstacles, and sound.

Tests: the `shell_snake*` goldens, and `shell_events_fuzz` for random input (see [the test list](../TESTING.md)).
