# שבעה ימים לסדר · Seven Days to the Seder

A learning game in Hebrew. A family was separated in 1929. The player reads old letters, flies to four cities and finds one relative in each, before the Seder night.

**Play:** https://lipskyj.github.io/seven-days-to-the-seder/

- Plain HTML and JavaScript modules, no build step. Serve the folder with any static server.
- `game.js` runs the game, `story.js` holds the cities, `c1.js` to `c4.js` are the four chapters, `lore.js` the pages about the communities.
- `stats.js` and the lines marked in `game.js` send anonymous play signals to the maker: time, city, step, hints, mistakes and one optional click on how the game feels. No name and no answers. The privacy line for players is under "מקורות". `?nostats=1` turns off the shared page in that browser.
- `?part=2`, `3` or `4` opens a later chapter directly.
- Population figures: Sergio DellaPergola, World Jewish Population 2024.
- Characters licence: `LICENSE-characters.txt`. Libraries are in `vendor/`.

Until 2026-12-30 the game lived in `lipskyj/123` under `games/seven-days`.
