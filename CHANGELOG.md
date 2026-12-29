# Changelog

All notable changes to Area Play, Android Edition.

## 1.3.1

### Added
- **New Year theme**, offered from 31 December to 3 January (and again every year): city fireworks wallpaper, champagne and party poppers, gold accent.

### Improved
- **Holiday themes keep their own wallpaper** (Christmas, New Year): choosing the theme sets it, leaving the theme puts your wallpaper back. They stay available all year in *Settings ▸ Theme*.

## 1.3

### Added
- **Showcase view:** the selected game's banner in large with its logo, the covers in a row below, a tint taken from the banner and a slow zoom (both optional). Images come from [SteamGridDB](https://www.steamgriddb.com) with your own free API key (*Settings ▸ Library ▸ SteamGridDB*).
- **SteamGridDB images…** in a game's SELECT menu: covers, banners and logos side by side in tabs, plus a *Game* tab when the name was not found.
- **Systems as a carousel:** the console in large with its name and stats, the others faded. **Tile frame** optional.
- **My stats** (left menu): play time, most played games and consoles, milestones, habits, forgotten games, 18 trophies in 5 families, and a **year in review** in full screen with an image to share, opened by itself from 20 December.
- **Game transfer** between Area Play devices on the same Wi-Fi (*Settings ▸ Network*, or the quick menu): search, both lists side by side, "Already there", Replace / Skip, progress, runs in the background. Games stored in their own folder are sent whole, with the tracks of .cue / .gdi / .m3u.
- **TV sharing: picture format per game** (phone screen, whole game, or balanced full screen), changed with up / down on the TV remote. The phone screen dims while the TV is the only receiver.
- **Spanish, German, Italian and Portuguese (Brazil)**, picked from the phone language. These translations were made with the help of an AI: corrections are welcome in an [issue](../../issues).
- **Delete a game** from its SELECT menu.

### Improved
- **Multiplayer mode and TV sharing:** picture sent over UDP like game streaming apps (no freeze when a packet is lost), 5 GHz forced for direct Wi-Fi, optional 30 fps for player 2, bitrate and losses shown, game sound on player 2's phone (on by default).
- After an update made from the app, a notification "Area Play is up to date" opens it in one tap (Android does not allow reopening it directly).
- *Settings ▸ Network* reorganised (state with Wi-Fi band or 4G / 5G, IP address, test, transfers; TV and Multiplayer in *Multiplayer*).
- One icon for each setting.
- Save status shown at once with the last known state.
- Covers: damaged images in the cache are ignored and downloaded again.
- About: SteamGridDB credit.

## 1.2

### Added
- **Saves** (*Settings ▸ Library ▸ Saves*, or *Saves…* in a game's SELECT menu): copies of your emulator saves, 3 copies kept per game, restore in one press, "Up to date" / "Not up to date" status, bulk backup.
- **Automatic save copy** when you come back from a game.
- **Common save folder** `<ROM folder>/AreaPlay/sauvegardes`: `Historique/<Maker>/<System>/<game>/<date>` (dated copies) and `Partage/<Maker>/<System>` (latest save of each game), with Emulation Hub folder names.
- **Newer save on launch:** if `Partage` holds a newer save than the game's own one, Area Play asks: restore and play, keep mine, or cancel.
- **Saves of each emulator:** *Settings ▸ Library ▸ Emulators* shows whether each emulator's saves are managed; Dolphin and PPSSPP are managed once their folder is allowed (Y).
- **Storage:** space used by each game, and deletion.
- **New Christmas theme**, offered from 1 December, and 3 new Nexa wallpapers.

### Improved
- **Multiplayer mode more responsive:** lower delay, automatic choice of the best network (direct 5 GHz Wi-Fi or the same Wi-Fi), picture recovered at once after a hiccup.
- SELECT menu and game sheet reworked; covers easier to find.
- Language: on a phone that is set to neither French nor another translated language, Area Play starts in English. Every text is translated.

## 1.0

- First version of Area Play, Android Edition.
- **Multiplayer mode:** player 2 plays on their own phone (AreaLink), both controllers on the host phone.
- **TV sharing:** the screen and sound on a Fire TV or Google TV (AreaLink).
- Android games, apps and ROMs in one place; carousel, grid, list and catalogue views.
- Automatic covers and backgrounds; themes, accent colours and wallpapers.
- Quick menu (hold START), Wi-Fi transfer from a PC or a phone, updates from the app.
