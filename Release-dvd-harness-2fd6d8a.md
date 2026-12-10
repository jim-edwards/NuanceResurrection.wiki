Built from [`2fd6d8a`](https://github.com/jim-edwards/NuanceResurrection/commit/2fd6d8a07de631badacf61785d8d7b3dad6b52e1), tested on 2026-12-10. [All games](Compatibility)

Upstream master 096c134 with the test harness and the DVD player branch: NUON-enhanced movies play with a Samsung DVD-N501 firmware ROM (supplied by the tester), and their NUON features are recorded. The emulator was built from 80708f6; the later commits change only test specs, the report and documentation.

Compared with **master 7879c6b** (2026-12-05).

| Game | Before | Now |
|---|---|---|
| [Dr. Dolittle 2](Dr.-Dolittle-2) | ⚪ Not tested | 🟡 Plays the film |
| [Freefall 3050 A.D.](Freefall-3050-A.D.) | 🔴 Black screen | 🟠 Boots |
| [Iron Soldier 3](Iron-Soldier-3) | 🔴 Black screen | 🟠 Boots |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | ⚪ Not tested | 🟡 Plays the film |
| [Yaroze Classics](Yaroze-Classics) | 🔴 Black screen | 🟠 Boots |

## Demo loops and NUON features

Each demo loop and each NUON feature of a movie is recorded and compared with the reference recording: how many of its frames look alike, and how closely the loudness of its sound follows the reference's (1 = the same).

| Game | Demo | Picture alike | Sound | Timing |
|---|---|---|---|---|
| [Ballistic](Ballistic) | Stage Mode scores | 98% | 0.98 | 1 frames earlier |
| [Ballistic](Ballistic) | Panic Mode scores | 98% | 0.98 | 44 frames later |
| [Crayon Shin-chan 3 (Jjangguneun Monmallyeo 3)](Crayon-Shin%E2%80%91chan-3-%28Jjangguneun-Monmallyeo-3%29) | intro | 96% | 0.91 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Scene Selection | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Viddie: Celebrity Voices | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Gamma Zoom | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Hyper Slides | 100% | 1.00 | as the reference |
| [Dr. Dolittle 2](Dr.-Dolittle-2) | Film: DISPLAY and NUON menu | 100% | 1.00 | as the reference |
| [Merlin Racing](Merlin-Racing) | track 1 ⚠️ | 2% | 0.49 | 1 frames later |
| [Merlin Racing](Merlin-Racing) | track 2 ⚠️ | 17% | 0.58 | 498 frames earlier |
| [Merlin Racing](Merlin-Racing) | track 3 ⚠️ | 0% | 0.01 | 98 frames later |
| [SameGame - Colors](SameGame-%E2%80%91-Colors) | demo 1 | 100% | 1.00 | as the reference |
| [SameGame - Colors](SameGame-%E2%80%91-Colors) | demo 2 | 100% | 1.00 | as the reference |
| [SameGame - Colors](SameGame-%E2%80%91-Colors) | demo 3 | 100% | 1.00 | as the reference |
| [SameGame - Shapes](SameGame-%E2%80%91-Shapes) | demo 1 | 100% | 1.00 | as the reference |
| [SameGame - Shapes](SameGame-%E2%80%91-Shapes) | demo 2 | 100% | 1.00 | as the reference |
| [Space Invaders XL](Space-Invaders-XL) | loop 1 | 99% | 0.78 | 29 frames earlier |
| [Space Invaders XL](Space-Invaders-XL) | loop 2 | 94% | 0.59 | 83 frames earlier |
| [Space Invaders XL](Space-Invaders-XL) | loop 3 | 61% | 0.45 | 509 frames later |
| [Space Invaders XL](Space-Invaders-XL) | loop 4 | 54% | 0.35 | 969 frames later |
| [Space Invaders XL](Space-Invaders-XL) | loop 5 | 41% | 0.65 | 369 frames later |
| [Tempest 3000](Tempest-3000) | loop 1 | 52% | 0.67 | 70 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 2 | 92% | 0.84 | 106 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 3 | 95% | 0.44 | 167 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 4 | 97% | 0.71 | 201 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 5 | 90% | 0.58 | 275 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 6 | 97% | 0.27 | 347 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 7 | 94% | 0.67 | 414 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 8 | 85% | 0.77 | 516 frames earlier |
| [Tempest 3000](Tempest-3000) | loop 9 | 67% | 0.63 | 656 frames earlier |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Enhanced NUON Features | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Viddie: Jet Car | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Gamma Zoom: Jet Car Designs | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Scene Selection | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Film: ZOOM and DISPLAY | 100% | 1.00 | as the reference |
| [The Adventures of Buckaroo Banzai Across the 8th Dimension](The-Adventures-of-Buckaroo-Banzai-Across-the-8th-Dimension) | Film: NUON menu | 100% | 1.00 | as the reference |
