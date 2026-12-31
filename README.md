# Spectre

A terminal for the Mac, written in Blood. `DESIGN.md` says what it is and why.

## Build

```sh
blood pkg fetch
blood test
blood build spectre.main --opt z --lto full --strip-blame -o build/spectre
blood build spectre.pack.main -o build/pack && ./build/pack
codesign --force --options runtime --entitlements build/may.plist --sign "Apple Development" build/Spectre.app
```

## Release

Xcode's own sign-in does the signing and the sending, so the release certificate doesn't have to be on
this Mac. Use `export.plist` in place of `upload.plist` to sign without sending.

```sh
ditto build/Spectre.app build/Spectre.xcarchive/Products/Applications/Spectre.app
xcodebuild -exportArchive -archivePath build/Spectre.xcarchive -exportOptionsPlist build/upload.plist -exportPath build/sent -allowProvisioningUpdates
xcodebuild -exportNotarizedApp -archivePath build/Spectre.xcarchive -exportPath build/release      # once Apple is done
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

Measured on 2026-12-31 on an M5 Max, in the installed app unless it says otherwise:

| | |
|---|---|
| Program | 857 KB |
| Memory at rest, one tab, 900 by 565 | 28 MB |
| Processor time in 20 idle seconds | 0.01 s |
| Printing 62 MB of colored text (in the rehearsal) | 0.6 s, 93 MB of memory afterwards |

## Not there

- Pictures inside the terminal (Kitty and Sixel). The bytes are understood and nothing is drawn.
- Marks beside commands in shells other than zsh, unless the shell sends OSC 133 by itself.
- Find doesn't see a word that is cut in two by the end of a line.
- Settings. The size of the letters is remembered; the rest is as it is.
