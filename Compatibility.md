How each game does in **master 9fed8b2**, built from [`e1f1e44`](https://github.com/jim-edwards/NuanceResurrection/commit/e1f1e44d86dc3a01d37356712aae7d6bc598a242) and tested on 2026-12-10.

Upstream master 9fed8b2, with every pull request merged so far for 0.6.8 (among them the DVD player, MemAlloc from system RAM and libSYNTH audio), and the test harness. NUON-enhanced DVDs (the movies, the Interactive Sampler and The Next Tetris) play with a Samsung DVD-N501 firmware ROM supplied by the tester. The emulator was built from d878970; the later commits change only test specs and add the libretro test runner. Bedazzled and both Planet of the Apes discs were added on 2026-12-14, with the same build.

- **Status** is the maintainer's verdict after playing the game.
- **Tested** is how far the automated run got on its own, without anyone playing: it boots, shows its title screen, or plays its demo loops (**Game loop**; **Demo loop buggy** when one of them goes wrong). ⚠️ marks a game that got less far than its status says it should.
- A game's page has its screenshots, its demo loops as videos with sound, its history and reports.
- A NUON-enhanced movie plays with a DVD player's firmware (Samsung DVD-N501). **Tested** says whether it got to its DVD **Menu** or **Plays the film**; its page has its NUON features, worked by a script of remote control presses and recorded like demo loops.

Tested: In-game 8, Game loop 7, Title screen 17, Boots 2, Doesn't load 3, Not tested 8

## Commercial games

|  | Game | Status | Tested | Since dvd-harness 2fd6d8a |
|---|---|---|---|---|
| <img src="images/master-9fed8b2/ballistic/thumb.png" width="240"> | [Ballistic](Ballistic) | ⚪ Not rated | 🟡 Game loop |  |
| <img src="images/master-9fed8b2/crayon-shin-chan-3/thumb.png" width="240"> | [Crayon Shin-chan 3 (Jjangguneun Monmallyeo 3)](Crayon-Shin%E2%80%91chan-3-%28Jjangguneun-Monmallyeo-3%29) | ⚪ Not rated | 🟡 Title screen |  |
|  | [Crayon Shin-chan 3 (Re-signed)](Crayon-Shin%E2%80%91chan-3-%28Re%E2%80%91signed%29) | ⚪ Not rated | 🔴 Doesn't load |  |
| <img src="images/master-9fed8b2/freefall-3050ad/thumb.png" width="240"> | [Freefall 3050 A.D.](Freefall-3050-A.D.) | ⚪ Not rated | 🟡 In-game | ▲ was Boots |
| <img src="images/master-9fed8b2/iron-soldier-3/thumb.png" width="240"> | [Iron Soldier 3](Iron-Soldier-3) | ⚪ Not rated | 🟡 Game loop | ▲ was Boots |
| <img src="images/master-9fed8b2/merlin-racing/thumb.png" width="240"> | [Merlin Racing](Merlin-Racing) | ⚪ Not rated | 🟡 Game loop | ▲ was Demo loop buggy |
|  | [Ring Flyer](Ring-Flyer) | ⚪ Not rated | ⚪ Not tested |  |
| <img src="images/master-9fed8b2/space-invaders-xl/thumb.png" width="240"> | [Space Invaders XL](Space-Invaders-XL) | ⚪ Not rated | 🟡 Game loop |  |
| <img src="images/master-9fed8b2/tempest-3000/thumb.png" width="240"> | [Tempest 3000](Tempest-3000) | ⚪ Not rated | 🟡 Game loop |  |
| <img src="images/master-9fed8b2/the-next-tetris/thumb.png" width="240"> | [The Next Tetris](The-Next-Tetris) | ⚪ Not rated | 🟡 Title screen | ▲ was Black screen |

## Homebrew, demos and tools

|  | Game | Status | Tested | Since dvd-harness 2fd6d8a |
|---|---|---|---|---|
| <img src="images/master-9fed8b2/ambient-monsters/thumb.png" width="240"> | [Ambient Monsters](Ambient-Monsters) | ⚪ Not rated | 🟡 Title screen | ▲ was Black screen |
| <img src="images/master-9fed8b2/atari-c64-video-game-music-player/thumb.png" width="240"> | [Atari & C64 Video Game Music Player](Atari-%26-C64-Video-Game-Music-Player) | ⚪ Not rated | 🟡 Title screen | ▲ was Black screen |
| <img src="images/master-9fed8b2/atari-2600-pac-man/thumb.png" width="240"> | [Atari 2600 Pac-Man](Atari-2600-Pac%E2%80%91Man) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/atari-800-emulator/thumb.png" width="240"> | [Atari 800 Emulator](Atari-800-Emulator) | ⚪ Not rated | 🟠 Boots |  |
| <img src="images/master-9fed8b2/bomb/thumb.png" width="240"> | [Bomb](Bomb) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/breakout/thumb.png" width="240"> | [Breakout](Breakout) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/chomp/thumb.png" width="240"> | [Chomp](Chomp) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/decaying-orbit/thumb.png" width="240"> | [Decaying Orbit](Decaying-Orbit) | ⚪ Not rated | 🟡 Title screen | ▲ was Boots |
| <img src="images/master-9fed8b2/doom/thumb.png" width="240"> | [Doom](Doom) | ⚪ Not rated | 🟡 Title screen | ▲ was Boots |
| <img src="images/master-9fed8b2/doom-aries-3/thumb.png" width="240"> | [Doom (Aries 3)](Doom-%28Aries-3%29) | ⚪ Not rated | 🟠 Boots |  |
|  | [Insta Death](Insta-Death) | ⚪ Not rated | ⚪ Not tested |  |
|  | [Invs](Invs) | ⚪ Not rated | ⚪ Not tested |  |
|  | [Katapila](Katapila) | ⚪ Not rated | ⚪ Not tested |  |
| <img src="images/master-9fed8b2/killminds/thumb.png" width="240"> | [KillMinds](KillMinds) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/nuon-boot-loader/thumb.png" width="240"> | [NUON Boot Loader](NUON-Boot-Loader) | ⚪ Not rated | 🟡 Title screen | ▲ was Boots |
| <img src="images/master-9fed8b2/nuon-homebrew-disk/thumb.png" width="240"> | [NUON Homebrew Disk](NUON-Homebrew-Disk) | ⚪ Not rated | 🟡 Title screen |  |
|  | [NUON Synth Jukebox](NUON-Synth-Jukebox) | ⚪ Not rated | 🔴 Doesn't load |  |
|  | [NUON Synth Jukebox (v2.0)](NUON-Synth-Jukebox-%28v2.0%29) | ⚪ Not rated | 🔴 Doesn't load |  |
| <img src="images/master-9fed8b2/pac-man/thumb.png" width="240"> | [Pac-Man](Pac%E2%80%91Man) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/samegame-colors/thumb.png" width="240"> | [SameGame - Colors](SameGame-%E2%80%91-Colors) | ⚪ Not rated | 🟡 Game loop |  |
| <img src="images/master-9fed8b2/samegame-shapes/thumb.png" width="240"> | [SameGame - Shapes](SameGame-%E2%80%91-Shapes) | ⚪ Not rated | 🟡 Game loop |  |
| <img src="images/master-9fed8b2/sheshells-sea-adventure/thumb.png" width="240"> | [Sheshell's Sea Adventure](Sheshell%27s-Sea-Adventure) | ⚪ Not rated | 🟡 Title screen |  |
| <img src="images/master-9fed8b2/snake/thumb.png" width="240"> | [Snake](Snake) | ⚪ Not rated | 🟡 Title screen | ▲ was Black screen |
| <img src="images/master-9fed8b2/yaroze-classics/thumb.png" width="240"> | [Yaroze Classics](Yaroze-Classics) | ⚪ Not rated | 🟡 Title screen | ▲ was Boots |

## Demo and sampler discs

|  | Disc | Status | Tested | Since dvd-harness 2fd6d8a |
|---|---|---|---|---|
| <img src="images/master-9fed8b2/interactive-sampler/thumb.png" width="240"> | [Interactive Sampler](Interactive-Sampler) | ⚪ Not rated | 🟡 In-game | was not tested |
|  | [Interactive Sampler (Spring 2000)](Interactive-Sampler-%28Spring-2000%29) | ⚪ Not rated | ⚪ Not tested |  |
|  | [Interactive Sampler (Spring 2000, VSDA Edition)](Interactive-Sampler-%28Spring-2000%2C-VSDA-Edition%29) | ⚪ Not rated | ⚪ Not tested |  |
|  | [Iron Soldier 3 demo](Iron-Soldier-3-demo) | ⚪ Not rated | ⚪ Not tested |  |
| <img src="images/master-9fed8b2/nuon-games-and-demos/thumb.png" width="240"> | [NUON Games + Demos](NUON-Games-%2B-Demos) | ⚪ Not rated | 🟡 In-game | was not tested |
|  | [NUON-Dome PhillyClassic 5 Demo Disc](NUON%E2%80%91Dome-PhillyClassic-5-Demo-Disc) | ⚪ Not rated | ⚪ Not tested |  |

## NUON-enhanced DVD movies

|  | Movie | Status | Tested | Since dvd-harness 2fd6d8a |
|---|---|---|---|---|
| <img src="images/master-9fed8b2/bedazzled/thumb.png" width="240"> | [Bedazzled](Bedazzled) | ⚪ Not rated | 🟡 Plays the film | was not tested |
| <img src="images/master-9fed8b2/dr-dolittle-2/thumb.png" width="240"> | [Dr. Dolittle 2](Dr.-Dolittle-2) | ⚪ Not rated | 🟡 Plays the film |  |
| <img src="images/master-9fed8b2/planet-of-the-apes/thumb.png" width="240"> | [Planet of the Apes](Planet-of-the-Apes) | ⚪ Not rated | 🟡 Plays the film | was not tested |
| <img src="images/master-9fed8b2/planet-of-the-apes-disc-2/thumb.png" width="240"> | [Planet of the Apes (Disc 2)](Planet-of-the-Apes-%28Disc-2%29) | ⚪ Not rated | 🟡 Plays the film | new |
| <img src="images/master-9fed8b2/buckaroo-banzai/thumb.png" width="240"> | [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | ⚪ Not rated | 🟡 Plays the film |  |

## Reporting a problem

Found a game that doesn't work as it says here? Please file [a bug report](https://github.com/andkrau/NuanceResurrection/issues) describing the problem: the game, the Nuance version or build and the platform you ran it on, what you did and what happened. A screenshot or video helps.
