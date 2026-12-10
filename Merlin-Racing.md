Racing game.

| Status | Tested in dvd-harness 2fd6d8a |
|---|---|
| ⚪ Not rated | 🟠 Demo loop buggy |

## Screenshots (dvd-harness 2fd6d8a)

| boot, 0:10 | title, 0:18 | demo loop (1 of 3) ▶ |
|---|---|---|
| <img src="images/dvd-harness-2fd6d8a/merlin-racing/boot.png" width="360"> | <img src="images/dvd-harness-2fd6d8a/merlin-racing/title.png" width="360"> | <a href="https://jim-edwards.github.io/NuanceResurrection/dvd-harness-2fd6d8a/merlin-racing/track-1.mp4"><img src="images/dvd-harness-2fd6d8a/merlin-racing/track-1.png" width="360"></a> |

## Demo loops

What the game plays by itself between showings of its title screen, recorded with sound (click a still for the video) and compared with the reference recording: how many frames look alike, and how closely the loudness of the sound follows the reference's (1 = the same).

| Video | Demo | Frames (reference) | Length | Picture alike | Sound | Timing |
|---|---|---|---|---|---|---|
| <a href="https://jim-edwards.github.io/NuanceResurrection/dvd-harness-2fd6d8a/merlin-racing/track-1.mp4"><img src="images/dvd-harness-2fd6d8a/merlin-racing/track-1.png" width="240"></a> | track 1 ⚠️ | 1664–6101 | 1:14 | 2% | 0.49 | 1 frames later |
| <a href="https://jim-edwards.github.io/NuanceResurrection/dvd-harness-2fd6d8a/merlin-racing/track-2.mp4"><img src="images/dvd-harness-2fd6d8a/merlin-racing/track-2.png" width="240"></a> | track 2 ⚠️ | 7325–13302 | 1:40 | 17% | 0.58 | 498 frames earlier |
| <a href="https://jim-edwards.github.io/NuanceResurrection/dvd-harness-2fd6d8a/merlin-racing/track-3.mp4"><img src="images/dvd-harness-2fd6d8a/merlin-racing/track-3.png" width="240"></a> | track 3 ⚠️ | 14525–17165 | 0:44 | 0% | 0.01 | 98 frames later |

- track 1: looks different, 2% of frames alike
- track 2: looks different, 17% of frames alike
- track 3: looks different, 0% of frames alike

## Releases and disc images

| Release | File | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|---|
| Original, serial 11103, barcode 8 08340 11103 1 | `Merlin Racing (USA, Europe).iso`<br><small>[Redump 59882](https://redump.info/disc/59882)</small> | 517,996,544 | `ca87fe8b` | `f8da1c4e727938b7675be5e843af7d09` | `a225cb4c09065dfb27a8ac94642b2f15c6233221` |

## History

| Release | Tested on | Tested | Demo loops alike | Speed |
|---|---|---|---|---|
| [dvd-harness 2fd6d8a](Release-dvd-harness-2fd6d8a) | 2026-12-10 | 🟠 Demo loop buggy | 0 of 3 | – |
| [master 7879c6b](Release-master-7879c6b) | 2026-12-05 | 🟠 Demo loop buggy | 2 of 3 | – |

## Reports

- **an older version**, GameCompatibility.txt in the repository: Playable, BUT some screen corruption when watching the Adventure intro, and minor gfx glitches during the race. Also some sporadic hangs or crashes (regression??).

Test spec: [tests/games/merlin-racing.toml](https://github.com/jim-edwards/NuanceResurrection/blob/dvd-harness/tests/games/merlin-racing.toml)
