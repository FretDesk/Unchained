# FretDesk Backstage Unchained 3.1.4

**Bring your own song library to Stage Tour on Steam for Windows.** Unchained adds local custom songs and shared song selection in private parties to the Backstage QoL tools.

> [!WARNING]
> **Crossplay does not work.** Both players need Stage Tour on Steam for Windows, the same version of Unchained and their own matching copies of each custom song.

**[Download Unchained 3.1.4 for Windows x64](https://github.com/FretDesk/Unchained/releases/download/unchained-v3.1.4/FretDesk-Backstage-Unchained-3.1.4-Windows-x64.zip)** · [Release notes and checksum](https://github.com/FretDesk/Unchained/releases/tag/unchained-v3.1.4) · [All 92 controller profiles](docs/CONTROLLERS.md) · [Get help](https://github.com/FretDesk/Unchained/issues)

## 3.1.4 · Finding Duel, Singers and Co-op Tour

- **Duel & Setlists** now appears in **Quickplay → Find**. Open it to apply your filters and reach Duel, saved setlists, Ghost races, party settings, favorites, records, your library and random songs. Press **Select** on the song list for the same menu.
- **Settings → Mod → Singers** opens the vocal controls again. Adjust countdowns for intros and breaks. Enable pitch adjustment to see per-player settings for offline custom songs and Practice.
- **Co-op Tour** rechecks party privacy, the current host and your controller when you open Play. A status message explains what’s still needed if Tour stays locked.
- **Party song headers** group shared songs by the selected sort. Hold **Find** and strum to jump between groups.

**Already have Unchained?** Close Stage Tour and Keybinds. In Backstage, choose **Updates → Check now → Update to 3.1.4** on each PC. Your saved library links and settings carry over.

## Quickplay with friends

In Quickplay, press **Select** on a song to open **Duel & Setlists**. Load a setlist, race a saved performance or set up a mixed-instrument Battle. Private parties can alternate picks, adjust timers, vote to restart and play a rematch.

## Duel, setlists and player records

| What you want to do | Where to start |
| --- | --- |
| Play a Duel | In Quickplay, press **Select → Duel**. Choose Face-Off, Precision, Battle or Team Battle. Try a single song, a series or a points cup. |
| Save a set | Open **Select → Current setlist** to load, arrange or save songs. Mark favorites or suggest shared picks to a private party. Each player confirms online picks through Stage Tour. |
| Race a saved performance | **Select → Ghost race** compares your score every ten seconds with your best run or a saved friend’s run. Share through **Records** with the same part and difficulty. |
| See where to practice | In **Records**, review each player’s runs by instrument, difficulty, modifiers and speed. Enable Quickplay history for personal bests and recurring trouble spots. |
| Check your library | Open **Library** for weekly picks, alternate charts and a read-only review of duplicate, unreadable or unsupported entries. |
| Know when to come back in | In **Settings → Mod → Singers**, adjust the countdown for long intros and breaks on any instrument. A fixed microphone pitch offset is optional per player in offline custom songs and Practice, outside Duel. |
| Customize a highway | In **Settings → Mod → Player views**, adjust each player’s highway, note size and hold indicators. Enable live inputs or compare your pace with your best run. |

**Duel and the new online features are experimental.** Installation, song matching and multiplayer simulations passed offline tests. Live two-PC gameplay, microphones and in-game rendering still need confirmation. Duel uses a separate scoreboard. Public matchmaking stays unchanged.

## Set up your library

1. Run the Steam game once and close it. Extract the full Windows ZIP to a new folder outside Stage Tour and open **FretDeskBackstage.exe**. In Backstage, use **Choose game folder** to select the folder containing `StageTour.exe`. In Steam, **Manage → Browse local files** opens the correct installation.
2. With the game closed, choose **Install / Repair**. Open **Custom songs → Song folders**.
3. Drag in a library folder, paste a path or browse the drives. Choose **Add folder** and **Save folders**. Backstage links to the songs where you keep them.
4. Launch from Backstage. Open **Quickplay → Find → Instruments** and check each part you need. Choose **Drums** and **Vocals** together to see only charts with both parts. **Clear required instruments** keeps your other filters.

## Quickplay

- Select **Search...** beside **Find Songs**, type a search and choose **Done**. **Sort By → Best accuracy** puts your highest percentages first.
- Tap **Find** again, press **Select**, or choose **Confirm** at the top to apply your changes. On the main Find panel, **red Back** clears filters. In a private party, the shared library still applies.
- On the song list, press **Select** for **Duel & Setlists**. Under **Random song**, **Random in Section** picks from the highlighted group. **Random** picks from all matching songs.
- Hold **Find**, strum to a section and release to jump. Song names, artists and headings can use installed Windows fonts for characters missing from the game’s fonts.

## Play with a friend

1. In Stage Tour, create a **Private** or **Friends Only** party and invite your friend. Both players need Unchained 3.1.4. Open Quickplay and wait for the shared count.
2. Press **Select → Party settings** on the song list. The host can choose one to four songs per player, adjust the final countdown, or choose **Wait for everyone**. Picks alternate each round. For a first Duel, choose **Face-Off** on both PCs and play **Signal Check** on Lead. Match the format, difficulty, speed and modifiers. Submit the song and ready up as usual.
3. For different instruments, try **Battle**, including guitar against vocals. Choose a power before the song. Two qualifying turns at 90% or better charge it for the next contested turn. With four competitors, **Team Battle** pairs seats 1 and 3 against 2 and 4. Choose **Off** for standard co-op.
4. During a private song, **Ctrl+R** requests a restart. Afterward, choose **Rematch** in Party settings. Both actions require everyone’s agreement.

**Experimental co-op Tour** can share host checkpoints and offer shared customs compatible with both instruments. Use one player per PC, spare save slots and **Settings → Mod → Tour → Co-op Tour**. Wait for **Private Tour ready** on both PCs. Each player controls their own menus and song start. Live two-PC verification is still needed. Read `START HERE.txt` first.

**How matching works.** Quickplay compares loaded chart IDs, timing, stem layouts and available cached audio fingerprints. This avoids reading every audio file while browsing. The shared list shows candidates. Both PCs check the selected files before play, so a re-encoded track can still fail at selection. **No song files are transferred.**

If the shared count stalls, see `FRIEND-PLAYTEST.txt` or use **Backstage → Guide → Connection report**. For a missing song, clear filters on both PCs and check the chart, audio and timing settings.

## What else is included

- Quickplay remembers confirmed filters between songs in the same session. Supported color tags appear on custom song headers.
- On slow drives, Unchained can load the last complete index for the same folders while scanning continues. New entries discovered in the background appear on the next launch.
- Enable **Save Quickplay history** to keep local scores and stars for custom songs. **Play Again** records a new attempt and keeps your best result.
- Open **Controllers** and **Soundcheck** to choose an instrument profile and test it. **Keybinds** lets you edit Menu and Gameplay controls.
- In **Statistics**, review local Quickplay history and timing. In **Settings → Mod**, tune instrument response, customize your highway or adjust vocal Octane options. Press **F1** in Backstage for the full guide.
- Startup update notifications are on by default. Automatic installation is optional.

## Troubleshooting

If the Mod menu is missing, verify the Steam folder and drive, run **Install / Repair** with the game closed and check `BepInEx/LogOutput.log`. The loader console stays hidden. If Windows reports an Application Control block, keep Windows protection enabled.

The public package uses Stage Tour’s standard characters. It includes no personal music library. Use content you have permission to play. Please keep song files and download links out of issue reports.

## Choose your edition

| What you want | Where to go |
| --- | --- |
| Custom songs and private parties with matching libraries | [Unchained 3.1.4](https://github.com/FretDesk/Unchained/releases/tag/unchained-v3.1.4) |
| The built-in catalog with Quickplay search, statistics and highway options | [Backstage QoL](https://github.com/FretDesk/FretDesk) |
| A controller mapper that leaves the game installation alone | [FretDesk Standalone](https://github.com/FretDesk/Standalone) |

For help, [open an issue](https://github.com/FretDesk/Unchained/issues) with the game and Unchained versions, steps to reproduce the problem and what each player saw. Remove personal information before attaching logs.

Unchained builds on [Stage Tour Enhanced](https://github.com/tonka4rly/stage-tour-enhanced). See the included license notices. Unchained is an unofficial community mod. Publisher approval and online account safety are unconfirmed.
