# TTracker

An Escape from Tarkov companion that runs on your own PC: interactive maps with your live position, squad positions,
automatic quest tracking, map layers, an overlay for one-monitor players and an inventory value scanner. Free, with nothing to set up.

TTracker only reads screenshot files and the game's own log files. It never touches the game: no injection, no memory reading.

## Install
1. Download **[TTracker-Setup.exe](https://github.com/Paancaakes/TTracker/releases/latest/download/TTracker-Setup.exe)** and run it.
   Windows may say *Windows protected your PC* because TTracker isn't signed: click **More info > Run anyway**.
   It installs for your Windows user only (no administrator rights needed) and adds TTracker to the Start menu.
2. TTracker opens in your browser, and a TTracker icon appears by the clock. If Windows asks about network access, **Allow**
   lets your phone open TTracker too (Cancel is fine if you don't need that). A short welcome shows the first steps.
3. In Tarkov, set a key for the **Screenshot** action (Settings > Controls; a mouse side button works well). Press it in a
   raid and your arrow jumps to where you are.

Updates: TTracker tells you when there's a new version - click **Update now**. To uninstall: Windows **Settings > Apps >
TTracker > Uninstall** (it asks whether to keep your squad, history and settings).

Closing the browser tab does not stop TTracker. Open it again from the Start menu; to stop it, right-click the tray icon and
choose **Quit TTracker**.

<details><summary>Prefer no installer?</summary>

Download [TTracker.zip](https://github.com/Paancaakes/TTracker/releases/latest/download/TTracker.zip), unzip it anywhere and double-click
**Start TTracker.bat**. Everything works the same.
</details>

## What it does
- **Live position.** Tarkov writes your position and facing into every screenshot's file name. TTracker reads the name,
  moves your arrow and switches map automatically (from the game log). Only TTracker's newest screenshots are kept, so
  they never pile up.
- **Every map.** Including Labs, the Labyrinth and Icebreaker (all their floors and decks).
- **Floors.** *Auto floor* follows your height, or pick a floor with the on-map buttons (PageUp/PageDown). In a raid, quest markers
  show a green ring when they're on your floor, or ▲/▼ and their floor when they're above or below you (the HUD says it too).
- **Map layers.** Extracts, transits, spawns (PMC/Scav/boss), valuable loose loot (set a minimum ₽), containers,
  locked doors with the key they need, hazards and more. Every kind has its own symbol (the sidebar list doubles as
  the legend); markers on other floors are faded.
- **Quests.** With *Auto from game*, quests you accept are ticked and their objectives show on the map as red **!** markers;
  finished quests drop off. The game only writes this between raids. Tick or untick anything yourself; collapse long
  descriptions with the arrow.
- **Squad.** Click **Squad**, set your name and share the code. Everyone with the same code sees each other's arrows,
  over the internet with no port forwarding. Positions update when each player takes a screenshot. In a raid, the
  squad list says whether each friend is **in your raid** or in a different one (if the group got split while matching).
  **Automatic squad:** just group up in Tarkov. When your group starts searching for a match, everyone in it who runs
  TTracker shares positions automatically - no code needed (it's keyed to the game's own group id, so only your group
  can join). The squad window also shows your Tarkov group members' level and Scav cooldown. Can be switched off there.
- **Raid timer.** Counts down the time left in the top bar from the moment the raid starts (read from the game log;
  hover it for the server you're on). On Lighthouse and Reserve the Armored Train label shows when it arrives, when
  it's there and when it has left (approximate timings from the wiki). Your arrow also jumps to your spawn by itself.
- **Pings and pins.** ⚑ ⚠ 💰 on the map, then click: your squad sees the ping for 30 s (Alt+click = quick ping).
  Right-click the map for a personal pin with a note.
- **Tarkov time.** In the menu, the top bar (and the HUD, while the game is open) shows the in-game time for both raid times you can pick.
- **Share an idea.** At the bottom of ⚙ Settings: sent anonymously and encrypted, like bug reports (a few a day at most).
- **Squad check.** Before a raid, the Squad panel shows the map, time slot and queue estimate, and each player's level, health, ready-up and kit value,
  their weapon with loaded ammo and pen, armor class and helmet. Yellow tag: no helmet; red: no armor or no meds. Click a player for the full kit and their
  secure container (optional, in Settings). It folds to one line once the raid starts.
  It comes from the game log when they join or ready up (your own isn't logged). Shown on your PC only.
- **Squad quests.** Squad players' active quests show as coloured dots in the quest list (and their objectives on the map in
  their colour); 🎯 Where to go ranks the maps by everyone's open objectives, with who has what and the keys you need. Can be turned off in 👥 Squad.
- **Raid ends.** An ✕ marks your last known position when a raid ends (and your squad players' in their colour). The game
  doesn't log deaths or extracts, so it means "ended around here".
- **Squad markers.** Pick a colour and shape for your marker in 👥 Squad; your squad sees you that way.
- **🎒 Bring.** The side panel lists what your active quests on the current map need you to carry in: markers, WI-FI cameras,
  items to plant, quest items and keys (with your squad players' needs in their colour, if they share quests). Click a line once
  it's done. Keys you own are marked "✓ you have it".
- **🔑 My keys.** Keys seen in your stash screenshots (in the menu) are remembered. In *Keys & locks*, "Only locks I have the key
  for" hides the rest, and every lock's tooltip says when you have its key. Open key tools and keycard holders before the
  screenshot - TTracker can't see inside closed containers. Remove keys you sold from the list.
- **📋 Recap.** Under *Tonight*, 📋 Recap makes a picture of the night (raids, maps, time in raid and in queue, flea sales, who
  you played with) to paste in Discord. No squad code, positions or gear are in it.
- **Screenshots stay tidy.** TTracker keeps only its newest screenshots (3, 10 or 25 - ⚙ Settings) and, when it starts, shrinks
  screenshots taken while it was closed (to small JPEGs, ~5% of the size) and moves them to the Recycle Bin, where you can
  restore them; if it finds more than 500, the oldest are deleted. Screenshots from before you used
  TTracker are never touched. Tip: bind Tarkov's screenshot key to a mouse side button for a steady map without the flood.
- **Health on the HUD.** A screenshot of your gear screen (Tab in a raid, or the character screen) also reads your health,
  hydration and energy from the line under your character, and your squad sees them on their HUD.
- **Discord pictures.** In 👥 Squad, **Log in with Discord** puts your Discord picture on your marker, in your squad's list and on
  their HUD. Discord only gives TTracker your name and picture, and TTracker doesn't keep the login. **Remove** takes it off.
- **HUD over the game.** Turn it on in ⚙ Settings: a small see-through block on top of the game, out of the way. Tick what it
  shows:
  - **Squad** - each squad player with health, hydration and energy, and an arrow (like an old racing game) with the distance.
    "✕ raid over" when one leaves your raid; in the menu, who has their Scav ready.
  - **Pings** - your squad's pings for 30 seconds, with an arrow to the spot.
  - **Nearest extract** - only extracts that are always open with nothing needed (no chance, flare, key, power, payment or
    co-op). Which extracts you get depends on where you spawned, so: **double-tap O** (the extract list), **then press your screenshot key** once a raid.
    TTracker reads the extract list in that screenshot and from then on only points to always-open extracts that are in it.
    Without one it goes by where you spawned (from the game log or an early screenshot). Maps where every extract has a
    condition (Reserve, Labs) and Scav runs say "check O" instead of pointing somewhere that might be closed.
  - **Quest objective** - the nearest objective of your active quests on this map.
  - **Train** - when the Armored Train comes and goes on Lighthouse and Reserve.
  - **Goons** - their latest reported map.
  - **Raid timer** and **scan value** - off unless you want them.
  - **Floors** - a squad player's floor ("2F", "3F", "BSMT") under their distance, gold when it isn't yours.

  Pick the corner, or click **Move it…** and drag it anywhere (for example clear of the extract list O shows in the top right),
  plus size and opacity. Arrows either turn with you (from your last screenshot) or point like the map, north up. Clicks go
  straight through it and **Ctrl+Shift+H** hides or shows it. Tarkov has to be in **borderless** or windowed mode; Windows can't
  draw over exclusive fullscreen. It only draws what TTracker already knows - it never touches the game.
- **Characters.** Your PvP, seasonal and PvE characters each keep their own quests, ticks and keys. TTracker follows the
  one you pick in the game (a "Seasonal" badge shows next to Quests), or pin one in ⚙ Settings. The seasonal character only
  sees the quests it can get.
- **Raid alert.** A sound when you spawn in, right before the raid starts (often only seconds), so you can tab out while
  you queue and load. Pick Chime, Ping or Alarm, or your own MP3/WAV, and the volume, in ⚙ Settings. It plays on the PC even with
  TTracker's page closed; a phone with TTracker open can play it too (switch it on in that phone's ⚙ Settings).
- **Raid history.** "Tonight" in the side panel: raids, time in raid, time waiting, maps, who you played with and what you
  sold. 📜 Raid history adds this week by map (with your active quests on each map) and every raid by day with its length,
  queue wait, server and ping. Read from the game's logs, kept in your user folder. The logs don't say whether you survived:
  press your screenshot key on the end-of-raid screen and the raid gets a KIA or survived tag.
- **Diagnostics.** 📊 next to ⚙: your last raid's server, ping, packet loss and loading stages against your usual, desync
  corrections, recent raids, the game's health this session (files check, Tarkov server response times, errors, audio
  dropouts) and your graphics setup. From the game's own logs; nothing is sent anywhere.
- **Flea sales.** Today's flea sales total, the last 7 days and the latest sales, read from the game log and kept in your
  user folder (never shared).
- **Goons.** "Goons: Customs · 25m ago" in the top bar is the latest player report (via tarkov.dev; highlighted when it's your map,
  faded after 2 hours, hidden after 6 hours or when tarkov.dev can't be reached). Reports can be wrong or late.
- **Trader restocks.** The ⟳ pill in the top bar shows the next trader restock; click it for all traders (times from tarkov.dev).
- **Updates.** TTracker tells you when a new version is out. Click **Update now** and it downloads, checks and installs it,
  then restarts by itself (your settings, squad and history are kept). "Download instead" is there as a backup.
- **Phone / second screen.** Click **Phone** and scan the QR code (same Wi-Fi).
- **Inventory value.** Open your stash or a container (in the menu or in a raid) and press your screenshot key. The value
  pops up in the corner of the map, so you don't have to tab out.
  - ⤢ opens the full view, where every item is framed with its price (gold = most ₽ per slot). Click an item to correct it.
  - Stack sizes are read from the item's corner number. "20/400" uses and "10/10" mag rounds are not counted as stacks.
  - **Beta:** the item's printed name is read too, to check the picture match and fix look-alikes. The corner number is
    checked as well (a stack must be a stackable item; "6/9" must be an item with 9 uses). Empty slots, quick slots and your own dog tag are skipped.
  - Gear-screen slots (headwear, earpiece, weapons on sling, holster...) are read by their printed name.
  - `≈` marks a weapon estimate: the base gun price, without attachments.
  - A small `→ Therapist` appears when a trader pays more than the flea market.
  - 📍 on a key shows its lock on the map.
  - **+ Stash history** tracks your stash value over time. Screenshots taken within 15 minutes of each other count as one
    stash, so stashes you have to scroll through still add up.
  - Closed containers aren't seen inside: open them first.

## Sharing it
Easiest: **👥 Squad > 🔗 Copy invite** copies a message with the download link and your squad code - paste it to a friend.
Or right-click the tray icon and choose **Share with a friend** (also in ⚙ Settings) to copy the download link. Your squad
name and code, settings, quest ticks, stash history and logs are never part of the download: they live in your Windows user
folder (`%APPDATA%\TTracker`), not in the app folder.

## Privacy and safety
- Squad positions go through a free public relay (HiveMQ, with EMQX as backup), encrypted with your squad code
  (AES-256-GCM). The relay only ever sees random bytes. Anyone with your code can see your position, so share it only
  with your squad.
- TTracker answers only on your PC and your home network (for the phone view). Other devices on your Wi-Fi can view
  the map but can't see your squad code, change your settings or quit TTracker. Websites you visit can't control it.
- Map, quest and price data come from tarkov.dev's public data and are cached in `cache/`.

## Troubleshooting
- **Arrow doesn't move.** Check the top bar: it shows your screenshot key, or a warning if none is bound.
- **Something looks old after an update.** Quit TTracker from the tray, start it again, and press Ctrl+F5 in the browser.
- **Squad stays "connecting".** Check that you're online. Right-click the tray icon > **Show log file** and send the last few lines.
- **Arrow is a bit off.** Take a screenshot, click **Fix position**, then click where you really are. 2-3 points far apart
  also fix scale and rotation. Fixes are saved in `%APPDATA%\TTracker\calibration.json` and survive updates.
- **A warning in the side panel** (orange) means Windows or an antivirus is blocking something TTracker needs, or a game
  update changed what it reads. Open **How to fix it** - it says what to do, and goes away by itself once it works.
- **Bug report.** ⚙ Settings → *Make a bug report* makes a text file you can read first and then send to whoever helps you
  with TTracker. Your names, squad code, squad players, Discord, game ids, Windows user, PC name and IP addresses are taken
  out; TTracker never sends it anywhere itself.
- `TTracker (debug).bat` starts TTracker and shows its log as it's written.

## Settings
Everything is detected automatically:
- the Documents folder, by asking Windows, so OneDrive and other drives work
- the game's Logs folder, from the launcher settings or by searching every drive
- your screenshot key, from the game log
- `config.json` is only for overrides: `port`, `screenshotsDir`, `logsDir`, `keepScreenshots` (0 = keep all) and
  `gameMode` (`regular` or `pve`)

## For developers
- `TTracker.exe` is a Node.js 22 single-executable build of `server.js`. The other files stay next to it and are read from
  disk, so changes to `public/`, `data-bundle.js`, `squad.js` and `sharezip.js` need no rebuild. After changing `server.js`,
  bump `VERSION` in it and rebuild with `bash tools/build-exe.sh`, or just run `node server.js`.
- Position: `date[time]_x, y, z_qx, qy, qz, qw_speed (n).png`; yaw comes from the quaternion. The map's Leaflet CRS uses
  tarkov.dev's `maps.json` (transform, coordinateRotation, bounds; latlng = [z, x]).
- Map detection: "scene preset path:maps/..." in `Logs\log_*\*application*.log`.
- Quests: push-notification logs, type 10 = started, 11 = failed, 12 = completed.
- Data: `json.tarkov.dev/{regular|pve}/{tasks,maps,items,traders}` are turned into one bundle by `data-bundle.js`.
  It is rebuilt every 6 hours in a separate short-lived process (`TTracker.exe --build-bundle`), skipped when the raw data
  hasn't changed. A fresh install starts from `data/starter_*.json.gz` (made with `tools/make-starter.js`) until then.
- Scanner (`public/scanner.js`): it finds grid cells from the separator lines, then matches each cell against tarkov.dev
  grid images. Reference features are built once per PC and kept in the browser. Stack numbers are read with glyph
  templates cut from real game screenshots. Item names are read with letter templates cut from tarkov.dev's item images
  (`public/names.json`) and fuzzy-matched against the candidates, or against every item when none fit.

## Credits and licenses
Map art: tarkov.dev SVG maps (the-hideout/tarkov-dev-svg-maps, CC BY-NC-SA 4.0, non-commercial; credit the authors).
Data: tarkov.dev. Which extracts are always open, by spawn side: adapted from the Single Player Tarkov project's map data
(sp-tarkov/server-csharp, CC BY-NC-SA 4.0), checked against the EFT Wiki and real in-raid extract lists. Libraries: Leaflet (BSD-2),
qrcode-generator (MIT), jpeg-js (BSD-3), Rajdhani font (SIL OFL 1.1), Node.js (MIT).
TTracker is a fan project and is not affiliated with Battlestate Games.

**License:** free for personal use; not open source. Don't republish, modify or sell it - share the official download link
instead (https://github.com/Paancaakes/TTracker). See `LICENSE`.
