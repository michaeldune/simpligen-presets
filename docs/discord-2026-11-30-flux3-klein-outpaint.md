**New pack: Community — FLUX 3 Klein Outpaint**
Make a picture bigger. Give it one picture, pick the new shape with the size buttons (square, 16:9, 9:16, 4:3, 3:4 or 21:9), and FLUX 3 Klein paints the new space around it. Your own picture is pasted back exactly as it was. It uses ausboss's Outpaint LoRA on SimpliGen's own FLUX 3 Klein files.

**Two sliders**
- **Anchor** is where your picture sits in the new canvas, like a phone keypad: 1 top-left, 2 top, 3 top-right, 4 left, 5 centre, 6 right, 7 bottom-left, 8 bottom, 9 bottom-right. Anchor 8 adds sky or ceiling above, anchor 2 adds floor below.
- **Zoom out** is how much new space you get: 1.0 fills only the change of shape, 1.4 adds the most on every side.

**How to prompt it**
Leave the prompt empty, it gives the best result. If you want something particular in the new space, describe only the surroundings and copy the words of any sign that runs off the edge. Do not describe the people in your picture: naming a person makes the model draw them a second time.

**What you need**
If you have SimpliGen's FLUX 3 Klein pack, only the 161 MB LoRA is new. Otherwise about 11 GB from Hugging Face when you install the preset. The Klein files are gated, so the app asks you to accept Black Forest Labs' licence and add a Hugging Face token the first time.

**What we checked** (in the app, 12 GB RTX 4070 Ti, 17 to 19 s per picture)
- Space added above a seated man: no extra heads on 3 of 3 seeds.
- Old scanned photos, in an earlier test of the same card: 13 of 15 usable, including legs added below people cut off at the waist.
- Legs, feet and clothes below the edge are invented and change from seed to seed. If you see a seam or something drawn twice, try another seed.

In the Preset Store after the next sync.
