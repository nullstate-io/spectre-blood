# Spectre

A terminal for the Mac, written in Blood. `DESIGN.md` says what it is and why.

## Build

```sh
blood pkg fetch
blood test
blood build spectre.main --opt z --lto full --strip-blame -o build/spectre
blood build spectre.pack.main -o build/pack && ./build/pack
codesign --force --options runtime --sign "Apple Development" build/Spectre.app
```

`pack` puts the app together and draws its icon. The version is in `VERSION` and `spectre/main.blood`; a
test holds them together. The font is Berkeley Mono when the Mac has it, Menlo when it doesn't. It isn't
in the repo or in the app.

## Try it without touching the screen

`spectre.rehearse.main` is the real app with a real shell, kept behind every window and played by its
arguments. `shot` prints the window's number and waits for a line, so a picture can be taken:

```sh
blood build spectre.rehearse.main -o build/rehearse
./build/rehearse 'ls' '<return>' wait:300 '<cmd+d>' shot      # then: screencapture -x -o -l NUMBER a.png
```

## What it weighs

MEASURES

## Not there

- Pictures inside the terminal (Kitty and Sixel). The bytes are understood and nothing is drawn.
- Marks beside commands in shells other than zsh, unless the shell sends OSC 133 by itself.
- Find doesn't see a word that is cut in two by the end of a line.
- Settings. The size of the letters is remembered; the rest is as it is.
