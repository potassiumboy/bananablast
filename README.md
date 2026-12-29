# bananablast
A offline bookmarklet requiring no download. 



This repo contains multiple no download required bookmarklets for immediate fun.
To use the bookmarklet you selected, simply copy the bookmarklet txt and paste it in the bookmark url.


## Arcade games

- [Gravity Run](Gravity-Run.txt) — Steer with A/D or hold either side. Grab gold and dodge red.

- [Pulse Jump](Pulse-Jump.txt) — Tap or press Space to jump. Hold to repeat. Clear 36 sets.

- [Border Rush](Border-Rush.txt) — Drag or use WASD. Loop back home to claim 45%. Avoid red.

- [Skyline Swing](Skyline-Swing.txt) — Hold Space or touch to swing. Release to launch. Collect gold.

- [Pocket Drive](Pocket-Drive.txt) — Tap a lane or press 1–3 to pass. Drag or use ↑ ↓ after the catch.

Open a game link and use **Copy raw file** to copy the full line including `javascript:`. Edit a bookmark and replace its URL with that line. Use on trusted pages only. Some sites or browsers restrict bookmarklets. Replace any old bookmarks to get the updated games.

Tap or press Space to start. P pauses, R restarts and Esc exits. Scores are saved per site when storage is available. The arcade in index.html runs offline and includes all five games. GitHub's source viewer does not run HTML.

## Local game packs

Choose **Open game pack** on the arcade page and select a trusted ZIP or HTML file. The page reads the file list locally and extracts only the game you click. Imported games run separately in a sandbox and can still make network requests. They may lose saves on exit or require features unavailable in the sandbox. Reopen the pack after refreshing. No external games are bundled in this repository.
