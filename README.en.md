[日本語](README.md) | **English**

# STAR FORT

**A side-scrolling shooter for the Sharp MZ-700**  ·  Ver 1.00  ·  (C) 2026 NEZIPOP powered by Claude

![Title screen](images/title.png)

Fly alone into the galactic fortress "STAR FORT" and destroy its core. This is a side-scrolling shooter with 3 stages.

- Terrain drawn with the standard character set only, scrolling smoothly one dot at a time
- Enemies of 3×2 characters attack in formations of 5. Wipe out a formation for a bonus
- Missiles crawl along the ground to hit turrets on the floor and ceiling, and the weak points of bosses
- A shield, so one hit does not end the game, and energy that runs down while you keep firing
- A different BGM for each stage, and jingles that play chords on the 8253
- Supports the AM7J joystick

You can also try it in a web browser: [STAR FORT on MZ-2K Player](https://nezipop.github.io/mzplayer/#starfort).

There is also a version for the Sharp MZ-80K: [MZ-80K version](#mz-80k-version)

| Stage 1: KYOUKOKU (canyon) | Stage 2: SHOUWAKUSEITAI (asteroid belt) |
|---|---|
| ![Stage 1](images/stage1.png) | ![Stage 2](images/stage2.png) |
| **Stage 3: AKKAI KUIKI (crusher zone)** | **Boss arrival** |
| ![Stage 3](images/stage3_press.png) | ![WARNING](images/warning.png) |
| **Stage 2 boss: KIDOUSENKAN (mobile battleship)** | **Final boss: CHUUSUU CORE (central core)** |
| ![Stage 2 boss](images/boss2.png) | ![Final boss](images/boss3.png) |
| **Stage briefing** | **Ending** |
| ![Stage briefing](images/briefing.png) | ![Ending](images/ending.png) |

The text in the game is in English letters and katakana. The names above are the in-game names, with their meaning in brackets.

## Download

Download `STARFORT_V100.zip` from [Releases](../../releases/latest).

| File | Contents |
|---|---|
| `STARFORT_V100.MZT` | The game (a tape image in MZT format) |
| `STARFORT_V100.wav` | Audio for loading from tape on a real machine (44.1 kHz, 16 bit, mono, about 5 min 45 s) |
| `README_JP.txt` | The manual, in Japanese (same content as this page) |
| `LICENSE.txt` | Terms of distribution (Japanese and English) |

## How to run

- It runs on a real MZ-700 or on an emulator (such as EmuZ-700). It does not use the monitor ROM routines and runs on its own.
- On an emulator, set `STARFORT_V100.MZT` as the tape and load it with the monitor's `L` command. The game starts by itself when loading ends (it loads at 1200h and runs from 1200h).
- On a real machine, write the MZT out to a tape, or use a loading device such as an SD card. You can also use `STARFORT_V100.wav` (see "Loading from the WAV" below).

### Loading from the WAV (real machine)

`STARFORT_V100.wav` is the sound of the MZ-700's standard tape format (normal speed). Its contents are the same as the MZT, with the header and the data each recorded twice.

1. Feed the sound of the WAV into the MZ-700 in one of these ways.
   - Play the WAV on a PC or similar and record it onto an ordinary cassette tape. Put that tape in the MZ-700's data recorder.
   - Connect the PC's audio output directly to the MZ-700's tape signal input (some models need extra parts or a modification for this).
2. Start the MZ-700. When the monitor shows `*`, type `L` and press the CR key.
3. Press play on the data recorder, or play the WAV on the PC.
4. The game starts by itself when loading ends. Loading takes about 6 minutes.

- Volume guide: start with the PC's volume at 70 to 80% of the maximum, and raise or lower it little by little if it does not load. Turn off anything that processes the sound (equalizer, automatic volume control, sound effects).
- After making the WAV, we read it back and checked that it matches the MZT (the checksums also match). **Loading the WAV on a real machine has not been tested yet.**

- The screen speed and the pitch of the sound are set for an NTSC MZ-700 (60 frames per second).
- Tested on: EmuZ-700, and a real MZ-700 loading the MZT from an SD card. Loading from tape with the WAV has not been tested yet.

## Controls

| Action | Keyboard | AM7J joystick |
|---|---|---|
| Move | W A S D | Stick |
| Shot (hold for rapid fire; missiles fire with it) | Z / J / SPACE | A button |
| Switch the missile direction (up / down) | X / K | B button |
| Start from the title, and screens that say "SPACE key" | SPACE | A button |

- Missiles leave the ship upward or downward, and crawl along the ground once they reach the terrain. The arrow next to the "M" at the bottom of the screen shows the direction.
- Screens where a tune is playing (title, stage clear and so on) can be skipped with SPACE.
- The AM7J is detected automatically each time the title screen appears. When it is connected, the title shows "JOYSTICK: AM7J".

## Shield and energy

- **Shield** (the upper bar at the bottom of the screen): it goes down when you run into an enemy, are hit by an enemy bullet, or run into the terrain. The game is over when it reaches 0. After a hit you are invincible for a short time.
- **Energy** (the lower bar): it goes down with every shot. When it runs out you cannot shoot, but the game is not over. It recovers faster when you stop firing. Missiles do not use energy.
- Shooting down a whole formation (5 enemies) restores shield and energy.
- Clearing a stage restores the shield and fills the energy.

## Score

| | Points |
|---|---|
| Enemy | 100 |
| Turret | 200 |
| Wiping out a formation | 1,000 |
| Boss | 20,000 |
| Stage clear | Remaining shield × 100 |

When you pass the high score, the score turns yellow and a sound plays. The high score is kept until the power is turned off.

## Flow of a stage

1. Stage briefing (the route, and the stage's enemies and boss)
2. Warp
3. The stage itself (about 1 min 40 s). The colour of the terrain changes when the section changes.
4. Boss arrival warning and the boss fight
5. Stage clear and the tally, then on to the next stage

### Stage 1: GAIEN → YOUSAI → KYOUKOKU → CHUUSUU (outer rim → fortress → canyon → core)
Shield generators on the floor or ceiling protect the boss's core. Destroy a generator with a missile and the core opens for a short time.

### Stage 2: SHOUWAKUSEITAI → SHIN'UCHUU (asteroid belt → deep space)
From an asteroid belt of drifting rocks into deep space with no terrain. The boss, KIDOUSENKAN, jumps onto the walls on the floor and ceiling. While it clings to a wall, only missiles crawling along the ground can hurt it.

### Stage 3: KIKAIYOUSAI → KOUATSUKAIRO → AKKAI KUIKI → CHUUSUU CORE (machine fortress → high-pressure corridor → crusher zone → central core)
Get through the crusher section, where the upper and lower walls close and open, and reach the core of the fortress. The final boss, CHUUSUU CORE, protects its core with two tentacles. Destroy the tentacles and the boss stops and the core opens. The tentacles grow back after a while, and attacks do not work on them until they are fully extended.

## Things to know

- The game is meant to be cleared in one run. There are no extra lives and no continues.
- The high score is not saved.
- It has not been tested on a PAL MZ-700 (50 frames per second).
- Sound is a single voice from the built-in speaker, and the tone of the BGM may differ between models and individual machines.

## MZ-80K version

**STAR FORT for MZ-80K** Ver 1.00 is a port of the MZ-700 version to the MZ-80K. It is monochrome and runs at about 2/3 of the MZ-700 speed, so it never slows down. Boss HP is 2/3 of the MZ-700 version. Press 2 on the title screen to switch the scene music between CHORD (three voices) and SINGLE (melody only).

| Title | Stage 1 |
|---|---|
| ![Title (MZ-80K)](images/title_80k.png) | ![Stage 1 (MZ-80K)](images/stage1_80k.png) |
| **Stage 3 (press)** | **Final boss** |
| ![Stage 3 (MZ-80K)](images/stage3_press_80k.png) | ![Final boss (MZ-80K)](images/boss3_80k.png) |

Download `STARFORT80K_V100.zip` from [Releases](../../releases). It contains the MZT, a WAV for loading from tape, the manual (`README_JP.txt`, Japanese) and `LICENSE.txt`. Load it with `LOAD` on the monitor (SP-1002); it starts automatically.

| Action | Keys |
|---|---|
| Move | W A S D / I J K L / cursor keys |
| Shot | SPACE / Z |
| Missile direction | N / C / X |
| Sound select (title screen) | 2 |

### If you have a real MZ-80K

The MZ-80K version has only been tested on emulators and a simulator. If you run it on real hardware, please report in [Issues](../../issues). We especially want to know:

1. Whether the characters (dither patterns, the boss core's ● ○, and so on) look as intended
2. Whether noise appears on the screen during the stage briefing when the music is set to CHORD
3. Whether the CHORD music sounds like three overlapping notes, and whether the pitch is right

Your model, how you loaded the game, and photos, videos or recordings are very helpful.

## Distribution

- This software is freeware. It is free to play.
- You may redistribute it freely, as long as the MZT and WAV files and the manual are passed on unchanged.
- For commercial distribution (sale, magazine cover disks, etc.), please contact the author first.
- The author accepts no responsibility for any damage arising from the use of this software.
- This software was made with the help of AI, including Claude.
- MZ-700 is a trademark of Sharp Corporation.

See [LICENSE.txt](LICENSE.txt) for details. For bug reports and other contact, please use this repository's [Issues](../../issues).

## Staff

NEZIPOP powered by Claude
