**Preset authoring guide v11: build your own audio, Loop and Studio cards**
If you make your own SimpliGen presets, by hand or with a coding agent, the community authoring guide is updated for SimpliGen 1.102.0 and Video Studio 1.8.1. Everything in it comes from packs that are already in the Preset Store.
<https://github.com/michaeldune/simpligen-presets/blob/master/CUSTOM-PRESET-AUTHORING-GUIDE.md>

**New in v11**
- **Audio presets (new section 8b):** songs and speech with an `audio` block. Your own Style or Text box, lyrics boxes with tag buttons, pick lists and sliders, a voice sample slot, and an MP3 result. The ACE Music, YuE2, MiniMax Music 3, IndexTTS and VoxCPM2 packs are the worked examples.
- **Loop switch (7.10):** add `"supportsLoop": true` to an H3 text-to-video or reference-to-video card. The guide lists which graphs can't loop and how to check the seam.
- **Video Studio (7.9):** "Continue the movement" needs three extra nodes in an H3 reference-to-video workflow, or the clip fails straight away. Copy them from the official workflow.
- **"Built with" credits (6):** credit a model's creator with a linked name on the card.
- **Sizes (6):** cards that keep the input picture's size hide the size picker by themselves, and custom sizes run locally only.
- **First run in a new model folder:** restart SimpliGen once after the download, or the first run says "Value not in list".
- New failure-guide entries for each of these.

Handing it to an agent? Point it at the repo's AGENTS.md first. It walks the agent through building, checking and testing a pack.
