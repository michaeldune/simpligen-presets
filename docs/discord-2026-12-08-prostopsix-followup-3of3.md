**Against your Maestro time**
Your 2 min 30 s for an 8-second clip compares with about 3 minutes here for Image-to-Video at the same size, and my card is a 4070 Ti, so a 4070 will probably take a little longer. On raw clip speed Maestro is ahead by your numbers. I have not used Maestro, so I can't compare the singing or the picture.

What SimpliGen adds is around the clip: the song, the characters, the takes and the export sit on one timeline, and an agent can work that timeline for you.

**What I would use on your PC**
- LTX 2.5 INT8 at 720p, clips of about 8 seconds.
- Image-to-Video for most sung shots, Multi-Reference where a character or place first appears.
- Your song on a Singing track: either the full song, or the vocals muted on the timeline and fed to the clips with the full song beside them.
- Start with one verse and a chorus before a whole song. At 3 to 7 minutes a clip, a 3-minute song is roughly one to three hours of rendering before retakes.

I have tested all of this on one English song only, so treat it as a first data point.

**The attached video** is today's test, exported from the Video Studio as it is: two 8-second clips at 1280x704 on LTX 2.5 INT8, rendered on my PC.
- First 8 seconds: Multi-Reference, from one character picture and one location picture. This clip was fed the vocals only, from the track that is muted on the timeline.
- Last 8 seconds: Image-to-Video, continuing from the last frame of the first clip, fed the full song.
- The sound is the full song track from the timeline, added at export.
- My agent (Claude) set up the film, the tracks and the clips through the MCP tools, then rendered and exported it. Nothing was edited outside SimpliGen.
