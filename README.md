# 8-bit to-do list

Todoist tasks as a [Lively](https://www.rocksdanister.com/lively/) wallpaper, with a pixel-art world that grows as you finish them. A knight fetches materials from each label's stockpile and builds.

## Places

| Place | How you get there |
| --- | --- |
| **The Keep**: a camp that grows into a Grand Castle | Where you start |
| **The Treehouse**: a rope swing that grows into a grand treehouse | At the Grand Castle an acorn falls by the gate. Light the beacon on 5 weekdays to grow the oak, and the Treehouse appears on the map. |

Open the **🗺️ Map** (in the Keep view) to travel between places you've found. Each place keeps its own buildings and XP. Your weekday streak, streak shields and today's progress travel with you, and so does the knight's armor. More places are fogged on the map for later.

Every place uses the same rules: XP per task (higher priority and School/Work labels earn more), a daily goal that lights the beacon (a lantern in the Treehouse), weekday streaks, and per-label clears that unlock extras.

## Setup

1. In Lively, add this folder as a wallpaper.
2. Paste your Todoist API token into `config.js` (Todoist → Settings → Integrations → Developer).

**Don't commit your token.** This repository is public: keep the token only in your local copy of `config.js`.
