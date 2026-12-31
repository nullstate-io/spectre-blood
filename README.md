# Spectre Terminal

A small, free terminal for the Mac, written in [Blood](https://github.com/anomalyco/blood). `DESIGN.md`
says what it is and why.

![Spectre Terminal in the Relay look](pictures/relay.png)
![The Blood look running down over it](pictures/pour.png)
![Spectre Terminal in the Blood look](pictures/blood.png)

- Tabs, splits and Find.
- A mark beside each command says if it worked (zsh). ⇧⌘C copies what the last one printed.
- It asks before a paste that would run something, and before closing what's still running.
- A link shows where it goes before it opens.
- Two looks, Relay and Blood, in the View menu. The cursor leaves ghosts behind. The Mac's Reduce Motion
  setting keeps everything still.
- No account, no telemetry. Once a day it asks GitHub if there's a newer version, and says nothing about you
  or your Mac but what every visit to a web page does. Check Every Day in the app's menu turns that off.

## Get it

Download the zip from Releases, open it, and drag Spectre Terminal into Applications. It needs a Mac with Apple
silicon. It's built for macOS 15 and later, and has only been run on macOS 27.

When there's a newer version, a word at the bottom left says so. Click it and press Return: it's put in place
while your shells go on, and opens the next time or when you choose to restart. Version 2.1.0 and older don't
have this and have to be replaced by hand once; 2.1.0 is called Spectre, so throw that one away.

## Build

This needs [Blood](https://github.com/anomalyco/blood) 0.0.28 and Xcode's command line tools.

```sh
blood pkg fetch
blood test
blood build spectre.main --opt z --lto full --strip-blame -o build/spectre
blood build spectre.pack.main -o build/pack && ./build/pack
codesign --force --options runtime --entitlements build/may.plist --sign - 'build/Spectre Terminal.app'
```

`--sign -` is enough for the Mac it was built on. With a certificate of your own, name that instead, and
macOS remembers what you allowed from one build to the next.

## Release

Xcode's own sign-in does the signing and the sending, so the release certificate doesn't have to be on
this Mac. Use `export.plist` in place of `upload.plist` to sign without sending. `TEAM` in
`spectre/pack.blood` is ours; put in your own.

```sh
ditto 'build/Spectre Terminal.app' 'build/Spectre.xcarchive/Products/Applications/Spectre Terminal.app'
xcodebuild -exportArchive -archivePath build/Spectre.xcarchive -exportOptionsPlist build/upload.plist -exportPath build/sent -allowProvisioningUpdates
xcodebuild -exportNotarizedApp -archivePath build/Spectre.xcarchive -exportPath build/release      # once Apple is done
ditto -c -k --keepParent 'build/release/Spectre Terminal.app' build/zip/Spectre-Terminal-VERSION.zip
```

The release on GitHub is called `vVERSION` and holds that zip under exactly that name. As soon as it's the
latest one, every copy finds it within a day. A copy only takes a version with a higher number, signed by
`TEAM` and notarized (`OURS` in `spectre/fresh.blood`); a fork puts its own team and address there.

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
| Program | 0.9 MB |
| Memory at rest, one tab, 900 by 565 | 28 MB |
| The same after asking GitHub for a newer version | 9 MB more, until it's closed |
| Processor time in 20 idle seconds | 0.01 s |
| Printing 62 MB of colored text (in the rehearsal) | 0.7 s, 93 MB of memory afterwards |

## Not there

- Pictures inside the terminal (Kitty and Sixel). The bytes are understood and nothing is drawn.
- Marks beside commands in shells other than zsh, unless the shell sends OSC 133 by itself.
- Find doesn't see a word that is cut in two by the end of a line, and ignores capitals only from A to Z.
  Once the history is full (48 MB), its marks drift while more is printed; Return looks again.
- Settings. The size of the letters and the look are remembered; the rest is as it is.

- Colors for programs that ask through `ssh`, `sudo`, `tmux` or another shell. The answer would reach a
  prompt just as well, and a file that's shown can ask too. A program that passes a line on and isn't on
  the list in `spectre/shell.blood` still gets them.

## License

MIT, see `LICENSE`. Blood's own library is part of the program; its notices are in `notices/`.
