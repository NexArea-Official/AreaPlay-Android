<p align="center">
  <img src="docs/logo-android.png" width="150" alt="Area Play logo">
</p>

<h1 align="center">Area Play</h1>
<p align="center"><b>A fast, good-looking game launcher for Android, made for controllers</b><br>Android Edition</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/NexArea-Official/AreaPlay-Android?label=download&color=3a8bff" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-1d5fd0" alt="Android 8.0 or later">
  <img src="https://img.shields.io/badge/languages-6-5fe0ff" alt="English, French, Spanish, German, Italian, Portuguese">
</p>

<p align="center">
  <a href="../../releases/latest">⬇ Download</a> ·
  <a href="https://youtu.be/Md9srT3uzi8">▶ What's new in 1.3 (video)</a> ·
  <a href="https://youtu.be/Ywxwocod3X0">▶ Watch the trailer</a> ·
  <a href="README.fr.md">Version française</a>
</p>

---

**Area Play** puts all your games on one screen: **Android games, apps and the ROMs of your retro consoles**, with covers and backgrounds downloaded automatically. Pick a game with your controller, press A, play.

And with **Multiplayer mode**, a friend plays with you **on their own phone**: the game runs on yours, its picture appears on theirs, and each player holds a controller.

> Designed, drawn and tested by me on a real phone with a controller, developed with the help of an AI.

![Area Play home screen](docs/screenshots/01_accueil.png)

<table>
  <tr>
    <td><img src="docs/screenshots/02_systemes.png" alt="Your systems"></td>
    <td><img src="docs/screenshots/03_carrousel.png" alt="Carousel view"></td>
    <td><img src="docs/screenshots/04_liste.png" alt="List view"></td>
  </tr>
  <tr>
    <td align="center">Your systems</td>
    <td align="center">Carousel view</td>
    <td align="center">List view</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05_catalogue.png" alt="Catalogue view"></td>
    <td><img src="docs/screenshots/06_fiche.png" alt="Game sheet"></td>
    <td><img src="docs/screenshots/08_jaquette.png" alt="Choose another cover"></td>
  </tr>
  <tr>
    <td align="center">Catalogue view</td>
    <td align="center">Game sheet</td>
    <td align="center">Choose another cover</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/07_collections.png" alt="Collections"></td>
    <td><img src="docs/screenshots/09_sauvegardes.png" alt="Saves"></td>
    <td><img src="docs/screenshots/10_noel.png" alt="Christmas theme"></td>
  </tr>
  <tr>
    <td align="center">Collections</td>
    <td align="center">Saves</td>
    <td align="center">Christmas theme</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/11_menu_rapide.png" alt="Quick menu (hold START)"></td>
    <td><img src="docs/screenshots/12_transfert.png" alt="Wi-Fi transfer"></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">Quick menu (hold START)</td>
    <td align="center">Wi-Fi transfer</td>
    <td align="center"></td>
  </tr>
</table>

<h3 align="center">New in 1.3</h3>
<table>
  <tr>
    <td><img src="docs/screenshots/14_vitrine.png" alt="Showcase view"></td>
    <td><img src="docs/screenshots/15_steamgriddb.png" alt="Your art from SteamGridDB"></td>
    <td><img src="docs/screenshots/16_carrousel_systemes.png" alt="Systems carousel"></td>
  </tr>
  <tr>
    <td align="center">Showcase view</td>
    <td align="center">Your art from SteamGridDB</td>
    <td align="center">Systems carousel</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/17_mes_stats.png" alt="My stats"></td>
    <td><img src="docs/screenshots/18_trophees.png" alt="Trophies"></td>
    <td><img src="docs/screenshots/19_bilan.png" alt="Year in review"></td>
  </tr>
  <tr>
    <td align="center">My stats</td>
    <td align="center">Trophies</td>
    <td align="center">Year in review</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/20_transfert_jeux.png" alt="Game transfer"></td>
    <td><img src="docs/screenshots/21_transfert_envoi.png" alt="Sending a game"></td>
    <td><img src="docs/screenshots/22_langues.png" alt="6 languages"></td>
  </tr>
  <tr>
    <td align="center">Game transfer</td>
    <td align="center">Sending a game</td>
    <td align="center">6 languages</td>
  </tr>
</table>

## Multiplayer mode

Two players, two screens, one game, with no special version of the game. Each phone shows the full game picture: in split-screen games, both players see the whole split screen.

![Multiplayer mode: the same game on player 1's and player 2's phones](docs/screenshots/13_multi.png)

- **The game runs on your phone** (any emulator: PS1, N64, GameCube, SNES…). Its picture and sound are copied to player 2's phone, live.
- **Both controllers connect to your phone** (Bluetooth): the emulator sees two players, as on a real console.
- **Player 2 only needs AreaLink**, a small app that Area Play hands over itself: player 2 scans a QR code, AreaLink downloads straight from your phone. No store, no account.
- **Anywhere:** Area Play creates its own direct Wi-Fi network (5 GHz), so you can play in the car, on the train or at a friend's, with no router and no mobile data. At home, both phones can also use the same Wi-Fi.
- **Reworked in 1.2 and 1.3:** lower delay, automatic choice of the best network, picture sent like game streaming apps do (no freeze when a packet is lost), optional 30 fps for player 2.
- Open it from **Multiplayer** in the left menu: the window guides you step by step (join the network, install AreaLink, connect the controllers).

**TV sharing** works the same way: install AreaLink on a Fire TV or Google TV and your phone's screen and sound go to the TV.

## Features

### Your whole library, in one place
- **Android games, apps and ROMs** on one screen, each system with its own tile.
- **Retro games launched directly** in the right emulator: RetroArch, DuckStation, PPSSPP, Dolphin, NetherSX2, melonDS, Azahar, Flycast, Mupen64Plus FZ, the EX+ emulators (GBA.emu, Snes9x EX+, MD.emu…), Redream, ScummVM and more. Choose the emulator per system in *Settings ▸ Library ▸ Emulators*.
- **Home screen** with the last game played in large and *Recently played* below.

### Covers and backgrounds, automatic
- **One button downloads everything:** box art and full-screen backgrounds for the whole library.
- **Smart name matching**, your region first, and another version of a cover when you prefer a different edition.
- **Your own images** for any game, or sent from a PC with the Wi-Fi transfer.

### Browse your way
- **Five views per menu:** carousel, grid, list, catalogue and **Showcase**, with banners, logos and covers from [SteamGridDB](https://www.steamgriddb.com) (free key of your own, *Settings ▸ Library ▸ SteamGridDB*).
- **Choose a game's images** from SteamGridDB (SELECT ▸ *SteamGridDB images…*): cover, banner and logo side by side, in tabs.
- **Systems as a carousel** (the console in large with its name and stats), tile frame optional.
- **Game sheet** (Y), **instant search**, favourites, collections, recently played, sorting.
- **Per-game options** (SELECT): favourite, collections, rename, cover, background, saves, hide.
- Made for **controllers** (tested with a GameSir X5), touch works everywhere too.

### Make it yours
- **Themes** (Christmas and New Year themes are offered at their dates), **accent colours**, **wallpapers**, a **dynamic background** from the selected game's art.
- **English, French, Spanish, German, Italian and Portuguese (Brazil)**, picked from the phone language.

### Handy tools
- **Saves:** copies of your emulator saves, automatic copy after each game, one common folder (see below).
- **Storage:** see the space taken by each game and delete it. A game can also be deleted from its SELECT menu.
- **My stats:** play time, most played games and consoles, milestones, habits, 18 trophies, and a **year in review** to share.
- **Game transfer** between Area Play devices on the same Wi-Fi (*Settings ▸ Network*, or the quick menu): both lists side by side, games sent with all their files.
- **Quick menu** (hold START), **Wi-Fi transfer** from a PC or a phone, **updates from the app**, and *What's new* in *Settings ▸ System*.

## Install

1. Download **`AreaPlay.apk`** from the [latest release](../../releases/latest).
2. Open it on your phone. Android asks to allow installs from this source: that's normal.
3. Launch **Area Play** and choose your ROM folder (*Settings ▸ Library*). It is scanned once, then only when you ask.

**Requirements**

- Android 8.0 or later. Tested on a Samsung Galaxy A53 (Android 16) with a GameSir X5 controller.
- The emulators you want to use, installed from their usual source. Area Play never ships emulators, BIOS files or games. Use your own legally obtained games.
- For Multiplayer mode: a second phone (Android) for player 2 and two controllers.

### Updates

When a new version is out, a small notification appears in Area Play. The APK is downloaded and checked (size and checksum), then Android asks you to confirm the install. Settings, covers and saves are kept.

## Saves

*Settings ▸ Library ▸ Saves*, or *Saves…* in a game's SELECT menu.

- Each game shows **Up to date** or **Not up to date**. Make a copy, put a copy back in one press (the current save is copied first). The last 3 copies of each game are kept.
- **Bulk backup** of all your games, and an **automatic copy** when you come back from a game.
- Everything goes to one folder, `<ROM folder>/AreaPlay/sauvegardes`, sorted like Emulation Hub:
  - `Historique/<Maker>/<System>/<game>/<date>/`: the dated copies;
  - `Partage/<Maker>/<System>/`: the latest save of each game. Copy this folder to keep your saves safe.
- If `Partage` holds a newer save than the game's own one, Area Play asks before launching: restore and play, keep mine, or cancel.

Android keeps some emulators' saves private: *Settings ▸ Library ▸ Emulators* shows, for each one, whether its saves are managed.

| Emulator | Saves |
|---|---|
| EX+ emulators (GBA.emu, GBC.emu, Snes9x EX+, NES.emu, MD.emu, PCE.emu, NGP.emu, Saturn.emu), melonDS | Managed (next to the ROM) |
| Dolphin, PPSSPP | Managed once you allow their folder (press Y on the emulator) |
| DuckStation, RetroArch and others | Not accessible (kept in the emulator's private folder) |

## Controls

| Button | Action |
|---|---|
| A | Open, launch |
| B | Back |
| Y | Game sheet |
| X | Change the view (carousel, grid, list, catalogue) |
| SELECT | Game options |
| START (hold) | Quick menu |

## Troubleshooting

- **No covers?** *Settings ▸ Network ▸ Test the connection*.
- **A game is missing?** *Settings ▸ Library ▸ Scan the library*.
- **Multiplayer: delay?** Prefer the direct network; at home, put both phones on the 5 GHz Wi-Fi.
- **Something else?** Open an [issue](../../issues).

## Credits

- [Kotlin](https://kotlinlang.org) and [Jetpack Compose](https://developer.android.com/compose) (Apache 2.0), [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines) (Apache 2.0)
- [Coil](https://github.com/coil-kt/coil) (Apache 2.0) for images, [ZXing](https://github.com/zxing/zxing) (Apache 2.0) for QR codes
- Font: [Inter](https://rsms.me/inter/) by Rasmus Andersson (SIL Open Font License 1.1)
- Covers: [libretro-thumbnails](https://github.com/libretro-thumbnails)
- Showcase images: [SteamGridDB](https://www.steamgriddb.com) (with your own API key)

Area Play is an unofficial fan project. Emulator and console names belong to their owners.

## Feedback

Bugs and ideas: open an [issue](../../issues).

## Licence

Area Play is free, for **noncommercial use only**: [PolyForm Noncommercial 1.0.0](LICENSE), © 2026 NexArea. The Inter font keeps its SIL Open Font License.
