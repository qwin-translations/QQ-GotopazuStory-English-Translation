# The Quintessential Quintuplets: Gotopazu Story — English Translation

**Version 1.0 · Nintendo Switch (Japanese release) · Title ID `0100137019E9C000`**

An unofficial English fan translation of *Gotoubun no Hanayome: Gotopazu Story* (五等分の花嫁 ごとぱずストーリー).

The game brings the first year of stories from the original Gotopazu mobile game to consoles, including 24 memorial stories, character stories, and confession stories.

This project is independent of MAGES., G Holdings, enish, Kodansha, Negi Haruba, and the other rights holders. You will need your own legally obtained copy of the game.

---

## Screenshots

| Japanese | English |
| --- | --- |
| ![1](images/1-title-jp.png) | ![1](images/1-title-en.png) |
| ![2](images/2-title-jp.png) | ![2](images/2-title-en.png) |
| ![3](images/3-ingame-jp.png) | ![3](images/3-ingame-en.png) |
| ![4](images/4-gacha-jp.png) | ![4](images/4-gacha-en.png) |
| ![5](images/5-card-jp.png) | ![5](images/5-card-en.png) |
| ![6](images/6-ch-jp.png) | ![6](images/6-ch-en.png) |



## How it was translated

The game was machine-translated using custom extraction, translation, and reinsertion scripts.

The translation covers 28,859 scenario lines, localization tables, serialized Unity assets, textures, and text embedded in the game's executable. In-game testing was used to identify and correct missing translations and display issues.

## What is translated

- Story dialogue, including event stories and character stories, along with speaker names.
- Menus, settings, confirmation messages, and save/load screens.
- Home screen text, character reactions, and other text stored in game data tables.
- Gacha menus, card reveal dialogue, card titles, and album-related text.
- Story titles, chapter names, notifications, and profile text.
- Text in edited UI images and textures.
- Extended support for English player names.

## Optional debug menus

The game's built-in debug menus have also been translated and can be enabled using a separate optional patch. These menus contain development functions such as unlocking stories and granting cards.

The debug patch is not required to play the English translation. Some debug functions can change save data, so use them carefully and keep a backup.

### Opening the debug menus

With the optional debug patch enabled:

1. From **Help** to open the general debug menu.
2. In the general debug menu, select **Gameplay Debug Menu** to open the second, gameplay debug menu.
3. Press **B** on the controller to leave the gameplay debug menu.

## Known issues

- The translation is machine-assisted, so occasional awkward wording or inconsistent phrasing may remain.
- Some rarely encountered text or text baked into artwork may still be Japanese. If you find any, please report it with a screenshot and the location in the game.

## Compatibility

- Nintendo Switch Japanese release only.
- The translation includes both RomFS modifications and an ExeFS IPS patch. The IPS patch must match the installed game build.
- Game launch, story and event playback, the anime storyline, gacha, debug menus, and save/load were checked in-game.

## Installation

Download the English translation patch from the repository's release page and extract it. Back up your save data first.

### yuzu (and forks using the same mod layout)

1. Right-click the game and select **Open Mod Data Location**, or navigate to `<emulator data folder>/load/0100137019E9C000/`.
2. Place the translation mod in that folder. The following example assumes the mod is named `QQ-GotopazuStory-EN`:

   ```text
   0100137019E9C000/
   └── QQ-GotopazuStory-EN/
       ├── romfs/
       └── exefs/
   ```

3. Open the game's **Properties** and enable the English translation in the Add-Ons list.
4. Launch the game.

### Ryujinx

Open the game's mod directory from the game list, copy the translation mod folder into it, and make sure the mod is enabled before launching. Keep the `romfs` and `exefs` directories inside the mod folder.

### Nintendo Switch with custom firmware (Atmosphere)

Copy the contents of `romfs` to `/atmosphere/contents/0100137019E9C000/romfs/` on your SD card.

Place the build-ID-named IPS patch from `exefs` in `/atmosphere/exefs_patches/QQ-GotopazuStory-EN/`. Keep the IPS filename unchanged.

This is the expected Atmosphere layout; installation on physical hardware has not been independently verified for this README.

### Uninstalling

Disable or remove the translation mod from your emulator. On Atmosphere, remove only the RomFS files and IPS patch belonging to this translation.

## Credits

- Translation, editing, testing, and image work: [Qwin-translations](https://github.com/qwin-translations)
- Custom machine translation, Unity localization, and asset editing scripts
- Unity asset extraction and editing tools

## Other translations

- [The Quintessential Quintuplets: Five Promises Made with Her — English translation releases](https://github.com/qwin-translations/QQ-FivePromises-English/releases)

## Legal

This free fan project is intended for players who already own the game. It must not be sold or distributed alongside a complete copy of the game. The original game, characters, artwork, and other intellectual property remain the property of their respective rights holders.

If a rights holder requests removal of the project, it will be taken down.

## Changelog

- **v1.0** — Initial public release of the English translation, including scenario and UI localization, edited textures, the consolidated ExeFS translation with card reveal and title fixes, and optional translated debug menus.
