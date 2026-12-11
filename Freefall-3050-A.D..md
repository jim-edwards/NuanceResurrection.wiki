Skydiving shooter: fall through a city's skies and shoot down enemy flyers. TAKS, 2000.

| Status | Tested in master 9fed8b2 |
|---|---|
| ⚪ Not rated | 🟡 In-game |

## Screenshots (master 9fed8b2)

| boot, 0:10 | title, 0:18 | missions, 0:23 | briefing, 0:33 | mission-1, 0:57 |
|---|---|---|---|---|
| <img src="images/master-9fed8b2/freefall-3050ad/boot.png" width="360"> | <img src="images/master-9fed8b2/freefall-3050ad/title.png" width="360"> | <img src="images/master-9fed8b2/freefall-3050ad/missions.png" width="360"> | <img src="images/master-9fed8b2/freefall-3050ad/briefing.png" width="360"> | <img src="images/master-9fed8b2/freefall-3050ad/mission-1.png" width="360"> |

## Releases and disc images

| Release | File | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|---|
| Original, serial 11102, barcode 8 08340 11102 4 | `Freefall 3050 A.D. (USA, Europe).iso`<br><small>[Redump 59883](https://redump.info/disc/59883)</small> | 1,149,239,296 | `72ccddd3` | `cea1427e00e2acbf7ff2dc2229f28973` | `d7a62e44edcffe0f32c684c8f7b270e0a5f3f24b` |
| Limited Edition and Signature Edition reprints, Songbird Productions, 2022<br><small>The same game data as the original.</small> | not dumped yet | | | | |
| Replacement disc, Songbird Productions, 2024<br><small>Free replacement for the reprint, which didn't work on the Toshiba SD2300.</small> | not dumped yet | | | | |

## History

| Release | Tested on | Tested | Demo loops alike | Speed |
|---|---|---|---|---|
| [master 9fed8b2](Release-master-9fed8b2) | 2026-12-10 | 🟡 In-game | – | – |
| [dvd-harness 2fd6d8a](Release-dvd-harness-2fd6d8a) | 2026-12-10 | 🟠 Boots | – | – |
| [master 7879c6b](Release-master-7879c6b) | 2026-12-05 | 🔴 Black screen | – | – |

## Reports

- **an older version**, GameCompatibility.txt in the repository: Unplayable. Will require MPEG playback, and proper reloading of code, etc.
- **master 9fed8b2**, Test harness: Shows its title screen, and starts and plays mission 1. Its intro and story clips need a presentation engine image: with the N501 ROM as [PresentationEngine] it stays on Loading..., and with the pe file unpacked from that ROM the screen stays black.

Test spec: [tests/games/freefall-3050ad.toml](https://github.com/jim-edwards/NuanceResurrection/blob/compat/master-9fed8b2-r2/tests/games/freefall-3050ad.toml)
