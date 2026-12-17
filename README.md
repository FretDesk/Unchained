# FretDesk Backstage Unchained 2.1.8

**Bring your own song library to Stage Tour on Steam for Windows.** Unchained adds local custom songs and shared song selection in private parties to the Backstage QoL tools.

> [!WARNING]
> **Crossplay does not work.** Both players need Stage Tour on Steam for Windows, the same version of Unchained and their own matching copies of each custom song.

**[Download Unchained 2.1.8 for Windows x64](https://github.com/FretDesk/Unchained/releases/download/unchained-v2.1.8/FretDesk-Backstage-Unchained-2.1.8-Windows-x64.zip)** · [Release notes and checksum](https://github.com/FretDesk/Unchained/releases/tag/unchained-v2.1.8) · [All 92 controller profiles](docs/CONTROLLERS.md) · [Get help](https://github.com/FretDesk/Unchained/issues)

## What’s new in 2.1.8

- **Faster comparisons in private parties.** Update both PCs. They can check several groups of songs at once and reuse checks for unchanged files. The first comparison still reads the shared charts and audio. Both PCs check the song again when you pick it.
- **Quickplay remembers confirmed filters between songs.** Search, required instruments, video, Hide FCs and Best accuracy stay active for this session. Use **Find → red Back** to clear them.
- **Large libraries can open from a saved index.** After five seconds, Unchained can show a complete index for the same folders while scanning continues. Changes found in the background appear the next time you launch.
- **Custom scores and stars stay on this PC.** Enable **Save Quickplay history** and check the same instrument in Quickplay. **Play Again** records a new attempt and keeps your best result.

## Set up your library

1. Run the Steam game once and close it. Extract the full Windows ZIP to a new folder outside Stage Tour and open **FretDeskBackstage.exe**. In Backstage, use **Choose game folder** to select the folder containing `StageTour.exe`. In Steam, **Manage → Browse local files** opens the correct installation.
2. With the game closed, choose **Install / Repair**. Open **Custom songs → Song folders**.
3. Drag in a library folder, paste a path or browse the drives. Choose **Add folder** and **Save folders**. Backstage links to the songs where you keep them.
4. Launch from Backstage. Open **Quickplay → Find → Instruments** and check each part you need. Choose **Drums** and **Vocals** together to see only charts with both parts. **Clear required instruments** keeps your other filters.

## Quickplay in 2.1.8

- Select **Search...** beside **Find Songs**, type a search and choose **Done**. **Sort By → Best accuracy** puts your highest percentages first.
- Tap **Find** again, press **Select**, or choose **Confirm** at the top to apply your changes. On the main Find panel, **red Back** clears filters. In a private party, the shared library still applies.
- On the song list, press **Select** for **Options**. **Random in Section** picks from the highlighted group. **Random** picks from all matching songs.
- Hold **Find**, strum to a section and release to jump. Song names, artists and headings can use installed Windows fonts for characters missing from the game’s fonts.

## Play with a friend

Create a private party in Stage Tour and invite your friend. Wait for the shared count in Quickplay. Each PC checks its own library and the song picker shows matching customs. **No song files are transferred.** If a song is missing, check that you both have the same chart and audio version.

Start with the included **Signal Check** chart. A live two-PC playthrough of 2.1.8 still needs testing. See `FRIEND-PLAYTEST.txt` for the test steps and tips if the shared count stalls. Re-encoded audio or different stems can prevent a match.

## What else is included

- Supported color tags appear on custom song headers.
- Open **Controllers** and **Soundcheck** to choose an instrument profile and test it. **Keybinds** lets you edit Menu and Gameplay controls.
- In **Statistics**, review local Quickplay history and timing. In **Settings → Mod**, tune instrument response, customize your highway or adjust vocal Octane options. Press **F1** in Backstage for the full guide.
- To update, close Stage Tour and Keybinds and choose **Backstage → Updates → Check now → Update to 2.1.8**. Startup notifications are on by default. Automatic installation is optional. Both players should use the same Unchained version.

## Troubleshooting

If the Mod menu is missing, verify the Steam folder and drive, run **Install / Repair** with the game closed and check `BepInEx/LogOutput.log`. The loader console stays hidden. If Windows reports an Application Control block, keep Windows protection enabled.

The public package uses Stage Tour’s standard characters. It includes no personal music library. Use content you have permission to play. Please keep song files and download links out of issue reports.

## Choose your edition

| What you want | Where to go |
| --- | --- |
| Custom songs and private parties with matching libraries | [Unchained 2.1.8](https://github.com/FretDesk/Unchained/releases/tag/unchained-v2.1.8) |
| The built-in catalog with Quickplay search, statistics and highway options | [Backstage QoL](https://github.com/FretDesk/FretDesk) |
| A controller mapper that leaves the game installation alone | [FretDesk Standalone](https://github.com/FretDesk/Standalone) |

For help, [open an issue](https://github.com/FretDesk/Unchained/issues) with the game and Unchained versions, steps to reproduce the problem and what each player saw. Remove personal information before attaching logs.

Unchained builds on [Stage Tour Enhanced](https://github.com/tonka4rly/stage-tour-enhanced). See the included license notices. Unchained is an unofficial community mod. Publisher approval and online account safety are unconfirmed.
