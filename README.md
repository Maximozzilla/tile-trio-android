# NoPop Tile Trio (Android)

A family-friendly triple tile-match puzzle for Android: tap uncovered tiles
from a layered pile into a 7-slot tray, match three of a kind to clear them,
and clear all **30 levels across 3 tile themes**. Built as a tiny native Java
WebView wrapper around a single self-contained HTML5 game
(`app/src/main/assets/index.html`) — no dependencies, no downloads, works
fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Tile Trio is part of the NoPop family; every NoPop title keeps this promise.

Version 1.0 · minSdk 24 · targetSdk 34 · package `com.minhas.tiletrio`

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

- **Guaranteed solvable**: levels are generated deterministically from a seed,
  with tile kinds assigned along a known-good removal order (top layer first,
  triples interleaved so the tray never overflows). Every level can always be
  finished — it is a puzzle, not luck.
- **Forgiving by design**: undo is free and unlimited (even after the tray
  fills), hints are free, covered tiles just shake when tapped, and there is
  no timer.
- **Accessible tiles**: every tile kind has a distinct picture, name and
  border colour, and covered tiles are visibly dimmed, so free tiles are
  obvious at a glance.
- **Look & feel**: glossy tiles that fly into the tray, themed backgrounds, a
  Play-Store-style menu and level select with stars and locks, and a small
  dimmed corner HUD (level, tiles left) — no popups in the middle of the
  screen during play. The pause screen only appears when you tap pause;
  win/lose screens appear only after the level ends.
- **Touch-first**: tap to play, no zoom / scroll / pull-to-refresh, haptic
  feedback, synthesized Web Audio sounds with a mute toggle (no audio files).

## Project layout

```
tile-trio-android/
├── README.md
├── .gitignore
├── build-apk.sh                  # command-line build (no Gradle needed)
└── app/src/main/
    ├── AndroidManifest.xml       # package com.minhas.tiletrio, v1.0 (code 1)
    ├── assets/index.html         # the whole game (HTML/CSS/JS, no dependencies)
    ├── java/com/minhas/tiletrio/MainActivity.java   # WebView wrapper
    └── res/mipmap-*/ic_launcher.png
```

## Build the APK

No Gradle/Android Studio required — just a JDK 17 and Android SDK
build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk   # contains build-tools/34.0.0 and platforms/android-34
./build-apk.sh
# -> build/TileTrio-v1.0.apk
```

The script compiles resources with `aapt2`, compiles the Java source with
`javac`, dexes with `d8`, packages with `aapt2 link`, zipaligns, and signs.
By default it creates/uses a **local debug keystore** (`debug.keystore`,
git-ignored — never commit it) so the APK can be sideloaded. For a release
build, point `KEYSTORE`, `KEY_ALIAS`, `KEYSTORE_PASS` and `KEY_PASS` at your
own release keystore:

```bash
KEYSTORE=~/release.keystore KEY_ALIAS=myalias \
KEYSTORE_PASS=... KEY_PASS=... ./build-apk.sh
```

Alternatively, open the folder in Android Studio and import `app/` as a
module, or just open `app/src/main/assets/index.html` in any browser to
play/test the game without building.

## Install

Copy `TileTrio-v1.0.apk` to the phone and open it. Because it is
debug-signed (sideload build), Android will ask you to allow installs from
your file manager/browser once. It installs alongside the other NoPop games
(each has its own package name).

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or pick any
   unlocked level from **Levels**.
2. Tap a bright tile that is not covered by another tile. It hops into the
   tray at the bottom and groups with tiles of the same kind.
3. Three of a kind in the tray clear away. Clear every tile to win.
4. If all 7 tray slots fill without a match, the level ends — undo the last
   move or try again. Use **Hint** whenever you are stuck; both are free, but
   using them costs stars.

## Notes

- All names, art, themes and level layouts in Tile Trio are original; only
  the generic triple tile-match mechanic is shared with the wider genre.
- Levels are generated in the `genLevel()` function in `index.html`
  (seeded, deterministic); the pure game logic (level generation, covered
  rule, tray matching, win/lose, undo, hints, stars, save shape) sits between
  the `PURE-START` / `PURE-END` markers and is unit-testable in Node.
- APKs are intentionally **not** committed to the repo (see `.gitignore`);
  attach built APKs to GitHub Releases instead.
