# Contributing to Tarkov Raid Overlay

Thanks for helping make Tarkov Raid Overlay, the free quest overlay and loot price scanner for Escape from Tarkov, better. Bug reports, log samples from new game versions, icon-matching fixes, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/Silverclihunt35/tarkov-raid-overlay/issues) and [Discussions](https://github.com/Silverclihunt35/tarkov-raid-overlay/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Tarkov Raid Overlay will not become
These are not up for discussion, so please do not spend time on them:
- No reading or writing of game memory, no code injection, no DirectX hooks, nothing drawn inside the game.
- No reading of network traffic between the game and the servers.
- No player, AI or loot positions, no map radar, no information the player can't see on their own screen.
- No automatic objective counters that would need memory access (kills, items picked up).
- No key presses or mouse clicks sent to the game, no automation of any kind.
- No screenshots without the hotkey, no saving or uploading of screenshots.
- No account, no telemetry, no ads.
- No claim that Tarkov Raid Overlay is "undetected", "ban-proof" or approved by Battlestate Games.

## Reporting a bug
Use the **Bug report** template. The most useful things to include: the Tarkov Raid Overlay version, operating system, the map, whether the game runs in Borderless, and for scan problems the item names and your screen resolution, what you saw and what you expected. *Settings → Copy diagnostics* fills most of it and contains no account names.

## Development setup
```bash
git clone https://github.com/Silverclihunt35/tarkov-raid-overlay
cd tarkov-raid-overlay
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **Log parsing**: add a sample log excerpt from the game version you tested (remove your profile name and IDs) to `tests/fixtures/logs/` and note the game version.
- **Icon matching**: include before/after match rates on the test inventory screenshots in `tests/fixtures/scan/`; never upload screenshots that show other players' names.
- **New widget**: it must show only information that comes from the log, from tarkov.dev or from a hotkey scan of the player's own screen.
- **UI** changes follow `design/DESIGN.md`: Chakra Petch and Azeret Mono, one flat green accent `#8cff66`, cut-corner panels (`clip-path`), 1 px hairlines, no gradients, no emoji in the UI. Re-render the screenshots with `python design/render.py .`
- No new network requests without discussion. Automatic requests are only the update check and the quest and price data from tarkov.dev.
- Update `CHANGELOG.md` under **Unreleased**.

## Game data
Quest and price data come from the community API at tarkov.dev. Report data errors to that project, not here. Log formats change with game patches; a PR that fixes parsing must name the game version.

## Code of conduct
Be kind, assume good intent, keep discussions about the work. No cheat requests, no links to cheats, no harassment of other players or of the game's developers.

By contributing you agree that your contribution is licensed under the MIT License.
