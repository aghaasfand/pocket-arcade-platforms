# Pocket Arcade: games list

This is the online games list for the **Pocket Arcade** Android TV app.
The app downloads `platforms.json` from this repo (press **Update games from GitHub** on the TV or on a phone's Remote screen) and **merges** it into its built-in list by `id`. New games show up without reinstalling the app.

Raw address the app uses:
`https://raw.githubusercontent.com/aghaasfand/pocket-arcade-platforms/main/platforms.json`

> **What belongs in this list (from v1.4):** multiplayer platforms where the **TV shows the game and phones are the controllers** (AirConsole, Jackbox, Gaming Couch, PlayCloud, PadConsole...). Single-player and web-game portals (CrazyGames, Poki, retro sites) were removed. Use group `party` and `"mode": "trackpad"` for these.

## How to add a game
1. Open `platforms.json` and add one entry inside the `"platforms"` list (copy an existing one and change it).
2. Commit to the **main** branch. The next time someone presses **Update games from GitHub**, it appears.

Example entry (a party platform: the TV opens its page, phones join with a code):

```json
{
  "id": "my-cool-game-example",
  "name": "Cool Game",
  "type": "webview",
  "group": "party",
  "url": "https://example.com/cool-game/",
  "players": "1-2",
  "screen": "shared",
  "color": "blue",
  "badge": "PARTY",
  "description": "One line shown on the tile."
}
```
(Change `id` before using it: the example id starts with `my-`, which is reserved, so the app would ignore it.)

## Rules
- **`id` must be lowercase**: letters `a-z`, digits `0-9`, `-` and `_`, up to 40 characters, starting with a letter or digit. No spaces, no capitals. Example: `tetrio`, `fireboy-watergirl`.
- **Ids that start with `my-` are reserved** for sites people add from their phone. Entries with them are ignored.
- Same `id` as a built-in game = **replaces** that game. A new `id` = **adds** a tile.
- Required: `id`, `name`, `type`. `type` is one of `webview`, `controller`, `app`, `browser`, `soon`. `webview` and `controller` also need an `https://` `url` (no http).
- `group` is one of `party`, `arcades`, `twoplayer`, `retro`, `shooters`, `solo`, `ours`. `screen` is `shared`, `mixed` or `online`.
- `preset` is a key preset from the app (for example `wasd`, `arrows`, `ijkl`, `numpad`, `emulatorjs`, `tetrio`); FPS games use `"mode": "fps"` with the preset `deadshot` or `shellshock`.
- Keep `"schema": 1` at the top. A file with a newer schema, broken JSON or no valid entries is ignored by the app (it keeps the last good copy).
- Games a person deleted on their TV stay deleted, even if they are in this list.

You only need the entries that are new or changed; the file does not have to repeat the whole built-in list (this copy does, so it matches the app).


## Ad blocker list (`adblock/hosts.txt`)
Pocket Arcade's built-in ad blocker downloads `adblock/hosts.txt` from this repo (when the TV starts, at most once a day, and when someone presses **Update games from GitHub**).

Address: `https://raw.githubusercontent.com/aghaasfand/pocket-arcade-platforms/main/adblock/hosts.txt`

- One domain per line. A domain also blocks all its subdomains (`doubleclick.net` blocks `ads.g.doubleclick.net`). Lines starting with `#` are comments. Lowercase only.
- **Fix a false positive** (a game or site stopped working): add a line `@@that-domain.com` anywhere in the file. Exceptions always win. Commit to **main**; the next update picks it up.
- **Block one more ad network**: add its domain on a new line.
- The app only accepts the file if it has at least 1,000 valid domains and is mostly valid lines (so a mistake or a GitHub error page can't switch the blocker off); otherwise it keeps its last good copy or its built-in list. This file **replaces** the built-in list, so keep it complete.
- Games the blocker must never touch (every tile's own site, AirConsole, Jackbox, Gaming Couch) are protected in the app itself, even if they appear in this file.

Source and licence: generated from [StevenBlack/hosts](https://github.com/StevenBlack/hosts) "unified" (MIT licence; it merges AdAway, Dan Pollock's list, URLhaus and others, each with its own licence), plus 8 extra ad networks used by game sites. Built Dec 14 2026, 87,688 domains. Regenerate with `tools/build-adlist.py` in the app repo.
