# NoPop Tile Trio (Android)

A family-friendly triple tile-match puzzle for Android: tap uncovered tiles
from a layered pile into a 7-slot tray, match three of a kind to clear them,
and clear all **30 levels across 3 tile themes**. Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Tile Trio is part of the NoPop family; every NoPop title keeps this promise.

## Features

- **30 levels in 3 themes** (10 levels each). Tiles are stacked in overlapping
  layers; only bright, uncovered tiles can be tapped. Tapped tiles hop into
  the tray and group with their kind; three of a kind clear. Clear every tile
  to win — fill all 7 tray slots and the level ends (retry freely, no lives
  or energy timers). Finish a level to unlock the next; locked levels are
  greyed out with a lock. Each level earns up to ★★★ (★★★ for no undos or
  hints), and progress, stars and the mute setting are saved on-device.

  | Levels | Theme | Tiles | Layers | Tile kinds |
  |---|---|---|---|---|
  | 1–10 | Food Feast | 18–39 | 2–3 | 4–6 |
  | 11–20 | Animal Friends | 42–66 | 3–4 | 6–8 |
  | 21–30 | Space Voyage | 69–90 | 4–5 | 9–10 |

- **Guaranteed solvable**: every level can always be finished — it is a
  puzzle, not luck.
- **Forgiving by design**: undo is free and unlimited (even after the tray
  fills), hints are free, covered tiles just shake when tapped, and there is
  no timer.
- **Accessible tiles**: every tile kind has a distinct picture, name and
  border colour, and covered tiles are visibly dimmed, so free tiles are
  obvious at a glance.
- **Look & feel**: glossy tiles that fly into the tray, themed backgrounds, a
  menu and level select with stars and locks, and a small
  dimmed corner HUD (level, tiles left) — no popups in the middle of the
  screen during play. The pause screen only appears when you tap pause;
  win/lose screens appear only after the level ends.
- **Touch-first**: tap to play, no zoom / scroll / pull-to-refresh, haptic
  feedback, synthesized Web Audio sounds with a mute toggle (no audio files).

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

## Install

Copy `TileTrio-v1.0.apk` to the phone and open it. Android may ask you to allow installs from your file manager/browser once.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or pick any
   unlocked level from **Levels**.
2. Tap a bright tile that is not covered by another tile. It hops into the
   tray at the bottom and groups with tiles of the same kind.
3. Three of a kind in the tray clear away. Clear every tile to win.
4. If all 7 tray slots fill without a match, the level ends — undo the last
   move or try again. Use **Hint** whenever you are stuck; both are free, but
   using them costs stars.
