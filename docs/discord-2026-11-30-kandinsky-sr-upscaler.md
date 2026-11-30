**New pack: Community — Kandinsky SR Upscaler**
Kandinsky Lab's open (MIT) upscalers for pictures and clips, asked for by Apple_Ryan. They sit on the Enhance page next to RTX and SeedVR2: pick the card, drop in your picture or clip, choose the scale. It is the first community upscaler pack, built on PedroMarinhoDev's ComfyUI-KandinskySR node.

**Pictures: ImageSR 2.0, 2x or 4x**
The Enhance page has no Creativity slider, so there are three cards:
- **Light** (Creativity 1): sharpens what is there and invents little. Faces you must keep, logos, screenshots.
- **Kandinsky ImageSR 2.0** (Creativity 4, Kandinsky's default): real new detail in skin, hair, fabric and small print.
- **Strong** (Creativity 7): reworks very soft or blurry pictures, and can change small things like an eye or a letter.
Run the same picture through each and keep the one you like.

**Clips: 6.0 VSR 2.0, 2x, 2.25x or 4x**
It looks at the whole clip rather than one frame at a time, and 2.25x takes 480p straight to 1080p. The audio is kept. Clips faster than 24 fps come out at 24 fps.

**What you need**
A 12 GB NVIDIA card. The picture cards download about 9.4 GB, the clip card about 11.1 GB, from Hugging Face when you install the preset.

**How fast** (12 GB RTX 4070 Ti)
- A small picture to 4x: 13 to 15 s. A 1888x1056 picture to 4x (32 MP): about a minute.
- A 5 s 480p clip at 2.25x: about 3.5 minutes.

**Good to know**
- No 1x clean-up card yet: the node only carries 2x and 4x.
- The app upscales a clip in pieces of about 60 frames, so a long clip can show a one-frame change in fine detail where two pieces meet.
- The clip card's seed is fixed, so the same clip gives the same result every time.

In the Preset Store now.
