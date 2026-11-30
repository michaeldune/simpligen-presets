The Kandinsky pack is built (`kandinsky-sr-upscale-pack`, kind tool, tool upscale) and runs from Enhance here: three ImageSR cards and one VSR card. What looked off, biggest first:

1. Every video tool upscale goes through the chunker, and a pack can't opt out. Kandinsky VSR already handles long clips itself (361-frame windows with overlap, tiles, 6.1 GB peak). A 5 s 480p clip at 2.25x on 12 GB was cut into 55/60/19 frames: 3 min 30 s, with a detail jump at frame 55 (frame-to-frame difference 6.9 against about 3.7 around it). The same clip in one pass on the engine has no jump and takes 3 min 10 s. With the node's pixel stitch the chunked run took 14 min, because each chunk re-decodes tile by tile, so I set the card to latent stitch. Could a tool preset carry a flag such as `"chunk": false` for models that window the clip themselves?

2. The chunker logs out 1944x1080 for 2.25x, but the node rounds up to a multiple of 16 and the file comes out 1952x1088. No harm here, but anything sized from the expected value will be 8 px off.

3. Enhance shows only the preset and the scale, so ImageSR's Creativity (0-8) can't be a slider. I made three cards at 1, 4 and 7. If a tool preset could expose one number from its media block, one card would do. The VSR seed is fixed at 42 for the same reason.

4. The UI greys out scales above `maxOutputPixels`, but `enhance_character_media` ran a 4x to 32 MP on a card capped at 16 MP. I raised the cap to 32 MP (67 s on 12 GB) so both agree.

Image times on 12 GB: 13-15 s for 629x352 at 4x, 21 s for 1888x1056 at 2x. Not pushed yet.
