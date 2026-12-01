**New pack: Community — LTX 2.5 Realism Remix**
Two Mature video cards, **LTX 2.5 Realism Remix (T2V)** and **(I2V)**, on KOVA Research Environment's Realism Remix checkpoint for LTX 2.5. It is LTX 2.5 tuned for photographic people: sharper eyes and skin, faces that stay lit, and in image-to-video a face that holds closer to your start picture. Everything else is SimpliGen's own LTX 2.5 card, unchanged: sound is generated with the picture, spoken lines are lip-synced, and timed beats work the same way. Only the model file is different.

Both cards are in the **Video Studio** too, as Text to video and Image to video shots, so a Studio clip can continue from the last frame of the one before.

**How to prompt it**
Prompt it like the LTX 2.5 cards. It is a Mature model and sometimes changes clothing you did not mention, so name the clothes you want kept ("a buttoned grey cardigan").

**What you need**
The model file is 21.5 GB from Civitai, so SimpliGen needs your Civitai API key. If you have SimpliGen's LTX 2.5 cards, that file is the only new download. Otherwise about 40 GB in all, and the rest comes from Lightricks' gated LTX 2.5 repo on Hugging Face. 12 GB of video memory and 32 GB of RAM.

**What we checked** (in the app, 12 GB RTX 4070 Ti, 480p, 5 s)
- Against stock LTX 2.5 on the same prompts and seeds: better faces on 2 of 2 text-to-video seeds, identity as good or better on 2 of 2 image-to-video seeds.
- Spoken lines word for word in 8 of 8 test takes.
- About 20 s faster than stock: 104 to 110 s per clip.
- A two-shot Video Studio scene (text-to-video, then a continue shot) joins cleanly on the last frame.
- One fault: on 1 of 2 image-to-video seeds it opened a cardigan nobody asked it to.

In the Preset Store after the next sync.
