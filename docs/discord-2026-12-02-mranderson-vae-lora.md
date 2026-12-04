Good questions.

**VAE decode in the speed tests:** full. Every H3 card in the test decodes in one pass with a plain VAE Decode, no tiling. That's how those card workflows are built, and the engine history for the December runs confirms it. pi-H3 is the one exception: its last step outputs the picture directly, so it skips the video VAE decode entirely (part of why it's the fastest).

**Keeping Full on:** the VAE DECODE switch (Full / Tiled) only changes cards whose workflow is built with tiled decode. On those, Full swaps the tiled decode for a one-pass decode. On the H3 cards it does nothing, even when it reads Tiled, because they already decode in full. I couldn't find a setting that turns Full on for every generation, so on a tiled card you set it per run.

**The 24 missing LoRAs:** there's no button to clear them yet. That line is only a count. The app keeps the details you saved (name, trigger words, preview, base model) in case the folder comes back, for example a drive that's unplugged. Two options:
1. Leave them. They do no harm.
2. Put a LoRA's file back in your LoRA folder. It shows up in the list again, and Delete there removes the file and its saved details together.

A "forget missing LoRAs" button would be a good feature request.
