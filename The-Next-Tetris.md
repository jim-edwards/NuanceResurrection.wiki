Only available with Toshiba players: bundled with the SD-2300, or by mail for sending its registration card back. A NUON and DVD-Video disc, with demos of Merlin Racing and Tempest 3000 and NUON videos too. Its volume label is Toshiba Sampler 11-1-2000, the name it also goes by.

| Status | Tested in master 9fed8b2 |
|---|---|
| ⚪ Not rated | 🟡 Title screen |

## Screenshots (master 9fed8b2)

| boot, 0:10 | disc-menu, 0:30 | title, 0:43 | demo, 0:50 |
|---|---|---|---|
| <img src="images/master-9fed8b2/the-next-tetris/boot.png" width="360"> | <img src="images/master-9fed8b2/the-next-tetris/disc-menu.png" width="360"> | <img src="images/master-9fed8b2/the-next-tetris/title.png" width="360"> | <img src="images/master-9fed8b2/the-next-tetris/demo.png" width="360"> |

## Releases and disc images

| Release | File | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|---|
| Toshiba SD-2300 bundle and mail-in offer, version 2.0<br><small>Volume label Toshiba Sampler 11-1-2000.</small> | `Next Tetris, The (USA).iso`<br><small>[Redump 90018](https://redump.info/disc/90018)</small> | 2,678,063,104 | `c5aa3f49` | `50b98e7511f1fea5a2eaae49083494af` | `a66759d1d3afb9d84ef9e566aef93a94d5617784` |
| Game-only image<br><small>Not a factory disc: the Toshiba disc's tnt.cof, tnt.n16 and tnt.dat, with the game as NUON.RUN so it starts straight away instead of in the disc's menu.</small> | `The Next Tetris.mdf`<br><small>[archive.org](https://archive.org/details/the-next-tetris-nuon)</small> | 424,869,888 | `ebfe8cc7` | `1d83be5ec55da40fcabfbaa4519c2e93` | `a24bbaec6b50100ef4bebea9dd6ce46d93d85146` |

## History

| Release | Tested on | Tested | Demo loops alike | Speed |
|---|---|---|---|---|
| [master 9fed8b2](Release-master-9fed8b2) | 2026-12-10 | 🟡 Title screen | – | – |
| [dvd-harness 2fd6d8a](Release-dvd-harness-2fd6d8a) | 2026-12-10 | 🔴 Black screen | – | – |
| [master 7879c6b](Release-master-7879c6b) | 2026-12-05 | 🔴 Black screen | – | – |

## Reports

- **an older version**, GameCompatibility.txt in the repository: Playable, very distorted music/speech.
- **master 9fed8b2 with the N501 firmware ROM**, Test harness: Plays through the DVD player firmware: NUON intro, videos, its menus, and The Next Tetris's menu and demo games. No controller or remote input reaches the game, so it can't be played yet.

Test spec: [tests/games/the-next-tetris.toml](https://github.com/jim-edwards/NuanceResurrection/blob/compat/master-9fed8b2-r3/tests/games/the-next-tetris.toml)
