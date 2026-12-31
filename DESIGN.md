# Spectre Terminal in Blood: the design

Spectre Terminal is a terminal. You type to a shell, it answers, and you can always find what you ran and how it
went. Everything else the old Spectre did (tube shaders, three phosphors, sounds, GPU telemetry, a model
that explains errors, fleet lists, broadcast, decks, a URL scheme, scripting) is not a terminal, so it
isn't here.

## What the person sees and does

One ink window. A strip on top holds the tabs. Under it are the shells: one, or several side by side. A
thin rail to the left of the text has one mark for each command: an acid square when it worked, a rose
cross when it failed, a hollow square when nobody knows yet. Click a mark to select what that command
printed. A line at the bottom says where you are and how the last command went. It turns into the search
field, the paste question or the "still running" question when one of those is needed.

## State

```
App      { tabs, at, panes, bar, grip }      there is always a tab, or the app quits
Tab      { tree, focus }
Tree     One(pane) | Two { across, part, a, b }
Pane     { term, shell, life, job, ... }
Life     Running | Ended { status }
Job      Idle | Running { since } | Done { status, took }            from the shell's own marks
Bar      Status | Find { ... } | Paste { ... } | Sure { ... } | Update   one thing at a time
Fresh    Nothing | Asking | Newest | Out | Getting | Ready | Failed      what's known about a newer version
Grip     Nothing | Text | Seam | ...                                 what the pointer has hold of
```

`Bar` is one enum, so a search field and a paste question can't both want the keyboard. The app never
touches the Mac: it asks two services, `Shells` and `Desk`. Tests give it their own.

## What comes in

| From | Becomes |
|---|---|
| the shell | bytes, fed to `vt` |
| the Mac | `mac.Event`, once, in `mac.next` |
| a key | `Act` (ours, always with ⌘) or bytes for the shell, in `keys.blood` |
| the size of the window | `Places`: where the strip, the tabs, the panes and the seams are |

## What runs at the same time

Nothing. There is one thread and one place it sleeps: `mac.next`. The pointer, a key, a menu, a shell that
printed something and a deadline all end that sleep. A shell is read until it has nothing more to say or
its share of the frame is used, so a flood of output can't hold up a key press. Nothing polls and nothing
is redrawn on a timer.

## A newer version

It looks when the app opens or comes to the front, if a day has gone by, so there's no timer. News is a word in
the line at the bottom and never a question by itself: Return belongs to the shell until someone clicks the
word. The web part is Apple's (`NSURLSession`, no cookies, no cache). GitHub is believed about nothing but the
number. The zip is read by our own reader, which refuses all of it when anything is odd, into a new folder on
the same disk. There the Mac says whether it's whole, notarized and signed by us for this app, and its own
papers have to give the number that was promised, which has to be higher than ours. Then the two apps trade
places in one step, so there's no moment without one, and the old one is removed. The app that's open goes on.
Nobody is made to restart.

## Drawing

We draw in plain memory. Each row of the window has a fingerprint made from everything that decides how it
looks. A row is painted only when its fingerprint differs from the one already in that buffer. Up to three
pictures are shared with the window server and take turns, so nothing is copied. Letters come from Core Text once and
are kept as small pictures.

## What it stands on

| Package | For |
|---|---|
| `std` | the language's library |
| `vt` (Blood's) | what the shell's bytes mean. Complete, tested, pure Blood |
| `pty` (Blood's) | starting a shell. Contains one C file, because `fork` needs it |
| `motion` (Blood's) | the springs and curves of what moves |
| `mac` (ours) | the window, keys, letters and the clipboard, through Apple's frameworks |

No helper programs, no Objective-C of ours, and no third-party code but what is inside Blood's own
library. Its notices are in `notices/` and go into the app.

## Budget

Program under 2 MB. At rest under 60 MB with one tab in a 900 by 565 window. The README has what it came
to. No processor time when idle.

## Look

Two looks, Relay and Blood, that share everything but their colors. Relay: ink ground, paper text, square corners, one-pixel rules, Berkeley Mono, acid for what's chosen or
went well. State is always a word or a shape as well as a color. No artwork behind the text: the owner had it
removed from Terminal.

## What moves

Motion says what changed and never holds anything up. The cursor is at once where it belongs, and three ghosts
come after it, thinner and fainter, as in the icon. They only follow a jump the person made with a key, so a
program that prints leaves none. The chosen tab glides, the line over the pane with the keyboard and the word
below grow into place, and a mark pops when its command is over. A new look comes down from the top; Blood
runs. All of it is over within a second, then nothing is drawn. Reduce Motion turns it off. The springs are
Blood's own `motion` package.
