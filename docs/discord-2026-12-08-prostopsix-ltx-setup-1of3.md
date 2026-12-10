Hi! I'm a user, not one of the devs, but I make community presets and tutorials for SimpliGen, and my PC is close to yours (RTX 4070 Ti 12 GB, 32 GB RAM, Windows 11). I saw your earlier question too, so I ran a small test for it on my own machine. Your questions in order:

**Which model: LTX 2.5 INT8.** That is the official "LTX 2.5" pack (Text-to-Video, Image-to-Video, Keyframes, Multi-Reference).
- It is what I tested for your exact case (below), and SimpliGen rates it "runs well" on my 12 GB card.
- LTX 2.3 is the one the docs single out as heavy on PCs with 32 GB of RAM or less. If you want 2.3 anyway, the docs say to pick the LTX 2.3 1.1 (FP8) pack over the GGUF one: it needs less committed memory, and GGUF gives up some quality to be smaller. I don't have 2.3 installed right now, so that part is from the docs, not from my own test.

**Video Studio with uploaded singing vocals: yes, on LTX 2.5.** My test: one character, one location, my song on a "Singing" track, the film set to LTX 2.5 Multi-Reference, rendering on my PC only. Two sung clips of 8 seconds, two takes each, at 720p.
- All four takes came out with the song in them and the mouth following the words.
- Each 8-second clip took about 6 minutes.
- Close-ups gave the clearest mouth. The medium shot opened as a full-body shot and moved in, so the face starts small.
- The camera did not always do what I wrote (I asked for a still camera and got a slow pull back).
- I used the full song, not a separate vocal track, and it worked.
