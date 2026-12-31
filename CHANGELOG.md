# Changelog

## 2.1.0 (2026-12-31)

- A second look, Blood: View, Blood Look. It's remembered.
- It moves: the cursor leaves ghosts behind, tabs glide, marks pop, and Blood runs down the window. The Mac's
  Reduce Motion turns that off, and nothing of it holds up a key.
- When a shell can't start, the window says so. Return tries again.
- Closing a tab ends what a closing window ends and no more. Jobs left running on purpose go on, and a shell
  that takes long to end isn't cut short.
- ^C and the like work on keyboards with other alphabets. Option and shift together, F13 to F20, Clear and the
  menu key do what they should.
- Nothing reaches a shell while a question is open, and a paste can't end up in another shell.
- Links and lines are followed past the edge of what's on show. Words of wide letters are picked whole.
- A cleared screen takes its marks along. `exec zsh` isn't a command that runs forever.

## 2.0.0 (2026-12-31)

Built again from the idea, in Blood. The 1.x line was a fork of Ghostty with a Swift shell around it.

- One window with tabs and split panes, in the Relay look.
- A mark beside every command says how it went (zsh). Click it to select what the command printed, ⇧⌘C to copy the last output, ⌘↑ and ⌘↓ to go from command to command.
- The line at the bottom says where you are and how long the last command took.
- Find with a count, links on ⌘-click that show where they go first, files dropped as quoted paths.
- Pasting several lines asks first, unless the program can take them safely.
- Closing or quitting asks only when a command still runs.
- Other apps can't read the keyboard while a password is asked for.
- Input methods and VoiceOver work with the text.

Gone: tube shaders, phosphors, sounds, solar switching, telemetry, the error adviser, fleet lists, broadcast, decks, the URL scheme and scripting.
