Built from [`e1f1e44`](https://github.com/jim-edwards/NuanceResurrection/commit/e1f1e44d86dc3a01d37356712aae7d6bc598a242), tested on 2026-12-10. [All games](Compatibility)

Upstream master 9fed8b2, with every pull request merged so far for 0.6.8 (among them the DVD player, MemAlloc from system RAM and libSYNTH audio), and the test harness. NUON-enhanced DVDs (the movies, the Interactive Sampler and The Next Tetris) play with a Samsung DVD-N501 firmware ROM supplied by the tester. The emulator was built from d878970; the later commits change only test specs and add the libretro test runner. Bedazzled and both Planet of the Apes discs were added on 2026-12-14, with the same build.

Compared with **dvd-harness 2fd6d8a** (2026-12-10).

| Game | Before | Now |
|---|---|---|
| [Ambient Monsters](Ambient-Monsters) | 🔴 Black screen | 🟡 Title screen |
| [Atari & C64 Video Game Music Player](Atari-%26-C64-Video-Game-Music-Player) | 🔴 Black screen | 🟡 Title screen |
| [Bedazzled](Bedazzled) | ⚪ Not tested | 🟡 Plays the film |
| [Decaying Orbit](Decaying-Orbit) | 🟠 Boots | 🟡 Title screen |
| [Doom](Doom) | 🟠 Boots | 🟡 Title screen |
| [Freefall 3050 A.D.](Freefall-3050-A.D.) | 🟠 Boots | 🟡 In-game |
| [Interactive Sampler](Interactive-Sampler) | ⚪ Not tested | 🟡 In-game |
| [Iron Soldier 3](Iron-Soldier-3) | 🟠 Boots | 🟡 Game loop |
| [Merlin Racing](Merlin-Racing) | 🟠 Demo loop buggy | 🟡 Game loop |
| [NUON Boot Loader](NUON-Boot-Loader) | 🟠 Boots | 🟡 Title screen |
| [NUON Games + Demos](NUON-Games-%2B-Demos) | ⚪ Not tested | 🟡 In-game |
| [Planet of the Apes](Planet-of-the-Apes) | ⚪ Not tested | 🟡 Plays the film |
| [Planet of the Apes (Disc 2)](Planet-of-the-Apes-%28Disc-2%29) | not tested | 🟡 Plays the film |
| [Snake](Snake) | 🔴 Black screen | 🟡 Title screen |
| [The Next Tetris](The-Next-Tetris) | 🔴 Black screen | 🟡 Title screen |
| [Yaroze Classics](Yaroze-Classics) | 🟠 Boots | 🟡 Title screen |

## Demo loops and NUON features

Each demo loop and each NUON feature of a movie is recorded and compared with the reference recording: how many of its frames look alike, and how closely the loudness of its sound follows the reference's (1 = the same).

| Game | Demo | Picture alike | Sound | Timing |
|---|---|---|---|---|
| [Ballistic](Ballistic) | Stage Mode scores | 100% | 1.00 | as the reference |
| [Ballistic](Ballistic) | Panic Mode scores | 100% | 1.00 | as the reference |
| [Bedazzled](Bedazzled) | NUON-Enhanced Features | 100% | 1.00 | as the reference |
| [Bedazzled](Bedazzled) | Viddie: Liz Hurley Fashion Show | 100% | 1.00 | as the reference |
| [Bedazzled](Bedazzled) | Gamma Zoom: Liz Hurley, The Devil | 100% | 1.00 | as the reference |
| [Bedazzled](Bedazzled) | Hyper Slides | 100% | 1.00 | as the reference |
| [Bedazzled](Bedazzled) | Scene Selection | 100% | 1.00 | as the reference |
| [Bedazzled](Bedazzled) | Film: DISPLAY and NUON menu | 100% | 1.00 | as the reference |
| [Crayon Shin-chan 3 (Jjangguneun Monmallyeo 3)](Crayon-Shin%E2%80%91chan-3-%28Jjangguneun-Monmallyeo-3%29) | intro | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Scene Selection | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Viddie: Celebrity Voices | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Gamma Zoom | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Hyper Slides | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Film: DISPLAY and NUON menu | 100% | 1.00 | as the reference |
| [Iron Soldier 3](Iron-Soldier-3) | intro film | 100% | 1.00 | as the reference |
| [Iron Soldier 3](Iron-Soldier-3) | city mission | 100% | 1.00 | as the reference |
| [Iron Soldier 3](Iron-Soldier-3) | snow mission | 100% | 1.00 | as the reference |
| [Merlin Racing](Merlin-Racing) | track 1 | 100% | 1.00 | as the reference |
| [Merlin Racing](Merlin-Racing) | track 2 | 100% | 1.00 | as the reference |
| [Merlin Racing](Merlin-Racing) | track 3 | 100% | 1.00 | as the reference |
| [Planet of the Apes](Planet-of-the-Apes) | NUON menu | 100% | 1.00 | as the reference |
| [Planet of the Apes](Planet-of-the-Apes) | Film: DISPLAY and ZOOM | 100% | 1.00 | as the reference |
| [SameGame - Colors](SameGame-%E2%80%91-Colors) | demo 1 | 100% | 1.00 | as the reference |
| [SameGame - Colors](SameGame-%E2%80%91-Colors) | demo 2 | 100% | 1.00 | as the reference |
| [SameGame - Colors](SameGame-%E2%80%91-Colors) | demo 3 | 100% | 1.00 | as the reference |
| [SameGame - Shapes](SameGame-%E2%80%91-Shapes) | demo 1 | 100% | 1.00 | as the reference |
| [SameGame - Shapes](SameGame-%E2%80%91-Shapes) | demo 2 | 100% | 1.00 | as the reference |
| [Space Invaders XL](Space-Invaders-XL) | loop 1 | 100% | 1.00 | as the reference |
| [Space Invaders XL](Space-Invaders-XL) | loop 2 | 100% | 1.00 | as the reference |
| [Space Invaders XL](Space-Invaders-XL) | loop 3 | 100% | 1.00 | as the reference |
| [Space Invaders XL](Space-Invaders-XL) | loop 4 | 100% | 1.00 | as the reference |
| [Space Invaders XL](Space-Invaders-XL) | loop 5 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 1 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 2 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 3 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 4 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 5 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 6 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 7 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 8 | 100% | 1.00 | as the reference |
| [Tempest 3000](Tempest-3000) | loop 9 | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Enhanced NUON Features | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Viddie: Jet Car | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Gamma Zoom: Jet Car Designs | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Scene Selection | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Film: ZOOM and DISPLAY | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Film: NUON menu | 100% | 1.00 | as the reference |
