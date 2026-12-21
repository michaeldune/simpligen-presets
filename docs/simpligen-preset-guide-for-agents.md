# SimpliGen presets: a guide for AI agents

Give this file to an AI agent that drives SimpliGen through its MCP server. It explains how presets work and lists the presets in the SimpliGen Preset Store, so the agent can suggest one the user has not installed yet.

Snapshot: 2026-12-21, SimpliGen 1.102.0. 133 packs, 459 presets. Official packs and most community packs come from the installed copies on one PC. Community packs that PC did not have come from the public pack repository (github.com/michaeldune/simpligen-presets). Missing: packs added to the store after this date, and official packs that PC never installed. The Preset Store tab in the app is always the current list.

## How presets work

- A **pack** is a group of presets for one model or job. A **preset** is one card the user picks in the app, such as text to video or image edit.
- A preset id looks like `packId:presetId`. Community packs have ids starting with `community--`.
- **What the agent can see:** `list_capabilities` lists the presets of the packs installed on this PC. `localReady: true` means the models are downloaded and it can run now. It does not list the Preset Store, and no MCP tool installs a pack.
- **Installing:** the user opens the Preset Store tab in SimpliGen, finds the pack by name, and installs it. After that the preset appears in `list_capabilities`. If it shows `localReady: false`, `prepare_preset` starts the model download (the sizes can be many GB, so ask first).
- **Before writing a prompt**, call `get_prompt_guide` for the chosen preset. Each model family wants a different prompt style.
- **Cloud presets** (marked CLOUD below) run on a paid service or the user's own API key. Ask before using one. Everything else runs on the user's own graphics card.
- **VRAM:** "from N GB VRAM" is the smallest size the preset declares. `list_capabilities` also gives `onThisMachine`, an estimate of whether a run will finish on this PC.
- Pick by task first (the sections below), then by the description: many models have a fast card and a quality card, and some packs are style or finetune variants of the same base model.

## Contents

- Pictures from text (45 packs)
- Picture editing (needs a source picture) (12 packs)
- Video (71 packs)
- Songs, speech and sound (5 packs)
- Tool packs (upscalers)

## Pictures from text

### Anima Anime

Pack `community--anima-anime-pack`, version 2.1.1, by various. Model format: not quantized (bf16 or fp16, depending on the card). Steps: 10 to 35 by default, depending on the card.

Anima (Cosmos) anime checkpoints: the official models and the fast cards. Anima Base v1.0 (the widest range of styles), the official Anima Turbo v1.1 (10 steps, about 6 s) and the official Anima-2.9B v1 preview, plus VXP Anima Turbo, the two RDBT distills and Diving v8 (flat TV-anime cel shading).

- **Anima Base v1.0** `community--anima-anime-pack:anima-base-v1` (image). Inputs: prompt (required), LoRAs.
  The plain base Anima model, with the widest range of styles of the Anima cards.
- **Anima Cat Tower v1.1** `community--anima-anime-pack:anima-cat-tower-v11` (image). Inputs: prompt (required), LoRAs.
  Soft, polished anime portraits from plain sentences.
- **Anima Turbo v1.1 (official)** `community--anima-anime-pack:anima-turbo-v11` (image). Inputs: prompt (required), LoRAs.
  The official fast Anima from the makers of the base model, and the fastest Anima card: about 6 seconds a picture on a 12 GB card, in 10 steps.
- **Anima-2.9B v1 (preview)** `community--anima-anime-pack:anima-29b-v1` (image). Inputs: prompt (required), LoRAs.
  A bigger Anima, grown from 28 to 40 layers and trained on 1.7 million more anime pictures, with characters and series up to July 2026.
- **Diving Anima v8.0** `community--anima-anime-pack:diving-anima-v8` (image). Inputs: prompt (required), LoRAs.
  The flattest, most TV-anime finish of the Anima cards: clean cel shading and bold outlines. About 11 seconds a picture on a 12 GB card.
- **RDBT Anima b1 v0.39.b** `community--anima-anime-pack:rdbt-anima-b1-v039b` (image). Inputs: prompt (required), LoRAs.
  Fast distilled Anima for illustration. Name an art style in the prompt for predictable results.
- **RDBT Anima v2.3 (16-step)** `community--anima-anime-pack:rdbt-anima-v23-16s` (image). Inputs: prompt (required), LoRAs.
  Painterly, moody anime in 16 steps, about 6 seconds a picture on a 12 GB card. Next to the RDBT b1 card it comes out softer, more painterly and darker-lit.
- **Vanima v2.0** `community--anima-anime-pack:vanima-v20` (image). Inputs: prompt (required), LoRAs.
  Anime close to Anima Base, with bolder outlines. RisingV trained it on a small dataset as a test, so artist and style tags work as they do on Anima Base.
- **VXP Anima Turbo V1** `community--anima-anime-pack:vxp-anima-turbo-v1` (image). Inputs: prompt (required), LoRAs.
  Fast anime pictures with one strong, consistent style: clean linework, rich colour and solid faces. Built to finish in 12-15 steps, about 12 seconds for a 1 MP picture on a 12 GB card.

### Anima Anime Mixes

Pack `community--anima-anime-mixes-pack`, version 1.1.1, by various. Model format: not quantized (bf16 or fp16, depending on the card). Steps: 24 to 35 by default, depending on the card.

Clean, bright anime mixes on the regular Anima base: Ri-Mix α and its Hi-Res card, One Obsession v4 (good pictures from plain prompts) and v5 (the most vivid), CocoaMix v4, Unholy Desire Mix Dark Serenity (keeps busy prompts in order), Element 7 Nexus Prism IV (glossy, high contrast), Male GG Mix (male characters) and, since 1.1.0, WAI-ANIMA v1.0 (...

- **Anima Element 7 Nexus Prism IV** `community--anima-anime-mixes-pack:anima-element7-nexus-prism-iv` (image). Inputs: prompt (required), LoRAs.
  Glossy, high-contrast anime with strong backlight and sparks. This is the most anime branch of the Element 7 suite, and this version fixes lighting and shadows.
- **CocoaMix Anima v4.0** `community--anima-anime-mixes-pack:cocoamix-anima-v4` (image). Inputs: prompt (required), LoRAs.
  Clean, soft, bright anime. About 22 seconds a picture on a 12 GB card; the author gives no settings, so the card uses the Anima base card's.
- **Male GG Mix v1.1 (Anima)** `community--anima-anime-mixes-pack:male-ggmix-illustrious-anima-v11` (image). Inputs: prompt (required), LoRAs.
  An Anima checkpoint made for male anime characters. Strong male anatomy and expressive faces, and it suits action, fantasy and portrait scenes.
- **One Obsession Anima v4.0** `community--anima-anime-mixes-pack:one-obsession-anima-v4` (image). Inputs: prompt (required), LoRAs.
  Beginner-friendly anime: a short prompt with no artist tags or LoRAs still gives a finished picture, because the card adds the author's recommended quality tags for you.
- **One Obsession Anima v5.0** `community--anima-anime-mixes-pack:one-obsession-anima-v5` (image). Inputs: prompt (required), LoRAs.
  Bright, punchy anime with saturated colour, strong contrast and lively poses. It is the most vivid of the Anima cards.
- **Ri-Mix α (Anima)** `community--anima-anime-mixes-pack:ri-mix-illustrious-anima` (image). Inputs: prompt (required), LoRAs.
  The Anima version of phinjo's Ri-mix style, for clean, vibrant anime. Prompt with Danbooru tags.
- **Ri-Mix α Hi-Res (Anima)** `community--anima-anime-mixes-pack:ri-mix-anima-hires` (image). Inputs: prompt (required), LoRAs.
  Ri-Mix α on the settings its creator lists: a hi-res pass and CFG 3. This is the card for the fine detail and wider framing you see in Ri-mix images on Civitai.
- **Unholy Desire Mix Dark Serenity v3.0** `community--anima-anime-mixes-pack:unholy-desire-dark-serenity-v3` (image). Inputs: prompt (required), LoRAs.
  Crisp, polished anime with clean faces and careful detail on armour, hair and clothing. In our side-by-side test it kept every attribute of a busy two-character prompt in place.
- **WAI-ANIMA v1.0** `community--anima-anime-mixes-pack:wai-anima-v10` (image). Inputs: prompt (required), LoRAs.
  The WAI look moved to Anima: bright, clean anime from the creator of WAI Illustrious SDXL, built on Anima Base 1.0. The creator calls this first version exploratory.

### Anima Art & Styles

Pack `community--anima-art-styles-pack`, version 1.2.1, by various. Model format: not quantized (bf16 or fp16, depending on the card), except BlueberryMix TURBO T6 (int8). Steps: 8 to 30 by default, depending on the card.

Anima checkpoints with a softer or moodier look of their own: MiaoMiao Harem (expression and skin detail), Pie Models Cream v2 (soft, glowing 2.5D), Riaku Lab (painterly atmosphere and complex light), Pearly Unknown (muted, moody, semi-real, deep backgrounds), MyGoo (soft 2.5D with warm, photo-like light), Fn-Moment v4.1 (cinematic anime with cool...

- **BlueberryMix TURBO T6 (Mature)** `community--anima-art-styles-pack:blueberrymix-turbo-t6` (image). Inputs: prompt (required), LoRAs.
  A fast Anima mix built for older graphics cards: 8 steps at CFG 1, about 7 seconds a picture on a 12 GB card, and the int8 file is half the size of the others.
- **Fn-Moment Anima v4.1** `community--anima-art-styles-pack:fn-moment-anima-v41` (image). Inputs: prompt (required), LoRAs.
  Cinematic anime: cool dusk light with warm rim light, clean backgrounds and faces turned to the viewer. It frames people closer than Anima base does.
- **MiaoMiao Harem Anima v1.6** `community--anima-art-styles-pack:miaomiao-harem-anima-v16` (image). Inputs: prompt (required), LoRAs.
  Anime illustration tuned for expression and skin detail. Prompts can mix tags and natural language. It uses the text encoder that comes with the release.
- **MyGoo v0.05 (Anima)** `community--anima-art-styles-pack:mygoo-anima-v005` (image). Inputs: prompt (required), LoRAs.
  Soft 2.5D anime: semi-real faces, warm light like a photo and a blurred background behind the subject. It frames people closer than most Anima cards.
- **Pearly Unknown v1.0** `community--anima-art-styles-pack:pearly-unknown-v1` (image). Inputs: prompt (required), LoRAs.
  Muted, moody, slightly semi-real anime with deep, detailed backgrounds and clean light. The card uses the author's quality tags. About 19 seconds a picture on a 12 GB card.
- **Pie Models Anima - Cream v2** `community--anima-art-styles-pack:pie-models-anima-cream-v2` (image). Inputs: prompt (required), LoRAs.
  Soft, glowing 2.5D anime with smooth shading. The card uses the author's quality tags and negative. About 22 seconds a picture on a 12 GB card.
- **Riaku Lab v1.0** `community--anima-art-styles-pack:riaku-lab-v1` (image). Inputs: prompt (required), LoRAs.
  An experimental Anima aimed at painterly atmosphere and complex lighting. In our test it was the most different of the newer Anima cards: warm backlight, glowing haze and a painterly finish.
- **SlivaniMix v2.0 (1280px)** `community--anima-art-styles-pack:slivanimix-v20` (image). Inputs: prompt (required), LoRAs.
  Anime that keeps one style from seed to seed, a little more polished than Anima Base.

### Anima Large

Pack `community--anima-large-pack`, version 1.0.4, by various. Model format: bf16, not quantized. Steps: 25 to 30 by default, depending on the card.

Anima fine-tunes on the bigger bases: the 40-layer Anima 2.9B (Nova Orange, Nova Anime, Delta Mix v7 Flat, KodoraAN, CC-Dream Island Mature, One Obsession 2.9B v2) and the 52-layer 3.8B (Delta Mix V8). Finer detail and fuller backgrounds than the regular Anima cards, at about 20-40 s a picture on a 12 GB card and a 7-9 GB download each.

- **Anima Delta Mix 2.9B v7.0 Flat** `community--anima-large-pack:anima-delta-mix-29b-v7-flat` (image). Inputs: prompt (required), LoRAs.
  Soft, cool-toned, glossy 2.5D pictures with gentle light, on the bigger 40-layer Anima 2.9B. The author says it leans a little toward kemonomimi. About 24 seconds a picture on a 12 GB card.
- **Anima Delta Mix 3.8B V8** `community--anima-large-pack:anima-delta-mix-38b-v8` (image). Inputs: prompt (required), LoRAs.
  Moody, painted anime with muted colour, cinematic light and busy, detailed backgrounds. Next to the brighter Anima cards it looks darker and more like a film still.
- **CC-Dream Island 2.9B Mature** `community--anima-large-pack:ccdream-island-29b-mature` (image). Inputs: prompt (required), LoRAs.
  Mature-looking characters on the bigger Anima 2.9B.
- **KodoraAN v5.0 (2.9B)** `community--anima-large-pack:kodoraan-v5` (image). Inputs: prompt (required), LoRAs.
  Bright, saturated, glossy anime with clean faces, on the bigger 40-layer Anima 2.9B. The author says this merge has no particular concept and its look changes from version to version.
- **Nova Anime AM v6.0 (2.9B)** `community--anima-large-pack:nova-anime-am-v6` (image). Inputs: prompt (required), LoRAs.
  Bright, airy anime with clean faces and fresh colour, on the bigger 2.9B version of Anima. Skies and backgrounds stay light, so pictures read clearly at a glance.
- **Nova Orange AM v4.0 (2.9B)** `community--anima-large-pack:nova-orange-am-v4` (image). Inputs: prompt (required), LoRAs.
  Bright, clean, polished anime with soft skin shading and lots of light, on the larger Anima 2.9B base. It uses the author's quality prefix and negative. About 20 seconds a picture on a 12 GB card.
- **One Obsession Anima 2.9B v2** `community--anima-large-pack:one-obsession-anima-29b-v2` (image). Inputs: prompt (required), LoRAs.
  Softer, more painted anime on the bigger 2.9B version of Anima, with gentler colour than most Anima cards and fine detail in fabric, armour and buildings.

### Anima Realism

Pack `community--anima-realism-pack`, version 1.1.7, by various. Model format: not quantized (bf16 or fp16, depending on the card). Steps: 12 to 30 by default, depending on the card.

Anima (Cosmos) photoreal checkpoints.

- **JedPointReal Anima v1** `community--anima-realism-pack:jedpointreal-anima-v1` (image). Inputs: prompt (required), LoRAs.
  Realistic Anima tuned for detailed faces, editorial fashion and cinematic lighting, in painterly or photoreal-leaning scenes. It uses the text encoder that comes with the release.
- **Nova Reality AM v1.0** `community--anima-realism-pack:nova-reality-am-v10` (image). Inputs: prompt (required), LoRAs.
  Photoreal Anima with realistic detail and flexible style control. Write prompts the way you would describe a photograph. Works with LoRAs.
- **PhotAnima v2.3 Turbo** `community--anima-realism-pack:photanima-v23-turbo` (image). Inputs: prompt (required), LoRAs.
  Photoreal Anima, distilled to run in few steps.

### DucHaiten

Pack `community--duchaiten-pack`, version 1.0.8, by DucHaiten. Model format: fp16, not quantized. Steps: 30 to 50 by default, depending on the card.

DucHaiten's checkpoints across SD 1.5, SDXL, NoobAI and Pony: Pixar-style 3D, cinematic pore-level realism (plain and Snapvu hires), Unreal-Engine game art, golden-age illustration, realistic 3D and retro film.

- **DucHaiten GameArt UnrealEngine V1.0** `community--duchaiten-pack:duchaiten-gameart-unrealengine-v10` (image). Inputs: prompt (required), LoRAs.
  Tuned toward the look of Unreal Engine 5 game cutscenes. No score tags are needed, because it is built on the author's no-score Pony base.
- **DucHaiten GoldenLife v1.0** `community--duchaiten-pack:duchaiten-goldenlife-v10` (image). Inputs: prompt (required), LoRAs.
  A 3D blend the author describes as 30% Pixar, 20% 3D realism and 50% 3D anime, trained with a focus on eyes and skin.
- **DucHaiten NoobAI-Cinematic Snapvu** `community--duchaiten-pack:duchaiten-noobai-cinematic-snapvu-v10` (image). Inputs: prompt (required), LoRAs.
  The Snapvu build of NoobAI-Cinematic: finer light through skin and sharper pores. It renders in two passes, the base picture and then a 1.5x hires pass, so it is slower than the plain card.
- **DucHaiten NoobAI-Cinematic v1.0** `community--duchaiten-pack:duchaiten-noobai-cinematic-v10` (image). Inputs: prompt (required), LoRAs.
  Cinematic realism with skin detail down to every pore. The author built it as a successor to his Pony-Real.
- **DucHaiten Real3D Figure v1.0** `community--duchaiten-pack:duchaiten-real3d-nsfw-v10` (image). Inputs: prompt (required), LoRAs.
  The author's mature build: realistic 3D figures with detailed skin and fuller body types. He notes a distinctive Asian face that is his own style rather than the common one.
- **DucHaiten Retro v2.0** `community--duchaiten-pack:duchaiten-retro-v20` (image). Inputs: prompt (required), LoRAs.
  Vintage photographic looks from the 50s to the 90s, pin-up and film stills, plus some live-action-anime range.
- **DucHaiten StyleLikeMe v1.5** `community--duchaiten-pack:duchaiten-stylelikeme-v15` (image). Inputs: prompt (required), LoRAs.
  Surreal, painterly pictures with very high detail. It is flexible across anime, 3D art, painting, cartoon and landscape, and simple prompts work.
- **DucHaiTen ThiccBoi v1.0** `community--duchaiten-pack:duchaiten-pack-thiccboi-v10` (image). Inputs: prompt (required), LoRAs.
  Stylised bodies and bright colour: NijiCute colours, MindBreak hips and FancyxFancy toned builds, with western-comic influence. It covers cartoon, Pixar-like 3D and 2.5D.
- **DucHaitenXL Golden-Age v1.0** `community--duchaiten-pack:duchaiten-xl-golden-age-v10` (image). Inputs: prompt (required), LoRAs.
  A classic, golden-age illustrated look across 2D and 2.5D, merged from the author's best SDXL models and several dozen style LoRAs.

### Flux 2 Klein

Pack `community--flux2-klein-pack`, version 1.2.6, by Black Forest Labs. Model format: fp8. Steps: 4 by default.

FLUX.2 Klein 9B (fp8) — Black Forest Labs' open Flux 2 model. Flux 2 DiT + Qwen 3 4B encoder + Flux 2 VAE, native ComfyUI Flux 2 support.

- **Flux 2 Klein 4B Maxx** `community--flux2-klein-pack:klein-4b-maxx-v10` (image). Inputs: prompt (required), LoRAs.
  A fine-tune of the distilled 4B Klein with a wide style range, from photoreal to painterly. Lighter and faster than the 9B, in 4 steps.
- **Flux 2 Klein 9B (FP8)** `community--flux2-klein-pack:flux2-klein-9b-fp8` (image). Inputs: prompt (required), LoRAs.
  Open Flux 2 model with excellent prompt adherence, coherent composition and clean detail, distilled to 4 steps.

### FLUX 3 Image Klein

Pack `flux3-klein-pack`, version 1.12.3, by Black Forest Labs.

FLUX 3 Image Klein from Black Forest Labs: one 5.6B model for text to image, single-reference edits and multi-reference composition with up to 10 references, reading your prompt through Qwen3-VL. Pick the build that matches your GPU.

- **FLUX 3 Klein** `flux3-klein-pack:flux3-klein-t2i` (image). Inputs: prompt (required), LoRAs. sizes 1 MP (native), 2 MP, 4 MP, 4K; from 8 GB VRAM.
  Text to image with FLUX 3 Image Klein, the distilled 5.6B model. Fast, and it renders readable text inside the picture.
- **FLUX 3 Klein Base** `flux3-klein-pack:flux3-klein-base-t2i` (image). Inputs: prompt (required), LoRAs. sizes 1 MP (native), 2 MP, 4 MP, 4K; from 8 GB VRAM.
  The undistilled base model at 50 steps with real guidance: slower, more controllable, and the checkpoint LoRAs and fine-tunes are trained against.
- **FLUX 3 Klein Base Edit** `flux3-klein-pack:flux3-klein-base-edit` (image-edit). Inputs: prompt (required), 1-10 pictures, LoRAs. sizes 1 MP (native), 2 MP, 4 MP, 4K; from 8 GB VRAM.
  Editing on the undistilled base model, which Black Forest Labs say edits better than the distilled one. Slower.
- **FLUX 3 Klein Edit** `flux3-klein-pack:flux3-klein-edit` (image-edit). Inputs: prompt (required), 1-10 pictures, LoRAs. sizes 1 MP (native), 2 MP, 4 MP, 4K; from 8 GB VRAM.
  Edit a photo or combine up to 10 references into one picture. You choose the size and the shape of the result, so two portraits can become one 16:9 scene at up to 4K.

### Ideogram 4

Pack `community--community-ideogram-4`, version 1.3.7, by Michael Pate (community). Model format: plain int8, without ConvRot. Steps: 8 by default.

Ideogram 4 Instant INT8 — the text-rendering powerhouse, distilled to 8 steps and quantized to INT8 so it runs on 12 GB cards. Paired with the Lenovo UltraReal LoRA for authentic candid-photo realism. Requires ComfyUI engine 0.28+ (SimpliGen with int8 support).

- **Ideogram 4 Instant (Graphic / Poster)** `community--community-ideogram-4:ideogram4-instant-graphic` (image). Inputs: prompt (required), LoRAs.
  Flat graphic design, posters, saturated colour and big typography. It uses the same model as the UltraReal card with the UltraReal LoRA turned down to 0.35.
- **Ideogram 4 Instant (INT8, UltraReal)** `community--community-ideogram-4:ideogram4-instant-int8` (image). Inputs: prompt (required), LoRAs.
  Photoreal pictures with a candid photographic look and excellent signage and text, in 8 steps. The Lenovo UltraReal realism LoRA is built in at full strength.

### Ideogram 4.6

Pack `community--ideogram-46-pack`, version 1.0.0+gf3fda64, by michaeldune. Model format: int8 ConvRot. Steps: 12 by default.

Ideogram 4.6 dev, Ideogram's open-weight model from December 2026, on a 12 GB card: text to image with strong lettering, and precise editing that changes what you ask for and keeps the rest of the picture. Both cards can rewrite your request with Ideogram's Magic Prompt first.

- **Ideogram 4.6** `community--ideogram-46-pack:ideogram46-t2i` (image). Inputs: prompt (required), LoRAs.
  Text to image with Ideogram 4.6 dev. Strong on signs, posters, covers and any picture with words in it, and good at natural photos.
- **Ideogram 4.6 Edit** `community--ideogram-46-pack:ideogram46-edit` (image-edit). Inputs: prompt (required), 1-3 pictures: Picture 1 (the one to edit); Picture 2 (image 2); Picture 3 (image 3), LoRAs.
  Edit a picture with Ideogram 4.6 dev by describing one change: recolour or restyle a piece of clothing, swap a material, rewrite the text on a sign, change the light or the setting.

### Illustrious Anime

Pack `community--illustrious-anime-pack`, version 2.0.2, by various. Model format: fp16, not quantized. Steps: 20 to 30 by default, depending on the card.

Illustrious-based anime SDXL checkpoints: WAI Illustrious v17, Nova Anime XL v7.0, IllumiYume XL v3.2 (V-pred), Vete Crimson Oath, Mega Cock Fantasy - Human, and two community-requested merges that stay close to their parents, MoonMix XL (close to WAI v17) and ClearColor Air XL (close to Nova Anime). Prompt with Danbooru tags.

- **ClearColor Air XL v1.0 (light, clean)** `community--illustrious-anime-pack:clearcolor-air-xl-v10` (image). Inputs: prompt (required), LoRAs.
  Light, clean colour with a little more depth and skin detail than Nova Anime XL, which it is mostly made from. In our test it stayed close to the Nova Anime XL v7.0 card, with softer, whiter light.
- **IllumiYume XL v3.2** `community--illustrious-anime-pack:illumiyume-xl-v32` (image). Inputs: prompt (required), LoRAs.
  Expressive anime with cleaner gradients and more expressive faces.
- **Mega Cock Fantasy - Human** `community--illustrious-anime-pack:mega-cock-fantasy-human` (image). Inputs: prompt (required), LoRAs.
  Anime model geared toward fantasy creatures and characters. Prompt with Danbooru tags.
- **MoonMix XL v1.0 (soft colour)** `community--illustrious-anime-pack:moonmix-xl-v10` (image). Inputs: prompt (required), LoRAs.
  Soft, careful colouring. In our test it stayed close to the WAI v17 card, with the same compositions from the same seed and slightly softer colour. It is here because the community asked for it.
- **Nova Anime XL v7.0** `community--illustrious-anime-pack:nova-anime-xl-v70` (image). Inputs: prompt (required), LoRAs.
  Polished anime and 2.5D illustration with vivid lighting, detailed characters and rich backgrounds. Works with LoRAs.
- **Vete Crimson Oath v0.2 ILL** `community--illustrious-anime-pack:vete-crimson-oath-v02ill` (image). Inputs: prompt (required), LoRAs.
  Anime with bold colour and dynamic composition. Prompt with Danbooru tags.
- **WAI Illustrious SDXL v17** `community--illustrious-anime-pack:wai-illustrious-sdxl-v170` (image). Inputs: prompt (required), LoRAs.
  One of the most used Illustrious anime models: clean colour, strong character knowledge, good with Danbooru tags. About 12 seconds a picture on a 12 GB card.

### Illustrious Anime Mixes

Pack `community--illustrious-anime-mixes-pack`, version 1.0.2, by various. Model format: not quantized (bf16 or fp16, depending on the card). Steps: 24 to 30 by default, depending on the card.

Five community-requested Illustrious SDXL mixes, each with a look of its own: SilvermoonMix v6 V-pred (soft, pale and airy, neutral for artist tags), JANKU v7.77 (bright and clean, thicker lines), dims2 Personal Merge v3.0 (bright, glossy cel shading), ReedXXX v16 (warm, saturated, golden light) and DREAMBOX v4.5 (flat, bold-outlined illustration w...

- **dims2 Personal Merge v3.0** `community--illustrious-anime-mixes-pack:dims2-merge-v30` (image). Inputs: prompt (required), LoRAs.
  Bright, glossy cel-shaded anime with clear colour and clean skies. It is a NoobAI-based merge with hands and bodies taken from CyberRealistic XL.
- **DREAMBOX v4.5** `community--illustrious-anime-mixes-pack:dreambox-v45` (image). Inputs: prompt (required), LoRAs.
  Often a flat illustration with bold outlines and retro poster colour, more like a picture book or a comic than anime, which makes it the least like the other Illustrious cards; on some prompts (a knig...
- **JANKU v7.77** `community--illustrious-anime-mixes-pack:janku-v777` (image). Inputs: prompt (required), LoRAs.
  Bright, clean anime with thicker outlines and detailed backgrounds, and wider framing than most anime cards. The author built v7.77 on JANKU and Chenkin to make Chenkin's pictures steadier.
- **ReedXXX v16.0** `community--illustrious-anime-mixes-pack:reedxxx-v16` (image). Inputs: prompt (required), LoRAs.
  Warm, saturated anime with golden light and rich colour. The author says v16 gets head-to-shoulder proportions and body perspective more stable than earlier versions.
- **SilvermoonMix v6.0 V-pred** `community--illustrious-anime-mixes-pack:silvermoonmix-v6-vpred` (image). Inputs: prompt (required), LoRAs.
  Soft, pale, airy anime with gentle pastel light and thin line work. Next to the other Illustrious cards it is the lightest and calmest.

### Illustrious Art & Styles

Pack `community--illustrious-art-styles-pack`, version 1.1.1, by various. Model format: not quantized (bf16 or fp16, depending on the card). Steps: 24 to 30 by default, depending on the card.

Illustrious SDXL checkpoints with a look of their own, which came from the Illustrious Anime pack when it was split on 2026-11-09. UnrealVision: a high-end 3D-render look (Unreal Engine, Arcane and Pixar-style light). Nova 3DCG XL (since 1.1.0): anime as glossy 3D, close to PVC figures.

- **Nova 3DCG XL IL v9.0** `community--illustrious-art-styles-pack:nova-3dcg-xl-il-v90` (image). Inputs: prompt (required), LoRAs.
  Anime characters rendered as 3D models, close to painted PVC figures, with the faces of Nova Anime XL. Crody's v9.0 handles extreme poses and keeps fingers steadier.
- **One Obsession v24 (Illustrious)** `community--illustrious-art-styles-pack:one-obsession-il-v24` (image). Inputs: prompt (required), LoRAs.
  Detailed Illustrious anime with muted, cinematic colour and hazy light. It suits atmosphere and dramatic scenes more than bright, candy colours.
- **PerfectDeliberate V9.0** `community--illustrious-art-styles-pack:perfectdeliberate-v90` (image). Inputs: prompt (required), LoRAs.
  Flexible between anime and semi-realistic, with strong aesthetics. Works with LoRAs.
- **RIN Flanime Illustrious v5.0** `community--illustrious-art-styles-pack:rin-flanime-il-v5` (image). Inputs: prompt (required), LoRAs.
  Flat colour with sharp line art, closer to a clean drawing than a painting. The lines stay fine even in busy backgrounds.
- **Rule of Moon v2p** `community--illustrious-art-styles-pack:rule-of-moon-v2p` (image). Inputs: prompt (required), LoRAs.
  Detailed semi-realistic anime with crisp linework, expressive eyes and clean lighting. Prompt with Danbooru tags.
- **SmoothMix Ultimate (Illustrious) v2.0** `community--illustrious-art-styles-pack:smoothmix-ultimate-anima-v20` (image). Inputs: prompt (required), LoRAs.
  High-quality anime with a semi-realistic push, combining the SmoothMix checkpoints into one. Prompt with Danbooru tags plus description.
- **UnrealVision (Illustrious) v1.0** `community--illustrious-art-styles-pack:unrealvision-illustrious-v10` (image). Inputs: prompt (required), LoRAs.
  A high-end 3D-render look that blends stylised anime with semi-realism: Unreal Engine 5, Arcane and Pixar-influenced lighting and volume, vibrant colours, deep skin and fabric texture.

### Illustrious Realism

Pack `community--illustrious-realism-pack`, version 1.2.7, by various. Model format: fp16, not quantized. Steps: 8 to 30 by default, depending on the card.

A collection of Illustrious-based photoreal SDXL checkpoints for lifelike output.

- **Babes Illustrious v5.5 FP16** `community--illustrious-realism-pack:babes-illustrious-v55-fp16` (image). Inputs: prompt (required), LoRAs.
  Natural portrait realism: realistic skin, diverse faces, stronger anatomy and controlled portrait lighting.
- **CatPony-Real v6.0** `community--illustrious-realism-pack:catpony-real-v60` (image). Inputs: prompt (required), LoRAs.
  Photorealistic Illustrious portraits from ggyydream's merge.
- **Illustrious Realism v4.0** `community--illustrious-realism-pack:illustrious-realism-v40` (image). Inputs: prompt (required), LoRAs.
  Photorealistic people on Illustrious, with no fixed look. The author built it to be a broad realism base rather than an amateur or cinematic style, and v4 moves further toward pure realism.
- **IllustriousSAT Real V3** `community--illustrious-realism-pack:illustrioussat-real-v3` (image). Inputs: prompt (required), LoRAs.
  Fast photorealistic Illustrious pictures with strong character knowledge, dynamic composition and cinematic scene handling.
- **Semi-Real Illustrious v3.0** `community--illustrious-realism-pack:semi-real-illustrious-v30` (image). Inputs: prompt (required), LoRAs.
  Semi-realistic pictures that blend anime and photoreal looks. Prompt with Danbooru tags plus description.
- **UnNamedIXL Realistic V5** `community--illustrious-realism-pack:unnamedixl-realistic-v5` (image). Inputs: prompt (required), LoRAs.
  Photorealistic Illustrious pictures with more fine detail than earlier versions, at the cost of following your prompt slightly less closely.

### Image & Video (API)

Pack `api-core-pack`, version 1.3.1, by SimpliGen.

Create stunning images and cinematic videos in seconds with Google's latest AI — no setup, no GPU, just your ideas.

- **Gemini Visual** `api-core-pack:nano-image` (image). Inputs: prompt (required). CLOUD (google, costs credits or uses the user's own API key).
  Text to image with Google's Nano Banana 2.1, on your own Google AI key
- **GPT Image 2** `api-core-pack:gpt-image-2` (image). Inputs: prompt (required). sizes 1K, 2K, 4K; CLOUD (openai, costs credits or uses the user's own API key).
  OpenAI's latest image model. Sharp text, strong prompt fidelity, up to 4K widescreen.
- **Omni Cinematic** `api-core-pack:nano-video` (video). Inputs: prompt (required), dialogue. CLOUD (google, costs credits or uses the user's own API key).
  Cinematic video with sound from Google's Gemini Omni Flash, on your own Google AI key

### Iris-3B

Pack `community--iris-3b-pack`, version 1.0.4, by Speridlabs.

Iris-3B by Speridlabs: a small (3B) text-to-image model that paints pixels directly, with no VAE. Two cards: the base model (50 steps, about 35 s a picture on a 12 GB card) and the official 4-step Turbo (about 10 s a picture).

- **Iris-3B** `community--iris-3b-pack:iris-3b` (image). Inputs: prompt (required), LoRAs.
  A small text-to-image model that paints pixels directly, so there is no VAE softening fine detail. About 35 seconds a picture on a 12 GB card.
- **Iris-3B Turbo** `community--iris-3b-pack:iris-3b-turbo` (image). Inputs: prompt (required), LoRAs.
  The official 4-step version of Iris-3B, about 10 seconds a picture on a 12 GB card.

### Krea 2

Pack `krea2-pack`, version 1.1.5, by SimpliGen.

Krea 2 Turbo, a high-aesthetic 8-step image model with a built-in two-pass detail refine. Every render does a second pass that sharpens detail; drag the Upscale slider to also push the resolution (up to 2.5x, toward 4K). Uses the Qwen Image VAE and Qwen3-VL encoder.

- **Krea 2 Turbo** `krea2-pack:krea2-turbo` (image). Inputs: prompt (required), LoRAs. sizes 1 MP, 2 MP.
  Fast 8-step distilled Krea 2. Near-instant high-aesthetic images with a built-in detail-refine pass. Use the Upscale slider for higher resolution.

### Krea 2 Anime

Pack `community--krea2-anime-pack`, version 1.1.0, by various.

Krea 2 checkpoints for anime and illustration, nine cards. Eight came from the Krea 2 and Krea 2 Art & Styles packs when they were split on 2026-11-09.

- **Animosity v2.0 (INT8)** `community--krea2-anime-pack:animosity-krea2-v2-int8` (image). Inputs: prompt (required), LoRAs.
  Text to image where anime clashes with realism: dark, ornate semi-real pictures with rich colour and a lot of fine detail. In our test it was clearly its own look.
- **DaSiWa Krea2 DarkDesire V3 (INT8)** `community--krea2-anime-pack:dasiwa-krea2-darkdesire-v3-int8` (image). Inputs: prompt (required), LoRAs.
  Krea 2 Turbo pushed toward a darker, anime-friendly style by Darksidewalker, the maker of our DaSiWa H3 packs.
- **Krea 2 Anime UWU v2.0** `community--krea2-anime-pack:krea2-anime-uwu-v2` (image). Inputs: prompt (required), LoRAs.
  Anime with flat cel shading and bolder lines than stock Krea 2, on compositions close to stock Krea 2's. Photo prompts stay photos, so it also handles CGI and semi-real pictures.
- **Krea 2 Full v1.0 Anime (INT8)** `community--krea2-anime-pack:krea2-full-v1-anime` (image). Inputs: prompt (required), LoRAs.
  Text to image from a mix of the community's favourites, in the anime build. The author describes it as a censor-free Krea 2 checkpoint.
- **Krea-2-Nippon_clear (INT8)** `community--krea2-anime-pack:nippon-clear-krea2-int8` (image). Inputs: prompt (required), LoRAs.
  Text to image for Japanese subjects, anime and photographs alike. It stayed the closest to stock Krea 2 Turbo in our test, with the same compositions from the same seed.
- **Krea2 CocoaMix v0.03 beta** `community--krea2-anime-pack:cocoamix-krea2-v003` (image). Inputs: prompt (required), LoRAs.
  Text to image with softer, rounder, cuter anime faces than stock Krea 2, with blush and bright eye highlights. This is a beta: a Krea 2 Turbo merge with the author's own training.
- **Krea2-Anime v2.0 (fp8)** `community--krea2-anime-pack:krea2-anime-v2` (image). Inputs: prompt (required), LoRAs.
  Text to image for clean, bright anime with thin lines, even light and its own poses. In our test it drew the cleanest, flattest anime of the Krea 2 cards.
- **See-Krea2 Genesis V2 (fp8)** `community--krea2-anime-pack:see-krea2-genesis-v2` (image). Inputs: prompt (required), LoRAs.
  Text to image for detailed anime characters and backgrounds. In our test it stayed fairly close to stock Krea 2, with warmer, more painterly faces and busier scenes.
- **VXP Krea 2 Beta 4 (Anime)** `community--krea2-anime-pack:vxp-krea2-beta4-anime-int8` (image). Inputs: prompt (required), LoRAs.
  Backlit, high-contrast anime and illustration, from an experimental beta series. It puts one look on everything: strong backlight, rim-lit hair, deep shadows and a dark grade.

### Krea 2 Art & Styles

Pack `community--krea2-art-styles-pack`, version 2.2.1, by various.

Krea 2 checkpoints that do not look like Krea 2. Equinox: crisp, idealised semi-real characters. Fascium KREA ART: 99 painterly artist styles, turns everything into paint. Fwaun Tune: flat-colour, lineless semi-chibi characters. Wulver: anthro and kemono characters that stay animals.

- **BF95 Krea 2 Dark Realism v3.0** `community--krea2-art-styles-pack:bf95-krea2-dark-realism-v30` (image). Inputs: prompt (required), LoRAs.
  Dark, cinematic photoreal pictures with a cool grade, clean skin and strong background separation. A mix of Realism Engine, Ideogram 4 and Krea 2.
- **Equinox Krea 2 (Semi-Realistic)** `community--krea2-art-styles-pack:equinox-krea2-semi-real` (image). Inputs: prompt (required), LoRAs.
  Text to image with crisp, idealised semi-real characters: sharp eyes, clean shading and compositions of its own instead of stock Krea 2's.
- **Fascium KREA ART (Painterly)** `community--krea2-art-styles-pack:fascium-krea-art-painterly` (image). Inputs: prompt (required), LoRAs.
  Text to image that paints everything: a merge of 99 artist styles covering old-master oil, Baroque, Impressionist, Art Nouveau, engraving, poster lithography and anime production art.
- **Fwaun Tune Krea 2 (Semi-Chibi)** `community--krea2-art-styles-pack:fwaun-tune-krea2-semi-chibi` (image). Inputs: prompt (required), LoRAs.
  Text to image in one look: flat colour, no outlines, and softly deformed, big-headed characters. The style is strong.
- **GodAgo v3 + 3ho Anime LoRA** `community--krea2-art-styles-pack:godago-krea2-v3` (image). Inputs: prompt (required), LoRAs.
  Backlit 90s cel anime: faces in shadow against the light, muted, filmic colour and soft expressions. Photo prompts stay photos but come out darker and higher-contrast, like a moody film still.
- **PulpTheory Classic Airbrush** `community--krea2-art-styles-pack:pulptheory-krea2-classic-airbrush` (image). Inputs: prompt (required), LoRAs.
  The look of 1970s and 80s airbrush illustration: smooth gradients, sculpted highlights, glowing skin and polished chrome, as on fantasy paintings, sci-fi paperback covers and pin-ups.
- **Ray Krea2 x Mid Aesthetic** `community--krea2-art-styles-pack:ray-krea2-mid-aesthetic` (image). Inputs: prompt (required), LoRAs.
  Moody, romantic pictures with a Midjourney and Niji feel: rich, dark colour, cinematic framing and a touch of gothic melancholy.
- **VXP Krea 2 Beta 3 (Hybrid)** `community--krea2-art-styles-pack:vxp-krea2-beta3-int8` (image). Inputs: prompt (required), LoRAs.
  The same dark, backlit, high-contrast look as Beta 4, but it covers anime, semi-real and realistic from one checkpoint. This is a separate branch of the experimental beta series, not an older Beta 4.
- **Wulver Krea 2 (Anthro)** `community--krea2-art-styles-pack:wulver-krea2-anthro` (image). Inputs: prompt (required), LoRAs.
  Text to image for anthro, furry and kemono characters that stay animals.

### Krea 2 December

Pack `community--krea2-december-pack`, version 1.0.1, by 770020801 / bonkaiii187 / Viliant_AI (pack: michaeldune).

Krea 2 checkpoints from the SimpliGen Discord's December wishlist, each tested side by side against stock Krea 2 Turbo. 77 3DCG: people as glossy, ultra-real 3D CG characters (the card adds the author's CG style words). Bonkaiii: warm, painterly light with a semi-real anime touch, a 25.6 GB bf16 file.

- **77 3DCG Realistic CG V3** `community--krea2-december-pack:krea2-77-3dcg-v3` (image). Inputs: prompt (required), LoRAs.
  People as high-end 3D CG characters: glossy, flawless skin, sculpted faces and game-cinematic light.
- **Bonkaiii Clean Krea2 v1.0** `community--krea2-december-pack:bonkaiii-clean-krea2-v10` (image). Inputs: prompt (required), LoRAs.
  Warm, glowing light and a painterly, semi-real anime touch on photo and illustration prompts alike: the most distinct look of the Krea 2 cards in our December test.
- **UnrealVision Krea2 (fp8 turbo)** `community--krea2-december-pack:unrealvision-krea2-fp8-turbo` (image). Inputs: prompt (required), LoRAs.
  Krea 2 Turbo with more drama: bigger, bolder architecture and scenery, richer city lights, and warmer, more textured portraits. Viliant_AI built it for their own all-round use, from people to sci-fi.

### Krea 2 Finetunes

Pack `community--krea2-finetunes-pack`, version 1.7.1, by Stable Yogi / Felldude / Binyuan / Adel_AI / lodestones (quant: silveroxides) / Cyberdelia / Noctaluna / FASCIUM.

Eight trained Krea 2 checkpoints, as opposed to the merges in the Krea 2 Realism pack, each with a specific, tested purpose. Muse v3.5 Extended: clean SFW editorial portraits with a real 8-20 step / CFG 1-3 range (ships 12 steps / CFG 1.5). FinalCut v2: matte skin instead of Krea 2's glossy 'wet skin', native up to 2432x1920, mature-capable.

- **Binyuan Krea 2 Portrait v3.2** `community--krea2-finetunes-pack:binyuan-krea2-portrait-v32` (image). Inputs: prompt (required), LoRAs.
  Text to image for East Asian portrait realism, trained on about 1,000 unedited studio photographs of East Asian women. It is the only checkpoint in this pack aimed at East Asian faces.
- **CyberRealistic Krea 2 v4.0 (INT8)** `community--krea2-finetunes-pack:cyberrealistic-krea2-v4-int8` (image). Inputs: prompt (required), LoRAs.
  Text to image that is photographic by default: natural freckled skin, crisp detail and believable light, without a stack of realism words.
- **Fascium KREA2 Photographic v8.0** `community--krea2-finetunes-pack:fascium-krea2-photographic-v8` (image). Inputs: prompt (required), LoRAs.
  Photographs with deliberate, moody light: a single soft key light, deep shadows, muted editorial colour and a film feel.
- **FinalCut Krea 2 Massive Update (INT8)** `community--krea2-finetunes-pack:finalcut-krea2-v2-int8` (image). Inputs: prompt (required), LoRAs.
  Text to image built to remove Krea 2's glossy 'wet skin'. It is a trained finetune, not a merge.
- **Krea Noct V4 (Uncensored, INT8)** `community--krea2-finetunes-pack:krea-noct-v4-int8` (image). Inputs: prompt (required), LoRAs.
  Text to image from Noctaluna's uncensored Krea 2 Turbo. Nudes and explicit scenes render as written, with no LoRA and no trigger word.
- **Kreamania Krea 2 V8 (fp8)** `community--krea2-finetunes-pack:kreamania-v8` (image). Inputs: prompt (required), LoRAs.
  Text to image with more volumetric light and less of Krea 2's 'wet/damp skin', with mature rendering left intact. It is a refinement trained directly on Krea 2, not a merge.
- **Kroma v0.3 Turbo (INT8)** `community--krea2-finetunes-pack:kroma-v03-txtfusion-turbo` (image). Inputs: prompt (required), LoRAs.
  Text to image with more artistic range than stock Krea 2: a full fine-tune on the Chroma dataset, by the maker of Chroma.
- **Muse Krea 2 v3.5 Extended** `community--krea2-finetunes-pack:muse-krea2-v35-extended` (image). Inputs: prompt (required), LoRAs.
  Text to image for clean SFW editorial portraits, fashion and lifestyle characters.
- **Ray Artshoot Krea 2 v6** `community--krea2-finetunes-pack:ray-krea2-artshoot-v6` (image). Inputs: prompt (required), LoRAs.
  Photographs with more of the scene around the subject: wider framing, busy, detailed rooms and landscapes, and strong directional light. Anime prompts come out as painted, semi-real pictures.

### Krea 2 Realism

Pack `community--krea-2-pack`, version 2.1.3, by Krea AI.

Krea 2 photoreal mixes, most of them uncensored: Moody Mix, RedCraft Red Mix (1.1 and 3.0), Realia, Fascium V3, Sick Ollie (natural, true-to-prompt photos) and Dark Beast (FP8, plus free GGUF Q8 and Q4 builds, since the FP8 file is paid on Civitai).

- **Dark Beast Krea 2 (FP8)** `community--krea-2-pack:dark-beast-krea2-fp8` (image). Inputs: prompt (required), LoRAs.
  Uncensored, bold and fast: a high-contrast film look with pale skin and wider, more environmental framing. This is the 2x-speed edition, so you can try 6 steps.
- **Dark Beast Krea 2 (GGUF Q4)** `community--krea-2-pack:dark-beast-krea2-gguf-q4` (image). Inputs: prompt (required), LoRAs.
  A free, smaller Dark Beast: an 8.3 GB file for cards that cannot hold the 12-15 GB builds. It fits 8 GB cards. Same uncensored, high-contrast look.
- **Dark Beast Krea 2 (GGUF Q8)** `community--krea-2-pack:dark-beast-krea2-gguf-q8` (image). Inputs: prompt (required), LoRAs.
  The free build of Dark Beast, for when you cannot download the FP8 file, which is paid on Civitai.
- **Fascium Krea 2 V3** `community--krea-2-pack:fascium-krea2-v3` (image). Inputs: prompt (required), LoRAs.
  Uncensored photoreal detail with a muted, desaturated palette and matte skin. It reads more editorial than the other Krea mixes.
- **Moody Krea 2 Mix V1.0** `community--krea-2-pack:moody-krea2-mix-v10` (image). Inputs: prompt (required), LoRAs.
  Uncensored, moody photoreal pictures with warm, freckled, natural skin. The best skin texture and natural anatomy of the Krea cards.
- **Realia Krea 2 V1.0** `community--krea-2-pack:realia-krea2-v10` (image). Inputs: prompt (required), LoRAs.
  Natural photoreal skin that is soft and slightly cooler than Moody's: the most 'unedited photo' look of the Krea mixes. Raise the steps to 10-12 for extra detail.
- **RedCraft Krea 2 Red Mix** `community--krea-2-pack:redcraft-krea2-red-mix` (image). Inputs: prompt (required), LoRAs.
  Uncensored realism with the strongest micro-detail of the six Krea mixes, warm and freckled. A merge of Krea 2 Raw and Turbo.
- **RedCraft Krea 2 Red Mix 3.0** `community--krea-2-pack:redcraft-krea2-red-mix-v3` (image). Inputs: prompt (required), LoRAs.
  Uncensored Krea 2 realism with a darker, more dramatic grade than Red Mix 1.1: deeper shadows, stronger contrast and more striking light, such as light shafts and coloured glow.
- **Sick Ollie Krea 2** `community--krea-2-pack:sickollie-krea2-int8` (image). Inputs: prompt (required), LoRAs.
  Clean, natural photographic realism. Colour and light follow the prompt instead of a strong house grade, skin looks natural, and small details such as fabric patterns and props come out as written.

### Krea Flux

Pack `community--krea-flux-pack`, version 1.2.3, by Community. Model format: GGUF Q4_K_M. Steps: 35 by default.

Flux.1 Krea community presets (BFL FLUX.1 Krea dev generation). Krea-CSG Foundation: a GGUF Flux.1 Krea fine-tune (Cyber Supergirl) with strong anime and photoreal range, 35-step euler/beta, lower VRAM than the Krea 2 DiT presets.

- **Krea 2 CSG Foundation** `community--krea-flux-pack:krea-csg-foundation` (image). Inputs: prompt (required), LoRAs.
  Handles anime illustration and photoreal portraits from the same model. A GGUF Flux.1 Krea fine-tune (Cyber Supergirl) that needs less VRAM than the Krea 2 cards.

### Mature Anime

Pack `community--hentai-mixes-pack`, version 1.2.8, by various. Model format: fp16, not quantized. Steps: 25 to 30 by default, depending on the card.

Nine mature anime checkpoints from Civitai — seven SD 1.5 and two SDXL (one of them Pony-based). SD 1.5 presets run at 512-768 with CLIP Skip 2 and the kl-f8-anime2 VAE; the SDXL pair run at native 1024 with the standard SDXL VAE. Every checkpoint here ships a baked VAE as well, so they will still work if you skip the VAE download.

- **Earth's Hentai Elite v1.0** `community--hentai-mixes-pack:earths-hentai-elite-v10` (image). Inputs: prompt (required), LoRAs.
  Polished, illustration-leaning mature anime. An SD 1.5 checkpoint that runs at 512-768.
- **Falkons Anime and Hentai v1.3** `community--hentai-mixes-pack:falkons-anime-hentai-v13` (image). Inputs: prompt (required), LoRAs.
  A solid general anime base and one of the older mixes in this pack. An SD 1.5 checkpoint that runs at 512-768.
- **Hentai Mix XL — Road to Freedom v5.0** `community--hentai-mixes-pack:hentai-mix-xl-v50` (image). Inputs: prompt (required), LoRAs.
  The most capable of the Mature Anime group at native 1024 and complex compositions. An SDXL checkpoint.
- **HentaiModel v1.0** `community--hentai-mixes-pack:hentaimodel-v10` (image). Inputs: prompt (required), LoRAs.
  A straightforward general-purpose mature anime mix. An SD 1.5 checkpoint that runs at 512-768.
- **Nova Hentai v1.0** `community--hentai-mixes-pack:nova-hentai-v10` (image). Inputs: prompt (required), LoRAs.
  Bright, saturated mature anime. An SD 1.5 checkpoint that runs at 512-768.
- **Ultimate Hentai v5.0** `community--hentai-mixes-pack:ultimate-hentai-v50` (image). Inputs: prompt (required), LoRAs.
  Anime checkpoint for explicit mature content, with vivid colour. Prompt with Danbooru tags. Best near 512px.
- **Ultimate Hentai — Realistic v5.0** `community--hentai-mixes-pack:ultimate-hentai-realistic-v50` (image). Inputs: prompt (required), LoRAs.
  The semi-real variant of Ultimate Hentai, with softer shading and less of a flat cel look. An SD 1.5 checkpoint that runs at 512-768.
- **WAI-ANI-HENTAI Pony XL v6.0** `community--hentai-mixes-pack:wai-ani-hentai-ponyxl-v60` (image). Inputs: prompt (required), LoRAs.
  Mature anime with strong character consistency and linework. A Pony XL checkpoint at native 1024: use Pony score tags in the prompt.
- **XE: Hentai Anime SD 1.5** `community--hentai-mixes-pack:xe-hentai-anime-sd15` (image). Inputs: prompt (required), LoRAs.
  Clean mature anime rendering. The largest of the SD 1.5 checkpoints in this pack. Runs at 512-768.

### Ming Image Design

Pack `community--ming-image-pack`, version 1.1.0, by michaeldune. Model format: int8 ConvRot. Steps: 12 by default.

Ming-Image Design from inclusionAI, a 6B model made for design work: app screens, web pages, posters, menus, infographics and ads, with the headlines, buttons and labels you ask for spelled correctly. Describe the layout, the sections and the exact words in quotes.

- **Ming Image 0.2 Design** `community--ming-image-pack:ming-image-02-design` (image). Inputs: prompt (required), LoRAs.
  Text to image for design on Ming-Image 0.2, the November 2026 update of the model behind Ming Image Design: app screens, web pages, posters, menus, ads.
- **Ming Image 0.2 Design 4MP** `community--ming-image-pack:ming-image-02-design-4mp` (image). Inputs: prompt (required), LoRAs.
  Ming-Image 0.2 Design at its native 2048 size, about 4 megapixels (2048 x 2048 square, 2752 x 1536 wide). Fine lettering, icons and textures come out cleaner than on the 1 MP card.
- **Ming Image Design** `community--ming-image-pack:ming-image-design` (image). Inputs: prompt (required), LoRAs.
  Text to image for design: app screens, web pages, posters, menus, infographics, ads.
- **Ming Image Design 4MP** `community--ming-image-pack:ming-image-design-4mp` (image). Inputs: prompt (required), LoRAs.
  Text to image for design at the size the model was published for: about 4 megapixels (2048 x 2048 square, 2752 x 1536 wide).
- **Ming Image Masked Edit** `community--ming-image-pack:ming-image-masked-edit` (image-edit). Inputs: prompt (required), 2 pictures: Design to change; Mask (white = area to change), LoRAs.
  Changes one part of a design and keeps the rest exactly as it was.

### Moody Models

Pack `community--moody-real-mix-pack`, version 7.5.8, by catlover1937. Model format: fp8. Steps: 4 to 40 by default, depending on the card.

Local Moody model variants collected into one selectable preset group.

- **Moody Desire V2 PRO FP8** `community--moody-real-mix-pack:moody-desire-v2-pro-fp8` (image). Inputs: prompt (required).
  High-detail FLUX.2 Klein 9B generation for inpainting-oriented realism and expressive character work.
- **Moody Pro V13 FP8** `community--moody-real-mix-pack:moody-pro-v13-fp8` (image). Inputs: prompt (required), LoRAs.
  Improved anatomy, stability and LoRA compatibility, with a balanced photographic aesthetic.
- **Moody Real V7 FP8** `community--moody-real-mix-pack:moody-real-v7-fp8` (image). Inputs: prompt (required), LoRAs.
  Realistic portraits with expressive faces, rich color and editorial lighting.
- **Moody Real V7 Global FP8** `community--moody-real-mix-pack:moody-real-v7-global-fp8` (image). Inputs: prompt (required), LoRAs.
  Natural-looking people of any background in four steps. This is the balanced, general-purpose Moody Real, and the one its author tells most people to download.
- **Moody Wild V4 Base FP8** `community--moody-real-mix-pack:moody-wild-v4-base-fp8` (image). Inputs: prompt (required), LoRAs.
  Full 40-step Z-Image sampling for high detail and flexible artistic generation.

### MOSS-Image

Pack `community--moss-image-pack`, version 1.0.4, by michaeldune. Model format: int8 ConvRot. Steps: 8 to 25 by default, depending on the card.

MOSS-Image from OpenMOSS: a 5B text-to-image model built around lettering. Headlines, signs, posters, menus and handwriting come out spelled right, Chinese and Japanese included, as long as every word is in quotes.

- **MOSS-Image** `community--moss-image-pack:moss-image` (image). Inputs: prompt (required), LoRAs.
  Text to image built around lettering: headlines, signs, menus and handwriting come out spelled right, including Chinese and Japanese.
- **MOSS-Image Fast** `community--moss-image-pack:moss-image-fast` (image). Inputs: prompt (required), LoRAs.
  MOSS-Image with an 8-step speed LoRA: about 3 seconds per picture once your prompt is loaded and about 10 seconds when you change it, on a 12 GB card.

### MOSS-Image Anime Finetunes

Pack `community--moss-anime-finetunes-pack`, version 1.1.1, by CitronLegacy / uraoto / Ikena / maxfeifei8 / ZoeJoe / aueki4g467 (pack: michaeldune).

Anime finetunes of MOSS-Image from Civitai, requested on the SimpliGen Discord. Galena CAT: soft, cute anime with a retro touch. CottonMoss: a fast 12-step anime merge, still experimental. Hassaku MOSS: the Hassaku look, best with Danbooru tags.

- **AniMos v2b (MOSS)** `community--moss-anime-finetunes-pack:moss-anime-animos-v2b` (image). Inputs: prompt (required), LoRAs.
  Clean, modern 2D anime illustration that keeps MOSS-Image's lettering and its handling of several characters in one scene. ZoeJoe trained it fully on MOSS-Image-heal.
- **CottonMoss (turbo test)** `community--moss-anime-finetunes-pack:moss-anime-cottonmoss` (image). Inputs: prompt (required), LoRAs.
  A fast anime MOSS-Image in 12 steps, about 13 seconds a picture on a 12 GB card. uraoto merged several anime LoRAs and a weakened 8-step speed LoRA into MOSS-Image Base.
- **Galena CAT (MOSS)** `community--moss-anime-finetunes-pack:moss-anime-galena-cat` (image). Inputs: prompt (required), LoRAs.
  Soft, cute anime with a light retro touch. CitronLegacy brought the Galena CAT look from Illustrious and Anima to MOSS-Image by merging the MOSS-Image SFT model with two of their own style models.
- **Hassaku MOSS v0.1** `community--moss-anime-finetunes-pack:moss-anime-hassaku` (image). Inputs: prompt (required), LoRAs.
  Detailed, semi-real anime on MOSS-Image, about 30 seconds a picture on a 12 GB card.
- **MOSS-FET v1.0 (turbo)** `community--moss-anime-finetunes-pack:moss-anime-moss-fet-v10` (image). Inputs: prompt (required), LoRAs.
  Fast anime with a cool, dramatic look: 8 steps, about 11 seconds a picture on a 12 GB card, the fastest MOSS card.
- **One Obsession MOSS BASE v2** `community--moss-anime-finetunes-pack:moss-anime-one-obsession-v2` (image). Inputs: prompt (required), LoRAs.
  Polished, glamorous anime: big bright eyes, glossy hair and strong contrast. maxfeifei8 brought the One Obsession look from Illustrious and Anima to MOSS-Image.

### MOSS-Image Figure Finetunes

Pack `community--moss-nsfw-finetunes-pack`, version 1.2.1, by iamddtla / neuroshaman / J1B / CrHasher / pahpah / Langzaigg (pack: michaeldune).

Mature MOSS-Image finetunes from Civitai and Hugging Face.

- **Anatomy Fix Moss** `community--moss-nsfw-finetunes-pack:moss-nsfw-pornmaster` (image). Inputs: prompt (required), LoRAs.
  A mature MOSS-Image merge by iamddtla, with LoRAs merged in to fix anatomy and add poses, keeping the base model's look and faces. In our test it avoided the anatomy errors the MOSS-Image cards made.
- **Artius Moss** `community--moss-nsfw-finetunes-pack:moss-nsfw-artius` (image). Inputs: prompt (required), LoRAs.
  A fast mature MOSS-Image finetune by neuroshaman: 8 steps at CFG 1, about 15 seconds a picture on a 12 GB card. In our test it avoided the anatomy errors the MOSS-Image cards made on mature prompts.
- **Jib Mix Moss Realistic** `community--moss-nsfw-finetunes-pack:moss-nsfw-jibmix` (image). Inputs: prompt (required), LoRAs.
  Mature photos with an amateur look, natural skin and lived-in rooms. By J1B: MOSS-Image with an 8-step speed LoRA merged in.
- **MOSS-Image Anime Turbo AIO** `community--moss-nsfw-finetunes-pack:moss-nsfw-anime-turbo-aio` (image). Inputs: prompt (required), LoRAs.
  A fast anime MOSS-Image: 4 steps at CFG 1, about 16 seconds a picture on a 12 GB card.
- **MossRAEL v0.1 (anime)** `community--moss-nsfw-finetunes-pack:moss-nsfw-mossrael` (image). Inputs: prompt (required), LoRAs.
  An anime finetune of MOSS-Image Base by pahpah, trained on about 68,000 Danbooru illustrations and anime screenshots, with expressive linework. It handles mature prompts.
- **Prime Lust Moss** `community--moss-nsfw-finetunes-pack:moss-nsfw-primelust` (image). Inputs: prompt (required), LoRAs.
  A MOSS-Image finetune by CrHasher, made for explicit mature work, with a glossy, tanned glamour look. 25 steps at CFG 3.5, about 37 seconds a picture on a 12 GB card.

### MOSS-Image Finetunes

Pack `community--moss-finetunes-pack`, version 1.4.1, by toya_san / catlover1937 / lodestones / malcolmrey / lonecatone23 / nuko_masshigura / _HaDeS_ / VeritasNovem (pack: michaeldune).

Nine MOSS-Image finetunes, each tested side by side against the MOSS-Image pack. Sam_MOSS Turbo (Civitai): natural-looking pictures in 8 steps, about 12 seconds on a 12 GB card. Moody Moss Mix (Civitai): deeper contrast and richer colour, 25 steps, about 27 seconds.

- **A.E.T. v1.0 (MOSS)** `community--moss-finetunes-pack:moss-ft-aet-v10` (image). Inputs: prompt (required), LoRAs.
  Sharper, more glamorous characters than MOSS-Image, with a dark, moody grade: fitted suits, polished armour, striking faces. VeritasNovem tagged it for sci-fi, cyberpunk, fantasy and realistic women.
- **AniMOSSity v1.0 (bf16)** `community--moss-finetunes-pack:moss-ft-animossity` (image). Inputs: prompt (required), LoRAs.
  Anime meets realism, with a lot of colour: in our test it had the deepest colour and contrast of the MOSS cards and kept lettering good.
- **Kromoss Turbo** `community--moss-finetunes-pack:moss-ft-kromoss-turbo` (image). Inputs: prompt (required), LoRAs.
  A full fine-tune of MOSS-Image Base by lodestones, with its own 8-step speed LoRA: about 4 seconds a picture on a 12 GB card.
- **Moody Moss Mix** `community--moss-finetunes-pack:moss-ft-moody` (image). Inputs: prompt (required), LoRAs.
  MOSS-Image with more contrast and saturation: darker shadows, richer colour, and a painterly look when you ask for illustration. By catlover1937.
- **MOSS Ad Infinitum Press (Classic)** `community--moss-finetunes-pack:moss-ft-ad-infinitum-classic` (image). Inputs: prompt (required), LoRAs.
  Vintage advertising posters from 1885 to 1948: chromolithograph colour, ornate period frames, a headline and a panel.
- **MOSS Cat Tower v1.0** `community--moss-finetunes-pack:moss-ft-cat-tower` (image). Inputs: prompt (required), LoRAs.
  The most polished anime of the MOSS cards in our test. It is nuko_masshigura's merge of full MOSS-Image finetunes, tuned for anime.
- **Moss Serenity v1.0** `community--moss-finetunes-pack:moss-ft-serenity` (image). Inputs: prompt (required), LoRAs.
  A brighter, flatter take on MOSS-Image, with looser, more calligraphic poster lettering.
- **Sam_MOSS Turbo** `community--moss-finetunes-pack:moss-ft-sam-turbo` (image). Inputs: prompt (required), LoRAs.
  Natural-looking pictures with the speed built in: toya_san's MOSS-Image finetune needs no speed LoRA and takes about 12 seconds a picture on a 12 GB card.
- **Shutter8 v2.0 (MOSS)** `community--moss-finetunes-pack:moss-ft-shutter8-v20` (image). Inputs: prompt (required), LoRAs.
  Natural, unretouched photographs: real skin, fabric and hair detail, believable light and a candid feel.

### P-H3-Image

Pack `community--p-h3-image-pack`, version 1.0.3, by michaeldune. Model format: int8 ConvRot. Steps: 8 by default.

P-H3-Image, Pruna's 8-step image model distilled from MiniMax H3: text to image at about 8 megapixels and editing with up to four pictures, through a built-in prompt writer. Runs on a 12 GB card. Uses the MiniMax H3 FL2VA int8 model the H3 video packs already download, plus about 17 GB of its own files.

- **P-H3-Image** `community--p-h3-image-pack:p-h3-image-t2i` (image). Inputs: prompt (required), LoRAs.
  Text to image with P-H3-Image, Pruna's 8-step image model distilled from MiniMax H3. Write a short request; a built-in prompt writer turns it into a full description first, so one line is enough.
- **P-H3-Image Edit** `community--p-h3-image-pack:p-h3-image-edit` (image-edit). Inputs: prompt (required), 1-4 pictures: Picture 1 (the one to edit); Picture 2; Picture 3; Picture 4, LoRAs.
  Edit a picture with P-H3-Image. Picture 1 is the one that changes; the result keeps its shape and comes out at about 4 megapixels.

### Pie Models

Pack `community--pie-models-pack`, version 1.0.3, by mommymia. Model format: fp16, not quantized. Steps: 30 by default.

Eight flavours of mommymia's Pie Models, a family of Illustrious SDXL checkpoints each named after a pie, chosen from 19 after baking them all side by side: the flavours that look clearly different from each other.

- **Pie Models: Apple Pie v2** `community--pie-models-pack:pie-apple-v2` (image). Inputs: prompt (required), LoRAs.
  Soft, glossy 2D and 2.5D anime with bright, pink-toned eyes and warm light.
- **Pie Models: Cherry Pie** `community--pie-models-pack:pie-cherry` (image). Inputs: prompt (required), LoRAs.
  Anime with a Western comic touch: brighter, lighter pictures than the other Pie flavours, sharp eyes and rosy cheeks.
- **Pie Models: Impossible Pie** `community--pie-models-pack:pie-impossible` (image). Inputs: prompt (required), LoRAs.
  The most realistic Pie flavour. Faces come out close to photographs, with real teeth and skin, while clothes and scenes keep an illustrated finish.
- **Pie Models: Jam Pie** `community--pie-models-pack:pie-jam` (image). Inputs: prompt (required), LoRAs.
  Stylized 2D anime with warmer colour than the other anime flavours: amber and brown eyes, orange light and bold colour.
- **Pie Models: Key Lime Pie** `community--pie-models-pack:pie-key-lime` (image). Inputs: prompt (required), LoRAs.
  A polished semi-real look with soft shading and smooth skin. Faces sit between anime and real, with realistic eye shapes and gentle, darker light.
- **Pie Models: Mango Pie** `community--pie-models-pack:pie-mango` (image). Inputs: prompt (required), LoRAs.
  Semi-real anime with glossy, vibrant colour and soft 2.5D shading. Faces have more realistic eyes and skin than the anime flavours, and the light is deeper and moodier.
- **Pie Models: Nutella Pie** `community--pie-models-pack:pie-nutella` (image). Inputs: prompt (required), LoRAs.
  Sharp anime with clean line work and smooth shading. Close to Apple Pie v2, with crisper lines and a little less gloss. The author describes it as sharp anime.
- **Pie Models: Raspberry Pie** `community--pie-models-pack:pie-raspberry` (image). Inputs: prompt (required), LoRAs.
  Anime with bold, heavy line art, flat shading and darker, muted colour. It is the newest Pie flavour and looks the least like the others. The author has not described it yet.

### Pony Anime

Pack `community--pony-anime-pack`, version 1.2.5, by various. Model format: fp16, not quantized. Steps: 25 to 30 by default, depending on the card.

Pony-based SDXL checkpoints for anime, illustration, and stylized characters.

- **AniVerse Pony XL V6** `community--pony-anime-pack:aniverse-pony-xl-v60` (image). Inputs: prompt (required), LoRAs.
  Anime character and illustration generation. The card adds the 4n1v3rs3 trigger and the score tags for you, so you don't need to type them.
- **AutismMix Confetti** `community--pony-anime-pack:autismmix-sdxl-confetti` (image). Inputs: prompt (required), LoRAs.
  A more predictable Pony for anime characters. It swings less in style than Pony Diffusion V6 and has better hands, while keeping Pony's knowledge of characters and artists.
- **Osorubeshi-Ultra Anime-V1** `community--pony-anime-pack:osorubeshi-ultra-anime-v1` (image). Inputs: prompt (required), LoRAs.
  Bright, clean, sunlit anime with wide compositions and clear eyes, from OsorubeshiAI's Pony checkpoint.
- **Pony Diffusion V6 XL** `community--pony-anime-pack:pony-diffusion-v6-xl` (image). Inputs: prompt (required), LoRAs.
  Versatile character and illustration generation with Pony V6 quality tags.
- **Prefect Pony XL V6** `community--pony-anime-pack:prefect-pony-xl-v6` (image). Inputs: prompt (required), LoRAs.
  Polished character generation with broad LoRA compatibility.

### Pony Realistic

Pack `community--pony-realistic-pack`, version 1.1.6, by various. Model format: fp16, not quantized. Steps: 25 to 30 by default, depending on the card.

Pony-based SDXL checkpoints tuned for photorealistic and semi-realistic output.

- **CyberRealistic Pony v18.0** `community--pony-realistic-pack:cyberrealistic-pony-v18` (image). Inputs: prompt (required), LoRAs.
  Photorealistic people that keep Pony's range, with detailed textures and moody, cinematic lighting. The author says v18 is cleaner, follows prompts better and gives steadier results.
- **Realism by Stable Yogi (Pony) v6.5** `community--pony-realistic-pack:realism-stable-yogi-pony-v65` (image). Inputs: prompt (required), LoRAs.
  Photorealistic Pony SDXL tuned over community feedback, with improved anatomy, hand grips, expressions and full-body proportions.
- **Semi-Realistic Pony v1.0** `community--pony-realistic-pack:semi-realistic-pony-v10` (image). Inputs: prompt (required), LoRAs.
  Blends Pony V6 with semi-realistic looks and proportions.

### Qwen Image 2.1

Pack `community--qwen-image-21-pack`, version 2.0.2, by michaeldune. Model format: int8 ConvRot. Steps: 5 to 25 by default, depending on the card.

Qwen-Image 2.1, the 7B model that writes lettering correctly and edits from plain words.

- **Qwen Image 2.1** `community--qwen-image-21-pack:qwen-image-21` (image). Inputs: prompt (required), LoRAs.
  Text to image that follows long prompts and spells lettering correctly. Put the words you want on signs, labels and posters in quotes. About 35 seconds per picture on a 12 GB card.
- **Qwen Image 2.1 4MP** `community--qwen-image-21-pack:qwen-image-21-4mp` (image). Inputs: prompt (required), LoRAs.
  Text to image at the size Qwen publishes for the model: about 4 megapixels (2048 x 2048 square, 2752 x 1536 wide).
- **Qwen Image 2.1 Edit** `community--qwen-image-21-pack:qwen-image-21-edit` (image-edit). Inputs: prompt (required), 1-4 pictures, LoRAs.
  Describe the edit in plain words and refer to the pictures by position: Keep the woman in <image1> unchanged, put the jacket from <image2> on her.
- **Qwen Image 2.1 Fast (HDR)** `community--qwen-image-21-pack:qwen-image-21-fast-hdr` (image). Inputs: prompt (required), LoRAs.
  The Fast Drafts card with a different finish.
- **Qwen Image 2.1 Fast Drafts** `community--qwen-image-21-pack:qwen-image-21-fast` (image). Inputs: prompt (required), LoRAs.
  Text to image in 5 steps, for trying ideas and seeds quickly: about 11 seconds per picture on a 12 GB card, against about 40 for the main card.
- **Qwen Image 2.1 Fast Edit** `community--qwen-image-21-pack:qwen-image-21-fast-edit` (image-edit). Inputs: prompt (required), 1-3 pictures, LoRAs.
  Describe the edit and refer to the pictures by position, as on the main Edit card: Change the thread in <image1> to green.
- **Qwen Image 2.1 Turbo** `community--qwen-image-21-pack:qwen-image-21-turbo` (image). Inputs: prompt (required), LoRAs.
  Text to image in 8 steps, using Qwen's official Turbo as a LoRA.
- **Qwen Image 2.1 Turbo 4MP** `community--qwen-image-21-pack:qwen-image-21-turbo-4mp` (image). Inputs: prompt (required), LoRAs.
  The Turbo card at Qwen's full size: about 4 megapixels (2048 x 2048 square, 2752 x 1536 wide) in 8 steps.

### Qwen Image 2.1 Chatr Omni

Pack `community--qwen-image-21-chatr-omni-pack`, version 1.0.0, by chatrlabs. Model format: int8 ConvRot. Steps: 8, fixed by the Turbo LoRA.

chatrlabs' uncensored Qwen-Image 2.1 (Omni, trained for both pictures and edits) with their 8-step Turbo LoRA. Two cards: text to image in about 15 seconds and picture edits in about 20, on a 12 GB card. Nudes, explicit scenes and undressing edits work without a LoRA or trigger word.

- **Chatr Omni Turbo (Uncensored)** `community--qwen-image-21-chatr-omni-pack:chatr-omni-turbo` (image). Inputs: prompt (required), LoRAs.
  Text to image from chatrlabs' uncensored Qwen-Image 2.1 with their 8-step Turbo LoRA. Nudes and explicit scenes render as written, with no trigger word, and lettering stays readable.
- **Chatr Omni Turbo Edit (Uncensored)** `community--qwen-image-21-chatr-omni-pack:chatr-omni-turbo-edit` (image-edit). Inputs: prompt (required), 1-3 pictures, LoRAs.
  Edits one to three pictures with the same uncensored Omni model and Turbo LoRA. Describe the change and refer to the pictures by position: Put the woman in <image1> in a black leather jacket.

### Qwen Image 2.1 Noct Q

Pack `community--qwen-image-21-noct-q-pack`, version 1.0.4, by Noctaluna. Model format: int8 ConvRot. Steps: 25 by default.

Noct Q V4 by Noctaluna: Qwen-Image 2.1 with the censorship taken out, so nudes and explicit scenes render without a LoRA. One text-to-image card at the author's settings (25 steps, CFG 3). It uses the same text encoder and VAE as the Qwen Image 2.1 pack, so if that is installed this adds only the 7.3 GB model. Mature.

- **Noct Q V4 (Uncensored)** `community--qwen-image-21-noct-q-pack:noct-q-v4` (image). Inputs: prompt (required), LoRAs.
  Text to image from Noctaluna's uncensored build of Qwen-Image 2.1. Nudes and explicit scenes render as written, with no LoRA and no trigger word, and it keeps Qwen's long-prompt following.

### Reij's Merges

Pack `community--reijs-merges-pack`, version 1.1.5, by reijlita. Model format: fp16, not quantized. Steps: 28 to 32 by default, depending on the card.

A collection of Reij's Illustrious merges spanning anime, semi-realism, digital art, and fantasy realism.

- **AniMiJ V10** `community--reijs-merges-pack:animij-v10` (image). Inputs: prompt (required), LoRAs.
  Soft, vibrant anime with a retro touch: clean subject separation, a gently blurred background, soft-gloss skin highlights and warm against cool colour. Expressions stay calm and restrained.
- **IllustriJ V21** `community--reijs-merges-pack:illustrij-v21` (image). Inputs: prompt (required), LoRAs.
  A comic and anime hybrid with digital-art rendering and a touch of 3D, heading toward semi-realism. It has a recognisable look of its own that the author calls an ID model.
- **ILustREAL V5** `community--reijs-merges-pack:ilustreal-v5` (image). Inputs: prompt (required), LoRAs.
  Realism mixed with fantasy, for vivid characters that feel lifelike and otherworldly at once. Rich textures and dynamic lighting give it a cinematic look.
- **Insight v1** `community--reijs-merges-pack:insight-v1` (image). Inputs: prompt (required), LoRAs.
  Intimate, gaze-led portraits with painterly softness, somewhere between anime and semi-realism. Light works as part of the story, with inner glows, cool tones and warm accents.
- **Project.R v1** `community--reijs-merges-pack:project-r-v1` (image). Inputs: prompt (required), LoRAs.
  Anime with a sharp subject against soft surroundings, dynamic camera angles and a mix of painted and rendered looks.
- **Twinlight v1** `community--reijs-merges-pack:twinlight-v1` (image). Inputs: prompt (required), LoRAs.
  Soft, ethereal fantasy characters that sit between cute and uncanny. Expect painterly dreamcore, a little baroque elegance and figures wrapped in light.

### SD 1.5 Anime

Pack `community--sd15-anime-pack`, version 1.1.5, by various. Model format: not quantized (fp16 or fp32, depending on the card). Steps: 30 by default.

Local SD 1.5 anime checkpoints (CLIP Skip 2, external kl-f8-anime2 VAE), tuned for ~512px.

- **AnythingElse V4.5** `community--sd15-anime-pack:anythingelse-v45` (image). Inputs: prompt (required), LoRAs.
  Classic detailed SD 1.5 anime with strong character work. Prompt with Danbooru tags. Sizes around 512 pixels work best.
- **DucHaiTen ThiccBoi v1.0** `community--sd15-anime-pack:duchaiten-thiccboi-v10` (image). Inputs: prompt (required), LoRAs.
  A stylized, curvy 2.5D SD 1.5 model. Prompt with Danbooru tags. Sizes around 512 pixels work best.

### SDXL Art & Anime

Pack `community--sdxl-art-anime-pack`, version 1.4.3, by various. Model format: fp16, not quantized. Steps: 28 to 30 by default, depending on the card.

Stylized, artistic, and anime SDXL 1.0 checkpoints.

- **Animagine XL 4.0** `community--sdxl-art-anime-pack:animagine-xl-40` (image). Inputs: prompt (required), LoRAs.
  Anime characters by name. CagliostroLab trained it on 8.4 million images up to January 2025, so it often knows a character's look from the name alone, with no LoRA.
- **Cheyenne 1.6** `community--sdxl-art-anime-pack:cheyenne-v16` (image). Inputs: prompt (required), LoRAs.
  Graphic-novel and comics illustration. The CFG setting controls the look, from rough sketches to bold outlined color.
- **Gock So Anime Love Song** `community--sdxl-art-anime-pack:gockso-anime-love-song` (image). Inputs: prompt (required), LoRAs.
  Warm, glowing, bloom-heavy anime with close framing, from GockSo's SDXL merge of AnythingXL and a Blue Archive model, fine-tuned for colour. It uses the author's short quality tags and negative.
- **HelloWorld XL 7.0** `community--sdxl-art-anime-pack:helloworld-xl-70` (image). Inputs: prompt (required), LoRAs.
  A general SDXL model for a wide range of subjects, not tied to one style.
- **Legacy Atelier v1.0** `community--sdxl-art-anime-pack:legacy-atelier-v10` (image). Inputs: prompt (required), LoRAs.
  Artistic SDXL merge with painterly brushwork and rich, warm color grading. Sister checkpoint to Art Studio Complete.
- **SDXL Niji Seven** `community--sdxl-art-anime-pack:sdxl-niji-seven` (image). Inputs: prompt (required), LoRAs.
  Niji-style anime SDXL with vivid color and clean linework. Works with both tags and natural language.
- **YamerMIX V11 + RunDiffusion** `community--sdxl-art-anime-pack:yamermix-v11-rundiffusion` (image). Inputs: prompt (required), LoRAs.
  Versatile artistic and illustration SDXL model. Prompt in natural language.

### SDXL Realism

Pack `community--sdxl-realism-pack`, version 1.1.9, by various. Model format: fp16, not quantized. Steps: 30 to 35 by default, depending on the card.

General SDXL 1.0 photoreal checkpoints for lifelike people and scenes.

- **EpicRealism XL** `community--sdxl-realism-pack:epicrealism-xl` (image). Inputs: prompt (required), LoRAs.
  Photorealistic pictures from the version of epiCRealism XL its author calls probably the best.
- **Juggernaut XL Ragnarok** `community--sdxl-realism-pack:juggernaut-xl-ragnarok` (image). Inputs: prompt (required), LoRAs.
  The final SDXL Juggernaut, for photorealism and digital painting, with better poses, hands and feet than earlier versions.
- **Pure Tukano v1.0** `community--sdxl-realism-pack:pure-tukano-nsfw-v10` (image). Inputs: prompt (required), LoRAs.
  Photoreal SDXL trained for explicit adult content, with realistic female anatomy, natural skin texture and flawless proportions. It avoids the common 'plastic skin' look.
- **RealVisXL V5.0** `community--sdxl-realism-pack:realvisxl-v50` (image). Inputs: prompt (required), LoRAs.
  Photorealistic people and scenes. The author aims it squarely at photorealism, and it makes both general and mature pictures.
- **Triple Headed Monkeys v1.0** `community--sdxl-realism-pack:sdxl-triple-headed-monkeys-v10` (image). Inputs: prompt (required), LoRAs.
  Photoreal SDXL for lifelike people and scenes, mature and general subjects alike. Prompt in natural language.

### SenseNova U1.6

Pack `community--sensenova-u16-pack`, version 1.0.1, by michaeldune. Model format: int8 ConvRot. Steps: 8 by default (50 on the Quality card).

SenseNova U1.6, an 8B model that understands and draws pictures in one network: text to image at about 4 megapixels with exact lettering for posters, covers and infographics, a 50-step Quality card, and an Edit card that changes a picture from a sentence and can borrow from a second picture.

- **SenseNova U1.6** `community--sensenova-u16-pack:sensenova-u16-t2i` (image). Inputs: prompt (required), LoRAs.
  Text to image with SenseNova U1.6, an 8B model that understands and draws pictures in one network.
- **SenseNova U1.6 Edit** `community--sensenova-u16-pack:sensenova-u16-edit` (image-edit). Inputs: prompt (required), 1-2 pictures: Picture 1 (the one to edit); Picture 2 (optional), LoRAs.
  Edit a picture by describing the change, with SenseNova U1.6 in 8 steps.
- **SenseNova U1.6 Quality** `community--sensenova-u16-pack:sensenova-u16-t2i-quality` (image). Inputs: prompt (required), LoRAs.
  SenseNova U1.6 without the 8-step LoRA: 50 steps at CFG 4, the model's own full-quality settings.

### SimpliGen Character Base

Pack `simpligen-character-base`, version 1.1.7, by SimpliGen.

Our purpose-built character base recipe: Z-Image Turbo tuned with two photorealism LoRAs, a hi-res refine pass, and an automatic FaceDetailer pass for crisp, consistent faces. Designed as the starting point for a character in Character Studio.

- **SimpliGen Character Base** `simpligen-character-base:simpligen-character-base` (image). Inputs: prompt (required), LoRAs. sizes 1 MP, 2 MP.
  Z-Image Turbo + photorealism LoRAs + hi-res refine + FaceDetailer. Creates a clean, detailed character base portrait.

### Z-Image

Pack `community--community-z-image`, version 1.2.6, by various. Model format: fp8. Steps: 30 by default.

Z-Image base checkpoints.

- **LucidDreamer Z v0.79 SR** `community--community-z-image:luciddreamer-z-v079-sr-zib` (image). Inputs: prompt (required), LoRAs.
  Semi-realistic pictures on Z-Image Base, general-purpose across subjects. The base was an anime model, so anime-style drawings can still appear. Name the style you want in the prompt.

### Z-Image

Pack `z-image-pack`, version 1.0.5, by SimpliGen.

Z-Image and Z-Image Turbo, high-quality Lumina-2 image generation that runs entirely on your own PC. On engine v0.28.2 and newer it runs a native INT8 build at roughly half the VRAM of bf16.

- **Z-Image** `z-image-pack:z-image-int8` (image). Inputs: prompt (required), LoRAs. sizes 1 MP, 2 MP.
  High-quality Lumina-2 generation
- **Z-Image Turbo** `z-image-pack:z-image-turbo-int8` (image). Inputs: prompt (required), LoRAs. sizes 1 MP, 2 MP.
  Ultra-fast generation with Z-Image Turbo

## Picture editing (needs a source picture)

### Fibo 2.0 Edit

Pack `community--fibo2-edit-pack`, version 1.0.5, by michaeldune. Model format: int8 ConvRot. Steps: 8 by default.

Bria's Fibo 2.0 Edit Turbo: hand it a picture and a sentence, and it changes the one thing you named. Eight steps, about 14 seconds for a 1 megapixel picture on a 12 GB card.

- **Fibo 2.0 Edit** `community--fibo2-edit-pack:fibo2-edit` (image-edit). Inputs: prompt (required), 1 pictures: Picture to edit, LoRAs.
  Changes the one thing you name in a picture and leaves the rest alone. About 14 seconds for a 1 megapixel picture on a 12 GB card.

### FireRed Image Edit

Pack `firered-image-edit-pack`, version 1.4.3, by SimpliGen.

Instruction-following image editing with FireRed Image Edit. Identity-preserving portrait edits, multi-element fusion, and style-faithful refinements driven by up to 3 reference images.

- **FireRed Image Edit** `firered-image-edit-pack:firered-image-edit-11` (image-edit). Inputs: prompt (required), 1-3 pictures, LoRAs.
  FireRed Image Edit 1.1 with the 8-step Lightning LoRA. Up to 3 reference images for portrait consistency, multi-element fusion, and style transfer.

### FLUX 3 Klein Outpaint

Pack `community--flux3-klein-outpaint-pack`, version 1.0.0, by michaeldune / ausboss (LoRA). Model format: int8 ConvRot. Steps: 16 by default.

Outpainting on FLUX 3 Image Klein: one card that extends a picture to a new shape, with an anchor that says where the picture sits and a zoom-out slider for how much new space to add. Your picture is pasted back unchanged.

- **FLUX 3 Klein Outpaint** `community--flux3-klein-outpaint-pack:flux3-klein-outpaint` (image-edit). Inputs: prompt, 1 pictures: The picture to extend, LoRAs.
  Makes a picture bigger.

### Image Edit (API)

Pack `api-edit-pack`, version 1.5.0, by SimpliGen.

Upload a photo, describe the change, and watch it happen. Swap outfits, restyle scenes, or blend subjects — all powered by the cloud, no hardware required.

- **GPT Image 2 Edit** `api-edit-pack:gpt-image-2-edit` (image-edit). Inputs: prompt (required), 1-10 pictures. sizes 1K, 2K, 4K; CLOUD (openai, costs credits or uses the user's own API key).
  Reference-guided editing with OpenAI GPT Image 2. Improved fidelity and text rendering over GPT Image 1.
- **Nano Banana 2.1** `api-edit-pack:nano-banana-2-edit` (image-edit). Inputs: prompt (required), 1-3 pictures. CLOUD (google, costs credits or uses the user's own API key).
  Reference-guided editing with Google's Nano Banana 2.1. Strong character and object fidelity.

### Krea 2 Identity Edit

Pack `community--krea2-identity-edit-pack`, version 1.1.5, by lbouaraba / conradlocke. Model format: fp8. Steps: 10 by default.

Image editing on Krea 2: hand it a photo and an instruction in plain English. Two presets on one LoRA - Identity Edit at neutral fidelity for outfit, colour and lighting changes, and Identity Lock at fidelity 4.0 for holding a face while you re-stage a character sheet into a new scene, transfer a face between two images, or do virtual try-on.

- **Krea 2 Identity Edit** `community--krea2-identity-edit-pack:krea2-identity-edit` (image-edit). Inputs: prompt (required), 1-2 pictures: Image to edit (the scene); Person or object to bring in, LoRAs.
  Edits the image you supply and leaves everything else alone: swap an outfit, change a colour, relight the scene. Describe the change in plain English.
- **Krea 2 Identity Lock** `community--krea2-identity-edit-pack:krea2-identity-lock` (image-edit). Inputs: prompt (required), 1-2 pictures: Image to edit (the scene); Person or object to bring in, LoRAs.
  Edits an image while holding a face, with reference fidelity turned up to 4.0.

### MiniMax H3 Image (Local)

Pack `minimax-h3-image-pack`, version 1.2.8, by SimpliGen.

MiniMax H3 as a still-image generator and editor. H3 renders a short frame packet and SimpliGen picks the sharpest still, keeping H3's composition, lighting and multi-reference identity strengths in a single finished image. Reuses the models from the MiniMax H3 video pack, so if you have that installed there is nothing new to download.

- **H3 Detail Refiner** `minimax-h3-image-pack:minimax-h3-detail-refiner` (image-edit). Inputs: prompt (required), 1 pictures, LoRAs.
  Second-pass detail polish for H3 stills. Qwen Image Edit 2511 regenerates fine texture (skin, hair, fabric) and a frequency-separation blend keeps H3's lighting, color and composition untouched.
- **MiniMax H3 Image** `minimax-h3-image-pack:minimax-h3-image` (image). Inputs: prompt (required), LoRAs. sizes 0.5 MP, 1 MP (native), 1.5 MP, 2 MP; from 12 GB VRAM.
  Text to image with H3's cinematic composition and lighting. Renders a 5-frame packet and keeps the sharpest still.
- **MiniMax H3 Image Edit** `minimax-h3-image-pack:minimax-h3-image-edit` (image-edit). Inputs: prompt (required), 1 pictures, LoRAs. sizes 0.5 MP, 1 MP (native), 1.5 MP, 2 MP; from 12 GB VRAM.
  Instruction-based editing of one source image. H3 re-renders the scene following your instruction while keeping the source's framing.
- **MiniMax H3 Reference Edit** `minimax-h3-image-pack:minimax-h3-reference-edit` (image-edit). Inputs: prompt (required), 1-4 pictures, LoRAs. sizes 0.5 MP, 1 MP (native), 1.5 MP, 2 MP; from 12 GB VRAM.
  Multi-reference editing with H3's identity strengths. Combine a source image with up to 3 extra references for character, product or style transfers.

### MiniMax H3-Image (open weights)

Pack `community--minimax-h3-image-open-pack`, version 1.4.0, by michaeldune. Model format: int8 ConvRot. Steps: 6 by default.

MiniMax's open-weight H3-Image model: text to image at 4 or 16 megapixels and editing with up to four pictures at 4 or 16 megapixels, through a built-in prompt writer, plus a five-view character sheet from one picture and a character swap that puts your character in place of one person in a picture, and a pose transfer that moves a person into the...

- **MiniMax H3-Image** `community--minimax-h3-image-open-pack:minimax-h3-image-open-t2i` (image). Inputs: prompt (required), LoRAs.
  Text to image with MiniMax H3-Image, the open-weight image model MiniMax released in November 2026.
- **MiniMax H3-Image 16 MP** `community--minimax-h3-image-open-pack:minimax-h3-image-open-t2i-16mp` (image). Inputs: prompt (required), LoRAs.
  The same model at 16 megapixels (4736x3552 at 4:3), the size MiniMax says gives the best results. Slower than the 4 MP card, and very large files.
- **MiniMax H3-Image Character Sheet** `community--minimax-h3-image-open-pack:minimax-h3-image-open-character-sheet` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into a reference sheet on a white background: a front portrait and a side portrait stacked on the left, then the full body from the front, the side and the back.
- **MiniMax H3-Image Character Swap** `community--minimax-h3-image-open-pack:minimax-h3-image-open-character-swap` (image-edit). Inputs: prompt (required), 2 pictures: Picture 1 (the scene); Picture 2 (the character), LoRAs.
  Put your own character in place of one person in a picture and leave everyone else alone.
- **MiniMax H3-Image Edit** `community--minimax-h3-image-open-pack:minimax-h3-image-open-edit` (image-edit). Inputs: prompt (required), 1-4 pictures: Picture 1 (the one to edit); Picture 2; Picture 3; Picture 4, LoRAs.
  Edit a picture with MiniMax H3-Image. Picture 1 is the one that changes; the result keeps its shape at about 4 megapixels.
- **MiniMax H3-Image Edit 16 MP** `community--minimax-h3-image-open-pack:minimax-h3-image-open-edit-16mp` (image-edit). Inputs: prompt (required), 1-4 pictures: Picture 1 (the one to edit); Picture 2; Picture 3; Picture 4, LoRAs.
  The same edit as MiniMax H3-Image Edit, with the result at about 16 megapixels, the size MiniMax says gives the best results.
- **MiniMax H3-Image Pose Transfer** `community--minimax-h3-image-open-pack:minimax-h3-image-open-pose-transfer` (image-edit). Inputs: prompt, 2 pictures: The person; The pose, LoRAs.
  Moves the person in Picture 1 into the pose shown in Picture 2, and keeps their face, hair, clothes and background.

### MiniMax H3-Image Character Sheets

Pack `community--minimax-h3-image-character-sheets-pack`, version 1.0.2, by michaeldune. Model format: int8 ConvRot. Steps: 6 by default.

Character reference sheets from one picture with MiniMax's open-weight H3-Image model, one card per layout: five views, four views, turnaround, a single full body, six head angles, seven views with hands and feet, the outfit laid flat, all thirteen views, and a sheet for animals and mascots.

- **H3-Image Sheet: All Thirteen Views** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-all-13` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into the fullest reference sheet on a white background: six head-and-shoulders portraits, the full body from the front, the side and the back, the outfit laid flat fro...
- **H3-Image Sheet: Animal or Mascot** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-creature` (image-edit). Inputs: prompt, 1 pictures: The animal or mascot, LoRAs.
  A reference sheet for animal characters and mascots without clothes: six head angles, three full-body views in the character's own stance, and close-ups of the paws or hands and the feet.
- **H3-Image Sheet: Five Views** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-standard-5` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into a reference sheet on a white background: a front portrait, a side portrait, then the full body from the front, the side and the back.
- **H3-Image Sheet: Four Views** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-basic-4` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into a reference sheet on a white background: a front portrait, then the full body from the front, the side and the back. The prompt box is only for extra notes.
- **H3-Image Sheet: Full Body** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-full-body` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into a single full-body view on a white background: standing, facing forward, head to feet with a small margin.
- **H3-Image Sheet: Outfit Front and Back** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-outfit` (image-edit). Inputs: prompt, 1 pictures: The character wearing the outfit, LoRAs.
  Takes the outfit from a picture of a character and lays it out flat on a white background, front and back side by side, with no person in it. The prompt box is only for extra notes.
- **H3-Image Sheet: Seven Views + Hands and Feet** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-seven` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into a reference sheet on a white background: a front and a side portrait, the full body from the front, the side and the back, then a close-up of both hands above a c...
- **H3-Image Sheet: Six Head Angles** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-head-6` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into six head-and-shoulders portraits on a white background, three on top and three below: front, both profiles, both three-quarter angles and the back of the head.
- **H3-Image Sheet: Turnaround** `community--minimax-h3-image-character-sheets-pack:minimax-h3-image-sheet-turnaround` (image-edit). Inputs: prompt, 1 pictures: The character, LoRAs.
  Turns one picture of a character into a three-view turnaround on a white background: the full body from the front, the side and the back, side by side. The prompt box is only for extra notes.

### MOSS-Image Edit

Pack `community--moss-image-edit-pack`, version 1.0.6, by michaeldune. Model format: int8 ConvRot. Steps: 30 by default.

Edit a picture with a sentence, on the same MOSS-Image weights the MOSS-Image pack already downloads. Colour, outfit, lighting, season and visual style: say what to change and what to keep, and the composition, the large structure and any lettering stay put.

- **MOSS-Image Edit** `community--moss-image-edit-pack:moss-image-edit` (image-edit). Inputs: prompt (required), 1 pictures: Picture to edit, LoRAs.
  Give it a picture and a sentence. Name the change and name what to keep: "Change only the dark green paintwork to deep navy blue.

### MOSS-Image Edit HQ

Pack `community--moss-image-edit-hq-pack`, version 1.0.5, by michaeldune. Model format: int8 ConvRot. Steps: 30 by default.

The same job as the MOSS-Image Edit card — hand it a picture and a sentence naming the change and what to keep — on a different edit LoRA: akhaliq's MOSS-Image-Edit-HQ (armV5), which is Apache-2.0.

- **MOSS-Image Edit HQ** `community--moss-image-edit-hq-pack:moss-image-edit-hq` (image-edit). Inputs: prompt (required), 1 pictures: Picture to edit, LoRAs.
  Give it a picture and a sentence. Name the change and name what to keep: "Change only the dark green paintwork to deep navy blue.

### Outfit Spec Sheet

Pack `community--outfit-spec-sheet-pack`, version 1.1.6, by michaeldune.

One photo of an outfit in, one fashion-house specification board out.

- **Outfit Spec Sheet** `community--outfit-spec-sheet-pack:outfit-spec-sheet` (image-edit). Inputs: prompt, 1 pictures: Photo of the outfit, LoRAs.
  Drop in a photo of someone wearing an outfit and get a luxury lookbook-style specification board: the clothing and accessories lifted off the person onto a plain white mannequin, on a warm ivory groun...
- **Outfit Spec Sheet (Qwen 2.1)** `community--outfit-spec-sheet-pack:outfit-spec-sheet-qwen21` (image-edit). Inputs: prompt, 1 pictures: Photo of the outfit, LoRAs.
  Turns an outfit photo into a specification board in two passes inside one job. First the outfit is lifted off the person as a ghost-mannequin shot (clothes, hat, bag, scarf, shoes).

### Qwen Image 2.1 Edit Tools

Pack `community--qwen-image-21-edit-tools-pack`, version 1.0.3, by michaeldune. Model format: int8 ConvRot. Steps: 20 to 25 by default, depending on the card.

Eight Qwen-Image 2.1 edit cards that each do one job to your picture; they came from the Qwen Image 2.1 pack when it was split on 2026-11-09. Edit (Steady Frame) keeps the result lined up with your original (ausboss's Consistency LoRA). Edit 4MP edits with one to four pictures at the model's full ~4 MP size.

- **Qwen Image 2.1 Character Sheet** `community--qwen-image-21-edit-tools-pack:qwen-image-21-character-sheet` (image-edit). Inputs: prompt, 1-2 pictures: The person; Outfit (optional), LoRAs.
  Turns one picture of a person into a character reference sheet on a white background: a large head in the middle, a headless full-body front view on the left, a full-body back view on the right, and t...
- **Qwen Image 2.1 Cutout** `community--qwen-image-21-edit-tools-pack:qwen-image-21-cutout` (image-edit). Inputs: prompt, 1 pictures: Picture to cut out, LoRAs.
  One picture in, the subject out on a transparent background, hair and soft edges included. A picture with no clear subject, such as a street scene, comes back mostly or fully transparent.
- **Qwen Image 2.1 Edit (Steady Frame)** `community--qwen-image-21-edit-tools-pack:qwen-image-21-edit-steady` (image-edit). Inputs: prompt (required), 1-4 pictures, LoRAs.
  The Edit card, but the picture stays where it is. Plain Qwen Image 2.1 edits drift: a restyle comes back a few percent taller or nudged sideways, so it no longer lines up with your original.
- **Qwen Image 2.1 Edit 4MP** `community--qwen-image-21-edit-tools-pack:qwen-image-21-edit-4mp` (image-edit). Inputs: prompt (required), 1-4 pictures, LoRAs.
  The Edit card at the model's full size. Describe the change and refer to the pictures by position: Keep the woman in <image1> unchanged, put the jacket from <image2> on her.
- **Qwen Image 2.1 Enhance to 4MP** `community--qwen-image-21-edit-tools-pack:qwen-image-21-enhance-4mp` (image-edit). Inputs: prompt, 1 pictures: Picture to enhance, LoRAs.
  Drop in a picture, one you made or any photo, and get it back at about 4 megapixels with fine detail added to skin, hair, fabric and surfaces. Uses the built-in Detail Enhancer LoRA by Elusarca.
- **Qwen Image 2.1 Head Swap** `community--qwen-image-21-edit-tools-pack:qwen-image-21-head-swap` (image-edit). Inputs: prompt, 2 pictures: Picture to change; Face and hair to use, LoRAs.
  Puts one person's face and hair into another picture. Picture 1 is the picture to change. Picture 2 is the person whose face and hair you want; a clear, front-facing photo works best.
- **Qwen Image 2.1 Outfit Swap** `community--qwen-image-21-edit-tools-pack:qwen-image-21-outfit-swap` (image-edit). Inputs: prompt, 2 pictures: The person; The outfit, LoRAs.
  Dresses a person in the clothes from another picture. Picture 1 is the person. Picture 2 is the outfit: a photo of someone wearing it, or a flat lay of the clothes.
- **Qwen Image 2.1 Pose Studio** `community--qwen-image-21-edit-tools-pack:qwen-image-21-pose-studio` (image-edit). Inputs: prompt, 2 pictures: The person; The doll (pose), LoRAs.
  Puts a person into the pose of a 3D doll. Picture 1 is a full-body photo of the person, or pick a saved character. Picture 2 is a Pose Studio doll in the pose you want.

## Video

### Frame Interpolation (RIFE)

Pack `community--frame-interpolation-pack`, version 1.0.0, by michaeldune. Model format: FP32.

More frames for a finished clip. RIFE 4.26 draws the in-between frames, so a 24 fps H3 or LTX clip plays at 48 or 96 fps, or as smooth 2x or 4x slow motion. No prompt; put the clip in Reference Video 1. Runs on ComfyUI's own frame-interpolation nodes, no custom node, and the only download is a 23 MB model (RIFE MIT licence, via Comfy-Org).

- **Frame Interpolation 2x (RIFE 4.26)** `community--frame-interpolation-pack:frame-interpolation-2x` (video). Inputs: prompt, video. 1-20 s; sizes Source size (tier ignored); from 4 GB VRAM.
  Doubles the frame rate of a finished clip. RIFE 4.26 draws one new frame between every pair, so a 24 fps H3 or LTX clip becomes 48 fps: same length, smoother motion.
- **Frame Interpolation 4x Slow Motion (RIFE 4.26)** `community--frame-interpolation-pack:frame-interpolation-4x` (video). Inputs: prompt, video. 1-20 s; sizes Source size (tier ignored); from 4 GB VRAM.
  Quadruples the frame rate of a finished clip. RIFE 4.26 draws three new frames between every pair, so a 24 fps clip becomes 96 fps. Put the clip in Reference Video 1; no prompt is needed.

### Image & Video

Pack `local-core-pack`, version 1.9.8, by SimpliGen.

Studio-grade image and video generation that runs entirely on your own PC. Completely private, unlimited, and free of per-image costs.

- **SDXL High Quality** `local-core-pack:sdxl-refiner` (image). Inputs: prompt (required), LoRAs.
  SDXL Base + Refiner workflow
- **Wan 2.2 14B I2V** `local-core-pack:wan-2.2-i2v` (video). Inputs: prompt (required), start or source picture (required), LoRAs. 3-10 s; sizes 480p, 720p, 1080p; from 12 GB VRAM.
  Local Image-to-Video with Wan 2.2
- **Wan 2.2 14B T2V** `local-core-pack:wan-2.2-t2v-local` (video). Inputs: prompt (required), LoRAs. 3-10 s; sizes 480p, 720p, 1080p; from 12 GB VRAM.
  Local Text-to-Video with Wan 2.2

### LTX 2.5

Pack `ltx-2.5-video-pack`, version 1.15.6, by SimpliGen.

Lightricks LTX 2.5, a 22B video model that generates synchronised audio in the same pass. Pick the tier that suits your GPU. Weights come from a gated Hugging Face repo, so you will need to accept the licence there and add a Hugging Face key in Settings before downloading.

- **LTX 2.5 Image-to-Video** `ltx-2.5-video-pack:ltx-2.5-i2v-int8` (video). Inputs: prompt (required), start or source picture (required), audio (optional), dialogue, LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Animate a still image, with synchronised audio (Balanced (INT8 ConvRot))
- **LTX 2.5 Keyframes** `ltx-2.5-video-pack:ltx-2.5-fml-int8` (video). Inputs: prompt (required), 2-3 pictures: First frame; Last frame; Middle frame (optional), audio (optional), dialogue, LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Move between a first and last frame, with an optional middle frame, plus synchronised audio (Balanced (INT8 ConvRot))
- **LTX 2.5 Multi-Reference** `ltx-2.5-video-pack:ltx-2.5-msr-int8` (video). Inputs: prompt (required), 1-4 pictures: Subject 1; Subject 2; Subject 3; Subject 4, audio (optional), dialogue, LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Keep up to four subjects and a background consistent across a clip, with synchronised audio (Balanced (INT8 ConvRot))
- **LTX 2.5 Text-to-Video** `ltx-2.5-video-pack:ltx-2.5-t2v-int8` (video). Inputs: prompt (required), audio (optional), dialogue, LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Cinematic text to video with synchronised audio (Balanced (INT8 ConvRot))

### LTX 2.5 (Video Refine, MSR)

Pack `community--ltx-2-5-refine-pack`, version 1.0.8, by LiconStudio + Lightricks. Model format: int8 ConvRot. Steps: 3 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Re-render any finished clip (MiniMax H3 or otherwise) at up to 1080p with LTX 2.5, holding the faces with Licon's Multi-Subject-Reference IC-LoRA. Drop the clip in Reference Video 1, one to four face pictures in the face slots, and optionally a background plate in the fifth slot, the same layout as the official Multi-Reference preset.

- **LTX 2.5 Video Refine (Multi-Reference)** `community--ltx-2-5-refine-pack:ltx-2-5-refine-msr` (video). Inputs: see list_capabilities after install.
  Re-renders a finished clip, from MiniMax H3 or anywhere else, at up to 1080p, with reference pictures holding the faces. The clip's soundtrack goes back on untouched.

### LTX 2.5 Alpha Matte (Video Cut-out)

Pack `community--ltx-2-5-alpha-matte-pack`, version 1.0.2, by Lightricks. Model format: int8 ConvRot. Steps: 8 by default.

Cut the subject out of any clip with Lightricks' Alpha-Gen IC-LoRA on LTX 2.5. Drop a clip in Reference Video 1 and get it back over a green screen, or as a black-and-white matte for an editor. No prompt: the model decides what the foreground is. It keeps single hair strands and gives smoke and motion blur soft, see-through edges.

- **LTX 2.5 Alpha Matte (Video Cut-out)** `community--ltx-2-5-alpha-matte-pack:ltx-2-5-alpha-matte` (video). Inputs: prompt, video. 1-6 s; sizes 480p, 720p; from 10 GB VRAM.
  Cuts the subject out of any clip. Put the clip in Reference Video 1 and leave the prompt empty: the model decides what the foreground is.

### LTX 2.5 Lip-Sync (A2V)

Pack `community--ltx-2-5-a2v-pack`, version 1.1.6, by michaeldune. Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Audio-to-video for LTX 2.5. SimpliGen ships LTX 2.5 image-to-video, which generates its own soundtrack, and a separate LTX 2.3 lip-sync preset that accepts your audio. This pack combines them: the 2.5 image-to-video graph with its invented-audio latent replaced by an encode of your uploaded track, so 2.5 lip-syncs to real audio.

- **LTX 2.5 Lip-Sync (Audio-to-Video)** `community--ltx-2-5-a2v-pack:ltx-2-5-a2v-int8` (video). Inputs: see list_capabilities after install.
  Makes a character sing or speak your own audio. Give it a character image and an audio file: the character lip-syncs to the track, and your audio goes into the finished video unchanged.

### LTX 2.5 Realism Remix

Pack `community--ltx-2-5-realism-remix-pack`, version 1.0.2, by KOVA Research Environment (model) + michaeldune (pack). Model format: int8 ConvRot. Steps: 8 by default.

KOVA Research Environment's LTX 2.5 Realism Remix v1.0 from Civitai, a 22B distilled merge for photographic people, on SimpliGen's official LTX 2.5 text-to-video and image-to-video graphs. Only the 21.5 GB model is new if you have the official LTX 2.5 pack. LTX-2.x Community License.

- **LTX 2.5 Realism Remix (I2V, Mature)** `community--ltx-2-5-realism-remix-pack:realism-remix-ltx-25-i2v` (video). Inputs: prompt (required), start or source picture (required), audio (optional), dialogue, LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Animates your picture with KOVA's Realism Remix, an LTX 2.5 merge tuned for live-action faces. It runs SimpliGen's LTX 2.5 graph with only the model swapped, so sound and lip sync work the same.
- **LTX 2.5 Realism Remix (T2V, Mature)** `community--ltx-2-5-realism-remix-pack:realism-remix-ltx-25-t2v` (video). Inputs: prompt (required), audio (optional), dialogue, LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Text-to-video for photographic people, using KOVA's Realism Remix, an LTX 2.5 merge tuned for live-action faces.

### LTX 2.5 REDgraft

Pack `community--ltx-2-5-redgraft-pack`, version 1.3.6, by michaeldune. Model format: mostly int8 ConvRot, with some layers in 4-bit (w4a8). Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

LTX 2.5 text-to-video and image-to-video using the REDgraft mature INT8 finetune from Civitai. The pack exposes both modes with separate workflows and reuses the official LTX 2.5 companion stack already installed by SimpliGen.

- **LTX 2.5 REDgraft Fast 2K (I2V, Mature)** `community--ltx-2-5-redgraft-pack:redgraft-ltx-25-fast2k-i2v` (video). Inputs: see list_capabilities after install.
  Animates a source image and generates its sound, using the REDgraft mature finetune of LTX 2.5. It runs two passes on a fast 8-step schedule. A source image is required.
- **LTX 2.5 REDgraft Fast 2K (T2V, Mature)** `community--ltx-2-5-redgraft-pack:redgraft-ltx-25-fast2k-t2v` (video). Inputs: see list_capabilities after install.
  Turns a text prompt into video with generated sound, using the REDgraft mature finetune of LTX 2.5. It runs two passes on a fast 8-step schedule. No source image is needed.

### LTX 2.5 Stubelius v1

Pack `community--ltx-2-5-stubelius-v1-pack`, version 1.0.2, by Stubelius (model) + michaeldune (pack). Model format: int8 ConvRot. Steps: 8 by default.

Stubelius Remix v1 for LTX 2.5: text to video and image to video with generated sound, for anime, 2.5D and stylized characters. Split out of the LTX 2.5 Stubelius pack, which carried the older beta 2 build and is now retired.

- **LTX 2.5 Stubelius v1 Anime (I2V, Mature)** `community--ltx-2-5-stubelius-v1-pack:stubelius-v1-ltx-25-anime-i2v` (video). Inputs: prompt (required), start or source picture (required), LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Animates a source image and generates its sound, for anime, 2.5D and stylized characters, using v1 of Stubelius Remix.
- **LTX 2.5 Stubelius v1 Anime (T2V, Mature)** `community--ltx-2-5-stubelius-v1-pack:stubelius-v1-ltx-25-anime-t2v` (video). Inputs: prompt (required), LoRAs. 3-20 s; sizes 480p, 720p, 1080p; from 8 GB VRAM.
  Text to video with generated sound for anime, 2.5D and stylized characters, using the sharper v1 of Stubelius Remix.

### MiniMax H3

Pack `minimax-h3-pack`, version 1.25.6, by SimpliGen.

Video with real sound, generated together. H3 writes the picture and the stereo audio in one pass, so dialogue, effects and music already match the action instead of being dubbed on afterwards.

- **MiniMax H3 Image to Video** `minimax-h3-pack:minimax-h3-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), audio (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Bring a still image to life, with stereo sound to match. Your image becomes the first frame. Add a last frame as well and the model animates from one to the other.
- **MiniMax H3 Reference to Video** `minimax-h3-pack:minimax-h3-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (optional), video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Carry a character and a look across into a new scene, with sound
- **MiniMax H3 Text to Video** `minimax-h3-pack:minimax-h3-t2v` (video). Inputs: prompt (required), audio (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound

### MiniMax H3 (10Eros Max 1.0)

Pack `community--minimax-h3-10eros-v1-pack`, version 1.0.3, by TenStrip. Model format: int8 ConvRot. Steps: 8 by default.

10Eros Max 1.0 for MiniMax H3: TenStrip's mix of beta5, beta7 and Sulphur 3 on a hybrid FL2VA base, turbo built in, 22.9 GB INT8 HQ. Text to video, image to video, reference to video and two 768p two-pass cards, on LCM at 8 steps. The author made it for explicit animation and suggests plain H3 for anything else.

- **MiniMax H3 Image to Video (10Eros Max 1.0)** `community--minimax-h3-10eros-v1-pack:minimax-h3-10eros-v1-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video on 10Eros Max 1.0.
- **MiniMax H3 Image to Video 768p Two-Pass (10Eros Max 1.0)** `community--minimax-h3-10eros-v1-pack:minimax-h3-10eros-v1-twopass-i2v` (video). Inputs: prompt (required), 1 pictures: First frame, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video at 768p in two passes on 10Eros Max 1.0. A smaller first pass is upscaled and refined at your chosen size; the default is 1344x768.
- **MiniMax H3 Reference to Video (10Eros Max 1.0)** `community--minimax-h3-10eros-v1-pack:minimax-h3-10eros-v1-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video on 10Eros Max 1.0.
- **MiniMax H3 Text to Video (10Eros Max 1.0)** `community--minimax-h3-10eros-v1-pack:minimax-h3-10eros-v1-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video on 10Eros Max 1.0.
- **MiniMax H3 Text to Video 768p Two-Pass (10Eros Max 1.0)** `community--minimax-h3-10eros-v1-pack:minimax-h3-10eros-v1-twopass-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video at 768p in two passes on 10Eros Max 1.0. A smaller first pass is upscaled and refined at your chosen size; the default is 1344x768.

### MiniMax H3 (10Eros Max beta5)

Pack `community--minimax-h3-10eros-beta5-pack`, version 1.1.8, by TenStrip. Model format: int8 ConvRot. Steps: 20 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on TenStrip's 10Eros Max beta5, the current release of the finetune (the author calls beta5 the only functional build; betas 3 and 4 are withdrawn).

- **MiniMax H3 Image to Video (10Eros Max beta5)** `community--minimax-h3-10eros-beta5-pack:minimax-h3-10eros-beta5-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on 10Eros Max beta5, which the author calls the only functional build of this release line. It runs the same way as the stock H3 preset, so the checkpoint is the only difference.
- **MiniMax H3 Reference to Video (10Eros Max beta5)** `community--minimax-h3-10eros-beta5-pack:minimax-h3-10eros-beta5-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on 10Eros Max beta5, which the author calls the only functional build of this release line.
- **MiniMax H3 Text to Video (10Eros Max beta5)** `community--minimax-h3-10eros-beta5-pack:minimax-h3-10eros-beta5-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on 10Eros Max beta5, which the author calls the only functional build of this release line. It runs the same way as the stock H3 preset, so the checkpoint is the only difference.

### MiniMax H3 (10Eros Max beta5, Turbo)

Pack `community--minimax-h3-10eros-beta5-turbo-pack`, version 1.2.9, by TenStrip. Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on TenStrip's 10Eros Max beta5 TURBO-hybrid: the same beta5 hybrid checkpoint with the turbo delta baked into the weights, so it runs at 8 steps with no Turbo LoRA to download or hold in memory (the author's figure: 4.2 GB saved against loading the LoRAs).

- **MiniMax H3 Character PV (10Eros Max beta5 Turbo)** `community--minimax-h3-10eros-beta5-turbo-pack:minimax-h3-10eros-beta5-turbo-character-pv` (video). Inputs: see list_capabilities after install.
  Turns one character design sheet into a 15-second, 13-shot reveal trailer with five kinetic typography cards, native music and a name-and-title card at the end.
- **MiniMax H3 Image to Video (10Eros Max beta5, Turbo)** `community--minimax-h3-10eros-beta5-turbo-pack:minimax-h3-10eros-beta5-turbo-i2v` (video). Inputs: see list_capabilities after install.
  Image to video in 8 steps on 10Eros Max beta5 with the turbo built into the checkpoint, so there is no Turbo LoRA to download or hold in memory.
- **MiniMax H3 Reference to Video (10Eros Max beta5, Turbo)** `community--minimax-h3-10eros-beta5-turbo-pack:minimax-h3-10eros-beta5-turbo-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video in 8 steps on 10Eros Max beta5 with the turbo built into the checkpoint, so there is no Turbo LoRA to download or hold in memory.
- **MiniMax H3 Text to Video (10Eros Max beta5, Turbo)** `community--minimax-h3-10eros-beta5-turbo-pack:minimax-h3-10eros-beta5-turbo-t2v` (video). Inputs: see list_capabilities after install.
  Text to video in 8 steps on 10Eros Max beta5 with the turbo built into the checkpoint, so there is no Turbo LoRA to download or hold in memory.

### MiniMax H3 (10Eros Max beta6)

Pack `community--minimax-h3-10eros-beta6-pack`, version 1.1.6, by TenStrip. Model format: int8 ConvRot. Steps: 10 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on TenStrip's 10Eros Max beta6 8-step TURBO: a mostly-reference hybrid with a custom turbo built into the weights. The author describes it as a slow 8 to 12 step model meant to look and sound like FastH3 v2. One 21.7 GB INT8 file, no Turbo LoRA to download or hold in memory.

- **MiniMax H3 Image to Video (10Eros Max beta6)** `community--minimax-h3-10eros-beta6-pack:minimax-h3-10eros-beta6-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on 10Eros Max beta6, with the turbo built into the checkpoint, so there is no LoRA to download or hold in memory.
- **MiniMax H3 Reference to Video (10Eros Max beta6)** `community--minimax-h3-10eros-beta6-pack:minimax-h3-10eros-beta6-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on 10Eros Max beta6, with the turbo built into the checkpoint, so there is no LoRA to download or hold in memory. The author built beta6 as a mostly-reference model.
- **MiniMax H3 Text to Video (10Eros Max beta6)** `community--minimax-h3-10eros-beta6-pack:minimax-h3-10eros-beta6-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on 10Eros Max beta6, with the turbo built into the checkpoint, so there is no LoRA to download or hold in memory.

### MiniMax H3 (10Eros Max beta7 fix1)

Pack `community--minimax-h3-10eros-beta7-fix1-pack`, version 1.0.8, by TenStrip. Model format: int8 ConvRot. Steps: 8 by default.

10Eros Max beta7 fix1 for MiniMax H3: text to video, image to video, reference to video and two 768p two-pass cards. The author's fix1 rebuild corrects the Omni adaln projection, the pdd heads and the final layer, alpha-mixed back toward the earlier beta7. This supersedes the original beta7 pack, which is deprecated and will be withdrawn.

- **MiniMax H3 Image to Video (10Eros Max beta7 fix1)** `community--minimax-h3-10eros-beta7-fix1-pack:minimax-h3-10eros-beta7-fix1-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video on 10Eros Max beta7, with the turbo built into the checkpoint, so there is no LoRA to load. A five-second 480p shot takes about 83 seconds on a 12 GB card in the app.
- **MiniMax H3 Image to Video 768p Two-Pass (10Eros Max beta7 fix1)** `community--minimax-h3-10eros-beta7-fix1-pack:minimax-h3-10eros-beta7-fix1-twopass-i2v` (video). Inputs: prompt (required), 1 pictures: First frame, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video at 768p in two passes on 10Eros Max beta7, with the turbo built into the checkpoint, so there is no LoRA to load.
- **MiniMax H3 Reference to Video (10Eros Max beta7 fix1)** `community--minimax-h3-10eros-beta7-fix1-pack:minimax-h3-10eros-beta7-fix1-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video on 10Eros Max beta7, with the turbo built into the checkpoint, so there is no LoRA to load. A five-second 480p shot takes about 84 seconds on a 12 GB card in the app.
- **MiniMax H3 Text to Video (10Eros Max beta7 fix1)** `community--minimax-h3-10eros-beta7-fix1-pack:minimax-h3-10eros-beta7-fix1-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video on 10Eros Max beta7, with the turbo built into the checkpoint, so there is no LoRA to load. A five-second 480p shot takes about 80 seconds on a 12 GB card in the app.
- **MiniMax H3 Text to Video 768p Two-Pass (10Eros Max beta7 fix1)** `community--minimax-h3-10eros-beta7-fix1-pack:minimax-h3-10eros-beta7-fix1-twopass-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video at 768p in two passes on 10Eros Max beta7, with the turbo built into the checkpoint, so there is no LoRA to load.

### MiniMax H3 (10Eros Max)

Pack `community--minimax-h3-10eros-pack`, version 2.1.7, by DmitryDB. Model format: int8 ConvRot. Steps: 20 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on the 10Eros Max finetune, INT8 ConvRot build for RTX 30/40. Non-pruned weights: faster than the stock base despite being larger, because fewer layers need per-step dequantisation. Text-to-video, image-to-video and reference-to-video, all on one model file. The Turbo variants moved to their own pack, MiniMax H3 (10Eros Max, Turbo).

- **MiniMax H3 Image to Video (10Eros Max)** `community--minimax-h3-10eros-pack:minimax-h3-10eros-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on the 10Eros Max finetune of MiniMax H3. Your picture is the first frame, and you can add a last frame.
- **MiniMax H3 Reference to Video (10Eros Max)** `community--minimax-h3-10eros-pack:minimax-h3-10eros-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on the 10Eros Max finetune of MiniMax H3. Add up to nine reference pictures. It runs the same way as the stock H3 preset, so the model is the only difference.
- **MiniMax H3 Text to Video (10Eros Max)** `community--minimax-h3-10eros-pack:minimax-h3-10eros-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on the 10Eros Max finetune of MiniMax H3. It runs the same way as the stock H3 preset, so the model is the only difference.

### MiniMax H3 (10Eros Max, Turbo)

Pack `community--minimax-h3-10eros-turbo-pack`, version 1.1.6, by DmitryDB. Model format: int8 ConvRot. Steps: 6 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on the 10Eros Max finetune with larryvrh's Turbo LoRA: six steps instead of twenty. Text-to-video, image-to-video and reference-to-video. Uses the same 10Eros Max weights as the plain pack, plus the Turbo LoRA - if you have the plain pack installed this costs one extra file.

- **MiniMax H3 Image to Video (10Eros Max + Turbo)** `community--minimax-h3-10eros-turbo-pack:minimax-h3-10eros-turbo-i2v` (video). Inputs: see list_capabilities after install.
  Animate a picture with sound on the 10Eros Max finetune, in six steps instead of twenty. Your picture is the first frame; an optional second picture is the last frame.
- **MiniMax H3 Reference to Video (10Eros Max + Turbo)** `community--minimax-h3-10eros-turbo-pack:minimax-h3-10eros-turbo-r2v` (video). Inputs: see list_capabilities after install.
  Make video with sound from up to nine reference pictures on the 10Eros Max finetune, in six steps instead of twenty.
- **MiniMax H3 Text to Video (10Eros Max + Turbo)** `community--minimax-h3-10eros-turbo-pack:minimax-h3-10eros-turbo-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with sound on the 10Eros Max finetune, in six steps instead of twenty.

### MiniMax H3 (AnyFlow 2.0 4-Step)

Pack `community--minimax-h3-anyflow2-pack`, version 1.0.1, by NVIDIA (AnyFlow 2.0 LoRA and ComfyUI nodes). Model format: int8 ConvRot. Steps: 4 by default.

NVIDIA's AnyFlow 2.0 four-step distillation of MiniMax H3, on the standard H3 FL2VA weights. One text to video card. Of our fast text-to-video cards it is the sharpest, close to Pika Flex in about three quarters of the time; pi-H3 is faster but softer.

- **MiniMax H3 Text to Video (AnyFlow 2.0 4-Step)** `community--minimax-h3-anyflow2-pack:minimax-h3-anyflow2-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound in four sampling steps, using NVIDIA's AnyFlow 2.0 distillation of MiniMax H3.

### MiniMax H3 (Character Swap)

Pack `community--minimax-h3-character-swap-pack`, version 1.3.4, by akatz-ai + UntMods (LoRAs) + lightx2v (Turbo LoRAs) + michaeldune (cards). Model format: int8 ConvRot. Steps: 8 by default.

Two cards for changing who is in an existing clip with MiniMax H3. Character Swap (akatz-ai's LoRA) replaces one chosen person with your character, face, hair and clothes, and leaves everyone else in the shot alone. Head Swap (UntMods' LoRA) gives someone a new face and hair from a head picture and keeps their clothes, props and pose.

- **MiniMax H3 Character Swap** `community--minimax-h3-character-swap-pack:minimax-h3-character-swap` (video). Inputs: prompt (required), 1 pictures: Character, video, LoRAs. 5-15 s; sizes 480p; from 12 GB VRAM.
  Swap one person in an existing clip for your own character, and leave everyone else in the shot alone. The camera, background, motion and the other people stay, and the clip keeps its own soundtrack.
- **MiniMax H3 Head Swap** `community--minimax-h3-character-swap-pack:minimax-h3-head-swap` (video). Inputs: prompt, 1 pictures: Head, video, LoRAs. 5-15 s; sizes 480p; from 12 GB VRAM.
  Put a new head on someone in a clip: a new face and hair, and everything else stays.

### MiniMax H3 (Clip Chaining)

Pack `community--minimax-h3-chain-pack`, version 1.2.5, by NikoDemon80 + seitanism (Motion Context), Comfy-Org (Add Guide). Model format: int8 ConvRot. Steps: 20 by default.

Continue an existing MiniMax H3 clip into a longer one with the motion, camera and sound carried across the cut. Drop the clip to continue into Reference Video 1 and describe what happens next.

- **MiniMax H3 Continue Clip (Add Guide)** `community--minimax-h3-chain-pack:minimax-h3-chain-guide` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Continues an existing MiniMax H3 clip into a new one, with the motion, camera and timing carried across the cut.
- **MiniMax H3 Continue Clip (Motion Context)** `community--minimax-h3-chain-pack:minimax-h3-chain-motion` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Continues an existing MiniMax H3 clip into a new one, with the motion, camera, timing and soundtrack carried across the cut.
- **MiniMax H3 Two-Shot Director (one render)** `community--minimax-h3-chain-pack:minimax-h3-director-two-shot` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Makes two connected shots in one render, so you get a single file with the join already made and no clip to feed back in. It uses AIMixer's MiniMax H3 Director.

### MiniMax H3 (DaSiWa GXS v5)

Pack `community--minimax-h3-dasiwa-v5-pack`, version 1.0.6, by Darksidewalker. Model format: int8 ConvRot. Steps: 8 by default.

Darksidewalker's DaSiWa GXS v5 Turbo (2026-11-08), the fifth release of the drop-in int8 ConvRot finetune. The author describes it as a merge of DaSiWa v4, DaSiWa v5 and Singularity v2 with the Pika Flex HD Turbo distillation baked in. One checkpoint covers text, image and reference to video, with no Turbo LoRA and nothing to install.

- **MiniMax H3 Image to Video (DaSiWa GXS v5)** `community--minimax-h3-dasiwa-v5-pack:minimax-h3-dasiwa-v5-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Animate a picture with synchronised audio on DaSiWa GXS v5 Turbo. Your picture is the first frame; an optional second picture is the last frame.
- **MiniMax H3 Reference to Video (DaSiWa GXS v5)** `community--minimax-h3-dasiwa-v5-pack:minimax-h3-dasiwa-v5-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make video with synchronised audio from up to nine reference pictures on DaSiWa GXS v5 Turbo.
- **MiniMax H3 Text to Video (DaSiWa GXS v5)** `community--minimax-h3-dasiwa-v5-pack:minimax-h3-dasiwa-v5-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with synchronised audio.

### MiniMax H3 (DaSiWa Hybrid v2)

Pack `community--minimax-h3-dasiwa-v2-pack`, version 1.2.7, by Darksidewalker. Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Darksidewalker's DaSiWa Hybrid Turbo v2 (2026-09-11): the same drop-in int8 ConvRot finetune idea as the DaSiWa Hybrid pack, now built as the FL2VA weights with a baked-in REF2VA delta and a retuned distillation blend. One checkpoint covers text, image and reference to video, distillation baked in, no Turbo LoRA, nothing to install.

- **MiniMax H3 Image to Video (DaSiWa Hybrid v2)** `community--minimax-h3-dasiwa-v2-pack:minimax-h3-dasiwa-v2-i2v` (video). Inputs: see list_capabilities after install.
  Animate a picture with synchronised audio, eight steps by default. Your picture is the first frame; an optional second picture is the last frame.
- **MiniMax H3 Reference to Video (DaSiWa Hybrid v2)** `community--minimax-h3-dasiwa-v2-pack:minimax-h3-dasiwa-v2-r2v` (video). Inputs: see list_capabilities after install.
  Make video with synchronised audio from up to nine reference pictures, eight steps by default.
- **MiniMax H3 Text to Video (DaSiWa Hybrid v2)** `community--minimax-h3-dasiwa-v2-pack:minimax-h3-dasiwa-v2-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with synchronised audio, eight steps by default. This is DaSiWa's most natural-looking portrait: lower contrast and cleaner skin than the v1 pack, with no oily sheen.

### MiniMax H3 (DaSiWa Hybrid v3)

Pack `community--minimax-h3-dasiwa-v3-pack`, version 1.0.6, by Darksidewalker. Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Darksidewalker's DaSiWa Hybrid Turbo v3 (2026-10-01): the third release of the drop-in int8 ConvRot finetune, with what the author describes as a retuned distillation blend, better motion and more detail on anime and stylised subjects.

- **MiniMax H3 Image to Video (DaSiWa Hybrid v3)** `community--minimax-h3-dasiwa-v3-pack:minimax-h3-dasiwa-v3-i2v` (video). Inputs: see list_capabilities after install.
  Animate a picture with synchronised audio, eight steps by default. Your picture is the first frame; an optional second picture is the last frame.
- **MiniMax H3 Reference to Video (DaSiWa Hybrid v3)** `community--minimax-h3-dasiwa-v3-pack:minimax-h3-dasiwa-v3-r2v` (video). Inputs: see list_capabilities after install.
  Make video with synchronised audio from up to nine reference pictures, eight steps by default. Every identity held on a solo reference, a two-person shot and a person-plus-location set.
- **MiniMax H3 Text to Video (DaSiWa Hybrid v3)** `community--minimax-h3-dasiwa-v3-pack:minimax-h3-dasiwa-v3-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with synchronised audio, eight steps by default. This is an option beside DaSiWa v2, not a replacement. It runs at the same speed.

### MiniMax H3 (DaSiWa Hybrid v4)

Pack `community--minimax-h3-dasiwa-v4-pack`, version 1.0.5, by Darksidewalker. Model format: int8 ConvRot. Steps: 4 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Darksidewalker's DaSiWa Hybrid v4 Turbo (2026-10-09): the fourth release of the drop-in int8 ConvRot finetune, and a four-step distill again where v2 and v3 Turbo wanted eight. One checkpoint covers text, image and reference to video, distillation baked in, no Turbo LoRA, nothing to install. WHY A FOURTH DASIWA PACK.

- **MiniMax H3 Image to Video (DaSiWa Hybrid v4)** `community--minimax-h3-dasiwa-v4-pack:minimax-h3-dasiwa-v4-i2v` (video). Inputs: see list_capabilities after install.
  Animate a picture with synchronised audio, four steps by default. Your picture is the first frame; an optional second picture is the last frame.
- **MiniMax H3 Reference to Video (DaSiWa Hybrid v4)** `community--minimax-h3-dasiwa-v4-pack:minimax-h3-dasiwa-v4-r2v` (video). Inputs: see list_capabilities after install.
  Make video with synchronised audio from up to nine reference pictures, four steps by default. Every identity held on a solo reference, a two-person shot and a person-plus-location set.
- **MiniMax H3 Text to Video (DaSiWa Hybrid v4)** `community--minimax-h3-dasiwa-v4-pack:minimax-h3-dasiwa-v4-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with synchronised audio, four steps by default. About 40% faster than the v3 pack, roughly 45 s per five-second shot at 480p on a 12 GB card with faster attention on.

### MiniMax H3 (DaSiWa Hybrid)

Pack `community--minimax-h3-dasiwa-pack`, version 1.3.7, by Darksidewalker. Model format: int8 ConvRot. Steps: 4 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

The fast MiniMax H3 pack. Darksidewalker's DaSiWa Hybrid 4Turbo is a finetune of the pruned int8 ConvRot weights with the distillation baked in, so it runs at four steps with no Turbo LoRA and nothing to install beyond what SimpliGen already ships — unlike the other H3 packs, which need the ComfyUI-MiniMax-H3-Turbo node cloned in by hand.

- **MiniMax H3 Character PV (DaSiWa Hybrid)** `community--minimax-h3-dasiwa-pack:minimax-h3-dasiwa-character-pv` (video). Inputs: see list_capabilities after install.
  Makes a 15-second, 13-shot character-reveal trailer from one reference image, with five kinetic typography cards, native music and a name-and-title card at the end.
- **MiniMax H3 Image to Video (DaSiWa Hybrid)** `community--minimax-h3-dasiwa-pack:minimax-h3-dasiwa-i2v` (video). Inputs: see list_capabilities after install.
  Animate a picture with synchronised audio in four steps. Your picture is the first frame; an optional second picture is the last frame. It holds the face from your picture.
- **MiniMax H3 Reference to Video (DaSiWa Hybrid)** `community--minimax-h3-dasiwa-pack:minimax-h3-dasiwa-r2v` (video). Inputs: see list_capabilities after install.
  Make video with synchronised audio from up to nine reference pictures, in four steps. Tested on five-person band wides, three-person shots with backing vocals, and over-the-shoulder two-shots.
- **MiniMax H3 Text to Video (DaSiWa Hybrid)** `community--minimax-h3-dasiwa-pack:minimax-h3-dasiwa-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with synchronised audio in four steps. One checkpoint covers every card in this pack, with no Turbo LoRA and nothing else to install.

### MiniMax H3 (Face Refine)

Pack `community--minimax-h3-face-refine-pack`, version 1.0.0, by drozbay + CSWRY + ylchen333 + amao2001. Model format: int8 ConvRot. Steps: 8.

Fix a small or smeared face in a finished MiniMax H3 clip. SAM 3.1 finds and tracks the face, drozbay's MaskVidExperiments cuts a steady square around it and scales it to about 512 px, and H3 redraws only the masked face at full denoise while the clip's own audio is locked in the latent, so the mouth follows the soundtrack.

- **MiniMax H3 Face Refine (masked + VOSR2)** `community--minimax-h3-face-refine-pack:minimax-h3-face-refine-masked` (video). Inputs: prompt, 1 pictures: Face, video. 5-10 s; sizes Source size (tier ignored); from 12 GB VRAM.
  Fixes one small or blurry face in a clip you already made. Only the face is redrawn. Hair, body, background and the soundtrack stay as they were, and the mouth follows the clip's own audio.

### MiniMax H3 (FastH3 8-Step V2)

Pack `community--minimax-h3-fasth3-pack`, version 1.2.8, by FastVideo (hao-ai-lab); Comfy-Org repack. Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

FastVideo's FastH3 8-Step V2: a data-free DMD2 distillation of MiniMax H3 trained with VSA block-sparse attention at 80% sparsity, so it generates video and stereo audio in eight transformer forwards with no classifier-free guidance.

- **MiniMax H3 Image to Video (FastH3 8-Step V2)** `community--minimax-h3-fasth3-pack:minimax-h3-fasth3-i2v` (video). Inputs: see list_capabilities after install.
  Your picture is the first frame; add a last frame and it animates between them, with stereo sound, on FastVideo's eight-step distilled H3 model.
- **MiniMax H3 Image to Video (FastH3 Trim 8-Step)** `community--minimax-h3-fasth3-pack:minimax-h3-fasth3-trim-i2v` (video). Inputs: see list_capabilities after install.
  Your picture is the first frame; add a last frame and it animates between them, with stereo sound, on FastVideo's experimental Trim model, a lighter FastH3 with 42 of H3's 50 blocks.
- **MiniMax H3 Text to Video (FastH3 8-Step V2)** `community--minimax-h3-fasth3-pack:minimax-h3-fasth3-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with matching stereo sound from FastVideo's eight-step distilled H3 model. About 80 s per five-second shot at 480p on a 12 GB card.
- **MiniMax H3 Text to Video (FastH3 Trim 8-Step)** `community--minimax-h3-fasth3-pack:minimax-h3-fasth3-trim-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on FastVideo's experimental Trim model, a lighter FastH3 with 42 of H3's 50 blocks.

### MiniMax H3 (FastH3 Omni)

Pack `community--minimax-h3-fasth3-omni-pack`, version 1.1.6, by FastVideo + Nuva Lab. Model format: int8 ConvRot. Steps: 8 by default.

FastVideo's FastH3 Omni (released 2026-10-20, co-developed with Nuva Lab): an eight-step MiniMax H3 distill built for references, taking up to nine pictures, three clips and three audio files per shot. One card, reference to video. WHY.

- **MiniMax H3 Reference to Video (FastH3 Omni)** `community--minimax-h3-fasth3-omni-pack:minimax-h3-fasth3-omni-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native); from 12 GB VRAM.
  Reference to video on an eight-step model built for references: up to nine pictures, three clips and three audio files per shot.
- **MiniMax H3 Reference to Video (FastH3 Omni, Sparse)** `community--minimax-h3-fasth3-omni-pack:minimax-h3-fasth3-omni-r2v-vsa` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native); from 12 GB VRAM.
  The FastH3 Omni reference card with FastVideo's own sparse attention switched on, the way the model was trained to run. There is no extra download.

### MiniMax H3 (Heptagram Turbo)

Pack `community--minimax-h3-heptagram-turbo-pack`, version 1.1.6, by eatyet. Model format: int8 ConvRot. Steps: 8 by default.

MiniMax H3 on eatyet's Heptagram Turbo v1.0: by the author's description a merge of several community H3 checkpoints with LoRA fine-tuning and the TaoMate and HyperFlow speed LoRAs built in. One 21.0 GB file from Civitai, no Turbo LoRA.

- **MiniMax H3 Image to Video (Heptagram Turbo)** `community--minimax-h3-heptagram-turbo-pack:minimax-h3-heptagram-turbo-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video on eatyet's Heptagram Turbo v1.0, a merged checkpoint with the speed LoRAs built in, so there is no second file.
- **MiniMax H3 Reference to Video (Heptagram Turbo)** `community--minimax-h3-heptagram-turbo-pack:minimax-h3-heptagram-turbo-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video on eatyet's Heptagram Turbo v1.0, a merged checkpoint with the speed LoRAs built in, so there is no second file. Supply one to three pictures of the same person.
- **MiniMax H3 Text to Video (Heptagram Turbo)** `community--minimax-h3-heptagram-turbo-pack:minimax-h3-heptagram-turbo-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video on eatyet's Heptagram Turbo v1.0, a merged checkpoint with the speed LoRAs built in, so there is no second file. It runs at the author's settings.

### MiniMax H3 (Heptagram v2 Entropy)

Pack `community--minimax-h3-heptagram-v2-pack`, version 1.0.9, by eatyet. Model format: int8 ConvRot. Steps: 8 by default.

MiniMax H3 on eatyet's Heptagram v2 Entropy preview: a merged checkpoint with the TaoMate and HyperFlow speed LoRAs built in, one 19.5 GB file with no LoRA to load. Text, image and reference cards at eight steps. It is a preview, and the author says v2's final form depends on community feedback.

- **MiniMax H3 Image to Video (Heptagram v2)** `community--minimax-h3-heptagram-v2-pack:minimax-h3-heptagram-v2-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video on eatyet's Heptagram v2 Entropy preview, a merged checkpoint with the TaoMate and HyperFlow speed LoRAs built in, so there is no second file.
- **MiniMax H3 Reference to Video (Heptagram v2)** `community--minimax-h3-heptagram-v2-pack:minimax-h3-heptagram-v2-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video on eatyet's Heptagram v2 Entropy preview, a merged checkpoint with the TaoMate and HyperFlow speed LoRAs built in, so there is no second file.
- **MiniMax H3 Text to Video (Heptagram v2)** `community--minimax-h3-heptagram-v2-pack:minimax-h3-heptagram-v2-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video on eatyet's Heptagram v2 Entropy preview, a merged checkpoint with the TaoMate and HyperFlow speed LoRAs built in, so there is no second file.

### MiniMax H3 (Hybrid DMAD PDMD)

Pack `community--minimax-h3-hybrid-dmad-pdmd-pack`, version 1.0.6, by OliviaRossi (merge); Zhengming Yu et al. (DMAD), Zimo Wang et al. and Iwannapose (PDMD). Model format: int8 ConvRot. Steps: 8 by default.

OliviaRossi's MiniMax H3 Hybrid DMAD PDMD (2026-11-03): a merge of MiniMax H3's two base models, FL2VA for the look and Ref2VA for following references, with the DMAD and PDMD distillations built in. Text, image and reference to video from one 18.9 GB int8 ConvRot file, with no LoRA to load and nothing to install.

- **MiniMax H3 Image to Video (Hybrid DMAD PDMD)** `community--minimax-h3-hybrid-dmad-pdmd-pack:minimax-h3-hybrid-dmad-pdmd-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Animate a picture with synchronised audio on OliviaRossi's Hybrid DMAD PDMD, a merge of MiniMax H3's two base models with the distillation built in.
- **MiniMax H3 Reference to Video (Hybrid DMAD PDMD)** `community--minimax-h3-hybrid-dmad-pdmd-pack:minimax-h3-hybrid-dmad-pdmd-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make video with synchronised audio from up to nine reference pictures on OliviaRossi's Hybrid DMAD PDMD, a merge of MiniMax H3's two base models with the distillation built in.
- **MiniMax H3 Text to Video (Hybrid DMAD PDMD)** `community--minimax-h3-hybrid-dmad-pdmd-pack:minimax-h3-hybrid-dmad-pdmd-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with synchronised audio.

### MiniMax H3 (HyperFlow 8-Step)

Pack `community--minimax-h3-hyperflow-pack`, version 1.0.6, by Video Rebirth (HyperFlow); drbaph (ComfyUI conversion). Model format: int8 ConvRot. Steps: 8 by default.

Video Rebirth's HyperFlow 8-step distill for MiniMax H3, as a plain LoRA on the standard pruned FL2VA weights: eight sampling steps on HyperFlow's own fixed schedule, no classifier-free guidance, Euler, core ComfyUI nodes only. WHAT IT IS FOR. A steadier eight-step option.

- **MiniMax H3 Image to Video (HyperFlow 8-Step)** `community--minimax-h3-hyperflow-pack:minimax-h3-hyperflow-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Bring a picture to life with matching sound in eight steps, as a steadier option among the eight-step cards. Reference Image 1 is the first frame; an optional second picture is the last frame.
- **MiniMax H3 Text to Video (HyperFlow 8-Step)** `community--minimax-h3-hyperflow-pack:minimax-h3-hyperflow-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching sound in eight steps, as a steadier option among the eight-step cards. About 90-96 s for 5 s at 480p on a 12 GB card, the same as PDD Acc 8-Step.

### MiniMax H3 (Low VRAM)

Pack `minimax-h3-gguf-pack`, version 1.3.7, by SimpliGen.

MiniMax H3 in compressed GGUF form, for graphics cards that cannot hold the standard pack. Generates video with real sound, same as the standard pack, but the model is smaller so far less of it has to be streamed from system memory. Slower per step than the standard pack on a card that already fits it.

- **MiniMax H3 Image to Video** `minimax-h3-gguf-pack:minimax-h3-gguf-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Bring a still image to life, with stereo sound to match. Your image becomes the first frame. Add a last frame as well and the model animates from one to the other.
- **MiniMax H3 Reference to Video** `minimax-h3-gguf-pack:minimax-h3-gguf-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (optional), video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Carry a character and a look across into a new scene, with sound
- **MiniMax H3 Text to Video** `minimax-h3-gguf-pack:minimax-h3-gguf-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound

### MiniMax H3 (PDD Acc 8-Step)

Pack `community--minimax-h3-pdd-acc-pack`, version 1.1.7, by alibaba-pai + Jalen-Brunson. Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Alibaba's OFFICIAL 8-step acceleration LoRA for MiniMax H3, trained with Parallel Decoding Distillation (PDD, Shaul et al. 2026). Guidance is distilled in, so this runs CFG-free at 8 sampler steps instead of the official 20.

- **MiniMax H3 Image to Video (PDD Acc 8-Step)** `community--minimax-h3-pdd-acc-pack:minimax-h3-pdd-acc-i2v` (video). Inputs: see list_capabilities after install.
  Bring a still image to life with matching stereo sound in eight steps, using Alibaba's official acceleration LoRA. Your picture is the first frame.
- **MiniMax H3 Reference to Video (PDD Acc 8-Step)** `community--minimax-h3-pdd-acc-pack:minimax-h3-pdd-acc-r2v` (video). Inputs: see list_capabilities after install.
  Supply reference images or sound to steer the cast, style and audio of a generated shot, in eight steps with Alibaba's official acceleration LoRA. You can give up to nine references.
- **MiniMax H3 Text to Video (PDD Acc 8-Step)** `community--minimax-h3-pdd-acc-pack:minimax-h3-pdd-acc-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with matching stereo sound in eight steps, using Alibaba's official acceleration LoRA. A five-second 480p shot takes about 1 3/4 minutes on a 12 GB card.

### MiniMax H3 (pi-H3 2-Step)

Pack `community--minimax-h3-pi-pack`, version 1.2.1, by Lakonik (pi-H3 adapters and ComfyUI-piFlow). Model format: int8 ConvRot. Steps: 2 by default.

Lakonik's pi-H3, a two-step pi-Flow distillation of MiniMax H3 on the standard FL2VA weights. The last step produces the picture directly, so there is no video VAE decode. Text to video, image to video (first frame, optional last frame) and, since 1.1.0, reference to video on the standard REF2VA weights.

- **MiniMax H3 Image to Video (pi-H3 2-Step)** `community--minimax-h3-pi-pack:minimax-h3-pi-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Your picture is the first frame. Add a last frame and it animates between the two, with stereo sound, in two sampling steps. A five-second 480p shot took about 33 s on a 12 GB card in the app.
- **MiniMax H3 Reference to Video (pi-H3 2-Step)** `community--minimax-h3-pi-pack:minimax-h3-pi-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make video with matching stereo sound from up to nine reference pictures, clips or voices, in two sampling steps.
- **MiniMax H3 Text to Video (pi-H3 2-Step)** `community--minimax-h3-pi-pack:minimax-h3-pi-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound in two sampling steps. A five-second 480p shot took 31-33 s on a 12 GB card in the app, against 36.5 s for TaoMate 3-Step.

### MiniMax H3 (Pika H3 Flex 6-Step)

Pack `community--minimax-h3-pika-flex-pack`, version 1.1.3, by Pika Labs (adapters); LightX2V (Turbo Fusion); Comfy-Org (ComfyUI repack).

Pika Labs' Pika H3 Flex (released 2026-10-29): MiniMax H3 post-trained on video, audio and reference examples, distilled to six steps and refined with reward feedback.

- **MiniMax H3 Image to Video (Pika H3 Flex 6-Step)** `community--minimax-h3-pika-flex-pack:minimax-h3-pika-flex-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Your picture is the first frame. Add a last frame and the video animates between the two, with stereo sound, in six steps. A five-second 480p shot takes about 1.5 minutes on a 12 GB card.
- **MiniMax H3 Reference to Video (Pika H3 Flex 6-Step)** `community--minimax-h3-pika-flex-pack:minimax-h3-pika-flex-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Steers the people, props, places and voices of a shot with up to nine reference pictures, three reference clips and three sounds, generated in six steps.
- **MiniMax H3 Reference to Video (Turbo Fusion 4-Step)** `community--minimax-h3-pika-flex-pack:minimax-h3-turbo-fusion-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Steers the people, props, places and voices of a shot with up to nine reference pictures, three reference clips and three sounds, in four steps.
- **MiniMax H3 Text to Video (Pika H3 Flex 6-Step)** `community--minimax-h3-pika-flex-pack:minimax-h3-pika-flex-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound in six steps. A five-second shot takes about 1.5 minutes at 480p and about 4 minutes at 768p on a 12 GB card.

### MiniMax H3 (PinkCherry v1.8 Hybrid)

Pack `community--minimax-h3-pinkcherry-v18-pack`, version 1.1.5, by SexGod1979. Model format: int8 ConvRot. Steps: 30 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on SexGod1979's PinkCherry v1.8 Hybrid: an adult fine-tune (the author publishes its explicit training captions), INT8, 21.1 GB, Apache-2.0. This card runs the author's full-step setting with no turbo LoRA: euler / simple, 30 steps. It is slow: about 19 minutes for a 15-second clip at 480p on a 12 GB card.

- **MiniMax H3 Image to Video (PinkCherry v1.8 Hybrid)** `community--minimax-h3-pinkcherry-v18-pack:minimax-h3-pinkcherry-v18-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on SexGod1979's PinkCherry v1.8 Hybrid, an adult fine-tune, at the author's full 30-step setting with no turbo LoRA. The author publishes its training captions and they are explicit.
- **MiniMax H3 Reference to Video (PinkCherry v1.8 Hybrid)** `community--minimax-h3-pinkcherry-v18-pack:minimax-h3-pinkcherry-v18-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on SexGod1979's PinkCherry v1.8 Hybrid, an adult fine-tune, at the author's full 30-step setting with no turbo LoRA.
- **MiniMax H3 Text to Video (PinkCherry v1.8 Hybrid)** `community--minimax-h3-pinkcherry-v18-pack:minimax-h3-pinkcherry-v18-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on SexGod1979's PinkCherry v1.8 Hybrid, an adult fine-tune, at the author's full 30-step setting with no turbo LoRA. The author publishes its training captions and they are explicit.

### MiniMax H3 (PRISM DMAD PDMD int8)

Pack `community--minimax-h3-prism-dmad-pdmd-int8-pack`, version 1.0.2, by OliviaRossi (merge of Singularity v2 and 10Eros Max); Zhengming Yu et al. (DMAD), Zimo Wang et al. and Iwannapose (PDMD). Model format: int8 ConvRot. Steps: 8 by default.

OliviaRossi's PRISM DMAD PDMD in its full-size int8 file (18.9 GB): the same merge and the same cards as the PRISM DMAD PDMD pack, which ships her smaller W6A8 file. Her PRISM merge of Singularity v2 and 10Eros Max, with the DMAD and PDMD distillations built in.

- **MiniMax H3 Image to Video (PRISM DMAD PDMD int8)** `community--minimax-h3-prism-dmad-pdmd-int8-pack:minimax-h3-prism-dmad-pdmd-int8-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Animate a picture with synchronised audio on OliviaRossi's PRISM DMAD PDMD in its full-size int8 file, a merge of Singularity v2 and 10Eros Max with the distillation built in.
- **MiniMax H3 Reference to Video (PRISM DMAD PDMD int8)** `community--minimax-h3-prism-dmad-pdmd-int8-pack:minimax-h3-prism-dmad-pdmd-int8-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make video with synchronised audio from up to nine reference pictures on OliviaRossi's PRISM DMAD PDMD in its full-size int8 file, a merge of Singularity v2 and 10Eros Max with the distillation built...
- **MiniMax H3 Text to Video (PRISM DMAD PDMD int8)** `community--minimax-h3-prism-dmad-pdmd-int8-pack:minimax-h3-prism-dmad-pdmd-int8-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with synchronised audio.

### MiniMax H3 (PRISM DMAD PDMD)

Pack `community--minimax-h3-prism-dmad-pdmd-pack`, version 1.0.2, by OliviaRossi (merge of Singularity v2 and 10Eros Max); Zhengming Yu et al. (DMAD), Zimo Wang et al. and Iwannapose (PDMD). Model format: w6a8 (6-bit weights, group size 32) with ConvRot. Steps: 8 by default.

OliviaRossi's PRISM DMAD PDMD: her PRISM merge of Singularity v2 and 10Eros Max, with the DMAD and PDMD distillations built in. Text, image and reference to video from one 14.8 GB file, the author's smaller W6A8 version, with no LoRA to load and nothing to install. It downloads from Hugging Face, so no Civitai key is needed.

- **MiniMax H3 Image to Video (PRISM DMAD PDMD)** `community--minimax-h3-prism-dmad-pdmd-pack:minimax-h3-prism-dmad-pdmd-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Animate a picture with synchronised audio on OliviaRossi's PRISM DMAD PDMD, a merge of Singularity v2 and 10Eros Max with the distillation built in.
- **MiniMax H3 Reference to Video (PRISM DMAD PDMD)** `community--minimax-h3-prism-dmad-pdmd-pack:minimax-h3-prism-dmad-pdmd-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make video with synchronised audio from up to nine reference pictures on OliviaRossi's PRISM DMAD PDMD, a merge of Singularity v2 and 10Eros Max with the distillation built in.
- **MiniMax H3 Text to Video (PRISM DMAD PDMD)** `community--minimax-h3-prism-dmad-pdmd-pack:minimax-h3-prism-dmad-pdmd-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with synchronised audio. This is OliviaRossi's PRISM DMAD PDMD: her merge of Singularity v2 and 10Eros Max, with the DMAD and PDMD distillations built in.

### MiniMax H3 (PRISM Singularity v3)

Pack `community--minimax-h3-prism-singularity-v3-pack`, version 1.0.1, by OliviaRossi (PRISM merge of Singularity v3 and 10Eros Max). Model format: int8 ConvRot. Steps: 8 by default.

OliviaRossi's merge of Singularity v3 and 10Eros Max, with no speed-up built in. One 21 GB checkpoint runs text, image and reference to video at eight steps, with the same settings as our PRISM pack. Brighter than Singularity v3 and about a third quicker, with calmer action. The PRISM pack, made from Singularity v2, is unchanged.

- **MiniMax H3 Image to Video (PRISM Singularity v3)** `community--minimax-h3-prism-singularity-v3-pack:minimax-h3-prism-singularity-v3-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video with sound, on a merge of Singularity v3 and 10Eros Max. Your picture is the first frame, and you can add a last frame.
- **MiniMax H3 Reference to Video (PRISM Singularity v3)** `community--minimax-h3-prism-singularity-v3-pack:minimax-h3-prism-singularity-v3-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video with sound, from up to nine pictures, on a merge of Singularity v3 and 10Eros Max.
- **MiniMax H3 Text to Video (PRISM Singularity v3)** `community--minimax-h3-prism-singularity-v3-pack:minimax-h3-prism-singularity-v3-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video with sound, on a merge of Singularity v3 and 10Eros Max. The picture is brighter than Singularity v3, with clear, natural skin.

### MiniMax H3 (PRISM)

Pack `community--minimax-h3-prism-pack`, version 1.0.2, by OliviaRossi (PRISM merge of Singularity v2 and 10Eros Max). Model format: int8 ConvRot. Steps: 8 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

OliviaRossi's PRISM merge of Singularity v2 and 10Eros Max, the plain merge without DMAD/PDMD or Pika built in (those are the PRISM DMAD PDMD and PRISM-PIKA packs). Realistic skin with no extra LoRA. Text, image and reference to video from one 18.9 GB file, with nothing to install. It downloads from Hugging Face, so no Civitai key is needed.

- **MiniMax H3 Image to Video (PRISM)** `community--minimax-h3-prism-pack:minimax-h3-prism-i2v` (video). Inputs: see list_capabilities after install.
  Animate a picture with synchronised audio on OliviaRossi's PRISM merge of Singularity v2 and 10Eros Max. Your picture is the first frame; an optional second picture sets the last frame.
- **MiniMax H3 Reference to Video (PRISM)** `community--minimax-h3-prism-pack:minimax-h3-prism-r2v` (video). Inputs: see list_capabilities after install.
  Make video with synchronised audio from up to nine reference pictures on OliviaRossi's PRISM merge of Singularity v2 and 10Eros Max.
- **MiniMax H3 Text to Video (PRISM)** `community--minimax-h3-prism-pack:minimax-h3-prism-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with synchronised audio. This is OliviaRossi's PRISM merge of Singularity v2 and 10Eros Max, with realistic skin built in.

### MiniMax H3 (PRISM-PIKA)

Pack `community--minimax-h3-prism-pika-pack`, version 1.0.10, by OliviaRossi (merge); WarmBloodAban, TenStrip, Pika Labs (source models). Model format: int8 ConvRot. Steps: 6 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 on OliviaRossi's PRISM-PIKA: Singularity v2 and 10Eros Max merged by the PRISM method, with Pika H3 Flex built in at 0.85. One 18.8 GB INT8 HQ file with no adapter to load. Text, image and reference cards on Pika Flex's six-step schedule, which is our choice because the author gives no settings.

- **MiniMax H3 Image to Video (PRISM-PIKA)** `community--minimax-h3-prism-pika-pack:minimax-h3-prism-pika-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on OliviaRossi's PRISM-PIKA, a merge of Singularity v2 and 10Eros Max with Pika H3 Flex built in at 0.85, so there is no adapter to load.
- **MiniMax H3 Reference to Video (PRISM-PIKA)** `community--minimax-h3-prism-pika-pack:minimax-h3-prism-pika-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on OliviaRossi's PRISM-PIKA, a merge of Singularity v2 and 10Eros Max with Pika H3 Flex built in at 0.85, so there is no adapter to load.
- **MiniMax H3 Text to Video (PRISM-PIKA)** `community--minimax-h3-prism-pika-pack:minimax-h3-prism-pika-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on OliviaRossi's PRISM-PIKA, a merge of Singularity v2 and 10Eros Max with Pika H3 Flex built in at 0.85, so there is no adapter to load.

### MiniMax H3 (Regenerate 1080p)

Pack `community--minimax-h3-regenerate-pack`, version 1.1.2, by NVIDIA (Open-H3-Regenerate-2K) + Kijai + LBH-123-AI. Model format: int8 ConvRot. Steps: 3 by default.

Regenerate a finished MiniMax H3 clip at 1080p with NVIDIA's Open-H3-Regenerate-2K refiner. Drop the clip in Reference Video 1 and paste the brief that made it.

- **MiniMax H3 Regenerate 1080p (Open-H3 refiner)** `community--minimax-h3-regenerate-pack:minimax-h3-regenerate-1080p` (video). Inputs: prompt (required), video, dialogue, LoRAs. 5-15 s; sizes 1080p; from 12 GB VRAM.
  Regenerates a finished H3 clip at 1080p with new fine detail in three steps, using NVIDIA's Open-H3-Regenerate-2K refiner. The source soundtrack is kept untouched.
- **MiniMax H3 Regenerate 1080p (tone-matched)** `community--minimax-h3-regenerate-pack:minimax-h3-regenerate-1080p-tonematch` (video). Inputs: prompt (required), video, dialogue, LoRAs. 5-15 s; sizes 1080p; from 12 GB VRAM.
  The same regenerate pass as the Regenerate 1080p card, with one step added at the end: the result's brightness and colour are matched back to your source clip.

### MiniMax H3 (Singularity v2)

Pack `community--minimax-h3-singularity-v2-pack`, version 1.2.2, by WarmBloodAban (AIGC-Singularity). Model format: int8 ConvRot. Steps: 20 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

WarmBloodAban's Singularity v2 (released 2026-10-23), the second version of the HDR merge-and-finetune of MiniMax H3 ref2va, as the pruned int8 build: the same 21 GB size, graphs and 20-step recipe as the v1.3 checkpoint in the Singularity pack, and one checkpoint for text, image and reference to video.

- **MiniMax H3 Image to Video (Singularity v2)** `community--minimax-h3-singularity-v2-pack:minimax-h3-singularity-v2-i2v` (video). Inputs: see list_capabilities after install.
  Image to video with more motion than Singularity v1.3. Your picture is the first frame, and you can add a last frame.
- **MiniMax H3 Reference to Video (Singularity v2 Facial Realism)** `community--minimax-h3-singularity-v2-pack:minimax-h3-singularity-v2-facial-realism-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on Singularity v2 with prithivMLmods' Facial Realism close-up LoRA built in.
- **MiniMax H3 Reference to Video (Singularity v2)** `community--minimax-h3-singularity-v2-pack:minimax-h3-singularity-v2-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video with more motion than Singularity v1.3, with up to nine references.
- **MiniMax H3 Text to Video (Singularity v2)** `community--minimax-h3-singularity-v2-pack:minimax-h3-singularity-v2-t2v` (video). Inputs: see list_capabilities after install.
  Text to video with more motion than Singularity v1.3. Moving shots such as a tracking cyclist or a sword duel come out livelier.

### MiniMax H3 (Singularity v3)

Pack `community--minimax-h3-singularity-v3-pack`, version 1.1.1, by DataifyResearch (Singularity). Model format: int8 ConvRot. Steps: 20 by default.

The third version of Singularity, a merge and finetune of MiniMax H3. One 21 GB checkpoint runs text, image and reference to video. Next to v2 on the same prompts and seeds it is brighter, shows more of the scene, and its sword fights use bigger moves; the amount of motion overall is about the same.

- **MiniMax H3 Image to Video (Singularity v3)** `community--minimax-h3-singularity-v3-pack:minimax-h3-singularity-v3-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), audio (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video with sound. Your picture is the first frame, and you can add a last frame.
- **MiniMax H3 Reference to Video (Singularity v3)** `community--minimax-h3-singularity-v3-pack:minimax-h3-singularity-v3-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (optional), video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video with sound, from up to nine pictures. People kept their faces and clothes in a walk, a café talk and a sword fight, and a short spoken line came out word for word.
- **MiniMax H3 Text to Video (Singularity v3)** `community--minimax-h3-singularity-v3-pack:minimax-h3-singularity-v3-t2v` (video). Inputs: prompt (required), audio (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video with sound. Brighter than Singularity v2: in our side-by-side clips a sunlit courtyard and a café both came out lighter, with more of the scene in frame.

### MiniMax H3 (Singularity)

Pack `community--minimax-h3-singularity-pack`, version 1.1.8, by WarmBloodAban (AIGC-Singularity). Model format: int8 ConvRot. Steps: 20 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

A community merge-and-finetune of MiniMax H3 ref2va by WarmBloodAban ('AIGC-Singularity'), trained on HDR footage with, per the author, three days of pruning and weight clean-up. What we could verify: sharper close-up faces and readable distant faces, at the cost of a darker, calmer image.

- **MiniMax H3 Image to Video (Singularity)** `community--minimax-h3-singularity-pack:minimax-h3-singularity-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on the Singularity checkpoint: sharper faces with a darker, calmer image than the official model. Your picture is the first frame, and you can add a last frame.
- **MiniMax H3 Reference to Video (Singularity)** `community--minimax-h3-singularity-pack:minimax-h3-singularity-r2v` (video). Inputs: see list_capabilities after install.
  Reference to video on the Singularity checkpoint, with up to nine references.
- **MiniMax H3 Text to Video (Singularity)** `community--minimax-h3-singularity-pack:minimax-h3-singularity-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on the Singularity checkpoint: sharper faces with a darker, calmer image than the official model.

### MiniMax H3 (Sol-Attn + EasyCache)

Pack `community--minimax-h3-solattn-pack`, version 1.4.5, by kijai. Model format: int8 ConvRot. Steps: 20 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 video using Sol-Attn (arXiv 2607.24027, training-free sparse attention) stacked with EasyCache (native ComfyUI step-skipping). Full 20 steps, no LoRA, no step reduction.

- **MiniMax H3 Image to Video (Sol-Attn + EasyCache)** `community--minimax-h3-solattn-pack:minimax-h3-solattn-i2v` (video). Inputs: see list_capabilities after install.
  Bring a still image to life with stereo sound to match, at the full 20 steps with no LoRA. Your image becomes the first frame. Add a last frame and the model animates from one to the other.
- **MiniMax H3 Reference to Video (Sol-Attn + EasyCache)** `community--minimax-h3-solattn-pack:minimax-h3-solattn-r2v` (video). Inputs: see list_capabilities after install.
  Carry a character and a look into a new scene, with sound.
- **MiniMax H3 Text to Video (Sol-Attn + EasyCache)** `community--minimax-h3-solattn-pack:minimax-h3-solattn-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with matching stereo sound, at the full 20 steps with no LoRA. It uses Sol-Attn sparse attention plus EasyCache step-skipping.

### MiniMax H3 (SparseRef15)

Pack `community--minimax-h3-sparseref15-pack`, version 1.1.7, by Aki7777777. Model format: int8 ConvRot on part of the model, the rest unquantized (the author calls it partial int8). Steps: 20 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Aki7777777's SparseRef15 Hybrid, Pruned Partial-INT8 V1.0: FL2VA with a sparse Ref2VA influence in 15 blocks, built for character consistency without losing FL2VA motion. One 21 GB checkpoint on the official 20-step graphs.

- **MiniMax H3 Image to Video (SparseRef15)** `community--minimax-h3-sparseref15-pack:minimax-h3-sparseref15-i2v` (video). Inputs: see list_capabilities after install.
  Image to video on Aki7777777's SparseRef15 Hybrid, a checkpoint built for stronger character consistency without losing motion freedom. Your picture is the first frame, and you can add a last frame.
- **MiniMax H3 Text to Video (SparseRef15)** `community--minimax-h3-sparseref15-pack:minimax-h3-sparseref15-t2v` (video). Inputs: see list_capabilities after install.
  Text to video on Aki7777777's SparseRef15 Hybrid, a checkpoint built for stronger character consistency without losing motion freedom.

### MiniMax H3 (Sulphur 3)

Pack `community--minimax-h3-sulphur3-pack`, version 1.0.3, by SulphurAI. Model format: W4A8 (4-bit weights, group size 16) with ConvRot. Steps: 20 by default.

Sulphur 3 for MiniMax H3: SulphurAI's uncensored finetune on the FL2VA base, in the author's 11.4 GB W4A8 file. Text to video, image to video and reference to video on Euler at 20 steps, CFG 1. Slower than the turbo checkpoints, but in our image-to-video test it held the camera steadiest and came out the sharpest.

- **MiniMax H3 Image to Video (Sulphur 3)** `community--minimax-h3-sulphur3-pack:minimax-h3-sulphur3-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video on Sulphur 3. Sulphur 3 is SulphurAI's uncensored finetune of MiniMax H3, trained on the FL2VA base.
- **MiniMax H3 Reference to Video (Sulphur 3)** `community--minimax-h3-sulphur3-pack:minimax-h3-sulphur3-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video on Sulphur 3. Sulphur 3 is SulphurAI's uncensored finetune of MiniMax H3, trained on the FL2VA base.
- **MiniMax H3 Text to Video (Sulphur 3)** `community--minimax-h3-sulphur3-pack:minimax-h3-sulphur3-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video on Sulphur 3. Sulphur 3 is SulphurAI's uncensored finetune of MiniMax H3, trained on the FL2VA base.

### MiniMax H3 (TaoMate 3-Step)

Pack `community--minimax-h3-taomate-pack`, version 1.1.9, by Alibaba TaoLive AIGC Team (LoRA); Kijai (ComfyUI conversion). Model format: int8 ConvRot. Steps: 3 by default.

Alibaba TaoLive's TaoMate-H3 three-step distillation LoRA on the standard MiniMax H3 FL2VA weights. Three sampling steps instead of twenty, no classifier-free guidance, Euler. Text and image to video only; the LoRA stops using reference pictures, so there is no reference-to-video card. WHAT IT IS FOR.

- **MiniMax H3 Image to Video (TaoMate 3-Step)** `community--minimax-h3-taomate-pack:minimax-h3-taomate-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Your picture is the first frame. Add a last frame and it animates between the two, with stereo sound, in three sampling steps. About 50 s per five-second shot at 480p on a 12 GB card.
- **MiniMax H3 Text to Video (TaoMate 3-Step)** `community--minimax-h3-taomate-pack:minimax-h3-taomate-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound in three sampling steps: about 50 s per five-second shot at 480p on a 12 GB card, against 83 s for the Turbo Accelerated pack.

### MiniMax H3 (TriPrism)

Pack `community--minimax-h3-triprism-pack`, version 1.0.3, by OliviaRossi (merge of Sulphur 3, 10Eros Max and Singularity v2); Zhengming Yu et al. (DMAD), Zimo Wang et al. and Iwannapose (PDMD). Model format: int8 ConvRot. Steps: 8 by default.

OliviaRossi's TriPrism, a merge of Sulphur 3, 10Eros Max and Singularity v2 with the DMAD and PDMD distillations and a realism LoRA baked into one 21.1 GB file. Text, image and reference to video from that one file, with no LoRA to load and nothing to install. Downloads from Hugging Face, so no Civitai key is needed.

- **MiniMax H3 Image to Video (TriPrism)** `community--minimax-h3-triprism-pack:minimax-h3-triprism-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Animate a picture with synchronised audio on OliviaRossi's TriPrism: her merge of Sulphur 3, 10Eros Max and Singularity v2, with the DMAD and PDMD distillations and a realism LoRA built in.
- **MiniMax H3 Reference to Video (TriPrism)** `community--minimax-h3-triprism-pack:minimax-h3-triprism-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make video with synchronised audio from up to nine reference pictures on OliviaRossi's TriPrism: her merge of Sulphur 3, 10Eros Max and Singularity v2, with the DMAD and PDMD distillations and a reali...
- **MiniMax H3 Text to Video (TriPrism)** `community--minimax-h3-triprism-pack:minimax-h3-triprism-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with synchronised audio.

### MiniMax H3 (Turbo LoRA, Fast Motion)

Pack `community--minimax-h3-turbo-motion-pack`, version 1.3.6, by larryvrh. Model format: int8 ConvRot. Steps: 4 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 video with the v1-850 Turbo LoRA + matching dual-schedule sampler from larryvrh/MiniMax-H3-Turbo-Lora — a focused 4-step option for heavy or fast motion, where the v4-600 line can produce motion-smear or trailing ghosting. It keeps audio in sync and caps at 6 steps because v1 over-sharpens at higher step counts.

- **MiniMax H3 Image to Video (Turbo, Fast Motion)** `community--minimax-h3-turbo-motion-pack:minimax-h3-turbo-motion-i2v` (video). Inputs: see list_capabilities after install.
  Bring a still image to life, with stereo sound to match, in 4 steps, made for heavy or fast motion. For static shots or small movement, use the default Turbo cards instead.
- **MiniMax H3 Reference to Video (Turbo, Fast Motion)** `community--minimax-h3-turbo-motion-pack:minimax-h3-turbo-motion-r2v` (video). Inputs: see list_capabilities after install.
  Carry a character and a look into a new scene with sound in 4 steps, made for heavy movement. Add up to nine references. The default Turbo cards can smear or leave trails on that kind of movement.
- **MiniMax H3 Text to Video (Turbo, Fast Motion)** `community--minimax-h3-turbo-motion-pack:minimax-h3-turbo-motion-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with matching stereo sound in 4 steps, made for heavy or fast motion. The default Turbo cards can smear or leave trails on that kind of movement.

### MiniMax H3 (Turbo LoRA, larryvrh)

Pack `community--minimax-h3-turbo-larryvrh-pack`, version 1.5.7, by larryvrh. Model format: int8 ConvRot. Steps: 4 to 6 by default, depending on the card.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

MiniMax H3 text-to-video with the v4-600 EMA Turbo LoRA + matching dual-schedule sampler from larryvrh/MiniMax-H3-Turbo-Lora — the default choice for 6-8 steps and for any motion that is not heavy/fast, while keeping audio in sync. The current best line improves static/small-motion detail and resolves the v1 over-sharpened plastic look.

- **MiniMax H3 Image to Video (lightx2v 4-step)** `community--minimax-h3-turbo-larryvrh-pack:minimax-h3-turbo-lightx2v-i2v` (video). Inputs: see list_capabilities after install.
  The fast image-to-video card, in 4 steps. Your image becomes the first frame. Add a last frame and the model animates from one to the other.
- **MiniMax H3 Image to Video (Turbo)** `community--minimax-h3-turbo-larryvrh-pack:minimax-h3-turbo-larryvrh-i2v` (video). Inputs: see list_capabilities after install.
  Bring a still image to life, with stereo sound to match, in 6 to 8 steps. Your image becomes the first frame. Add a last frame as well and the model animates from one to the other.
- **MiniMax H3 Image to Video (Turbo, Comfy Kitchen attention)** `community--minimax-h3-turbo-larryvrh-pack:minimax-h3-turbo-larryvrh-i2v-kitchen` (video). Inputs: see list_capabilities after install.
  The same as MiniMax H3 Image to Video (Turbo), about 25% faster, with no visible change to the picture or the sound.
- **MiniMax H3 Reference to Video (Turbo)** `community--minimax-h3-turbo-larryvrh-pack:minimax-h3-turbo-larryvrh-r2v` (video). Inputs: see list_capabilities after install.
  Carry a character and a look into a new scene with sound, in 6 to 8 steps. Add up to nine references.
- **MiniMax H3 Text to Video (Turbo)** `community--minimax-h3-turbo-larryvrh-pack:minimax-h3-turbo-larryvrh-t2v` (video). Inputs: see list_capabilities after install.
  Describe a scene and get video with matching stereo sound in 6 to 8 steps. This is the default Turbo choice, best for static shots and small movement, and for any motion that isn't heavy or fast.

### MiniMax H3 (Turbo, Fully Accelerated)

Pack `community--minimax-h3-turbo-accelerated-pack`, version 1.7.10, by larryvrh + kijai + xmarre. Model format: int8 ConvRot. Steps: 10 by default.

BEST WITH FASTER ATTENTION. Turn on SimpliGen's faster-attention support (Settings > Advanced) for the speeds quoted here.

- **MiniMax H3 Image to Video (Turbo, Fully Accelerated)** `community--minimax-h3-turbo-accelerated-pack:minimax-h3-turbo-accelerated-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Bring a still image to life with matching stereo sound, with every acceleration technique stacked: Turbo LoRA, faster attention, Sigma Shift, Spectrum and Sol-Attn. Your picture is the first frame.
- **MiniMax H3 Reference to Video (Turbo, Fully Accelerated)** `community--minimax-h3-turbo-accelerated-pack:minimax-h3-turbo-accelerated-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Supply reference images or sound to steer the cast, style and audio of a generated shot, with every acceleration technique stacked: Turbo LoRA, faster attention, Sigma Shift, Spectrum and Sol-Attn.
- **MiniMax H3 Text to Video (Turbo, Fully Accelerated)** `community--minimax-h3-turbo-accelerated-pack:minimax-h3-turbo-accelerated-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get video with matching stereo sound, with every acceleration technique stacked: Turbo LoRA, faster attention, Sigma Shift, Spectrum and Sol-Attn.

### MiniMax H3 (Two-Person Swap)

Pack `community--minimax-h3-two-person-swap-pack`, version 1.0.3, by D3voz (graph and nodes) + ZhengmingYu (DMAD LoRA) + michaeldune (card). Model format: int8 ConvRot. Steps: 6 by default.

One card that swaps two people in an existing clip for two characters at once, which the Character Swap card cannot do: it replaces one person. Graph by D3voz (OpenJutsu), running SAM 3.1 tracking, a small vision model that matches your two role lines to the people it tracks, and H3 masked editing with the DMAD 4-step LoRA.

- **MiniMax H3 Two-Person Swap** `community--minimax-h3-two-person-swap-pack:minimax-h3-two-person-swap` (video). Inputs: prompt (required), 2 pictures: Character 1; Character 2, video. 5-15 s; sizes 480p; from 12 GB VRAM.
  Swap two people in an existing clip for two characters of your own, and leave everyone else in the shot alone. The camera, background, motion, cuts and the clip's own soundtrack stay.

### MiniMax H3 (Two-Stage Latent Upscale)

Pack `community--minimax-h3-two-stage-pack`, version 1.1.6, by LBH-123-AI + lightx2v. Model format: int8 ConvRot. Steps: 20 by default.

MiniMax H3 the way the LTX family does it: a small full-quality first pass, a trained latent upscaler, then a short Turbo refine at your chosen size.

- **MiniMax H3 Image to Video (Two-Stage Upscale)** `community--minimax-h3-two-stage-pack:minimax-h3-two-stage-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Animate a still at 768p, optionally toward a last frame, with the stock, non-distilled look, in about half the time a direct full-steps render takes.
- **MiniMax H3 Reference to Video (Two-Stage Upscale)** `community--minimax-h3-two-stage-pack:minimax-h3-two-stage-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Carry a character and a look into a new scene at 768p, with sound, without a 7-minute direct render. Best with one or two reference images. Reference video is untested on this card.
- **MiniMax H3 Text to Video (Two-Stage Upscale)** `community--minimax-h3-two-stage-pack:minimax-h3-two-stage-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video at 768p with the stock, non-distilled look, in about half the time a direct full-steps render takes.

### MiniMax H3 (Video Refine)

Pack `community--minimax-h3-refine-pack`, version 1.1.5, by LBH-123-AI + alibaba-pai + Jalen-Brunson. Model format: int8 ConvRot. Steps: 8 by default.

Re-render a finished MiniMax H3 clip at a higher tier without leaving H3. Drop the clip in Reference Video 1, paste the brief that made it, pick the output tier.

- **MiniMax H3 Video Refine (PDD 8-Step)** `community--minimax-h3-refine-pack:minimax-h3-refine-pdd` (video). Inputs: prompt (required), video, dialogue, LoRAs. 5-15 s; sizes 672p, 768p; from 12 GB VRAM.
  Re-renders a finished H3 clip at a higher tier and sharpens it, keeping the clip's own soundtrack untouched. It stays in the same model family, so the look, motion and cast remain H3's own.

### MiniMax H3 (Z-Image Graft)

Pack `community--minimax-h3-zimage-graft-pack`, version 1.1.8, by joeygambino. Model format: int8 ConvRot. Steps: 20 by default.

Stock MiniMax H3 with Z-Image's attention statistics grafted in for richer surfaces and textures at the same identity, speed and VRAM. Two pruned int8 checkpoints (FL2VA for text/image to video, ref2va for reference to video), official 20-step graphs.

- **MiniMax H3 Image to Video (Z-Image Graft)** `community--minimax-h3-zimage-graft-pack:minimax-h3-zimage-graft-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Image to video with richer surfaces and materials than stock MiniMax H3, at the same identity, speed and VRAM. It is joeygambino's graft of Z-Image's attention statistics into H3, with no retraining.
- **MiniMax H3 Reference to Video (Z-Image Graft)** `community--minimax-h3-zimage-graft-pack:minimax-h3-zimage-graft-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Reference to video with richer surfaces and materials than stock MiniMax H3, at the same identity, speed and VRAM.
- **MiniMax H3 Text to Video (Z-Image Graft)** `community--minimax-h3-zimage-graft-pack:minimax-h3-zimage-graft-t2v` (video). Inputs: prompt (required), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Text to video with richer surfaces and materials than stock MiniMax H3, at the same identity, speed and VRAM. It is joeygambino's graft of Z-Image's attention statistics into H3, with no retraining.

### MiniMax H3 8+2 Two-Pass R2V

Pack `community--minimax-h3-8plus2-pack`, version 1.0.4, by Deno (recipe, DenoMix); WarmBloodAban (Singularity); Alibaba PAI, drbaph, Kijai, LBH-123-AI (LoRAs, refiner, upscaler). Model format: int8 ConvRot. Steps: 8 by default.

Reference to video in two passes on Deno's 8+2 recipe: eight fast steps at a small size, a latent upscale, then the last two of the same eight steps at full size. The sound from the first pass is kept untouched, so the second pass cannot change a spoken line.

- **MiniMax H3 8+2 Reference to Video (DenoMix)** `community--minimax-h3-8plus2-pack:minimax-h3-8plus2-denomix-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-10 s; sizes 768p (native), 928p; from 12 GB VRAM.
  Put your people, places or props into a new shot at 768p with sound. Use this card when you want a steady camera, low-key natural light and textured skin, and a 5 s clip in about 3 minutes on 12 GB.
- **MiniMax H3 8+2 Reference to Video (Singularity v2)** `community--minimax-h3-8plus2-pack:minimax-h3-8plus2-singularity-v2-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, video, dialogue, LoRAs. 5-10 s; sizes 768p (native), 928p; from 12 GB VRAM.
  Put your people, places or props into a new shot at 768p with sound.

### MiniMax H3 Emotion TTS Lip-Sync

Pack `community--minimax-h3-tts-lipsync-pack`, version 1.3.5, by T8mars + IndexTeam + larryvrh. Model format: int8 ConvRot. Steps: 6 by default.

Type the line, pick the mood, get the character saying it. IndexTTS 2.5 speaks your quoted dialogue in the voice you supply, with the emotion you name, and MiniMax H3 lip-syncs the reference character to that speech in one generation.

- **MiniMax H3 Emotion TTS Lip-Sync** `community--minimax-h3-tts-lipsync-pack:minimax-h3-tts-lipsync-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Type the line, pick the mood, and get the character saying it.
- **MiniMax H3 Emotion TTS Lip-Sync v2** `community--minimax-h3-tts-lipsync-pack:minimax-h3-tts-lipsync-v2-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Type the line, pick the mood, and get the character saying it, spoken exactly, then silence.
- **MiniMax H3 TTS Lip-Sync (Fit to Shot)** `community--minimax-h3-tts-lipsync-pack:minimax-h3-tts-lipsync-fit-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Works like the Emotion TTS Lip-Sync card, with one difference: the spoken line is paced to fill the shot.

### MiniMax H3 Emotion TTS Lip-Sync (FastH3 Omni)

Pack `community--minimax-h3-fasth3-omni-tts-pack`, version 1.0.4, by FastVideo + Nuva Lab + T8mars + IndexTeam. Model format: int8 ConvRot. Steps: 8 by default.

Cloned-voice lip-sync on FastH3 Omni. Type the line, pick the mood, supply a voice sample and a picture: IndexTTS 2.5 speaks the line in that voice and FastH3 Omni lip-syncs the character to it in one generation.

- **MiniMax H3 Emotion TTS Lip-Sync (FastH3 Omni)** `community--minimax-h3-fasth3-omni-tts-pack:minimax-h3-fasth3-omni-tts-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Type a line, pick the mood, and supply a voice sample and a picture. IndexTTS 2.5 speaks the line in that voice and FastH3 Omni lip-syncs the character to it, in one generation.

### MiniMax H3 Lip-Sync

Pack `community--minimax-h3-lipsync-pack`, version 1.3.5, by michaeldune. Model format: int8 ConvRot. Steps: 6 by default.

Audio-driven lip sync on MiniMax H3. Supply reference images and an audio track, and H3 sings or speaks your audio - syncing whoever is at the microphone. Because H3 takes up to nine reference images at once, a whole band can be in frame with every face staying recognisable, which is what sets it apart from single-portrait lip-sync models.

- **MiniMax H3 Lip-Sync** `community--minimax-h3-lipsync-pack:minimax-h3-lipsync-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Make your characters sing or speak your own audio.

### MiniMax H3 Midnight

Pack `minimax-h3-unlocked-pack`, version 1.2.5, by SimpliGen.

MiniMax H3 with The Midnight Lab's M3 LoRA and the lightx2v 8 step turbo distill baked in: adult video with matching stereo sound, at a fraction of the usual render time. Text, image and reference to video. Uses the same base models as the MiniMax H3 pack, so an existing install only adds the two LoRAs.

- **H3 Midnight Image to Video** `minimax-h3-unlocked-pack:minimax-h3-unlocked-i2v` (video). Inputs: prompt (required), 1-2 pictures: First frame; Last frame (optional), audio (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Bring an explicit still to life with stereo sound. Your image becomes the first frame; add a last frame and the model animates from one to the other.
- **H3 Midnight Reference to Video** `minimax-h3-unlocked-pack:minimax-h3-unlocked-r2v` (video). Inputs: prompt (required), 0-9 pictures (optional): Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (optional), video, dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Keep a character, outfit or place from reference pictures while the scene plays out uncensored. Reference clips drive motion and carry their soundtrack.
- **H3 Midnight Text to Video** `minimax-h3-unlocked-pack:minimax-h3-unlocked-t2v` (video). Inputs: prompt (required), audio (optional), dialogue, LoRAs. 5-15 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe an explicit scene and get uncensored video with matching stereo sound, in 8 turbo steps

### MiniMax H3 Motion Transfer

Pack `community--minimax-h3-motion-transfer-pack`, version 1.1.5, by alibaba-pai + kijai + Comfy-Org + larryvrh + xmarre. Model format: int8 ConvRot. Steps: 10 by default.

Pose-controlled MiniMax H3: a reference clip's body motion, read by SDPose, drives a new video through the Fun ControlNet union 2.0. One card, Turbo + Spectrum + Sol-Attn, 480p.

- **MiniMax H3 Motion Transfer** `community--minimax-h3-motion-transfer-pack:minimax-h3-motion-transfer` (video). Inputs: prompt (required), video, LoRAs. 5-10 s; sizes 480p; from 12 GB VRAM.
  A dance or movement clip drives a brand-new MiniMax H3 video. Only the motion carries over: the person, clothes, setting and lighting all come from your prompt.

### MiniMax H3 Music Video Chain

Pack `community--minimax-h3-mv-chain-pack`, version 1.1.4, by michaeldune. Model format: int8 ConvRot. Steps: 7 by default.

Long single-take singing shots to your own song: 14, 21 or 27 seconds from 2, 3 or 4 chained H3 clips, with the original track in the finished file.

- **H3 Music Video Chain - 2 clips (14 s)** `community--minimax-h3-mv-chain-pack:minimax-h3-mv-chain-2` (video). Inputs: prompt (required), 1-4 pictures: Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 14-14 s; sizes 480p; from 12 GB VRAM.
  A 14-second performance shot to your own song, built as 2 H3 clips that continue each other with no visible cut.
- **H3 Music Video Chain - 3 clips (21 s)** `community--minimax-h3-mv-chain-pack:minimax-h3-mv-chain-3` (video). Inputs: prompt (required), 1-4 pictures: Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 21-21 s; sizes 480p; from 12 GB VRAM.
  A 21-second performance shot to your own song, built as 3 H3 clips that continue each other with no visible cut.
- **H3 Music Video Chain - 4 clips (27 s)** `community--minimax-h3-mv-chain-pack:minimax-h3-mv-chain-4` (video). Inputs: prompt (required), 1-4 pictures: Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9, audio (required), LoRAs. 27-27 s; sizes 480p; from 12 GB VRAM.
  A 27-second performance shot to your own song, built as 4 H3 clips that continue each other with no visible cut.

### MiniMax H3 ORB360 Orbit

Pack `community--minimax-h3-orb360-pack`, version 1.0.6, by MATLOWAI + Comfy-Org. Model format: int8 ConvRot. Steps: 20 by default.

One photo in, a frozen-moment 360-degree camera orbit out, on MiniMax H3's reference model with MATLOWAI's ORB360 LoRA. One card, 5-second silent clips.

- **MiniMax H3 ORB360 Orbit** `community--minimax-h3-orb360-pack:minimax-h3-orb360` (video). Inputs: prompt, 1 pictures: Photo to orbit, LoRAs. 5-5 s; sizes 480p, 608p, 768p (native); from 12 GB VRAM.
  Turns one photo into a frozen-moment orbit: the camera circles the subject once and comes back to the start while everything stays still. Always 5 seconds, with no sound.

### MiniMax H3 Perfect Looper

Pack `community--minimax-h3-perfect-looper-pack`, version 1.0.1, by CoolBreeze_ (workflow), seitanism (bridge node), Larryvrh (Turbo LoRA). Model format: int8 ConvRot. Steps: 6 by default.

Seamless looping video with sound from MiniMax H3, after CoolBreeze_'s Perfect Looper workflow (Civitai 3023857).

- **MiniMax H3 Perfect Looper - Image to Video** `community--minimax-h3-perfect-looper-pack:minimax-h3-looper-i2v` (video). Inputs: prompt (required), 1 pictures: First frame. 5-14 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Your picture becomes the start of a seamless loop with sound, on the official pruned H3 base with the Turbo LoRA at 6 steps.
- **MiniMax H3 Perfect Looper - Image to Video (Singularity v2)** `community--minimax-h3-perfect-looper-pack:minimax-h3-looper-singularity-i2v` (video). Inputs: prompt (required), 1 pictures: First frame. 5-14 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Your picture becomes the start of a seamless loop with sound, on Singularity v2 (darker than the official base) with the Turbo LoRA at 6 steps.
- **MiniMax H3 Perfect Looper - Reference to Video** `community--minimax-h3-perfect-looper-pack:minimax-h3-looper-r2v` (video). Inputs: prompt (required), 1-9 pictures: Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9. 5-14 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Up to nine reference pictures for the people or things in a seamless loop with sound, on the official pruned H3 base with the Turbo LoRA at 6 steps.
- **MiniMax H3 Perfect Looper - Reference to Video (Singularity v2)** `community--minimax-h3-perfect-looper-pack:minimax-h3-looper-singularity-r2v` (video). Inputs: prompt (required), 1-9 pictures: Reference 1; Reference 2; Reference 3; Reference 4; Reference 5; Reference 6; Reference 7; Reference 8; Reference 9. 5-14 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Up to nine reference pictures for the people or things in a seamless loop with sound, on Singularity v2 (darker than the official base) with the Turbo LoRA at 6 steps.
- **MiniMax H3 Perfect Looper - Text to Video** `community--minimax-h3-perfect-looper-pack:minimax-h3-looper-t2v` (video). Inputs: prompt (required). 5-14 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get a seamless loop with sound, on the official pruned H3 base with the Turbo LoRA at 6 steps. About 3 minutes for 7 seconds at 480p on a 12 GB card.
- **MiniMax H3 Perfect Looper - Text to Video (Singularity v2)** `community--minimax-h3-perfect-looper-pack:minimax-h3-looper-singularity-t2v` (video). Inputs: prompt (required). 5-14 s; sizes 480p, 544p, 608p, 672p, 768p (native), 928p, 1088p (max); from 12 GB VRAM.
  Describe a scene and get a seamless loop with sound, on Singularity v2 (darker than the official base) with the Turbo LoRA at 6 steps. About 3 minutes for 7 seconds at 480p on a 12 GB card.

### Song + Album Art

Pack `community--song-album-art-pack`, version 1.2.7, by m-a-p (YuE2) + MiniMax (Music 3) + Alibaba Qwen (Qwen-Image 2.1). Model format: int8 ConvRot (YuE2 or Music 3 for the song, Qwen-Image 2.1 for the cover).

Local song generation delivered as an MP4 with album art: your picture, a Character, or art painted by Qwen-Image 2.1. YuE2 and MiniMax Music 3 write full songs with lyrics from a style and a lyric sheet.

- **MiniMax Music 3 Song + Album Art** `community--song-album-art-pack:minimax-music3-song-album-art` (video). Inputs: prompt (required), 0-1 pictures (optional): Album art (optional), dialogue. 30-300 s; sizes Album art; from 8 GB VRAM.
  MiniMax Music 3 writes a full song from a style description and your lyrics. You get an MP4 with album art. For the song alone as an MP3, use the MiniMax Music 3 Song card in the MiniMax Music 3 pack.
- **Swap Album Art** `community--song-album-art-pack:song-swap-album-art` (video). Inputs: prompt, 1 pictures: New album art, video. sizes Album art.
  Puts new album art on a song you already made with a Song + Album Art card. The audio is copied untouched and the new picture is held for the same length. No model loads, so it takes seconds.
- **YuE2 Cover Song + Album Art** `community--song-album-art-pack:yue2-cover-song-album-art` (video). Inputs: prompt (required), 0-1 pictures (optional): Album art (optional), video, dialogue, LoRAs. 30-360 s; sizes Album art; from 8 GB VRAM.
  Makes a cover of a song you already have: YuE2 keeps the original's melody and sings your lyrics in your style over it. The same tune can become a jazz ballad, a punk track or a lullaby.
- **YuE2 Faithful Cover + Album Art** `community--song-album-art-pack:yue2-faithful-cover-song-album-art` (video). Inputs: prompt (required), 0-1 pictures (optional): Album art (optional), video, dialogue, LoRAs. 30-360 s; sizes Album art; from 8 GB VRAM.
  A cover that stays close to the original: YuE2 keeps the source song's melody and its chords, and sings your lyrics in your style over them.
- **YuE2 Song + Album Art** `community--song-album-art-pack:yue2-song-album-art` (video). Inputs: prompt (required), 0-1 pictures (optional): Album art (optional), dialogue, LoRAs. 30-360 s; sizes Album art; from 8 GB VRAM.
  Type a style, add lyrics and get a finished song as an MP4 with album art. The song comes as a video: your album art, or art painted for you, held on screen for the whole track.

### Viggle Animate for H3 (Character Swap)

Pack `community--viggle-animate-h3-pack`, version 1.1.4, by Viggle Research + drbaph (ComfyUI conversion) + Saganaki22 (nodes) + michaeldune (card). Model format: int8 ConvRot for the H3 model; the Flux 2 Klein 9B repaint model is fp8. Steps: 3 by default.

Put a character of your own into an existing video.

- **Viggle Animate - Character Swap** `community--viggle-animate-h3-pack:viggle-animate-h3` (video). Inputs: prompt, 1 pictures: Character, video. 5-5 s; sizes 480p; from 12 GB VRAM.
  Puts your own character into an existing video, keeping the clip's motion, camera, background and soundtrack.

### VOSR 2.0 (Video Refine)

Pack `community--vosr2-refine-pack`, version 1.0.4, by CSWRY + ylchen333.

Double the resolution of any finished clip with VOSR 2.0, a one-step 1.4B image super-resolution model (LightningDiT + Qwen-Image 2D VAE + DINOv2-L conditioning). No prompt, no references, no big video model: every frame is restored on its own and the source soundtrack and frame rate are muxed back untouched.

- **VOSR 2.0 Video Refine (2x, per frame)** `community--vosr2-refine-pack:vosr2-refine-x2` (video). Inputs: prompt, video. 5-15 s; sizes 2x source (tier ignored); from 8 GB VRAM.
  Doubles the resolution of a finished clip. Output is exactly twice the source size (an 864x480 H3 clip becomes 1728x960), with the clip's own soundtrack.

### Wan 2.2 I2V (GGUF)

Pack `community--wan22-i2v-gguf-pack`, version 1.3.4, by Wan-AI. Model format: GGUF Q4_K_M. Steps: 4 by default.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Wan 2.2 14B image-to-video, GGUF Q4 quant for lower VRAM (12 GB-friendly). Dual high/low-noise experts + 4-step lightx2v LoRAs. Reuses the umt5 encoder + Wan VAE.

- **Wan 2.2 I2V (GGUF Q4)** `community--wan22-i2v-gguf-pack:wan-22-i2v-gguf-q4` (video). Inputs: see list_capabilities after install.
  Animates a still image from a motion prompt, in 4 steps. This GGUF Q4 build of Wan 2.2 14B is lighter on memory than the fp8 build and tuned for 12 GB cards.

## Songs, speech and sound

### ACE Music

Pack `community--ace-music-pack`, version 1.0.1, by ACE Music (pack: michaeldune). Model format: int8 ConvRot, one 6.9 GB checkpoint.

Whole songs from a style description and optional lyrics with ACE Music V1 Flash: up to 10 minutes of 48 kHz stereo, sung in about 30 languages, or instrumental when the lyrics box is empty. It writes a plan and a score first, then the song. On a 4070 Ti 12 GB a 5.5-minute song took about 2 minutes. Runs only on your own GPU.

- **ACE Music Flash** `community--ace-music-pack:ace-music-flash` (audio). Inputs: prompt (required).
  Describe the style (language first, then genre, voice, instruments, mood and tempo) and add lyrics with section tags. Leave the lyrics empty for an instrumental.

### IndexTTS

Pack `community--indextts-speech-pack`, version 1.0.0, by IndexTeam + T8mars (pack: michaeldune). Model format: IndexTTS 2.5 (PyTorch weights, 7.7 GB in 26 files).

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Speech in a voice you supply: type the words, attach a few seconds of someone speaking, and IndexTTS 2.5 says it in that voice, with an emotion you describe in plain words. English, Chinese, Japanese, Spanish and Arabic. Runs only on your own GPU.

- **IndexTTS Speech** `community--indextts-speech-pack:indextts-speech` (audio). Inputs: see list_capabilities after install.
  Type what should be said, attach a voice sample, and get it spoken in that voice. IndexTTS 2.5 clones the voice from the sample; nothing is trained.

### MiniMax Music 3

Pack `community--minimax-music3-audio-pack`, version 1.0.1, by MiniMax (Music 3) (pack: michaeldune). Model format: int8 ConvRot, 11.9 GB in three files.

(Not installed on the PC this guide was built from, so its inputs and sizes are not listed here.)

Whole songs as MP3 files with MiniMax Music 3: a Style box for MiniMax's structured description, a Lyrics box with section tag buttons, and a length limit up to 5 minutes. Empty lyrics make a short instrumental.

- **MiniMax Music 3 Song** `community--minimax-music3-audio-pack:minimax-music3-song` (audio). Inputs: see list_capabilities after install.
  Describe the music in English. MiniMax's own format works best: "Global Metadata: lo-fi hip-hop, 78 BPM, D flat major, laid-back and dreamy. Vocal Details: soft female vocal, half-sung.

### VoxCPM2

Pack `community--voxcpm2-voice-design-pack`, version 1.0.0, by OpenBMB + wildminder (pack: michaeldune). Model format: VoxCPM2 2B (safetensors, 5.0 GB in 7 files).

Speech in a voice you describe: type the words and a few words about the voice (age, gender, tone, accent, pace), and VoxCPM2 invents that voice and speaks the line. No voice sample needed. 48 kHz, about 30 languages. Runs only on your own GPU.

- **VoxCPM2 Voice Design** `community--voxcpm2-voice-design-pack:voxcpm2-voice-design` (audio). Inputs: prompt (required).
  Type what should be said and describe the voice. VoxCPM2 makes up a voice that fits the description and speaks the text in it.

### YuE2

Pack `community--yue2-audio-pack`, version 1.0.0, by m-a-p (YuE2) (pack: michaeldune). Model format: int8 ConvRot, one 4.0 GB checkpoint.

Whole songs with vocals as MP3 files with YuE2: a Style box, a Lyrics box with section tag buttons, and a length limit up to 6 minutes. It writes a melody and chord score first, then sings it. The same song as the YuE2 Song + Album Art card, without the album art, so it finishes sooner and plays in the Library's song player.

- **YuE2 Song** `community--yue2-audio-pack:yue2-song` (audio). Inputs: prompt (required).
  Type the style as short tags, starting with the language: language, voice, genre, instruments, mood, tempo.

## Tool packs (upscalers)

These run from the app's tools and are not listed by `list_capabilities`.

- **Kandinsky SR Upscaler** (`community--kandinsky-sr-upscale-pack`, version 1.0.1). Kandinsky Lab's open (MIT) upscalers for pictures and clips, next to RTX and SeedVR2 on the Enhance page. ImageSR 2.0 upscales a picture 2x or 4x in one step, on three cards that add less or more new detail. 6.0 VSR 2.0 upscales a clip 2x, 2.25x or 4x in two steps and keeps its audio.
- **RTX Upscaler** (`upscale-pack`, version 1.0.7). NVIDIA RTX Video Super Resolution upscaling for images and video. Runs locally on NVIDIA RTX GPUs, no model downloads required.
- **SeedVR2 Upscaler** (`seedvr2-pack`, version 1.1.4). SeedVR2 diffusion upscaler for images and video, up to 4K. Pick the model variant that fits your GPU when you install: lighter 3B models for mainstream cards, 7B for maximum quality on high-VRAM GPUs.
