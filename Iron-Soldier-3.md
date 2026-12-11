Mech combat game by Eclipse Software Design, whose logo opens its intro film.

| Status | Tested in master 9fed8b2 |
|---|---|
| ⚪ Not rated | 🟡 Game loop |

## Screenshots (master 9fed8b2)

| boot, 0:10 | film, 1:20 | title, 8:20 | demo loop (1 of 3) ▶ |
|---|---|---|---|
| <img src="images/master-9fed8b2/iron-soldier-3/boot.png" width="360"> | <img src="images/master-9fed8b2/iron-soldier-3/film.png" width="360"> | <img src="images/master-9fed8b2/iron-soldier-3/title.png" width="360"> | <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/iron-soldier-3/intro-film.mp4"><img src="images/master-9fed8b2/iron-soldier-3/intro-film.png" width="360"></a> |

## Demo loops

What the game plays by itself between showings of its title screen, recorded with sound (click a still for the video) and compared with the reference recording: how many frames look alike, and how closely the loudness of the sound follows the reference's (1 = the same).

| Video | Demo | Frames (reference) | Length | Picture alike | Sound | Timing |
|---|---|---|---|---|---|---|
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/iron-soldier-3/intro-film.mp4"><img src="images/master-9fed8b2/iron-soldier-3/intro-film.png" width="240"></a> | intro film | 300–27610 | 7:35 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/iron-soldier-3/city-mission.mp4"><img src="images/master-9fed8b2/iron-soldier-3/city-mission.png" width="240"></a> | city mission | 33033–43429 | 2:53 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/iron-soldier-3/snow-mission.mp4"><img src="images/master-9fed8b2/iron-soldier-3/snow-mission.png" width="240"></a> | snow mission | 48607–61545 | 3:36 | 100% | 1.00 | as the reference |

## Releases and disc images

| Release | File | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|---|
| Original, serial 11104, barcode 8 08340 11104 8<br><small>Recalled for not working on some players.</small> | `Iron Soldier 3 (USA).iso`<br><small>[Redump 59885](https://redump.info/disc/59885)</small> | 1,863,319,552 | `9d58b4c8` | `330ec825dc3dfe8656531ff22a20d2d8` | `c8d21af0958ae534f4896d589c8acfa3392fd3fd` |
| Reprint, Songbird Productions, 2021, serial 11104<br><small>Redump: the extracted data is the same as the original release's.</small> | `Iron Soldier 3 (USA) (Songbird).iso`<br><small>[Redump 98083](https://redump.info/disc/98083)</small> | 1,862,336,512 | `8387a00e` | `b2d00297f63c3b799020009fce2101ef` | `d7992ae070de859a83f1b4bbfaf848202c1a8573` |
| Replacement disc, Songbird Productions, 2024<br><small>Free replacement for the reprint, which didn't work on the Toshiba SD2300.</small> | not dumped yet | | | | |

## History

| Release | Tested on | Tested | Demo loops alike | Speed |
|---|---|---|---|---|
| [master 9fed8b2](Release-master-9fed8b2) | 2026-12-10 | 🟡 Game loop | 3 of 3 | – |
| [dvd-harness 2fd6d8a](Release-dvd-harness-2fd6d8a) | 2026-12-10 | 🟠 Boots | – | – |
| [master 7879c6b](Release-master-7879c6b) | 2026-12-05 | 🔴 Black screen | – | – |

## Reports

- **an older version**, GameCompatibility.txt in the repository: Unplayable. Will require MPEG playback, and proper reloading of code, etc.
- **master 9fed8b2**, Test harness: Plays its intro film, shows its title menu, and plays both demo missions.

Test spec: [tests/games/iron-soldier-3.toml](https://github.com/jim-edwards/NuanceResurrection/blob/compat/master-9fed8b2-r2/tests/games/iron-soldier-3.toml)
