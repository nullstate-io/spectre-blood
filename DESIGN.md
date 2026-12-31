# Spectre in Blood: the design

Spectre is a terminal. You type to a shell, it answers, and you can always find what you ran and how it
went. Everything else the old Spectre did (tube shaders, three phosphors, sounds, GPU telemetry, a model
that explains errors, fleet lists, broadcast, decks, a URL scheme, scripting) is not a terminal, so it
isn't here.

## What the person sees and does

One ink window. A strip on top holds the tabs. Under it is the shell. A thin rail to the left of the text
has one mark for each command: acid when it worked, rose when it failed. Click a mark to select what that
command printed. A line at the bottom says where you are and how the last command went, and it turns into
the search field, the paste question or the "shell ended" note when one of those is needed.

## State

```
App      { tabs, at }                    there is always a tab, or the app quits
Tab      { term, life, strip, trail }
Life     Running | Ended { status }
Strip    Status | Find { needle, hits, at } | Paste { text, lines }     one thing at a time
Job      Idle | Running { since } | Done { status, took }               from the shell's own marks
```

`Strip` is one enum, so a search field and a paste question can't both want the keyboard.

## What comes in

| From | Becomes |
|---|---|
| the shell | bytes, fed to `vt` |
| the Mac | `mac.Event`, once, in `mac.next` |
| a key | `Act` (ours, always with ⌘) or bytes for the shell, in `keys.blood` |
| the layout | `Place`: which part of the window a point is in |

## What runs at the same time

Nothing. There is one thread and one place it sleeps: `mac.next`. The pointer, a key, a menu, a shell that
printed something and a deadline all end that sleep. A shell is read until it has nothing more to say or
its share of the frame is used, so a flood of output can't hold up a key press. Nothing polls and nothing
is redrawn on a timer.

## Drawing

We draw in plain memory. Each row of the window has a fingerprint made from everything that decides how it
looks. A row is painted only when its fingerprint differs from the one already in that buffer. Two buffers
are shared with the window server and swapped, so nothing is copied. Letters come from Core Text once and
are kept as small pictures.

## What it stands on

| Package | For |
|---|---|
| `std` | the language's library |
| `vt` (Blood's) | what the shell's bytes mean. Complete, tested, pure Blood |
| `pty` (Blood's) | starting a shell. Contains one C file, because `fork` needs it |
| `mac` (ours) | the window, keys, letters and the clipboard, through Apple's frameworks |

No third-party code, no helper programs, no Objective-C of ours.

## Budget

Program under 2 MB. At rest under 60 MB with one tab in a 900 by 565 window. No processor time when idle.

## Look

Relay. Ink ground, paper text, square corners, one-pixel rules, Berkeley Mono, acid for what's chosen or
went well. State is always a word or a shape as well as a color. No artwork behind the text: Ian had it
removed from Terminal.
