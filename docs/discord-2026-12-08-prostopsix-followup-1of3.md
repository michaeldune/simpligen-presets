Glad it helped! I ran a few more short tests for these: same PC, same song, 1280x704, 8-second clips.

**1. Image-to-Video and Multi-Reference for singing: yes, both work in the Video Studio.**
- Multi-Reference is what a clip uses when it has a cast, so it works from reference pictures of your character and place. That was my first test.
- Image-to-Video is what a clip uses when it opens on a picture. I tested the "continue from the clip before" form: the second clip started on the last frame of the first, with the song fed in. It sang the next line, and the character held from the first clip.
- Speed: Image-to-Video took about 3 minutes per 8-second clip (3 min 1 s and 3 min 8 s). Multi-Reference took 6 to 7 minutes.
- So what I would try first: one Multi-Reference clip to bring the character in, then Image-to-Video clips that continue from it. I have only chained two clips, so I can't say how long a chain holds.

**2. Lighter or faster alternatives**
- GGUF or NVFP4 for LTX 2.5: I don't know of a SimpliGen preset for either. The official LTX 2.5 pack is INT8.
- Realism Remix: that is a community pack I made (LTX 2.5 Realism Remix, Text-to-Video and Image-to-Video), and it works in the Video Studio. It is not lighter: its model file is 21.5 GB, the same class as the official one. In my test at 480p it was about 20 seconds faster per 5-second clip. It is a Mature-rated model, and I have not tried a sung track on it.
- The biggest speed difference I measured is the one above: Image-to-Video instead of Multi-Reference.
