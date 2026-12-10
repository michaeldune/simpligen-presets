**Low-memory settings for a 12 GB card and 32 GB of RAM.** The three switches are in SimpliGen's Settings.
- **Reduce system RAM usage:** leave it on. SimpliGen describes it as stopping the engine from holding a large block of RAM in reserve, and says it turns itself on for cards of 16 GB and smaller.
- **Balanced VRAM Mode:** SimpliGen marks it as recommended. Mine happens to be off and my numbers were measured that way, so I can't tell you what it changes on LTX 2.5.
- **Low Memory Mode:** I would leave it off. SimpliGen describes it as meant for cards with less than 8 GB, slower but more stable. The docs' page-file page also lists lowering the VRAM setting or turning on Low Memory Mode as things that may not help or may make RAM trouble worse.
- **Windows page file:** on and large, as above.
- **Other apps:** close the browser and anything heavy before you render. At the peak my PC had only 0.3 to 1.3 GB of RAM free.

**720p or 1080p, and clip length.** I would make the film at 720p with clips of 5 to 8 seconds (8 seconds is what I tested; the preset allows 3 to 20). 1080p works, but at 34 minutes per clip it is not practical for a whole song on this card. SimpliGen also has an Enhance tool that upscales finished videos, so 720p first and upscale after is an option. I have not tried that on sung clips.

If a render does run out of memory, this page lists what to try: <https://www.simpligen.io/docs/troubleshooting/out-of-memory>

Your earlier question, about an agent building the whole music video, is in my next messages.
