# Light Fantasy (Super Famicom) English translation v1.1

An unofficial fan translation patch. It contains only the changes to the game,
not the game: you need your own ROM of **Light Fantasy (Japan)**.

This is a new, complete translation. An earlier English patch by another author exists (2023).
This one was made independently, with the aim of staying as close to the
original text as possible, and its names and terms match the
[Light Fantasy II translation](https://github.com/suddenlythis/lightfantasy-ii-snes-english).

**[Download the patch (v1.1)](https://github.com/suddenlythis/lightfantasy-snes-english/releases/tag/v1.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01-title.png" width="512" alt="Title screen with the line: ENGLISH v1.1: suddenlythis">
</p>

## Progress

| Area | Status | Details |
|---|---|---|
| English font and text system | Done | A proportional font for the dialogue box and an English font for menus. The ROM is expanded from 1 MB to 2 MB to hold the script |
| Dialogue | Done | All 1,517 messages: story, townspeople, shops, system messages, item descriptions, intro, epilogue and credits |
| Menus | Done | Field menu, items, magic, equipment, status screen, settings, battle commands, party menu, save and load |
| Names | Done | Items, spells, monsters, party members, species, traits and conditions, at full length (up to 12-13 letters) |
| Name entry | Done | An English letter grid with upper case, lower case, digits and punctuation. Names are still 4 letters at most |
| Text drawn as pictures | Done | The 10 speech bubbles shown when someone is hit or missed in battle |
| Tested on | Mesen 2.1.1 | Not tested on other emulators or on real hardware |

## About the game

Light Fantasy (ライトファンタジー) is a role-playing game for the Super Famicom,
published by Tonkin House in 1992 (the title screen reads "©1992 TONKINHOUSE").
It was followed by Light Fantasy II in 1995.

| | |
|---|---|
| Scenario and character design | Reiko Haketa |
| Program | Naohisa Kurosawa, Noboru Fujisawa |
| Design | Naoki Iwai, A.Yu-ki, Mis |
| Direction | V MAX |
| Sound | Mitiharu Hasuya, Osamu Kasai, Turuchan |

The staff names are as the game's own credits write them.

It was never released outside Japan.

**The story.** The King of Light has been beaten by the forces of Darkness and
his daughter, Princess Refina, has been taken. A timid boy said to carry the
blood of the Earthborn Hero is sent after her. He would much rather not go.
On the way he gathers companions from every tribe, learns that the Demon
Dragon is behind the war, and has to restore the eight lost powers of the
Earth Sword.

**How it plays.** Towns and dungeons are seen from above. Battles take place
on a small field where each side moves and attacks in turn. About 70 kinds of
people and creatures can be asked to join a party of up to five. The tone is
gentle and often silly, with serious turns in the main story.

## Screenshots

| | |
|---|---|
| ![Intro narration](screenshots/02-intro.png) | ![Name entry with an English letter grid](screenshots/03-name-entry.png) |
| ![The throne room](screenshots/04-throne-room.png) | ![The King's request](screenshots/05-request.png) |
| ![The field menu](screenshots/06-field-menu.png) | ![The status screen](screenshots/07-status.png) |
| ![The party menu](screenshots/08-party-menu.png) | ![A speech bubble in battle](screenshots/09-battle-bubble.png) |
| ![An item shop](screenshots/10-shop.png) |  |

## Installing

Short version: apply `LightFantasy-EN-v1.1.bps` to an unmodified, headerless
ROM of **Light Fantasy (Japan)** with Floating IPS (Flips) or any other BPS
patcher.

The ROM must match the No-Intro entry `Light Fantasy (Japan)`:

| | |
|---|---|
| Size | 1,048,576 bytes (no 512-byte copier header) |
| CRC32 | `17BBF914` |
| SHA-1 | `7c4be5b562695e737ea614ec375b6b3d0d5dd7b0` |

Full instructions, including how to check your ROM and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game after patching, rather than loading a save state made on the
Japanese game.

## About this translation

The script was translated from the game's own Japanese text, read a second
time line by line against the Japanese, and then read through in full as
English. The aim was a natural, faithful localization that keeps the game's
humor and each character's way of speaking.

Names and terms follow the Light Fantasy II translation where the two games
share them (the Earthborn Hero, the Earth Sword, Refina, Nymphy, Ril, spell and
item names). The hero's default name is Alf and you can change it. Speech
habits in the Japanese are kept as English ones: the owl ends his sentences
with "hoo", the Sage Rock drawls, Nymphy squeals "Eep!".

## What was changed in the game

Text alone would not fit: the original has room for about 19 wide characters
per line, menu names are limited to 8 characters, and the ROM has no free
space. So besides the words, the patch changes how the game stores and draws
them. Nothing about the rules, the story, the difficulty or the content was
changed.

- The ROM is expanded from 1 MB to 2 MB. The script and the name lists live in
  the new space.
- Dialogue is drawn with a proportional font, about 32 characters per line.
- Menus use an English 8x8 font in place of the Japanese menu characters.
- Menu windows were re-laid for English words, and item, spell and monster
  names are shown at full length instead of 8 characters.
- The shop list window was widened so a full name and a price fit on one line.
  Your money is shown in its top border, because the wider list covers the Money window.
- The 10 battle speech bubbles ("Whiff", "Ouch!" and so on) were redrawn in English.
  The original draws these as small pictures.
- The name entry screen has an English letter grid.

## Known issues

- The hero's name is limited to four letters, as in the original.
- In the party list (the window with HP and MP), names and conditions have
  five cells, so longer companion names are cut short there and conditions use
  short forms (Psn, Shock and so on).

If you find a problem, please open an issue and include a screenshot.

## Technical

- The patch is in BPS format and is made against the No-Intro ROM. A BPS patch
  stores the checksum of the ROM it expects, so a patcher refuses any other file.
- The patched ROM is 2,097,152 bytes (LoROM, expanded), with a corrected header
  checksum.
- Save states made on the Japanese game can show wrong text or wrong menu
  letters until the game reloads that data. In-game saves are not affected.
- Tested on Mesen 2.1.1. Not tested on other emulators or on real hardware.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.1 | 2026-12-11 | Script re-read against the Japanese (74 lines revised). Names and menu labels matched to the Light Fantasy II patch (Hat / Armor, Guard, Money, Crystal Mage, Great Mole). Punctuation redrawn in the dialogue font. Text pauses now fall at sentence ends. Room reserved for the longest names so lines cannot run past the box |
| v1.0 | 2026-11-19 | First release. Full script, menus, full-length names, English name entry |

---

This is an unofficial, non-commercial fan work. Light Fantasy and everything
in it belong to their owners. The patch contains no game data that can be used
without an original ROM.
