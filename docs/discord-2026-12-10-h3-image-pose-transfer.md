**New card: MiniMax H3-Image Pose Transfer**
Put a person into the pose from another picture. Picture 1 is the person (a photo, a drawing or a saved character), Picture 2 is the pose. They keep their face, hair, clothes and background; only the body moves. The pose can come from a photo of anyone (their outfit does not carry over), a quick stick figure, or a 3D doll from the free pose gallery: <https://michaeldune.github.io/simpligen-pose-gallery/>
It comes with supermansundies' H3-Image Pose Transfer LoRA built in, and it is in the MiniMax H3-Image (open weights) pack.

**How to prompt it**
You don't need to type anything: the instruction is built in. The prompt box is only for an extra note. The result keeps Picture 1's shape at about 4 megapixels, so the aspect ratio setting does nothing here.

**What you need**
If you already have the H3-Image pack, only the 298 MB LoRA is new. Otherwise about 38 GB, downloaded from Hugging Face when you install the preset. It runs on a 12 GB card, needs ComfyUI 0.45.0 or newer like the rest of the pack, and takes about a minute per picture.

**What we checked** (in the app, 12 GB RTX 4070 Ti, empty prompt)
- 18 runs: six people, including an anime character, in poses from gallery dolls (kneeling, cross-legged, high kick, side kick, arms raised), a stick figure and a photo of another woman in a leotard. The pose matched 18 of 18, and face, clothes and background held.
- Things it can drop: something held in a hand the new pose needs (a lantern went both times), and small details such as a sleeve patch or a bag strap.

In the Preset Store after the next sync.
