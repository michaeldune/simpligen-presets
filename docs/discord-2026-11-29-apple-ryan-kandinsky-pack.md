Hi Apple_Ryan! The Kandinsky upscalers are coming as a community pack, "Community — Kandinsky SR Upscaler". They show up on the Enhance page next to RTX and SeedVR2.

**ImageSR 2.0** (BF16, 2x or 4x): the Enhance page has no Creativity slider, so there are three cards instead:
- **Light** (Creativity 1): a faithful enlargement for faces you must keep, logos and screenshots
- **the plain ImageSR 2.0 card** (Creativity 4, Kandinsky's default): real new detail in skin, hair and fabric
- **Strong** (Creativity 7): reworks very soft or blurry pictures, and can change small things like an eye or a letter

Run the same picture through each and keep the best. On a 12 GB 4070 Ti a 4x takes 13-15 s from a small picture, and about a minute to 32 MP.

**6.0 VSR 2.0** (2-step distilled, BF16): 2x, 2.25x (480p straight to 1080p) or 4x, with the audio kept. Clips above 24 fps come out at 24 fps, and the seed is fixed. A 5 s 480p clip at 2.25x took 3 min 30 s here.

Not in it yet: the x1 clean-up, since the node we use only carries 2x and 4x. The per-clip upscale in the Video Studio is with Sharmystic.

It runs on PedroMarinhoDev's ComfyUI-KandinskySR node, because Kandinsky's own nodes don't install in SimpliGen's engine yet. The downloads are about 9.4 GB for the picture cards and 11.1 GB for the video card. I'll post again when it's in the Store.
