**Loop switch on 69 community H3 cards**
SimpliGen 1.98.0 can make a MiniMax H3 clip that loops: the last frame runs straight into the first, so it plays forever with no jump. I've turned it on for the Text to Video and Reference to Video cards in 35 of the community H3 packs, including TriPrism, Sulphur 3, Singularity v2, PRISM, Pika Flex, Heptagram v2, DaSiWa (all versions), 10Eros (all versions), FastH3, PDD-Acc and Pink Cherry.

**How to use it**
Update SimpliGen to 1.98.0 and update the packs in the Preset Store, then open one of those cards and, under Timing & Duration, set Loop from "Plays once" to "Loops". A loop comes in five lengths: 6.4, 8.5, 10.6, 12.8 or 14.9 seconds. Loop turns Spectrum off for that render. Nothing else about the cards changed, so there is nothing new to download.

Prompt it for a moment that can repeat: a steady camera and an action that cycles, like a campfire, rain on a window, someone polishing a cup or waves on a pier. A story that goes somewhere (someone walks in and sits down) will still loop, but you may see the action start over.

**Which cards don't have it**
- Image to Video: it starts on your picture, so it can't loop.
- Two-pass cards, and cards with Spectrum or EasyCache built in.
- Lip-sync and TTS cards, where your voice track sets the length.
- Character PV, Continue Clip and ORB360 (fixed at 5 seconds).

**Local only**
Loop works on local renders. On cloud, these cards make a normal clip even with Loop on.

**What I checked** (in the app, 12 GB RTX 4070 Ti, 480p)
- TriPrism Text to Video, 8.5 s campfire: the step from the last frame back to the first was no bigger than the largest step inside the clip, and the sound level carried straight across the join.
- TriPrism Reference to Video with one reference picture: the same, and she still looked like the reference.

In the Preset Store after the next sync.
