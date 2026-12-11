**New community pack: Ideogram 4.6**
Ideogram's new open-weight model, running locally on a 12 GB card. It should be in the Preset Store after the next sync, around 7 PM Eastern.

**Two cards**
- **Ideogram 4.6**: text to image, strong on signs, posters and anything with words in it. About 15-20 s a picture once the model is loaded.
- **Ideogram 4.6 Edit**: describe one change and it leaves the rest of the picture alone. Recolour a jacket, rewrite a sign, add a cat to a window. Picture 1 is the one that changes; pictures 2 and 3 are optional, for bringing in a person or an object ("put the man from image 2 in the doorway of image 1").

**Unlike Ideogram 4, it has no safety filter.** All six test prompts came out clean, including one that Ideogram 4 blocked every time.

**Two switches** under More Advanced Options, both on by default:
- **Magic Prompt** rewrites your request into the detailed caption the model was trained on. Better layout and lettering, about 30 s extra, and it sometimes adds a small extra of its own, like a second sign. Turn it off to send your words as written.
- **Snapback** (Edit only) copies back every part of picture 1 the edit didn't touch. Turn it off for changes to the whole picture, like snow, night or a new season, because it can undo part of those.

**Before you install**
The model is a gated download. Open huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy, accept the licence with your Hugging Face account, and put a Hugging Face read token from that account in SimpliGen's Settings. About 20 GB to download; the 9 GB text encoder is the same one the Qwen Image 2.1 cards use, so if you have those it's about 10 GB.

The licence allows non-commercial use, and commercial use if your business makes under US$1M a year.
