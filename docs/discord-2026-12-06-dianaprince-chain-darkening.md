Hi Diana, I went through your movie and the log. Yes, it is known, and nothing is wrong with your setup, your characters or your location.

Chained MiniMax H3 clips getting darker and muddier is a known problem with H3 in general, not only here. Shar has shipped three fixes for it in the last few days: 1.97.1 and 1.97.2 for clips that continue from the last frame, and 1.97.3 with Video Studio 1.7.0, which matches the colour at the cut for "Continue the movement". You are on 1.97.3, so you have all three, and your log shows the colour match working at nearly every join.

What your film shows is what is left after those fixes on a long chain:
- The joins sit every 13 seconds, and the first eleven or so clips are one unbroken chain.
- The typical brightness of the picture slides from 25 (out of 255) in the first clip to about 6 at the two-minute mark, so the night sky and the city sink to black. Fine detail drops to about a third.
- Each cut itself is matched, but the new clip is matched to the end of the clip before it, so whatever that clip lost is passed on. A dark night scene shows it fastest.

Your Ring of Fire video stayed clean because every clip started fresh from the character pictures, with nothing inherited.

Until there is a fix for long chains, what I would do:
- Continue the movement for two or three clips, then let the next clip start fresh as a new shot (new angle or framing). In your film the first two or three clips still look fine. The characters and location you set for the whole movie still apply, so the people stay the same.
- To repair this film, re-render the first clip that looks too dark as a fresh one. The clips after it then inherit a clean picture.

Your movie and log are a very clear eleven-clip example on the newest version, so they are exactly what Shar and Peter need to see for the next round.
