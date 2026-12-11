Jeff Minter's tube shooter, the follow-up to Tempest 2000. (2000)

| Status | Tested in master 9fed8b2 |
|---|---|
| ⚪ Not rated | 🟡 Game loop |

## Screenshots (master 9fed8b2)

| boot, 0:10 | title, 0:25 | demo loop (1 of 9) ▶ |
|---|---|---|
| <img src="images/master-9fed8b2/tempest-3000/boot.png" width="360"> | <img src="images/master-9fed8b2/tempest-3000/title.png" width="360"> | <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-1.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-1.png" width="360"></a> |

## Demo loops

What the game plays by itself between showings of its title screen, recorded with sound (click a still for the video) and compared with the reference recording: how many frames look alike, and how closely the loudness of the sound follows the reference's (1 = the same).

| Video | Demo | Frames (reference) | Length | Picture alike | Sound | Timing |
|---|---|---|---|---|---|---|
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-1.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-1.png" width="240"></a> | loop 1 | 2480–5431 | 0:49 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-2.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-2.png" width="240"></a> | loop 2 | 7091–8668 | 0:26 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-3.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-3.png" width="240"></a> | loop 3 | 10329–12109 | 0:30 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-4.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-4.png" width="240"></a> | loop 4 | 13763–15691 | 0:32 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-5.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-5.png" width="240"></a> | loop 5 | 17350–19132 | 0:30 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-6.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-6.png" width="240"></a> | loop 6 | 20825–22652 | 0:30 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-7.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-7.png" width="240"></a> | loop 7 | 24276–26174 | 0:32 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-8.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-8.png" width="240"></a> | loop 8 | 27798–30506 | 0:45 | 100% | 1.00 | as the reference |
| <a href="https://jim-edwards.github.io/NuanceResurrection/master-9fed8b2/tempest-3000/loop-9.mp4"><img src="images/master-9fed8b2/tempest-3000/loop-9.png" width="240"></a> | loop 9 | 32149–34752 | 0:43 | 100% | 1.00 | as the reference |

## Releases and disc images

| Release | File | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|---|
| Original, Hasbro Interactive, serial 11101, barcode 8 08340 11101 7 | `Tempest 3000 (USA, Europe).iso`<br><small>[Redump 59884](https://redump.info/disc/59884)</small> | 743,440,384 | `d54d445a` | `2edceb559f903ce8b65519cfc697b82a` | `6afe029177b3c4afeeea294324bc2aaf0f624e48` |
| Limited Edition reprint, Songbird Productions, with Atari, 2024<br><small>The same game data as the original.</small> | not dumped yet | | | | |

## History

| Release | Tested on | Tested | Demo loops alike | Speed |
|---|---|---|---|---|
| [master 9fed8b2](Release-master-9fed8b2) | 2026-12-10 | 🟡 Game loop | 9 of 9 | – |
| [dvd-harness 2fd6d8a](Release-dvd-harness-2fd6d8a) | 2026-12-10 | 🟡 Game loop | 9 of 9 | – |
| [master 7879c6b](Release-master-7879c6b) | 2026-12-05 | 🟡 Game loop | 9 of 9 | – |

## Reports

- **an older version**, GameCompatibility.txt in the repository: Playable. (Hangs if dynamic compilation is enabled and MPE3PacketHack disabled, on entering level select.)

Test spec: [tests/games/tempest-3000.toml](https://github.com/jim-edwards/NuanceResurrection/blob/compat/master-9fed8b2-r2/tests/games/tempest-3000.toml)
