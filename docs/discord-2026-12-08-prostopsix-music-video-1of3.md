**Your earlier question: can an agent build the whole music video from your song?**
Yes, that is a documented Video Studio feature. What you get is a first cut that you review and fix, not a finished video from one request. The official page, with the steps the agent takes: <https://www.simpligen.io/docs/agents/agent-music-video>

- **Song analysis and scene planning:** the Studio finds the song's tempo and bar lines, and the agent places the clips on the bars and writes every shot. As far as I can tell it does not read the words out of the song, so give the agent your lyrics.
- **Lip-sync to the original vocals:** the song goes on a "Singing" track and the cast's mouths follow it, as in my LTX 2.5 test above. I also had my agent (Claude) build a 1 min 42 s music video this way on MiniMax H3: 19 clips, 7 of them sung.
- **Consistent characters:** you make each character once and every clip reuses them. The LTX presets carry up to four people in a clip. In my own videos, one or two people per shot held far better than a group.
- **Generation and final assembly:** the agent renders the clips, picks between takes and exports the film with your song.
- **Local LTX only, no H3, no cloud:** yes. You pick the preset the film renders on, and there is a Local only switch. The LTX 2.5 files are gated on Hugging Face: a free account, accept their licence, and paste a key into SimpliGen.
- **What to expect:** a full song is a lot of clips. At about 6 minutes per 8-second clip, a 3-minute song is over two hours of rendering before any retakes, so I would start with one verse and a chorus. Ukrainian: the mouth follows the audio, so the language should not matter, but I have not tested a Ukrainian song.
