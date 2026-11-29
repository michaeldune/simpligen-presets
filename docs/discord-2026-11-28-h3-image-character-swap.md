**New card: MiniMax H3-Image Character Swap**
Put your own character in place of one person in a picture and leave everyone else alone. Picture 1 is the scene, Picture 2 is your character (a full-body picture or a character sheet works best). The character takes the old person's place, pose and gaze, and the background, the light and the other people stay as they were. It works across styles too, for example an anime character into a photo. It comes with akatz's Character Swap LoRA built in, which changes the whole outfit and not only the face and hair. It is in the MiniMax H3-Image (open weights) pack.

**How to prompt it**
Write only who to replace, by their clothes, where they are or what they hold:
`the woman in the black blazer on the right`
If anyone else is in the picture, name them on the next lines, one per line:
`the man in the mustard jacket`
In a crowd, one line such as `the shoppers behind her` is enough. Leave out the hair colour of the person you replace, and do not describe your character or the scene: the card writes the rest of the instruction.

**What you need**
If you already have the H3-Image pack, only the 155 MB LoRA is new. Otherwise about 38 GB, downloaded from Hugging Face when you install the preset. It runs on a 12 GB card, needs the beta engine (ComfyUI 0.45.0) like the rest of the pack, and takes about a minute per picture at 4 megapixels.

**What we checked** (in the app, 12 GB RTX 4070 Ti)
- Two people at a café table, one swapped: 4 of 4 clean with the second line naming the other person, 0 of 4 without it, so do name them.
- Three on a bench, a market crowd, and two waitresses in identical uniforms: the right person swapped and everyone else unchanged in 18 of 18.
- About one swap in three keeps part of the old clothes, such as an apron or a shirt over the new top. Try another seed.

In the Preset Store after the next sync.
