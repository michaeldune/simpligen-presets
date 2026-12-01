**Update: Community — Kandinsky SR Upscaler, clips in one pass (pack 1.0.1)**
The clip card, **Kandinsky 6.0 VSR 2.0 (Video)**, now upscales a clip in a single pass. Before, the app cut every clip into pieces of about 60 frames and joined them afterwards, which was slow and could show a change in fine detail where two pieces met. Now the whole clip goes through at once, so there is no join to see.

The app also now expects the size the model really makes. Kandinsky rounds width and height up to a multiple of 16, so 480p at 2.25x comes out at 1952x1088.

Thanks to Sharmystic, who added both settings to SimpliGen 1.97.0 for this card. You need 1.97.0 or newer.

The three picture cards (Kandinsky ImageSR 2.0, Light and Strong) have not changed.

**What you need**
Nothing new to download. The clip card still needs a 12 GB NVIDIA card.

**What we checked** (in the app, 12 GB RTX 4070 Ti)
- A 5 s 864x480 clip at 2.25x: one pass, 1952x1088 out, 6.2 GB of video memory at the peak.
- About 5 and a half minutes. The first post said about 3.5 minutes, but that was timed outside the app, so it was too low. Most of that time is the last step, turning the result back into frames, and it goes faster when your computer has more free memory.

In the Preset Store after the next sync.
