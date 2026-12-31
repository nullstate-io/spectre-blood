# Gaps and rough spots in Blood 0.0.28

Met while building Spectre on macOS. Nothing here has been posted anywhere.

1. **`vt`: `Terminal.grapheme_at` is empty for ordinary letters.** It answers only for cells that hold
   several scalars, so a renderer that asks it for `é` draws nothing. `letter_at` in `spectre/pane.blood`
   asks the cell first. A sentence in its doc comment would do.
2. **`pty`: no way to set the line's flags.** `IUTF8` is off, so deleting `é` in a program without a line
   editor leaves half of it behind. `mac.whole_letters` calls `tcsetattr` itself.
3. **`match mut` isn't there**, so changing something deep in a tree means building the tree again
   (`Tree.pulled`).
4. **`blood guide` with no reader on the other end hangs** in a shell without a terminal. The files under
   `share/guide` say the same.
