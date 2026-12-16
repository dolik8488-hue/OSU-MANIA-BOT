# ManiaPilot

A small auto-play bot for **osu!Lazer mania only**.

Open a mania beatmap in osu!Lazer, press Play, and ManiaPilot plays it for you.
It has a simple window where you can change the lane keys, the timing and how the bot hits.

## What it does

- Follows osu!Lazer and finds the mania beatmap you open.
- Starts playing when you press Play in the game.
- Lets you pick the hit target: **Perfect**, **Great** or **Good**.
- Lets you change all lane keys (1K to 10K).
- Works with DT and HT speed changes.
- No setup of beatmap files: it reads the beatmap from tosu.

## What you need

- Windows
- [osu!Lazer](https://osu.ppy.sh/home/download) (mania mode)
- [tosu](https://github.com/tosuapp/tosu/releases/latest) — download `tosu.exe`
- Python 3.10 or newer

## How to run

1. Download `ManiaPilot.pyw` or `ManiaPilot.py`, and `tosu.exe`.
2. Put them in the same folder.
3. Double-click `ManiaPilot.pyw` (no black window) or `ManiaPilot.py`.
   ManiaPilot starts `tosu.exe` for you, hidden. You do not need to open tosu yourself.
4. In osu!Lazer, open a mania beatmap and press Play.

The top pill turns green when tosu is ready and your beatmap is found.

## Keys

| Key | What it does |
| --- | --- |
| `F6` | Turn auto-play on or off |
| `F7` | Hit target: Perfect |
| `F8` | Hit target: Great |
| `F9` | Hit target: Good |

The hit target keys work while osu!Lazer is in front, even in the middle of a play.
Lane keys are shown in the app window and can be changed there.

## Settings

All settings are saved in `config.json` next to ManiaPilot:

- Lane keys for 1K to 10K
- Toggle key and hit target keys
- Hit target (Perfect / Great / Good)
- Timing: timing offset and tap length

## Notes

- Mania only. Standard, taiko and catch maps are ignored.
- ManiaPilot needs tosu to read the game clock and the beatmap.
- This was tested with fake game data, not in a full real game session. Timing may need a small offset change in your setup.
- Use it only where auto-play is allowed. Do not use it to cheat on ranked or multiplayer scores.

