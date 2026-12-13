# Pocket Arcade: games list

This is the online games list for the **Pocket Arcade** Android TV app.
The app downloads `platforms.json` from this repo (press **Update games from GitHub** on the TV or on a phone's Remote screen) and **merges** it into its built-in list by `id`. New games show up without reinstalling the app.

Raw address the app uses:
`https://raw.githubusercontent.com/aghaasfand/pocket-arcade-platforms/main/platforms.json`

## How to add a game
1. Open `platforms.json` and add one entry inside the `"platforms"` list (copy an existing one and change it).
2. Commit to the **main** branch. The next time someone presses **Update games from GitHub**, it appears.

Example entry (a browser game that is played with the phone as a gamepad):

```json
{
  "id": "my-cool-game-example",
  "name": "Cool Game",
  "type": "webview",
  "group": "arcades",
  "url": "https://example.com/cool-game/",
  "players": "1-2",
  "screen": "shared",
  "preset": "wasd",
  "color": "blue",
  "badge": "ARCADE",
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
