<div align="center">

<a href="https://github.com/Silverclihunt35/tarkov-raid-overlay/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Tarkov Raid Overlay: free Tarkov quest overlay and loot value scanner showing quests on Customs and a loot price scan">
</a>

<h1>Tarkov Raid Overlay: free quest overlay and loot price scanner for Escape from Tarkov</h1>

<p>
Tarkov Raid Overlay is a free, open-source in-game overlay for Escape from Tarkov on Windows 10 and 11 that shows the <b>quests for the map you loaded</b>, scans your inventory on a hotkey to show <b>loot prices</b> and keeps a running <b>raid haul</b>, without reading game memory.<br>
It works from the game's own log files, community price data and a screenshot you trigger yourself. Nothing is injected, nothing is drawn inside the game.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-263026?style=flat-square&labelColor=0b0d0b" alt="MIT license"></a>
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-263026?style=flat-square&labelColor=0b0d0b" alt="Windows 10 and Windows 11">
</p>

<p>
</p>

<p>
<a href="#one-raid-start-to-finish">One raid</a> ·
<a href="#loot-scan">Loot scan</a> ·
<a href="#what-it-cannot-do">What it can't do</a> ·
<a href="#where-the-numbers-come-from">Data</a> ·
<a href="#download">Download</a> ·
<a href="#anti-cheat-and-battleye">BattlEye</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/tarkov-overlay-raid-start-quests-for-map.gif" width="92%" alt="Tarkov quest overlay demo: the raid starts on Customs and the overlay shows the four active quests for that map">

</div>

## At a glance

| | |
|---|---|
| **What it is** | A click-through overlay window for Escape from Tarkov with quests for the current map, a loot price scan on a hotkey and a raid haul total, plus a companion window with quests by map and raid history |
| **Price and license** | Free, open source under MIT. No account, no ads, no telemetry |
| **Platforms** | Windows 10 (21H2+) and Windows 11, 64-bit. The game must run in **Borderless** mode (not exclusive fullscreen) |
| **Main features** | Quests for the loaded map · raid timer · quest completion from the game log · loot price scan (Ctrl Shift S) · raid haul · quests by map · raid history · layout editor and hotkeys |
| **Where data comes from** | The game's log files (map, raid start and end, quest started / completed), the community API at tarkov.dev (quests, flea market and trader prices), and a screenshot of one screen region taken only when you press the scan hotkey |
| **What it never does** | Read or write game memory, inject code, hook DirectX, read network traffic, show anything you can't see yourself, send input to the game, change game files |
| **Anti-cheat** | Escape from Tarkov uses BattlEye. The overlay is a separate window and reads nothing from the game process. It is still third-party software, and no tool can promise anything on behalf of Battlestate Games |
| **Alternative to** | A quest wiki open on a second monitor, alt-tabbing to a price website, guessing what a bag of loot is worth |

<a name="one-raid-start-to-finish"></a>
## One raid, start to finish

### Before the raid

The companion window lists your active quests **by map**, with what to bring (markers, items to hand over) and what unlocks next. Progress comes from the game log as you play; you can also import it once from TarkovTracker.

<div align="center">
<img src="assets/screenshots/tarkov-quests-by-map-tracker.png" width="92%" alt="Tarkov quests by map: four quests on Customs with objectives, items to bring and quests that unlock next">
</div>

### The raid loads

When the game writes that a raid has started, the overlay picks the map from the log, starts the **raid timer** and shows the **quests on that map** in the corner you chose. Up to four, the closest to done first.

### In raid

The panel stays small and click-through. Tick an objective with **Alt 1–4** when you do it; when a quest is completed, the game writes it to its log and the overlay marks it done and shows a short note. **F8** hides everything.

<div align="center">
<img src="assets/gifs/tarkov-overlay-quest-completed-from-log.gif" width="88%" alt="Tarkov quest overlay demo: the game log reports Checking completed and the overlay ticks the bronze pocket watch objective">
</div>

<a name="loot-scan"></a>
### Loot scan

Open your inventory and press **Ctrl Shift S**. The overlay takes a screenshot of the inventory region only, matches the item icons on your PC and shows the best price for each item: flea market after fees, or the trader that pays most. The total is added to the **raid haul**.

<div align="center">
<img src="assets/gifs/tarkov-loot-price-scan-hotkey.gif" width="88%" alt="Tarkov loot value scanner demo: pressing Ctrl Shift S over the inventory lists nine items with prices and a total of 412,300 roubles">
</div>

The screenshot is processed in memory and never saved or uploaded. No hotkey, no screenshot.

### Extract

When the log says the raid has ended, the haul is stored with the map, the time and the result (survived, killed, run-through). The **Raids** tab shows your season: raids, survival rate, scanned haul per raid and per map.

<div align="center">
<img src="assets/screenshots/tarkov-raid-history-loot-haul.png" width="92%" alt="Tarkov raid history: 48 raids, 29 survived, scanned haul per raid and quests progressed">
</div>

<a name="what-it-cannot-do"></a>
## What it can't do, on purpose

People ask for these. They are not coming, because the only way to do them is to read the game's memory or network traffic, which is cheating:

- **A live value of your backpack** that updates by itself as you loot. The raid haul counts only what you scanned.
- **Your position on the map**, other players, AI, or loot you haven't seen.
- **Objective counters that fill by themselves** (kills, items found). The game log does not contain them; you tick objectives with a hotkey.
- **Anything in exclusive fullscreen.** Windows does not draw other windows over it; use Borderless.

If a tool promises any of the first three, it reads the game's memory.

<a name="where-the-numbers-come-from"></a>
## Where the numbers come from

| Number | Source | Updated |
|---|---|---|
| Map, raid start and end, quest started / completed / failed | The game's own log files in the install folder (`Logs\`) | As the game writes them |
| Quest list, objectives, rewards, unlocks | Community API at [tarkov.dev](https://tarkov.dev) | On start, cached |
| Item prices (flea market after fees, traders) | Community API at [tarkov.dev](https://tarkov.dev), PvP or PvE | Every 10 minutes, cached |
| Items in a scan | Icon matching on a screenshot of one region, on your PC | Only when you press the hotkey |

<div align="center">
<img src="assets/screenshots/tarkov-overlay-settings-no-memory-reading.png" width="92%" alt="Tarkov Raid Overlay settings: game logs, tarkov.dev prices, local loot scan and a list of what it never does">
</div>

## Put it where it doesn't cover anything

Drag each widget in the layout editor, set opacity, hide it for the first 60 seconds of a raid, or change any hotkey.

<div align="center">
<img src="assets/screenshots/tarkov-overlay-layout-hotkeys.png" width="92%" alt="Tarkov overlay layout editor with raid timer, quests and raid haul widgets and hotkeys F8, Ctrl Shift S and Alt 1-4">
</div>

## Screens

<table>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-quest-overlay-in-raid-customs.png" alt="Tarkov quest overlay in raid on Customs with raid timer and raid haul"><br><sub><b>In raid.</b> Quests, timer, haul.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-loot-value-scanner-inventory.png" alt="Tarkov loot value scanner over the inventory"><br><sub><b>Loot scan.</b> Prices on a hotkey.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-quests-by-map-tracker.png" alt="Tarkov quests by map tracker"><br><sub><b>Quests by map.</b> What to bring.</sub></td>
</tr>
<tr>
<td width="33%"><img src="assets/screenshots/tarkov-raid-history-loot-haul.png" alt="Tarkov raid history and loot haul"><br><sub><b>Raids.</b> Your season in numbers.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-overlay-layout-hotkeys.png" alt="Tarkov overlay layout and hotkeys"><br><sub><b>Overlay.</b> Layout and hotkeys.</sub></td>
<td width="33%"><img src="assets/screenshots/tarkov-overlay-settings-no-memory-reading.png" alt="Tarkov overlay settings and data sources"><br><sub><b>Settings.</b> Every source, listed.</sub></td>
</tr>
</table>

<a name="download"></a>
## Download

| Package | File | Notes |
|---|---|---|
| Installer | [`TarkovRaidOverlay-Setup-1.0.0-x64.exe`](https://github.com/Silverclihunt35/tarkov-raid-overlay/releases/latest/download/tarkov-raid-overlay-portable-1.1.12.exe) | Start menu entry, optional start with Windows, update check against GitHub Releases |
| Portable | [`TarkovRaidOverlay-1.0.0-portable-x64.zip`](https://github.com/Silverclihunt35/tarkov-raid-overlay/releases/latest/download/tarkov-raid-overlay-portable-1.1.12.exe) | Unzip and run, settings stay in the folder |
| winget | `winget install TarkovRaidOverlay.TarkovRaidOverlay` | After the package is accepted |
| Scoop | `scoop install extras/tarkov-raid-overlay` | After the package is accepted |

**Needs:** Windows 10 (21H2+) or Windows 11, 64-bit, Escape from Tarkov in Borderless mode. About 60 MB on disk (icon set for matching included). No admin rights.

Downloads come only from [GitHub Releases](https://github.com/Silverclihunt35/tarkov-raid-overlay/releases), with SHA-256 checksums. Builds are made by GitHub Actions from the tagged source.

### Quick start

1. Set the game to **Borderless** (Settings → Graphics → Screen mode).
2. Open Tarkov Raid Overlay. It finds the game's log folder on its own; check it in Settings.
3. Start a raid. Your quests for the map appear; open the inventory and press **Ctrl Shift S** to scan.

## Tarkov Raid Overlay vs the other ways

At the time of writing; check each option yourself, they change.

| | Tarkov Raid Overlay | Wiki on a second monitor | Price websites | Memory-reading tools |
|---|:---:|:---:|:---:|:---:|
| Price | Free, MIT | Free | Free | Varies |
| Quests for the current map, automatically | ✅ | ❌ | ❌ | ✅ |
| Prices without alt-tab | ✅ on a hotkey | ❌ | ❌ | ✅ |
| Live backpack value | ❌ by design | ❌ | ❌ | ✅ |
| Reads game memory | **Never** | No | No | **Yes, that is cheating** |
| Open source | ✅ | n/a | n/a | Rarely |

## Use cases

**Tarkov quest tracker in game.** Quests for the map you load, without alt-tab.

**Tarkov price check overlay.** Open the inventory, press the hotkey, see the best price for each item and where to sell it.

**How much did I bring out?** The raid haul and the Raids tab show the scanned value per raid and per map over the season.

**Tarkov quests by map for the new season.** Plan raids that finish several quests on one map, with the items to bring.

**Tarkov PvE prices.** Switch prices to PvE in Settings.

<a name="anti-cheat-and-battleye"></a>
## Anti-cheat and BattlEye

Escape from Tarkov uses BattlEye. Tarkov Raid Overlay:

- is a **separate window** on top of the game, like a chat or a music player; it does not draw inside the game and does not hook DirectX;
- reads the game's **log files** from disk, which the game writes for everyone;
- takes a **screenshot of one region** only when you press the scan hotkey, like a screenshot tool, and keeps it only in memory;
- does **not** read or write game memory, inject code, read network traffic or send input to the game.

That is the same approach as long-standing community quest trackers and price scanners. It is still third-party software: Battlestate Games decides what is allowed, and has banned players for third-party image filters in the past. We can't promise anything on their behalf, and no tool can. If you want zero risk, use the companion window on a second monitor and turn the overlay off.

<a name="faq"></a>
## FAQ

<details><summary><b>Is there a Tarkov overlay that shows quests in raid?</b></summary>

Yes, that is what this is. Tarkov Raid Overlay shows your active quests for the map you loaded in a small click-through panel, with a raid timer. It learns the map and quest completions from the game's log files.
</details>

<details><summary><b>How does the loot price scan work?</b></summary>

Open your inventory and press Ctrl Shift S. The overlay takes a screenshot of the inventory region, matches item icons on your PC and shows the best price for each item from the community API at tarkov.dev (flea market after fees or the best trader). The screenshot is never saved or uploaded.
</details>

<details><summary><b>Can it show how much loot I'm carrying right now, live?</b></summary>

No. Doing that without your help would mean reading the game's memory, which is cheating. The raid haul adds up what you scanned during the raid; scan again after you loot.
</details>

<details><summary><b>Can I get banned for using Tarkov Raid Overlay?</b></summary>

We can't promise anything on behalf of Battlestate Games. The overlay is a separate window that reads log files and takes a screenshot on a hotkey; it never touches the game process or its memory. Battlestate Games decides what third-party software is allowed. For zero risk, use only the companion window on a second monitor.
</details>

<details><summary><b>Why doesn't the overlay show in fullscreen?</b></summary>

Exclusive fullscreen does not let Windows draw other windows over the game. Switch the game to Borderless in the graphics settings.
</details>

<details><summary><b>Does it work with the PvE mode and the Steam version?</b></summary>

Yes. Pick PvP or PvE prices in Settings. The log files are the same for the Steam version and the BSG launcher.
</details>

<details><summary><b>Does it slow down the game?</b></summary>

Barely. The overlay is a small window that redraws only when something changes, and the scan runs only when you press the hotkey (about 0.4 s on the test PC).
</details>

<details><summary><b>Where does the quest data come from, and is it up to date?</b></summary>

From the community API at tarkov.dev, which is maintained by players and updated after patches. The overlay caches it and refreshes on start. If a quest changed in a patch, it may take a short while to update there.
</details>

<details><summary><b>Is it free? Does it collect data?</b></summary>

Yes, it is free and open source under MIT. No account, no ads, no telemetry. It goes online only for quest and price data from tarkov.dev and to check GitHub Releases for updates.
</details>

## Roadmap

- [x] Quests for the loaded map, raid timer, completion from the game log
- [x] Loot price scan on a hotkey, raid haul, raid history
- [x] Layout editor, opacity, hotkeys, PvP / PvE prices
- [ ] "Items to keep" marker in the scan (needed for quests or the hideout)
- [ ] Second-monitor mode without the overlay
- [ ] Import and export of progress (TarkovTracker format)
- [ ] More interface languages

## Built with

<p>
<img src="https://img.shields.io/badge/Rust-core-263026?style=flat-square&labelColor=0b0d0b&logo=rust&logoColor=e9f0e4" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-263026?style=flat-square&labelColor=0b0d0b&logo=tauri&logoColor=e9f0e4" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-263026?style=flat-square&labelColor=0b0d0b&logo=typescript&logoColor=e9f0e4" alt="TypeScript">
<img src="https://img.shields.io/badge/data-tarkov.dev-263026?style=flat-square&labelColor=0b0d0b" alt="tarkov.dev API">
</p>

## Contributing

Bug reports, log samples from new game versions, icon-matching fixes and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; pull requests that read game memory, network traffic or send input to the game will be closed. Security issues go through [SECURITY.md](SECURITY.md).

<a href="https://star-history.com/#Silverclihunt35/tarkov-raid-overlay&Date"><img src="https://api.star-history.com/svg?repos=Silverclihunt35/tarkov-raid-overlay&type=Date&theme=dark" width="600" alt="Tarkov Raid Overlay star history"></a>

<a href="https://github.com/Silverclihunt35/tarkov-raid-overlay/graphs/contributors"><img src="https://contrib.rocks/image?repo=Silverclihunt35/tarkov-raid-overlay" alt="Tarkov Raid Overlay contributors"></a>

## License and disclaimer

MIT, see [LICENSE](LICENSE).

Tarkov Raid Overlay is an independent fan project. It is **not affiliated with, endorsed or sponsored by Battlestate Games**. Escape from Tarkov and Battlestate Games are trademarks of Battlestate Games Limited. Game screenshots in this repository are promotional images from the Escape from Tarkov Steam page, used for illustration only. Quest and price data come from the community project tarkov.dev, which is not affiliated with this project. Prices in the screenshots are examples.

<div align="center">
<br>
<p>If Tarkov Raid Overlay saved you an alt-tab, <b>⭐ star the repo</b> so other players can find it.</p>
<sub>Keywords: tarkov overlay, tarkov quest overlay, tarkov quest tracker, escape from tarkov overlay, tarkov price check, tarkov loot value, tarkov item scanner, tarkov quests by map, tarkov raid timer, tarkov pve prices</sub>
</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.