Shar, a request for a new prompt family: SenseNova U1.6.

We pushed a new pack today, sensenova-u16-pack (origin 72372d3), on Comfy's native SenseNova nodes (v0.46.0). Its three presets carry no promptFamily, because the index has no SenseNova family, so Improve gives them the generic guide. Each description has a "What to type" paragraph for now.

Could you add two families? The names are your call; my suggestion:

1. sensenova-u16 for the two text-to-image presets (sensenova-u16-t2i and sensenova-u16-t2i-quality).
2. sensenova-u16-edit for the edit preset (sensenova-u16-edit), which takes one or two pictures.

What the model wants, from Comfy-Org's template notes and our tests today:

Text to image
- A full description in plain sentences: the kind of picture first ("This is a ..."), then the subject, the setting, the light and the layout. A one-line prompt gives a plain result.
- Every word that should appear in the picture goes in double quotes, with where it sits. Quoted text came out letter-exact on 7 of 7 posters and infographics.
- No trigger words and no quality tags. The presets drop the app's quality suffix.
- A negative prompt only works on the Quality preset (CFG 4). The other two run at CFG 1.

Edit
- One or two sentences that name the change and what to keep.
- New wording goes in double quotes.
- With two pictures, "the first picture" and "the second picture" worked on 6 of 6 edits (an outfit or a poster taken from the second).
- The result takes the first picture's shape, so no aspect ratio or size words.

Once the families are live I'll add promptFamily to the three presets. If it saves you time, I can draft both guides like the five I sent before.
