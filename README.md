# 8-bit to-do list

Todoist tasks as a [Lively](https://www.rocksdanister.com/lively/) wallpaper, with a pixel-art world that grows as you finish them.

| Folder | World |
| --- | --- |
| `/` (this folder) | **Keep**: a camp that grows into a castle |
| `treehouse/` | **Treehouse**: a rope swing that grows into a grand treehouse |

Both use the same rules: XP per task (higher priority and School/Work labels earn more), a daily goal that lights the beacon (lantern in the Treehouse), weekday streaks, and per-label clears that unlock extras.

## Setup

1. In Lively, add the folder of the world you want (each folder is its own wallpaper).
2. Paste your Todoist API token into that folder's `config.js` (Todoist → Settings → Integrations → Developer).

**Don't commit your token.** This repository is public: keep the token only in your local copy of `config.js`.

## Switching worlds

Progress belongs to one world at a time. When you open the other wallpaper, it asks before starting over. Erasing the old world takes two clicks. Your weekday streak and streak shields carry over, and today's finished tasks count again in the new world.

This relies on both wallpapers sharing the same browser storage. If Lively keeps them apart, each world simply keeps its own separate progress: nothing gets erased, but nothing resets either.
