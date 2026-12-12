**New community pack: MiniMax H3 AnyFlow 2.0 (4-Step)**
One text to video card running NVIDIA's AnyFlow 2.0, a four-step distillation of MiniMax H3. It should be in the Preset Store after the next sync, around 1 AM Eastern.

**What we checked** (side by side with the other fast text to video cards, same prompts and seeds, 480p, 5 s, 12 GB RTX 4070 Ti)
- Speed: about 41 s a shot, against 56 s for Pika Flex, 39 s for TaoMate and 25 s for pi-H3.
- Of the three fast cards it is the sharpest, and close to Pika Flex. pi-H3 is faster, but faces and backgrounds come out visibly smoother.
- Every spoken line came out word for word.
- It follows the prompt like the others: the same action, camera move and ending.

So pick it when you want a fast card that keeps most of the full-quality look, and pi-H3 when speed matters most.

**What you need**
The same MiniMax H3 base weights as the other H3 packs, so with one of them installed it's a 2.8 GB LoRA plus NVIDIA's AnyFlow nodes, which SimpliGen installs for you. Default is 4 steps, and you can go up to 8. Faster attention and the Loop switch are on for this card. Spectrum and Sol-Attn are off on this card, because AnyFlow replaces the part of the model they change.

**Why no reference to video card?** NVIDIA also released a reference version. In the same test it was slower and softer than the Turbo Fusion card in the Pika Flex pack, so that card stays the one to use.

LoRA: Apache 2.0. MiniMax H3: community licence.
