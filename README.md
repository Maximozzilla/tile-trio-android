# NoPop Tile Trio (Android)

A sleek triple-tile puzzle for Android: tap uncovered neon glyph tiles from a
layered stack into a 7-slot tray, match three of a kind to clear them, and
work through **60 levels across 6 chapters** — plus a fresh **Daily
Challenge** every day. Works fully offline.

## The NoPop promise

> **AD-FREE GAMES AND APPS**
>
> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Tile Trio is part of the NoPop family by **Maximozzilla**; every NoPop title
keeps this promise.

## Features

- **60 levels in 6 chapters** — Neon Grid, Obsidian, Circuit, Eclipse, Prism
  and Void (10 levels each). Boards grow from 24 to 96 tiles, 6 to 14 glyph
  kinds and 3 to 6 stacked layers. Only uncovered tiles can be tapped; tapped
  tiles fly into the tray and group with their kind; three of a kind clear.
  Clear every tile to win — fill all 7 tray slots and the level ends (retry
  freely, no lives). Finish a level to unlock the next. Each level earns up
  to ★★★ for a fast, assist-free clear, and progress, stars, best scores and
  the mute setting are saved on-device. Updating from v1 keeps your unlocked
  levels and stars.
- **Special tiles**, introduced chapter by chapter: **fog** tiles hide their
  glyph until uncovered, **locked** tiles open only after you have cleared
  enough triples, and **chained** tiles can only be taken after their linked
  partner.
- **Strategy tools, in limited supply**: undo ×3, shuffle ×2 and hints ×3 per
  level. Shuffling rearranges the remaining glyphs while keeping the board
  solvable. Quick consecutive clears build a **combo multiplier** for bigger
  scores.
- **Timed challenge levels**: every 5th level runs against the clock, with a
  score bonus for time to spare. Run out of time and you simply retry.
- **Daily Challenge**: one date-seeded board a day — the same for everyone —
  with a streak counter and best score/time saved on-device.
- **Guaranteed solvable**: every level and daily board can always be
  finished — it is a puzzle, not luck.
- **Readable glyphs**: every kind has a distinct geometric shape *and* neon
  colour, so tiles stay tellable apart for colour-blind players. Covered
  tiles are visibly dimmed, and stacked layers cast real depth shadows.
- **Look & feel**: premium-minimal dark/neon art, tiles that fly into the
  tray, a menu and level select with stars and locks, and a small dimmed
  corner HUD (level, score/combo, tiles left, timer on timed levels) — no
  popups in the middle of the screen during play. The pause screen only
  appears when you tap pause; win/lose screens appear only after the level
  ends.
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

Copy `TileTrio-v2.0.apk` to the phone and open it. Android may ask you to
allow installs from your file manager/browser once. It installs over v1.0
and keeps your progress.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, pick any unlocked
   level from **Levels**, or take on today's **Daily Challenge**.
2. Tap a bright glyph tile that is not covered by another tile. It flies into
   the tray at the bottom and groups with tiles of the same kind.
3. Three of a kind in the tray clear away. Clear them in quick succession to
   build your combo multiplier. Clear every tile to win.
4. If all 7 tray slots fill without a match, the level ends — undo a move
   (×3), shuffle the board (×2), take a hint (×3), or just try again.
5. Fog tiles reveal their glyph once uncovered; locked tiles show how many
   more triples will open them; chained tiles wait for their partner. On
   timed levels (marked ◷), beat the clock for a time bonus.
