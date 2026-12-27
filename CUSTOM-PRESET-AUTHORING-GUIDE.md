# SimpliGen Custom Local Preset Authoring Guide (v11)

> **What changed in v11 (2026-12-17, app 1.102.0, Video Studio 1.8.1)** — read these first if you knew v10:
> - **Audio presets (app 1.100.0).** A card can now make a song or speech with an `audio` block, its own text and pick-list controls, and an MP3 output (§8b).
> - **The Loop switch (app 1.98.0).** An H3 text-to-video or reference-to-video card offers Loop when its `video` block says `"supportsLoop": true`, and the app adds the loop nodes itself. Only some graph shapes can take it (§7.10).
> - **"Continue the movement" on H3 R2V cards (Video Studio 1.7.0)** needs three optional `sgopt_guide_tail__` nodes in the workflow, or the clip fails at once (§7.9).
> - **"Built with" credits (app 1.99.0)**: a `credits` list of up to three linked labels shown with the card (§6).
> - **Sizes:** a card whose workflow has no size placeholder hides the size picker by itself (1.96.1); a custom width x height runs locally only (1.96.0); new ratios 21:9, 2:1 and 1:2 (§6).
> - **Tool flags (app 1.97.0):** `chunk: false` and `outputMultiple` on video tools (§8.1). A file-in card that is not an upscaler is a generate card with `promptFamily: "no-prompt"` (§8).
> - New: a model folder the engine has not seen before needs an engine restart after the first download (§7.1); what counts as a content change for cloud now (§6.1); a gated Hugging Face repo must be accepted by the store's own account too (§6.1); plugins are not a route for packs (§1); new failure rows (§15).
> - **Added 2026-12-22 (app 1.103.0):** when two installed packs pin one shared node to different commits, the newer commit now stays and serves both. Two cases still flip (§7.6).

> **What changed in v10 (2026-11-22, app 1.90.0)** — read these first if you knew v9:
> - **The Improve button (app 1.89.0) uses your card's `promptFamily` guide and then its description**, so every card a person can type into needs a family, and a short "What to type:" paragraph when the guide alone would mislead (§6.4). The family list now comes from the live index (§6.4).
> - **Description conventions:** each card ends with a `Model format: ...` line read from the file header, and the pack description opens with `Model format: X. Steps: N by default.`, because the store's pack window shows only that text (§6.5). No licence paragraph. Nine cards per pack is the soft cap, twelve the hard one (§14).
> - **Installers must follow `data_dir`**, not `%APPDATA%\simpligen`, and must not pick cards by menu position (§12). There is still no "import pack" button: a hand-built pack is a file copied into `<data_dir>\presets` plus an app restart (§1).
> - **A pack that will not load is named in the Preset Store** with the reason (UTF-16, BOM, a JSON typo at line N) and a "Show file" button, from app 1.88.0 (§15).
> - Studio: single-pass R2V cards declare `guides: "minimax-h3"` so a continued shot keeps the previous clip's last frame; H3 holds 8 people plus a location (§7.9). Every Spectrum declaration uses one shared pin (§7.6).

> **What changed in v9 (2026-11-02)**:
> - **Declare `promptFamily`** so the app's Assistant gives your card the right prompting guide, and **put prompt rules in the description**, which the Assistant reads; `requirements.notes` it does not (§6.4).
> - **A tier's `minVramGB` is a warning, not a gate**, and a tier can cap its own duration with `maxDurationSeconds`; `vramModel` replaces the tier figure when it is set (§7.1). Label heavy tiers for bigger cards instead of removing them.
> - **Time your card in the app, not on the engine.** The app adds its own SageAttention patch to every model path and keeps models loaded between jobs; a two-pass H3 graph that took 150 s engine-direct took 160-205 s in the app, and up to 20 minutes where it sat at the edge of 12 GB (§7.7, §13).
> - New: pack-declared on/off switches (§7.1); `deprecated: true` to retire a pack (§6.1); the Mature wording rule (§6); every card gets its own thumbnail subject (§11); the store sync's real schedule, its warnings, and what switches a card's cloud off (§6.1); extra model folders (§1); reference uploads made before an app restart can be gone after it, and the first H3 render after a restart loads for minutes (§7.8); check spoken lines by transcript (§13); gated Hugging Face downloads need a token in Settings, not only an accepted licence (§12); new failure rows (§15).
> - Fixed: the minimal workflow in §4 and the generator note in §12 still quoted `{{width}}`/`{{height}}`, against §2.6.

> **What changed in v8 (2026-10-08)**:
> - **GGUF cards use molbal's ComfyUI-GGUF fork**, one pin shared with the official packs, and a big model needs the fork's DynamicVRAM loader plus `reclaimVramBeforeSampling` (§7.6c). The legacy loader ran one card 25x slower in the app while passing every test outside it.
> - **Moving a shared extension to another repo or commit is a coordinated release** (§7.6): hold, push in the same window as the official packs, and expect the app to move the checkout only when a card that pins it is prepared or run.
> - **What a `+g<commit>` version in the store means**, and that your own version bump is always served as written (§6.1).
> - New: dropping the app's prompt suffix per card with `image.values.quality` (§6.3); `reclaimVramBeforeSampling` (§7.1); the ratio picker only offers shapes a tier defines (§7.1); sparse attention is off by default and a baked node is not covered by that (§7.7); the agent route validates aspect ratios the Generate screen used to let through (§7.8); a `test_`-prefixed test copy (§14); a paid Civitai file does not hold the pack (§6.1); new failure rows (§15).
> - Added 2026-10-12: **offering a card in the Video Studio** with `shotModes`, and trying it privately first with `studioPreview` (§7.9).

> **What changed in v7 (2026-09-22)**:
> - **Declare every custom node, rgthree included** (§7.6). v6 said rgthree was exempt; it is not. Packs that used the Power Lora Loader without declaring it only ran for people who had it from another pack. `tests/check_declared_extensions.py` now checks this (§13).
> - **The presets folder is the `data_dir` setting**, not always `%APPDATA%` (§1).
> - **Numbers stay bare** (`{{width}}`, `{{height}}`, `{{seed}}`); §2.6 no longer tells you to quote everything (§2, §8.2).
> - New: pack-level `checksums` and how the store pins downloads (§6.1); pin Hugging Face URLs to a commit (§6.1); optional reference slots with `sgopt_` (§7.5b); `characterContract.maxCharacters` for the cast picker (§6.2); the negative prompt arrives empty (§8.2); store thumbnails show only the top strip (§11); test copies share workflow files with the store copy (§14); new failure rows (§15); Qwen-Image 2.1 and H3 lip-closure notes (§9, §10).

A practical guide for building **local** SimpliGen preset packs: researching a model, writing the preset pack + ComfyUI **API-format** workflow, adding a thumbnail and LoRA support, installing safely on Windows, and verifying the result. Covers both **image** and **video** presets. Written for a capable coding agent or a hands-on user.

A preset is **done** only when SimpliGen loads the pack, shows its thumbnail, and a test generation produces output — not when files are copied. Examples assume a ~12 GB VRAM GPU; adjust `requirements` and step counts for your hardware.

---

## 1. Locations
```text
Installed packs:      <data_dir>\presets\<pack>.json          (default data_dir: %APPDATA%\simpligen)
Installed workflows:  <data_dir>\presets\workflows\<id>.json   (shared across packs)
Installed thumbnails: <data_dir>\presets\previews\<id>.jpg     (shared)
Engine models root:   <data_dir>\models\  (older installs: %APPDATA%\simpligen\engine\models\)
                        checkpoints\  diffusion_models\  clip\  vae\  loras\  ...
Engine custom nodes:  %APPDATA%\simpligen\engine\ComfyUI\custom_nodes\
Logs:                 %APPDATA%\simpligen\logs\session-*.log
Engine model-path map: %APPDATA%\simpligen\engine\ComfyUI\extra_model_paths.yaml
```
- **Find `data_dir` before installing anything.** Users can move SimpliGen's data to another drive (Settings), and the app then reads packs only from `<data_dir>\presets`. Read it from the `settings` table of `%APPDATA%\simpligen\simpligen.db` (key `data_dir`). A pack copied into `%APPDATA%\simpligen\presets` on such a machine is silently ignored, and a restart proves nothing.
- Keep editable **source copies + installers** in one folder per pack, **outside** the app's program directory (`%LOCALAPPDATA%\Programs\simpligen\...`) — that directory can be reset on app updates. Anywhere stable works (a docs folder, another drive, etc.).
- `extra_model_paths.yaml` maps **both** `text_encoders:` and `clip:` to the **`clip\`** folder, so text encoders (e.g. `qwen_3_06b_base.safetensors`) live in `engine\models\clip\`, not `text_encoders\`. Check there when validating encoders.
- **There is no import button.** As of app 1.90.0 the app has no way to load a pack or a ComfyUI workflow from a file; the Preset Store is the only install route inside the app. A hand-built pack is installed by copying its JSON, workflows and previews into `<data_dir>\presets` and restarting SimpliGen (§12). Since app 1.81.0 uploads, references and Video Studio files also live under `data_dir`.
- **Plugins (app 1.99.0, beta) are not a way to ship packs.** A plugin is a sandboxed web page added from a GitHub repo in Settings > Plugins (guide: simpligen.io/docs/plugins). It can carry presets, but they show only inside that plugin, never in Generate, the Store or the agent tools, and its workflows may use only a short list of node classes (ComfyUI core, a few rgthree and KJNodes nodes), with a sha256 for every model. Build a plugin only for a page of your own; a preset for the Generate screen is still a pack.
- Do not modify `resources\app.asar` or official packs (those carry `i18nId`/`characterContract` fields). Custom packs are just JSON in `<data_dir>\presets`.
- If the system drive is tight, add a second models folder in **Settings > Storage > "+ Add another folder"** instead of junctions. The app maps each added root in `extra_model_paths.yaml` on the next engine restart, with ComfyUI's folder names (`checkpoints\`, `loras\`, `diffusion_models\`, `vae\`, `clip\` ...), so files must sit in folders with those names. Directory junctions (`mklink /J`) also still work and are transparent to the app.

---

## 2. Required agent behavior
1. Inspect an existing working pack of the same family (and same media type — image or video) before writing a new one.
2. Verify exact model version, base architecture, filename, VAE/encoder/custom-node needs, CLIP skip, sampler/scheduler, steps/CFG, prompt conventions, native resolutions.
3. Prefer the creator's published generation metadata over generic assumptions.
4. One self-contained source folder per pack.
5. Use a ComfyUI **API-format** workflow (flat node map), not a UI graph export.
6. Validate every JSON with a parser. **Numbers that feed typed nodes stay bare** (`"width": {{width}}`, `"height": {{height}}`, `"seed": {{seed}}`), exactly as the official templates do: a quoted `"{{width}}"` arrives as a string and nodes such as `ComfyMathExpression` fail with `'>' not supported between 'str' and 'int'` — only inside the app, never in an engine test that substituted real numbers. Text and filenames stay quoted (`"unet_name": "{{unet}}"`). A bare placeholder is not valid JSON until substituted, so *any tool you write must handle both forms* — and must preserve which form each placeholder used. Substitute quoted `"{{x}}"` and bare `{{x}}` with **different sentinels** and invert each separately; a single blind substitution turns `"unet_name": "{{unet}}"` into `""sentinel""` on the way in, or drops the quotes on the way out. Assert after the round trip that every placeholder name survived *with the same quoting*.
7. Install via an idempotent Windows installer.
8. Write JSON as UTF-8 **without BOM**; preserve Unicode/emoji.
9. Add the LoRA marker node (§5) and a `tagline` (§6) to every preset.
10. Confirm model/pack/workflow/thumbnail all exist; restart SimpliGen; check the newest log.
11. Don't claim success on file copy alone — confirm the pack loads and ideally that a test generation completes.

---

## 3. Research the model
For Civitai, the public API is easier to parse than the web page. (Note: Civitai **requires auth to download** model files — download via the site/logged-in client; HuggingFace files are open and can be fetched directly.)
```powershell
$m = Invoke-RestMethod 'https://civitai.com/api/v1/models/<ID>'
$ver = $m.modelVersions | Select-Object -First 1
$ver | Select-Object name, baseModel
$ver.files | ? {$_.type -eq 'Model'} | Select-Object name, @{n='GB';e={$_.sizeKB/1MB}}
$ver.images | ? {$_.meta.sampler} | Select-Object -First 3 -Expand meta   # sampler/steps/cfg/clip skip
$ver.images | ? {$_.type -eq 'image'} | Sort-Object nsfwLevel | Select -First 1 -Expand url  # cleanest thumb
```
Record: base model, exact filename, full-checkpoint vs UNet-only, VAE/encoder/custom-node needs, CLIP skip, sampler/scheduler, steps/CFG, native sizes, recommended prompt prefix + negative. Image metadata is usually the best source for settings. For video/LoRA-accelerator models found as ComfyUI workflow exports (Civitai "Workflows" resource type, or a linked custom-node repo's README), the node graph itself and the repo's README are the best source — check the repo's own `pyproject.toml`/`requirements.txt` for real dependencies rather than assuming.

### Detect architecture from the safetensors header (don't trust the name)
Read the header (first 8 bytes = little-endian header length, then that many bytes of UTF-8 JSON) and inspect key prefixes:
- `conditioner.embedders.*` + `first_stage_model.*` → **SDXL / Illustrious / Pony** full checkpoint (~6.5 GB).
- `cond_stage_model.*` + `first_stage_model.*` → **SD 1.5** full checkpoint (~2 GB).
- `*.blocks.*adaln_modulation_cross_attn*` (prefix `net.` or `model.diffusion_model.`) → **Anima / Cosmos** UNet-only (~4 GB); load via `UNETLoader`.
- `model.diffusion_model.blocks.*attn.*weight_scale` → **Krea-2** DiT (fp8 ~12 GB).
- Flux / Z-Image / Qwen / Boogu are their own UNet/DiT families.

---

## 4. Workflow families (ComfyUI API format)
SimpliGen substitutes these placeholders at generation time:
```text
{{checkpoint}} {{unet}} {{clip}} {{vae}} {{prompt}} {{negative_prompt}}
{{width}} {{height}} {{seed}} {{steps}} {{cfg}} {{denoise}}
```
Any extra `image.<key>` or `video.<key>` field in the pack is also exposed as `{{key}}`. Sampler names are machine ids: `euler`, `euler_ancestral`, `dpmpp_2m`, `dpmpp_2m_sde`, `dpmpp_2s_ancestral`, `dpmpp_sde`, `er_sde`, `res_multistep`. Schedulers: `normal`, `karras`, `simple`, `exponential`, `lcm`, `beta`.

**4.1 Conventional checkpoint** (most SD 1.5 / SDXL): `CheckpointLoaderSimple` → encoders → `KSampler` → `VAEDecode` (vae from `["4",2]`) → `SaveImage`.

**4.2 CLIP Skip 2** (Illustrious, Pony, most anime): insert between CLIP and both encoders, and route both encoders to it:
```json
"10": { "inputs": { "stop_at_clip_layer": -2, "clip": ["4", 1] }, "class_type": "CLIPSetLastLayer" }
```

**4.3 External VAE** (e.g. SD 1.5 anime, which looks washed-out on its baked VAE → use `kl-f8-anime2`): add `VAELoader { "vae_name": "{{vae}}" }`, point `VAEDecode.vae` at it, and set `"vae"` in the pack.

**4.4 UNet + encoder + VAE (Anima / Cosmos):**
```text
UNETLoader → ModelSamplingAuraFlow {shift:3} → KSampler (er_sde / simple)
CLIPLoader {type:"stable_diffusion"}  (Qwen 0.6B encoder)
VAELoader  (Qwen-Image VAE)
Positive text preamble: "You are an assistant designed to generate <high quality / anime> images based on textual prompts. <Prompt Start>\n{{prompt}}"
```
Files go in their own folders: UNet → `diffusion_models\`, encoder → `clip\`, VAE → `vae\`. Turbo/distilled variants: ~12–16 steps, CFG 1.

**4.5 Krea-2 DiT:** `UNETLoader {weight_dtype:"default"}` + `CLIPLoader {type:"krea2"}` (Qwen3VL encoder) + `VAELoader` (Qwen-Image VAE); positive `CLIPTextEncode` → `ConditioningZeroOut` for the negative (CFG 1); `KSampler euler / simple, 8 steps, cfg 1`. No `ModelSamplingAuraFlow`.

**4.6 Two-pass hi-res:** base KSampler → `VAEDecode` → `ImageScaleBy {lanczos, 1.5}` → `VAEEncode` → 2nd KSampler (denoise ~0.1, ~4 steps) → `VAEDecode` → SaveImage.

**4.7 Custom nodes:** clone the repo into `engine\ComfyUI\custom_nodes\` (the bundled engine loads custom nodes). Some nodes happen to be present on most machines, but a preset may only rely on what it declares in `extensions[]` (§7.6). SimpliGen has no custom UI slider, so to expose a node parameter you can repurpose the `steps`/`cfg` slider (route `{{cfg}}` into the node param and hardcode the sampler cfg). See §7.3 for the two very different *kinds* of "custom node dependency" — a git clone is not always the whole story.

**Minimal checkpoint workflow** (add the LoRA marker from §5):
```json
{
  "4": { "inputs": { "ckpt_name": "{{checkpoint}}" }, "class_type": "CheckpointLoaderSimple" },
  "5": { "inputs": { "width": {{width}}, "height": {{height}}, "batch_size": 1 }, "class_type": "EmptyLatentImage" },
  "6": { "inputs": { "text": "{{prompt}}", "clip": ["4", 1] }, "class_type": "CLIPTextEncode" },
  "7": { "inputs": { "text": "{{negative_prompt}}", "clip": ["4", 1] }, "class_type": "CLIPTextEncode" },
  "3": { "inputs": { "seed": {{seed}}, "steps": {{steps}}, "cfg": {{cfg}}, "sampler_name": "dpmpp_2m", "scheduler": "karras", "denoise": {{denoise}}, "model": ["4",0], "positive": ["6",0], "negative": ["7",0], "latent_image": ["5",0] }, "class_type": "KSampler" },
  "8": { "inputs": { "samples": ["3",0], "vae": ["4",2] }, "class_type": "VAEDecode" },
  "9": { "inputs": { "filename_prefix": "<preset-id>", "images": ["8",0] }, "class_type": "SaveImage" }
}
```

---

## 5. LoRA support — the `simpligen_lora_1` marker (add to every preset)
SimpliGen shows the user LoRA picker only if the workflow contains a node with **id `simpligen_lora_1`**, class **`Power Lora Loader (rgthree)`**, titled "SimpliGen User LoRAs". Place it right after the model/clip source; route everything downstream through it (transparent passthrough when no LoRA is selected).
```json
"simpligen_lora_1": {
  "inputs": {
    "PowerLoraLoaderHeaderWidget": { "type": "PowerLoraLoaderHeaderWidget" },
    "➕ Add Lora": "",
    "model": ["4", 0],
    "clip":  ["4", 1]
  },
  "class_type": "Power Lora Loader (rgthree)",
  "_meta": { "title": "SimpliGen User LoRAs" }
}
```
Wiring: redirect every consumer of the checkpoint model output `[ckpt,0]` → `["simpligen_lora_1",0]` and clip output `[ckpt,1]` → `["simpligen_lora_1",1]`; the marker itself points back to the loader. For **UNet families**, the marker takes model from `UNETLoader[,0]` and clip from `CLIPLoader[,0]`. VAE is not routed through the marker.
- Preserve the `➕` key — write JSON with UTF-8 (no BOM), don't let it get mangled.
- Subgraph-namespaced workflows (node ids like `75:70`, e.g. some Flux `SamplerCustomAdvanced` graphs) don't take this flat marker cleanly — wire LoRA there manually in the graph editor or skip.
- LoRA compatibility: SDXL-family LoRAs (incl. Illustrious, Pony) load on any SDXL/Illustrious/Pony preset (effect varies off the native base). They do NOT load on SD 1.5 / Krea-2 / Anima / Z-Image. There is no reliable cross-architecture LoRA conversion — retrain for the target base.
- If a pack adds its own baked-in accelerator LoRA (e.g. a "turbo" LoRA, §7), that node is **separate** from `simpligen_lora_1` and goes further downstream in the chain — the user LoRA marker still comes first, right after the model/clip source.

---

## 6. Pack schema (image presets)
This is a **generate** preset. For an upscale / restoration tool (Enhance page) see §8 — the shape is different.
```json
{
  "id": "<slug>-pack",
  "name": "<display name>",
  "version": "1.0.0",
  "author": "<creator>",
  "nsfw": false,                                           // REQUIRED - drives the store's "Hide mature" filter
  "description": "<desc>",
  "tags": ["Local", "<family>", "<style>"],
  "minComfyuiVersion": "v0.33.0",                          // optional; blocks install on older engines
  "addedAt": "2026-08-24",                                 // optional ISO date, for "Latest" ordering
  "presets": [{
    "id": "<preset-id>",
    "name": "<display name>",
    "tagline": "<short plain line shown under the name in the store/pickers>",
    "icon": "✨",
    "previewImage": "previews/<preset-id>.jpg",          // SOURCE = relative; INSTALLED = local-file:/// absolute
    "description": "<short desc>",
    "tags": ["<style>", "<family>", "Local"],
    "enabled": true,
    "template": "sdxl",                                    // "booru" tag-trained anime, "wan-video" video
    "promptStyle": "natural",                              // optional; pairs with template
    "ui": { "visibleFields": ["content","aspectRatio","shotType","environment","lightingSource","atmosphere"] },
    "image": {
      "supports": ["local"], "provider": "comfyui",
      "displayModel": "<name>", "baseModels": ["sdxl"],
      "workflow": "workflows/<preset-id>.json",
      "checkpoint": "<file>.safetensors",                  // OR "unet" + "clip" + "vae" for UNet families
      "checkpointUrl": "https://civitai.com/api/download/models/<verId>",  // or unetUrl/clipUrl/vaeUrl
      "steps": 30, "cfg": 7, "denoise": 1,
      "negativePrompt": "<neg>",
      "resolutionOverrides": {
        "1:1": {"width":1024,"height":1024}, "2:3": {"width":832,"height":1216}, "3:2": {"width":1216,"height":832},
        "3:4": {"width":896,"height":1152}, "4:3": {"width":1152,"height":896},
        "9:16": {"width":768,"height":1344}, "16:9": {"width":1344,"height":768}
      },
      "controls": { "steps": {"min":20,"max":45,"step":1}, "cfg": {"min":3,"max":10,"step":0.5} },
      "requirements": { "minVramGB":8, "recommendedVramGB":12, "minRamGB":16, "sizeGB":6.5 }
    }
  }]
}
```
- **Resolutions:** SD 1.5 = 512-based (512/512, 512/768, 768/512); SDXL/Illustrious/Pony = 1024-based. All dimensions divisible by 8. Use the creator's buckets when published.
- **What the size picker does (apps 1.96.0 and 1.96.1).** Since 1.96.1 the app hides the size picker on any card whose workflow has none of `{{width}}`, `{{height}}`, `{{latent_width}}`, `{{latent_height}}`, and shows "This model keeps the size of your input picture" instead; edit and swap cards that take their size from the input need nothing more. A card can force it either way with `"sizeFromInput": true` or `false`. Since 1.96.0 the picker also has a custom width x height (each divisible by 16), which runs locally only and reaches the workflow as `{{width}}`/`{{height}}`, so a graph must not assume the sizes in its own table. The app's default table gained 21:9 (1344x576), 2:1 (1408x704) and 1:2 (704x1408); list a ratio in `resolutionOverrides` if your model needs another size for it.
- **`template`:** `booru` for tag-trained anime, `sdxl` for natural language.
- Filenames, pack id, preset id, workflow reference, and installer destinations must agree exactly (lowercase hyphenated ids).
- **`minComfyuiVersion` is read per pack, not per preset.** Put it at the pack's top level; one on a preset is ignored. `minAppVersion` (e.g. `"1.77.0"`) sits in the same place and gates on the app version instead of the engine.
- **Say "Mature", not "NSFW", in your own wording**: pack and card names, taglines, descriptions, tags (`"Mature"`) and `displayModel`. The app's own filter is called "Hide mature", and the store maintainer asked for this in October 2026 because payment reviewers object to the other word. Third-party model names stay exactly as their creators wrote them, and so do prompt tokens a model reads (a card that tells the user to put `nsfw` in the negative keeps saying so). Never rename a shipped pack or preset id or a model filename to fix wording: a new id makes a duplicate store listing and orphans existing installs. The `nsfw` field keeps its name. A single adult card in an otherwise general pack can carry `"nsfw": true` on the preset; since 2026-10-29 the store hides that card alone instead of the whole pack.
- **"Built with" credits (app 1.99.0).** A `credits` list puts linked names in the preset window, the Generate header and the Gallery sidebar:
  ```json
  "credits": [ { "label": "Dark Beast Krea 2 by <creator>", "url": "https://civitai.com/models/<id>" } ]
  ```
  `url` must be https, `label` at most 60 characters, and at most three are shown. Put it at the preset's top level, or at the pack's top level, from where the app copies it to every card (the audio packs do this). Use it where a model's creator or licence asks for credit: on Civitai, a model whose `allowNoCredit` is false (`/api/v1/models/<id>`). This repo credits the Civitai creator on every such card since 2026-12-15.

**6.1 Downloads the store will serve: `checksums` and pinned URLs.** The store checksums every model entry a pack declares and refuses to publish the pack if even one cannot be pinned. You can supply the hashes yourself with a pack-level map, which is also how a Civitai file gets pinned:
```json
"checksums": {
  "https://huggingface.co/Comfy-Org/<repo>/resolve/<40-char commit>/<path>/<file>.safetensors": "<sha256>",
  "https://civitai.com/api/download/models/<versionId>": "<sha256>"
}
```
- **Pin Hugging Face URLs to a commit** (`/resolve/<sha>/...`, not `/resolve/main/...`). A repo owner can move or rename a file at any time; `main` URLs then 404 for every new user while your PC keeps working (the H3 latent upscaler moved into a subfolder on 2026-09-22 and broke H3 Refine and Two-Stage until they were repinned). Get the commit from `https://huggingface.co/api/models/<owner>/<repo>` (`sha`) and the file hash from the `X-Linked-Etag` response header.
- Civitai: take the SHA-256 from `https://civitai.com/api/v1/model-versions/<versionId>` (`files[].hashes.SHA256`) and compare it with the file on disk before shipping. The app downloads Civitai files with the user's Civitai token; if a user has none, they are asked for one.
- Small non-LFS files on Hugging Face (config.yaml, vocab.json) have no content-hash ETag; the store now hashes those itself, but prefer packs that do not need them.
- **Declare each file's byte size in `sizes` (new packs, from app 1.95.0).** Inside every preset's `image` or `video` block, beside its other fields: `"sizes": { "<download url>": <bytes>, ... }`, keyed by the exact URL string the block declares. The app judges a model file on disk against it: a shorter file is not ready, and the download replaces it. With no declared size (and no record of the app having finished that download itself) the app only checks that the file exists, so a download cut short before 1.95 passes as installed and fails at run time. Fill it with `python tests/check_declared_sizes.py --write packs/<slug>/<manifest>.json` and check it without `--write`, which must print `problems: 0`. The script asks the host for each size (it matched all 12 sizes in the official core pack, 2026-11-26) and sends the token in `CIVITAI_API_TOKEN` with Civitai links (that path is not yet tried on a real Civitai file). Extra entries are harmless: the official core pack repeats one pack-wide map in every preset. Packs published before 2026-11-26 have no `sizes` and are deliberately left that way for now; adding them to an existing pack needs a version bump, which shows every user of that pack an update badge.
- **A file that later goes paid on Civitai does not hold the pack.** The creator of Dark Beast Krea 2 made its FP8 file paid; the Krea 2 pack kept syncing with that card in it (1.7.0, 2026-10-06). New users simply cannot download that one file, so say so in the card's description and offer a replacement card. A pin that fails during one sync run is usually a temporary Civitai failure: the sync keeps the last good version live, and from the store update after 2026-10-08 the warning names the URL and the reason. **`paidAccess` is the ONLY field that answers this, and `availability` / `earlyAccessConfig` will mislead you.** On 2026-11-07 the Dark Beast FP8 version (3078453) reported `availability` null and `earlyAccessConfig` null, and a user downloaded the file at full speed, and both of those were taken as proof the paywall had gone. It had not: the same payload carries `paidAccess: {"permanent": true, "endsAt": null}`, and that user had unlocked the model by spending Buzz. The wrong reading shipped in krea-2 1.10.1, stripping a true warning off three cards and the README, and was reverted in 1.10.2. The rule: read `paidAccess` from `https://civitai.com/api/v1/model-versions/<versionId>` and nothing else. `availability` and `earlyAccessConfig` describe *early access*, a separate mechanism, and are null on paid models. **A successful download proves only that whoever ran it has access**, since Civitai paywalls are per-account unlocks - never take one user's working download as evidence that a file is free.
- **A version like `1.7.0+gedaf31a` in the store is the store re-serving your pack, not something you pushed.** It appears when content changed without a version bump from you: a linked model file got new bytes upstream (the store re-pins to the new sha256), content changed with no bump, or the store added a required extension itself. The suffix stays until something changes again. A version bump from you is always served exactly as written, never gets a suffix, and replaces one that was there. App 1.71.0 is the first build that offers these re-served versions to people who already have the pack; before it they were silently skipped (since late September 2026), and a pack could flip between `1.9.1+g13b3bc7` and `1.9.1` on consecutive syncs. If a version in the sync report looks wrong, give the pack id to the store maintainer.
- **The sync runs on a timer, not on your push.** It runs every six hours, about 1 AM, 7 AM, 1 PM and 7 PM Eastern (2 AM, 8 AM, 2 PM and 8 PM in daylight time), and posts a report to the store's Discord channel when something changed: `N new / N updated, N warnings`, the repo commit it read, and `N packs seen · N live · N held`. Compare that commit with your `git log` to see whether a push made it. A push is in the store within hours; nobody needs to be asked.
- **What switches a card's cloud off.** A community card that also runs in the cloud needs the store maintainer's approval again after a change to its content: the workflow, or text inside the `image` / `video` block such as control and slot labels. The report then says `content changed; cloud switched off for <cards> until re-approved`. Local use is never affected. Name, description, tagline, tags, `requirements` (notes included) and `promptFamily` do not count, so a wording pass keeps the cloud on.
  - Since December 2026 an automatic review re-approves a changed card by itself when the change brings no new code or model files: adding `supportsLoop` switched cloud off on 21 cards at the 2026-12-11 sync, and the review put them back on minutes later. The report line still appears and does not say it was undone.
  - `credits` counted as content at the 2026-12-16 sync (24 cards switched off and straight back on); the store maintainer has taken them out of the check from the following backend update.
- **A gated Hugging Face repo must also be accepted by the store's own account.** The store pins every file with its own Hugging Face login, so a pack whose files sit behind a licence gate is held with `unresolved-pins` until the store maintainer accepts that gate (Ideogram 4.6, 2026-12-11). Give the pack-level `checksums` for those files and tell the maintainer about the repo before the first push.
- **`anomaly: N packs changed content in one sync (tripwire 12)`** is a warning line only. It switches nothing off, so a catalogue-wide sweep can go out as one push.
- **`<pack>: pin resolution failed on re-sync; keeping the previous live version`** means the store could not re-pin one of the pack's model URLs, and users keep getting the older version until it can. Check every `*Url` in the pack (with a Civitai token): a link answering 404 or 410 is yours to fix. If every link answers and the hashes match, it is usually transient on the store's side; wait one more report before changing anything.
- **Retiring a pack: `"deprecated": true`** at the pack's top level, with a version bump. The store stops offering it to new users, and people who have it keep it and can still run it. Say in the description what replaces it. Deleting the pack from the repo instead gives existing users no warning, and putting it back later needs another bump (§7.6).

**6.2 Character picker: `characterContract.maxCharacters`.** From app 1.65.0 the cast picker lets a user put several saved characters into one generation, up to the number the preset declares. Undeclared means **1**. Declare it on presets whose reference slots are interchangeable subjects, and leave it at 1 when each slot has a fixed meaning (person + outfit, first + last frame):
```json
"characterRoles": ["identity_edit"],
"characterContract": { "placeholders": ["prompt"], "inputImage": "ref_image_1", "maxCharacters": 4 }
```
Characters and uploaded reference pictures share the same slots, so `maxCharacters` should not exceed `acceptsReferenceImages.max`. Verified 2026-09-22: four characters cast on a 4-slot Qwen edit card all reached the render, each `@name` rewritten to `[image N]`.

**6.3 Dropping the app's prompt suffix: `image.values.quality`.** For cards on the `sdxl` prompt template the app appends ` high quality, detailed, sharp focus.` to the user's prompt. A style checkpoint that reads those words as an instruction (a flat-colour or anthro model, for example) gets pulled toward a generic look. Remove the suffix for one card with an empty value **inside the `image` block**:
```json
"image": { "values": { "quality": "" }, "workflow": "workflows/<file>.json" }
```
A `values` key at the preset's top level is silently dropped, because the app stores only the `image` / `video` blocks; the official social-girls pack is the reference for the position. Verified 2026-10-03 on the Fwaun Tune and Wulver cards of Krea 2 Art & Styles (three seeds each, before and after). The Wan template appends ` high.`; the LTX 2.5 and H3 video cards append nothing.

**6.4 The Assistant: `promptFamily` and the description.** The app's Assistant (and the MCP `get_prompt_guide` tool) gives each card a prompting guide for its model. Official cards are mapped by the store; a community card names its guide with `promptFamily` **inside the `image` or `video` block** (a top-level one is not read):
```json
"video": { "promptFamily": "minimax-h3-video", "workflow": "workflows/<file>.json", ... }
```
- Use the family of **the model that reads the prompt**: an H3 card is `minimax-h3-video` whatever the checkpoint, an upscaler with a diffusion pass that takes a prompt uses that model's family. `no-prompt` is only for a workflow with no `{{prompt}}` at all.
- The live list is the `families` map of `https://www.simpligen.io/presets/prompt-guides/index.json`. On 2026-11-22 it held: `anima`, `boogu-image`, `ernie-image`, `fibo-edit`, `flux-2`, `flux-klein`, `flux-klein-edit`, `gemini-image-edit`, `google-imagen`, `google-veo`, `gpt-image`, `hidream-i1`, `hidream-o1`, `ideogram-4`, `iris`, `krea-2`, `krea-2-edit`, `ltx-2`, `ming-image`, `minimax-h3-image`, `minimax-h3-image-edit`, `minimax-h3-swap`, `minimax-h3-video`, `moss-image`, `moss-image-edit`, `no-prompt`, `pony`, `qwen-image`, `qwen-image-21`, `qwen-image-21-edit`, `qwen-image-edit`, `sd15`, `sdxl` (realistic and artistic SDXL), `sdxl-booru` (Illustrious and NoobAI, realism included), `wan-2.2`, `z-image`. The store's index decides what exists. An unknown name falls back to the generic guide with no error, so check it: after the store update is installed, `get_prompt_guide` on `community--<pack>:<preset>` must return your `family` and `generic: false`. Before that update the store copy reads null even when the sync has the field. If no family fits your model, leave the field out and ask the store maintainer; one guide per model is the rule.
- **Prompt rules belong in the description.** From the app release after 1.79.0 a community card's description is added under its guide, and the Assistant is told to follow it where it says what to type. `requirements.notes` never reaches the Assistant. So write the typing instructions exactly: trigger words, the tag style, what goes in each reference slot, and whether the card adds a trigger or tags by itself.
- **The Improve button (app 1.89.0) makes this user-facing.** Next to Subject & Action, Improve has the Assistant rewrite what the user typed with the card's guide, then the description, and puts the result back in the box (Undo restores the original). It is greyed out while the box is empty. A card with no family gets the generic guide's rewrite. When the family's guide describes a different prompt format from your workflow's (the live H3-Image guides describe a node pack's text wrapper our graphs do not use), leave the family off and put a short `What to type:` paragraph in the description: the description is read after the guide and wins. An optional `promptNotes` field (Assistant-only, never shown in the store) exists for text too long for the description; no card in this repo uses it yet.
- **Write the description for a person choosing a card.** App 1.79.0 shows it in full (an info button on every preset, and list view), so readability matters more than length. Say what the card is good at and when to pick it over its neighbours, triggers and slot instructions, and any download catch (gated repo, paid file). Leave test dates, engine versions and measurements out unless they help someone choose; put the numbers in `requirements.notes`, where they are kept. No licence paragraph: Civitai licence terms stay in your own records.

**6.5 The model-format lines.** File names lie about quantisation (several "int8-convrot" files are plain int8, one "INT8" file is fp8), so state the format read from the file itself:
- **Every card's description ends with a paragraph `Model format: <format>.`**, using one of: `int8 ConvRot`, `plain int8 without ConvRot`, `fp8`, `bf16` / `fp16` / `fp32 (not quantized)`, `GGUF Qx`. Read it from the safetensors header (a ConvRot layer carries `"convrot": true` in its `comfy_quant` JSON, or the file has `__metadata__._quantization_metadata`); for a sign-in-gated Civitai file use `files[].metadata.fp` from `/api/v1/model-versions/<id>`. A card with two large models names both.
- **The pack description opens with `Model format: X. Steps: N by default.`** (a mixed pack: `Model format and default steps by card: <card>: <format> at N steps; ...`). The Preset Store's pack window shows only the pack `description`, as one paragraph with line breaks collapsed, so this is the one place a person sees the format before installing.

---

## 7. Video presets

Video presets follow the same overall pack shape as image ones (§6), but the per-preset media block is called **`video`** instead of `image`, and both the schema and the typical workflow graph differ enough to warrant their own section. Cross-reference, all shipped and working in this repo: `packs/wan22-i2v-gguf/` (dual-expert GGUF, image-to-video), `packs/minimax-h3-10eros-turbo/` (single checkpoint + baked accelerator LoRA, three variants off one model file), and `packs/minimax-h3-solattn/` (the fullest example of reference inputs — nine image slots, audio and video references).

**7.1 Video pack schema.** A `video` block replaces `image`, with these differences:
```json
"video": {
  "supports": ["local"],
  "displayModel": "<name>",
  "baseModels": ["<family>"],
  "workflow": "workflows/<preset-id>.json",
  "duration": { "type": "slider", "min": 5, "max": 15, "default": 5, "step": 1, "unit": "seconds", "vramScalesWithDuration": true },

  // ---- User inputs. See 7.5 - getting these wrong rejects the render before it starts.
  "acceptsReferenceImages": { "min": 1, "max": 2,
                              "slotLabels": ["First frame", "Last frame (optional)"] },
  "acceptsReferenceAudios": { "min": 0, "max": 3 },
  "acceptsReferenceVideos": { "min": 0, "max": 3, "soundtrack": true },
  "acceptsAudio": true,                                  // a single audio track (lip-sync presets)
  "requiresImage": false,                                // legacy single-image flag; prefer acceptsReferenceImages

  // Single-checkpoint models (e.g. MiniMax H3): same core fields as image packs,
  // plus audio_vae for models that emit a synced audio stream
  "unet": "<file>", "unetUrl": "...", "clip": "<file>", "clipUrl": "...", "vae": "<file>", "vaeUrl": "...",
  "audio_vae": "<audio_vae_file>",                       // exposed as {{audio_vae}}; still needs an extraModels entry to download
  "spatialUpscaler": "<file>", "spatialUpscalerUrl": "...",   // two-pass latent upscale presets
  // Extra model files beyond the core fields (audio VAEs, baked accelerator LoRAs) go here -
  // each entry is its own download, `dir` is the exact engine\models\<dir>\ subfolder name:
  "extraModels": [
    { "dir": "vae",   "filename": "<audio_vae_file>", "url": "..." },
    { "dir": "loras", "filename": "<turbo_lora_file>", "url": "..." }
  ],

  // Dual-expert models (e.g. Wan 2.2 high/low-noise) use arrays instead of single unet/clip/vae fields:
  "unets": [ { "filename": "<high_noise_file>", "url": "..." }, { "filename": "<low_noise_file>", "url": "..." } ],
  "loras": [ { "filename": "<high_noise_lora>", "url": "...", "strength": 1 }, { "filename": "<low_noise_lora>", "url": "...", "strength": 1 } ],

  "steps": 20,
  "negativePrompt": "",
  "controls": { "steps": { "min": 10, "max": 30, "step": 1, "affectsCost": true },
                "sparse_attention": { "type": "boolean", "default": true, "note": "<what it changes>" } },  // a switch, app 1.77.0+
  "sparse_attention": true,                              // the switch's card-level value - needed as well, see below
  "extensions": [ { "name": "<custom-node-repo-name>", "url": "https://github.com/...",
                    "pinnedCommit": "<40-char sha>",     // see 7.6 - shared across packs
                    "description": "<why it's needed>" } ],

  // ---- Accelerators the APP owns. Declare support; do not bake the node in. See 7.7.
  "supportsSage": true,
  "supportsSolAttn": true,
  "supportsSpectrum": true,
  "supportsLoop": true,                                   // H3 T2V/R2V only, app 1.98.0+; see 7.10

  "resolutionOptions": [                                  // NOT resolutionOverrides - a list of tiers, each labelled with the VRAM it needs
    { "label": "480p", "minVramGB": 12, "aspects": { "16:9": {"width":864,"height":480}, "1:1": {"width":640,"height":640} } },
    { "label": "720p", "minVramGB": 16, "maxDurationSeconds": 10, "aspects": { "16:9": {"width":1280,"height":720} } }
  ],
  "defaultResolutionTier": 0,                             // index into resolutionOptions, not a label
  "reclaimVramBeforeDecode": true,                        // unload the model before VAE decode on tight cards
  "vramModel": { "floorGB": 8, "gbPerMpSecond": 0.38 },   // lets the app predict VRAM from resolution x duration
  "requirements": { "minVramGB": 12, "recommendedVramGB": 16, "minRamGB": 48, "sizeGB": 41, "notes": "<free-text caveats>" }
}
```
Key differences from image presets, spelled out:
- `resolutionOptions` (array of `{label, minVramGB, aspects}` tiers) replaces `resolutionOverrides` (flat aspect→size map) — video models often have a ladder of supported resolutions, not one fixed native size.
- **A tier's `minVramGB` warns; it never blocks.** On a smaller card the resolution chip shows "!" with the tooltip `Requires N GB VRAM (you have M GB)`, and the tier can still be picked. So keep heavy tiers and label them honestly rather than leaving them out: removing a tier that is slow on 12 GB takes it away from everyone with 16 or 24 GB. Set the figure from what you measured in the app (§13), and say in the description what a smaller card should expect (for example "runs on 12 GB but takes 4 to 20 minutes instead of 3").
- **`vramModel` replaces the tier figures when it is set.** With `"vramModel": {"floorGB": F, "gbPerMpSecond": G}` and `duration.vramScalesWithDuration: true`, the app computes the need as the larger of F and G × megapixels × seconds (rounded up), for every tier, and ignores each tier's `minVramGB`. That suits a model whose memory grows smoothly with size and length. It cannot express "slow at this size on 12 GB, fine at any length on 24 GB"; use plain tier figures for that.
- **`maxDurationSeconds` on a tier** caps the duration at that resolution: the server clamps a longer request and the slider stops there. Use it where a model is unstable or runs out of memory past a length at one size only, instead of shortening the slider for every tier.
- **A boolean switch (app 1.77.0).** A `controls` entry with `"type": "boolean"`, a `default` and a `note` shows as an on/off switch under More Advanced Options. The workflow reads it as a placeholder feeding a core switch node: `"switch": "{{sparse_attention}}", "on_true": [...], "on_false": [...]`; the switch inputs are lazy, so the unused branch never loads its model. A switch needs **two** entries, as with `steps`: the `controls.<name>` entry (the UI) and a card-level `"<name>": true` in the same block (the value). With only the controls entry, a run that does not pass the option, such as one from the agent route, fails with `missing render settings {{<name>}}`. Set `"minAppVersion": "1.77.0"` on the pack: an older app leaves the placeholder unfilled. Reference: `packs/minimax-h3-fasth3-omni-tts/`.
- **A ratio only exists where a tier defines it.** The tier's `aspects` map is merged over a built-in default table, so a ratio the tier does not list falls back to a fixed size whatever tier is selected. Up to app 1.69.0 the Generate screen still offered 3:2 and 2:3 on every video card, and on H3 they rendered at 1152x768 even at 480p: the same 5 min 13 s of sampling at tier 0 as at tier 4 (measured 2026-10-06). From 1.70.1 every surface that offers a ratio (the Generate screen, the agent API, recipe steps) asks one function, `supportedAspectRatios`, which returns the keys of the selected tier's `aspects` map, or the whole default table when the preset has no tiers or the tier has no `aspects`. Checked on app 1.71.0 (2026-10-08): the function and its tests are in the app bundle, and the agent route refuses 3:2 on an H3 card with `Unsupported aspectRatio "3:2" ... Supported: 1:1, 16:9, 9:16, 4:3, 3:4, 21:9`; and the Generate screen's Aspect Ratio list on an H3 text-to-video card shows exactly those six, with 3:2 and 2:3 gone. Per the release notes it moves the user to the closest supported ratio when the preset or tier changes (that jump was not exercised). So a ratio is offered exactly where you list it: list every ratio you want in **every** tier, since a ratio present in only some tiers makes the picker jump as the user changes resolution, and on apps before 1.70.1 falls back to the default size in the tiers that lack it.
- `reclaimVramBeforeSampling` / `reclaimVramBeforeDecode` (booleans in the media block, image or video) make the app insert an unload-all-models step before the sampler's latent input or before the decode. Use `reclaimVramBeforeSampling` when the text encoder would otherwise stay on the card next to a model that fills it; it is required with the GGUF DynamicVRAM loader (§7.6c). `reclaimVramBeforeDecode` assumes the decode is the last heavy step.
- `duration` (slider config) has no image equivalent.
- A single checkpoint model uses the same `unet`/`clip`/`vae` core fields as an image UNet-family pack, **plus** `extraModels[]` for anything beyond those three (most commonly an audio VAE and/or a baked accelerator LoRA).
- **An `extraModels` `dir` the engine has never seen needs an engine restart after the first download.** The app writes `extra_model_paths.yaml` only when the engine starts, so a folder created by the download (`frame_interpolation`, `pdd_acc`) is not mapped yet and the first run fails with `Value not in list`. Say in the card description to quit and reopen SimpliGen once after "Install preset locally" finishes, and when testing through the agent tools call `restart_engine` after `prepare_preset`.
- A dual-expert model (two diffusion models sharing one CLIP/VAE, e.g. Wan's high-noise/low-noise split) uses `unets[]`/`loras[]` arrays instead of singular `unet`/`lora` fields.
- `extensions[]` (not `requirements.notes` alone) is where you list required custom nodes for the reader's benefit; **also** register the node's real `class_type` name(s) in `build-zips.py`'s `CUSTOM_NODES` dict (§12) so the generated installer readme actually warns about it — `extensions[]` in the pack JSON is documentation, `CUSTOM_NODES` in the generator is what makes that documentation actually appear in the shipped zip.

**7.2 Typical video workflow shape** (single-checkpoint, text-to-video, audio-synced — e.g. MiniMax H3):
```text
UNETLoader → CLIPLoader → simpligen_lora_1 (§5) → [optional: accelerator LoRA node] →
  ├─→ BasicGuider (conditioning) ─┐
  └─→ BasicScheduler (steps)      ├─→ SamplerCustomAdvanced (+ RandomNoise, KSamplerSelect) →
                                   ┘     VAEDecode (video) + VAEDecodeAudio (audio) →
                                         CreateVideo (fps, audio) → SaveVideo
```
This `RandomNoise`/`BasicGuider`/`KSamplerSelect`/`BasicScheduler`/`SamplerCustomAdvanced` chain (rather than a single `KSampler` node) is the common pattern for models with more exotic sampling needs (flow-matching schedules, dual video/audio streams). A dual-expert model (Wan-style) instead runs two `KSamplerAdvanced` passes in sequence (high-noise steps, then low-noise steps) between a shared conditioning stage and a shared `VAEDecodeTiled`.

**7.3 Custom node dependencies: two very different tiers.** Not every "clone this repo" requirement is equally risky:
- **Pure-Python, no extra pip deps** (e.g. `ComfyUI-MiniMax-H3-Turbo`): `git clone` into `custom_nodes\`, restart, done. Check the repo's `pyproject.toml` `dependencies = []` (or absence of a `requirements.txt` beyond stdlib/torch/comfy internals) to confirm this before promising it'll be simple.
- **Needs a compiled Python package too** (e.g. `sageattention`, which some SageAttention-based nodes require): this is a materially bigger ask. On Windows, `pip install sageattention` from PyPI typically wants to compile from source, which needs `nvcc` (CUDA Toolkit) and a matching MSVC linker — **SimpliGen's bundled Python has neither**, and its embeddable-Python distribution also lacks `Python.h`/`python3XX.lib`, which additionally blocks Triton's own JIT compiler (a dependency of some SageAttention code paths) from working even if a prebuilt `sageattention` wheel installs cleanly. Prebuilt Windows wheels exist for some exact torch/CUDA/Python combinations (search GitHub releases, e.g. the `woct0rdho/SageAttention` and `woct0rdho/triton-windows` forks) but are not guaranteed to match your exact engine build. **Verify a specific node's actual runtime dependency chain before shipping a preset that depends on it** — a node existing and importing successfully does not mean its default configuration will run without a compiler toolchain this app doesn't have.

**7.5 Reference inputs: the `acceptsReference*` fields.** This is the single easiest way to ship a preset that cannot run at all. A video workflow that takes user pictures carries placeholders like `{{ref_image_1}}`, `{{ref_image_2}}`, `{{ref_2_enabled}}`. **Those are filled from the preset's `acceptsReference*` declarations, not from the workflow.** Omit them and generation is rejected before a single step runs, with `missing render settings {{ref_2_enabled}}, {{ref_image_1}}, ...`. Nothing about the workflow file looks wrong; the pack is what is incomplete.

Two shapes are in use, and the distinction matters more than the names suggest:
```json
// First/last frame ("image to video"). The plate IS the first frame of the clip.
"acceptsReferenceImages": { "min": 1, "max": 2,
                            "slotLabels": ["First frame", "Last frame (optional)"] }

// Reference to video. The plate is READ and set aside - it never appears in the output.
"acceptsReferenceImages": { "min": 0, "max": 9,
                            "slotLabels": ["Reference 1", ... "Reference 9"] },
"acceptsReferenceAudios": { "min": 0, "max": 3 },
"acceptsReferenceVideos": { "min": 0, "max": 3, "soundtrack": true }

`min` on `acceptsReferenceVideos` / `acceptsReferenceAudios` is honoured by the app's pre-submit gate only from the build after 1.59.2; before that only the image minimum disabled Generate, so a preset that requires a clip (the chain packs) could be dispatched without one and failed in the engine instead (see §15). No first-party preset sets a clip or sound minimum, so this only bites presets that declare one — declare it anyway, the gate reads it now.
```
- What SimpliGen labels **"image to video" is first/last-frame** — which is what the `FL2VA` in checkpoint names such as `minimax_h3_fl2va_*` refers to. It optionally takes a *last* frame too, which is worth exposing.
- **Reference-to-video takes a different prompt.** With a first frame, the picture already established the setting, so the prompt only has to describe motion. With a reference there is no first frame and nothing to inherit: the prompt must describe the whole shot — setting, action, and camera — or you get a person standing still in a grey nowhere.
- **First/last frame images are CENTRE-CROPPED to the output shape** (`ImageScale` with `crop: "center"`), not letterboxed. A 896×1152 portrait plate rendered at 16:9 864×480 loses 57% of its height, and what goes is the top — i.e. the head. Match the aspect ratio to the source picture, or crop the picture first. Say so in the preset description; users hit this and assume the model is broken.
- `ref2va` and `fl2va` are **separate checkpoints**, but an `fl2va` checkpoint *does* drive `MiniMaxH3ReferenceToVideo` — verified by A/B against the `ref2va` build at equal likeness. That matters because it means a finetune published only in `FL2VA` form (e.g. 10Eros Max) can still ship all three of T2V, I2V and R2V off one file, with no second 19.5 GB download.
- **MiniMax H3 frame counts must be 17n+5** (73, 124, 192, 277...). Any other value errors out. The shipped workflows snap to that grid with a `ComfyMathExpression` node driven by the duration slider rather than trusting the user — copy that node rather than reinventing it.

**7.5b Optional reference slots: the `sgopt_` naming.** A loader whose node id is `sgopt_<slot>__<suffix>` (for example `sgopt_ref_image_2__load`) is optional: when the user leaves that slot empty, the app deletes the node **and** every input that pointed at it (such as an `images.image_2` key on a multi-input encoder) before queueing. One encoder can therefore serve 1..N pictures without a switch per slot. To branch the graph on whether a slot was filled, add a `PrimitiveBoolean` named `sgopt_<slot>__flag` (value `true`) and feed it into `ComfyOrNode(values.value0=false, values.value1=[flag])`: when the slot is empty the flag disappears with it and the Or returns false. Use the **lazy** `ComfySwitchNode` on that result so the unused branch never loads its model (`ComfySoftSwitchNode` exists in the source but is not registered).

**7.6 Shared extensions and `pinnedCommit`.** Every `extensions[]` entry carries a `pinnedCommit`, the full 40-character commit. Extensions are installed **once and shared by every pack**, so two installed packs that pin the same repo to different commits share one checkout.

- **From app 1.103.0 the newer commit stays and serves both packs.** When a preset asks for a pin and the checkout already sits on a commit that another installed pack pins, the app leaves it there if it is the same repo and its commit date is not older than the pin asked for. Nothing is reinstalled and the engine does not restart. The log says `Extension 'x' stays at <a>: another installed pack pins it, and it is newer than <b>`.
- **Before 1.103.0 the two packs took turns moving the checkout.** Each switch logged `Extension 'x' is at <a>, pack pins <b> — re-pinning`, reinstalled the node's requirements and restarted the engine, and the preset could ask to be installed again although every file was there.
- **Two cases still move it back and forth:** pins that name different repos (a fork and its original), and a newer commit that only community packs pin, against a different commit that an official pack declares as its `pinnedCommit`. A community commit never stands in for an official pin.
- **So keep one pin per node across all your packs**, and use the official packs' `pinnedCommit` where they declare one. A user on an older app still gets the reinstalls, and on 1.103.0 a card whose pin is older than another pack's runs on a newer node than the one you tested. `ltx-2-5-realism-remix` 1.0.0 and 1.0.1 pinned KJNodes `ab72eda` while every other pack here pinned `3f20054`, and switching between it and the pi-H3 pack restarted the engine each time (fixed in 1.0.2).
- **A pin is now honoured on an existing checkout, not only on a fresh clone.** This is the more useful half for authors: bumping `pinnedCommit` in a pack update actually repairs an installed node now, where previously a checkout cloned once drifted forever while the engine moved underneath it. So a pin bump is a real remediation channel for "this node broke against the current ComfyUI".
- Still prefer a commit that is current rather than whatever was latest the day you built the pack — an older pin can drag a shared extension *backwards* past a fix other packs depend on.
- **Declare every custom node the workflow uses, and give each a `pinnedCommit` — `rgthree-comfy` included.** v6 of this guide exempted rgthree as a baseline node; that was wrong. The app only installs a node a preset declares, so a workflow that uses `Power Lora Loader (rgthree)` (every `simpligen_lora_1` marker) or `UnetLoaderGGUF` without declaring it runs only on machines that got the node from another pack. That is how Krea CSG Foundation failed for a user with `Node 'Load Krea-CSG Foundation (GGUF)' not found` for a month (fixed 2026-09-22, with 99 other undeclared rgthree uses across 24 packs). Run `tests/check_declared_extensions.py` (§13). If your packs are generated by a builder script, put the declaration in the builder: a rebuild otherwise drops a hand-added entry. Leaving a pin out is not "track the branch": the store refuses to serve an untrusted node from a moving reference, so at sync time it resolves the branch head itself and writes it into the served pack as `commit`. On app <= 1.59.2 readiness treated that store-written `commit` as an exact pin, so every user whose checkout sat at any other commit saw the cards stuck on "Install preset locally" — that is what took all three Singularity 1.0.0 cards down on 2026-09-10 (store wrote KJNodes `da90cca`, engines held the `3f20054` every other pack pins; it had drifted to `5710537` a day later). The next app build enforces only an author-declared `pinnedCommit` and the sync warns which nodes it had to pin itself, but an explicit pin is still what makes the pin enforceable at all.
- **A pack withdrawn from the repo and put back at the same version is never re-published.** The store keys on pack id + version; the TTS Lip-Sync pack returned at 1.0.0 on 2026-09-09 and was skipped by every sync until it was bumped to 1.0.1. Any return to master is a version bump, even when the content is byte-identical.
- **Moving a shared extension to a different repo or commit is a coordinated release, not a pack edit.** The folder is shared, so if your packs pin another repo than the official packs, or a newer commit than an official `pinnedCommit`, every user's checkout flips back and forth, on app 1.103.0 too. When ComfyUI-GGUF moved from city96 to molbal's fork (2026-10-06) the sequence was: agree the exact `url` and 40-character `pinnedCommit` with the store maintainer, prepare the new versions and hold them, push in the same window as the official packs, then have the store synced. A changed `url` is honoured on an existing checkout: the log shows `Extension 'ComfyUI-GGUF' is at 6ea2651e, pack pins 48de657b — re-pinning` and `moves to https://github.com/molbal/ComfyUI-GGUF.git`, followed by a requirements install and an engine restart. **That happens when a card pinning the new commit is prepared or run, not when the pack is updated**, so "I updated the pack" does not mean the loader moved; read the checkout's `git rev-parse HEAD`. No `minAppVersion` was needed for the repo change. Update the node's URL in `build-zips.py`'s `CUSTOM_NODES` too (§12), or the zip readme keeps linking the old repo.

- **Spectrum has one agreed pin.** Every pack that declares `ComfyUI-Spectrum-MiniMax-H3` uses `https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3.git` at `7df883bb2361b7884ad789e97effd1dc37c8963a` (v0.2.30, agreed with the store maintainer 2026-11-11). Engine 0.45 renamed the H3 final layer's `shifts` argument to `grids`, and the older v0.2.27 fails on it; the engine moved only once every pack pinned the same commit.

**7.6b No `cloud` block in a community pack.** A preset copied from an official manifest carries `"cloud": {"appGroup": "minimax-h3"}` (and often a `cloudWorkflow`). The store refuses the whole pack before assigning a version: `appGroup 'minimax-h3' must start with the pack's own prefix ... or name a family pool`, because a community pack can never share a first-party Modal app. Delete `cloud` from every preset (and `cloudWorkflow` from the media block); cloud is added on the store's side when a pack is onboarded, and the sync drops anything an author writes there (Sharmystic, 2026-09-16; cost TaoMate and FastH3 a sync).

**7.6c GGUF model loaders.** GGUF cards load through `ComfyUI-GGUF`, which since 2026-10-06 is `https://github.com/molbal/ComfyUI-GGUF.git` at `48de657b3aa830ae6981960e928b31cb51fd16aa` for every pack, official and community. Use exactly that url and commit until a new one is agreed (§7.6). The fork has two model loaders, and which one a card needs is something only a timed render in the app can tell you:

| Loader | Use it when | Measured on a 12 GB card, in the app |
|---|---|---|
| `UnetLoaderGGUF` (legacy) | The model plus its text encoder fit on the card with room for the render | Wan 2.2 Q4_K_M 480p 5 s: 167 s (159 s on the old city96 loader). Krea Flux Q4, 35 steps at 1024: 68 s |
| `UnetLoaderGGUFDynamicVRAM` + `"reclaimVramBeforeSampling": true` | A large model at a large size, where the legacy loader's full load leaves no headroom | Dark Beast Krea 2 Q4 and Q8 at ~2 MP: 39–40 s. The same cards on the legacy loader: 60–110 s per step |

- The legacy loader puts the whole file on the card. With an 8.1 GB Krea 2 file, the text encoder still loaded and a 1408 px render, sampling slowed to 110 s per step; adding `reclaimVramBeforeSampling` alone only brought that to about 60. The DynamicVRAM loader fixed it, and it needs the reclaim flag because it keeps models in memory and they spill without it.
- **The slowdown did not show outside the app.** The same card rendered in 33–47 s with the legacy loader on plain ComfyUI started with `--lowvram`. Run one timed render through the app before shipping any GGUF card (§13).
- Results: for Dark Beast the DynamicVRAM render was byte-identical to the legacy-loader render of the same seed. The store maintainer saw the DynamicVRAM **text-encoder** loaders change results per seed, and the legacy text-encoder loaders (`CLIPLoaderGGUF`, `DualCLIPLoaderGGUF`) run about 5x slower on the fork; none of this repo's packs load a GGUF text encoder.
- The old city96 loader cannot read newer architectures at all (`Unexpected architecture type in GGUF file: 'krea2'`). A switch of loader can also change an existing card's output for the same seed: Krea Flux differs by 21–24 dB between city96 and the fork, although both decode the file to bit-identical weights. A render of those decoded weights through the stock `UNETLoader` matched the fork, so the fork is the faithful one. Say in the pack notes when an update changes what an old seed produces.
- Declare the extension with the node name the workflow really uses, and keep the model file name in the manifest identical to the file the download produces (Civitai's `_q80.gguf`, not a hand-renamed `_Q8_0.gguf`), or a user who already has the file downloads it again.

**7.7 Accelerators the app owns — declare, don't bake.** SageAttention, Sol-Attn and Spectrum are injected by SimpliGen at render time when the preset declares `supportsSage` / `supportsSolAttn` / `supportsSpectrum`. **Do not put the corresponding node (e.g. `PathchSageAttentionKJ`) in the workflow.** If you bake it in, the app sees the workflow as already controlling that accelerator and withholds its own handling — which also disables its crash-recovery path, so a card that can't run the accelerator has no way to fall back. Declaring instead of baking lets the app withdraw the accelerator and retry. Note the node's provider still has to be installed (`ComfyUI-KJNodes` for Sage), so keep it in `extensions[]` even though it appears nowhere in your graph.

**What the app adds to your graph, and why it changes your timings.** With `supportsSage` and "Faster attention" on (the default), the app inserts a `PathchSageAttentionKJ` (`sage_attention: auto`) after **every** model path it finds: in a two-pass H3 graph, one after each pass's shift node. The session log says `Faster attention: ON ... 2 model path(s) patched`. Two consequences:
- **Engine-direct timings are not app timings.** The app's Sage patch, its VRAM reclaim steps, and models kept loaded from earlier jobs all change the speed. The H3 8+2 two-pass graph rendered in about 150 s when posted straight to the engine, and in 160-205 s through the app at the same size on a 12 GB card; at 928p, where it sat at the edge of 12 GB, one app render took 236 s and another 885 s. Quote the times you measured in the app (§13), as a range.
- **The attention backend changes pixels.** The same seed rendered with `ModelAttentionBackend` "comfy kitchen attention" and with the default backend gave different frames, and the app's Sage patch is a third backend. Make previews and comparisons through the app, or reproduce the app's patch in your test graph.
- The injector picks up every linked input named `model`, with no type check. A graph that has a non-diffusion node with a `model` input (a TTS model, for example) gets a Sage node on that too; set `supportsSage: false` on such cards (as of app 1.77.0).

**Sparse attention (Sol-Attn) is off by default from app 1.70.1.** It smears small or distant faces on H3 (eyes collapsing into a dark band, brows and beards merging) and adds only about 5% speed on top of Spectrum, so the app now leaves it off on every H3 preset; the user can turn it back on in the Generate screen, with a warning. Checked on app 1.71.0 (2026-10-08): the official H3 GGUF text-to-video card, queued with no accelerator options, dispatched with `accel=sage+spectrum+vramReclaim`; the same card on 1.69.0 two days earlier logged `accel=sage+spectrum+solAttn+vramReclaim`. That default only reaches cards that **declare** `supportsSolAttn`: the app's injector returns the workflow untouched when the workflow already controls Sol-Attn. A workflow with the node built in keeps running it regardless: as of 2026-10-07 that is `SolAttnPatch` in the Sol-Attn pack (3 cards), Turbo Accelerated (3 cards) and Motion Transfer (1 card), and `BlockSparseAttention` in the two FastH3 cards. Do not build a sparse-attention node into a new workflow. Whether those nine shipped cards need a variant without it is open; the face damage was measured on the app's toggle, not on those cards.

**7.8 Testing a video preset via MCP:** a clip for a card that reads `{{ref_video_1}}` must go in as `referenceVideos` on the control API's `POST /generate` (same pairing token as the MCP). The SimpliGen MCP 0.2.0 `generate` tool only has `video`, which fills `{{video_file}}`/`{{driving_video}}`, and the job fails with `missing render settings {{ref_video_1}}` (verified 2026-09-23 on the Viggle Animate card). Otherwise: `mcp__simpligen__generate` with `mediaType: "video"`, then poll with `wait_for_result`/`get_job` — note `wait_for_result` has its own internal timeout shorter than any `timeoutSeconds` you pass it, so a timeout error there does **not** mean the job failed; check `get_job` or the session log directly for real progress before concluding anything. Compare actual per-step timing (grep the session log for the `it/s]`/`s/it]` progress lines, or check the completed job's `createdAt`/`completedAt`) against any baseline you're trying to beat — don't trust a community-claimed speedup number without reproducing it on this hardware.

Three more things about the agent route (verified 2026-10-06, MCP `generate`):
- `presetId` is `<packId>:<presetId>`, and every run control goes **inside `options`** (`aspectRatio`, `resolution`, `durationSeconds`, `seed`, plus any control the card declares). The same keys at the top level are ignored.
- It validates more than the Generate screen did: an aspect ratio the card's tiers do not list is refused with `Unsupported aspectRatio "3:2" ... Supported: ...`. A request the agent route rejects can therefore still be a bug users hit from the screen; reproduce those from the Generate screen and read the `Run: preset=... | WxH | ar=... | tier=N` line in the session log. When that line has no `WxH`, the tier had no entry for the ratio.
- To read only what the app would dispatch, queue the job, wait for the `Run:` line, then cancel it.
- **Upload reference pictures again after an app restart.** `upload_file` returns a handle (a sha256 file name in `%APPDATA%\simpligen\reference-images\`), and a handle uploaded before a restart was gone after it on 2026-11-02: the job failed with `Cannot read reference image ... ENOENT`. In a long test batch, upload the references at the start of each session.
- **The first H3 render after an engine restart sits at `0/N ... Model Initializing`** for minutes while about 38 GB of models stream in. Do not cancel it; every warm run in the same log shows `Model Initializing` at `00:00`. Leave the first timed run out of any speed figure.

**7.9 Video Studio: `shotModes` and `studioPreview`.** The Video Studio builds a film shot by shot and picks a preset for each shot. From app 1.72.0 a community card can offer itself there by listing the kinds of shot it can do, as the first key of its `video` block:
```json
"video": { "shotModes": ["i2v"], "studioPreview": true, "supports": ["local"], ... }
```
| Mode | Shot | MiniMax H3 workflow needs | LTX 2.5 workflow needs |
|---|---|---|---|
| `t2v` | from text only | `{{prompt}}` | `{{prompt}}` |
| `i2v` | starts on a picture | `{{prompt}}` + `{{ref_image_1}}` (`{{ref_image_2}}` for an optional last frame) | `{{prompt}}` + `{{image}}` |
| `flf` | first and last frame | not offered | `{{prompt}}` + `{{ref_image_1}}` + `{{ref_image_2}}` |
| `r2v` | cast shot from character reference pictures | `{{prompt}}` + `{{ref_image_1}}` | `{{prompt}}` + `{{ref_image_1}}` |

- **Only two families are accepted, recognised by the preset id:** it must contain `minimax-h3`, or one of `ltx-2.5`, `ltx-25`, `ltx-2-5` (the last two need app 1.73.3: the 1.73.2 build still gave the Studio's picker the older list, so `ltx-25` cards passed the sync and were sent to the app but did not appear). LTX 2.3, Wan and everything else cannot go into the Studio yet. Because the family is read from the id and a shipped id cannot be renamed, put the family in the id when you name a new card.
- **The store sync checks it automatically.** A card that passes appears in the Studio's preset picker for everyone on a new enough app with Studio access, labelled as declared by you. A card that fails just stays out of the Studio: the pack keeps working everywhere else, and the sync report gives the reason. Nobody has to approve it.
- **The check reads only the workflow, so it cannot tell whether the card makes a good shot.** Several special-purpose cards would pass it while being unusable in a film: anything that needs a driving clip or an audio file the Studio does not supply (clip chaining, lip-sync, motion transfer, music-video chains, refine), or a fixed prompt format (Character PV). Do not declare those.
- **Declare in preview first.** `"studioPreview": true` next to `shotModes` limits the card to preview accounts (the author's and the store maintainer's) after the sync. Film it, then remove the flag to make it public. Each step is a version bump and a push, and takes effect at the next sync, which runs every six hours (§6.1), not at push time. The same workflow check still runs in preview. If any variant sharing a preset id carries the flag, the whole card stays in preview. The picker shows no preview badge yet.
- **Preview is also the way to pull a card back.** If a public card misbehaves in a film, set `studioPreview` instead of deleting `shotModes`: it disappears for everyone else while you fix it.
- A card with an accelerator built into its workflow keeps it in the Studio too. For the cards with a sparse-attention node (§7.7) that means smeared small faces in wide shots is the first thing to look for when filming.
- Declared so far in this repo: MiniMax H3 Turbo Accelerated (t2v, i2v, r2v; public, pack 1.7.0, 2026-10-10, before the preview flag existed), the two LTX 2.5 REDgraft cards (preview from 2026-10-12, public since pack 1.3.1 on 2026-10-13 after each rendered a Studio clip), and still in preview the four LTX 2.5 Stubelius cards (pack 1.2.0). Seen in the picker on app 1.73.3 (2026-10-13): each family is one column with a build dropdown, the MiniMax H3 one listing the official card and Turbo Accelerated, the LTX 2.5 one listing the official card, REDgraft and both Stubelius builds. By 2026-10-13 five of the six LTX cards had rendered a Studio clip as themselves (Stubelius beta 2 text was the one left). App 1.73.3 rendered the first card of a pack for a shot kind whichever build was picked, so a pack with two same-kind cards could not reach its second; fixed in 1.73.4. If a pack is generated by a builder script, add both keys in the builder, or a rebuild drops them.
- **The list above is history.** By 2026-11-22, 13 packs in this repo declared `shotModes`; grep `packs\` for `"shotModes"` for the current set rather than trusting a list here.
- **Continued shots with cast need `"guides": "minimax-h3"` on the R2V card's `video` block.** A clip with cast always renders through R2V, and the previous clip's last frame is sent (as the first reference plus a frame-0 pin) only when the card declares this flag; without it the frame is dropped silently and the clip starts fresh. Declare it on single-pass R2V cards only: a two-pass graph that upscales the latent and samples again on the same conditioning crashes with a token-count mismatch (the 8+2 card did, and was reverted). 10 packs carried it on 2026-11-22.
- **Video Studio 1.3.0 (with app 1.82.0) changed the cast limit and the picker.** The build decides how many people fit: MiniMax H3 holds 8 plus a location, the LTX 2.5 cast presets 4. A cast too big for a clip's build moves the clip to one that holds it. "Change" on a clip opens a build picker listing every build that can do the shot, installed or not, so a declared card can be installed from inside the Studio. An R2V card that takes 0-9 reference pictures fits a full cast.
- The official Studio cards also carry a `studio` block (`{"good": "...", "cannot": "..."}`, one line each on what the card is good at and what it cannot do). Community packs have not been asked for one; leave it out unless the store maintainer says otherwise.
- **"Continue the movement" needs a guide-tail chain in every H3 R2V card (Video Studio 1.7.0).** A clip set to continue the movement renders in R2V mode with the previous clip's last 22 frames (about 0.9 s, with sound) uploaded as the `guide_tail` slot. The app feeds it into three optional nodes the workflow must already have, as in the official `video_minimax_h3_r2v.json`:
  ```text
  sgopt_guide_tail__load        LoadVideo (file: "{{guide_tail}}")
  sgopt_guide_tail__components  GetVideoComponents
  sgopt_guide_tail__addguide    MiniMaxH3AddGuide (frame_idx 0): positive and latent from the card's MiniMaxH3ReferenceToVideo
                                (outputs 0 and 1), its video and audio VAEs, image and audio from the components node
  ```
  Copy the three nodes from the official workflow and rewire them to your card's nodes. Without them the app sends the graph down the LTX path, and the clip fails in about a second with `this graph cannot carry motion across a cut: it needs one start picture reaching LTXVImgToVideoInplace`. Every Studio R2V card in this repo got the chain on 2026-12-05 (`db4ea4e`); a builder script must add it too.
- **The exact join (Video Studio 1.8.0) needs one plain sampler.** A Studio take now saves its latent, and the next clip that continues it holds the old frames as latents instead of pictures. The app finds the nodes by class and wiring, so it works on community graphs that have one sampler whose `latent_image` is the conditioning node's latent output and whose result goes only to the decoders. Two-pass graphs (8+2) and graphs with a custom decoder (pi-H3's `DWD Decode`) fall back to pictures, which still works, with a less exact seam.
- **Each R2V card is reached in its own right from Video Studio 1.8.1.** Before 1.8.1 a continued clip always ran on the first R2V card in the pack's manifest, whatever the clip editor showed, so a pack's second R2V card could not continue a movement. Card order no longer matters.

**7.10 The Loop switch: `supportsLoop` (app 1.98.0).** A card with `"supportsLoop": true` in its `video` block shows a Loop switch under Timing & Duration. With it on, the app turns Spectrum off, adds `SimpliGenH3Loop` on the guider's model and `SimpliGenH3LoopDecode` in place of the two decoders, sets the length to one of its loop lengths (158 to 362 frames, about 6.4 to 14.9 s) and saves at a high quality. You add nothing to the workflow. The app renders a plain clip instead, and says why in the session log, when the graph has:
- any `MiniMaxH3AddGuide` or `ContinueFrom` node, or a linked first or last frame (so image-to-video cards never loop: declare it only on T2V and R2V);
- anything but exactly one `BasicGuider`/`CFGGuider` and one `SamplerCustomAdvanced` (two-pass cards cannot loop);
- a sampler result read by anything other than `VAEDecode`, `VAEDecodeAudio` and the Studio's save-take node (custom decoders such as pi-H3's cannot loop);
- Spectrum or EasyCache built into the workflow (§7.7): the loop switches the app's own Spectrum off, but a baked node keeps running and spoils the seam. Leave those cards without the flag.

A card shorter than the shortest loop (a fixed 5 s card) should not declare it either. The loop runs locally only for now: on the cloud a community card renders a normal clip even with Loop on. Through the agent tools, pass `options.h3Loop: true` (`@simpligen/mcp` 0.13.1 or newer; a card without the flag refuses with a reason) and read `get_job`'s `loop` field, which says how many frames looped or why it did not. Check a loop by comparing the step from the last frame to the first with the largest step inside the clip: on our cards the wrap measured 0.7x to 1.35x of it. 70 T2V and R2V cards in 36 packs of this repo carry the flag (2026-12-17); grep for `"supportsLoop"` for the current set.

---

## 8. Tool presets: Upscale / Enhance (image and video)

Everything above describes **generate** presets: the user types a prompt, the app picks a size from an aspect ratio, a sampler runs. SimpliGen has a second preset kind, **tool**, which is what the Enhance page (upscale / restore) lists. A tool preset takes a *file the user already has* and a *scale or target size* — no prompt, no aspect ratio, no `resolutionOverrides`. The app decides which list a preset appears in from two top-level fields, and nothing else:

```json
"kind": "tool",
"tool": "upscale"
```

Leave those out and the preset lands in the generation pickers, where the Enhance page will never see it; put them in and the generation pickers hide it. A preset is one or the other. Reference, installed on every machine: the official `upscale-pack.json` (RTX Super Resolution, image + video) in your presets folder — copy its shape rather than a generate preset's.

**A file-in card that is not an upscaler is a generate card.** `upscale` is the only tool the Enhance page lists, so anything else that takes a finished clip or picture (frame interpolation, a colour or matte pass) goes on the Generate screen: a `video` block with `acceptsReferenceVideos` (`{{ref_video_1}}`), `"promptFamily": "no-prompt"`, `"promptOptional": true` and no `{{prompt}}`. Say in the description that the size and aspect settings are ignored. Reference: `packs/frame-interpolation/` (RIFE 2x and 4x, 2026-12-16).

**Preset types at a glance**

| You want | `kind` / `tool` | media block | user gives | workflow placeholders for the input |
|---|---|---|---|---|
| Text to image | (none) | `image` | prompt, aspect ratio | `{{prompt}}`, `{{width}}`, `{{height}}`, `{{seed}}` … (§6) |
| Image edit (reference in, image out) | (none) + `acceptsReferenceImages` + `editCapable: true` | `image` | prompt + 1..N pictures | `{{ref_image_1}}` … (§7.5 rules apply to image packs too) |
| Text / image / reference to video | (none) | `video` | prompt, duration, refs | §7 |
| Song or speech | (none) | `audio` | prompt + the card's own controls | `{{prompt}}`, `{{<control>}}`, `{{ref_audio_1}}` (§8b) |
| **Upscale / restore an image** | `"tool"` / `"upscale"` | `image` | one picture + scale | `{{ref_image_1}}` (or `{{image}}`), `{{scale}}` |
| **Upscale / restore a video** | `"tool"` / `"upscale"` | `video` | one clip + scale | `{{video_file}}`, `{{scale}}`, `{{VIDEO_FRAME_RATE}}` |

**8.1 Tool preset schema.** A tool pack is a normal pack (§6 top level: `id`, `name`, `version`, `nsfw`, `presets[]`). Each tool preset:

```json
{
  "id": "<preset-id>",
  "name": "<display name>",
  "tagline": "<one line>",
  "icon": "🔍",
  "previewImage": "previews/<preset-id>.jpg",
  "description": "<what it restores / when to use it>",
  "kind": "tool",                                   // REQUIRED - makes it a tool
  "tool": "upscale",                                // REQUIRED - the only tool the app has today
  "enabled": true,
  "image": {                                        // and/or "video" - one preset may carry both blocks
    "supports": ["local"],
    "displayModel": "<model name shown in the picker>",
    "workflow": "workflows/<preset-id>.json",

    // ---- What the user picks. Choose ONE of the two modes:
    "scale": 2,                                     // default multiplier
    "supportedScales": [2, 4],                      // multiplier mode: the picker offers these -> {{scale}}
    // "targetResolutions": [720, 1080, 1440],      // target mode (video mostly): picker offers "to 1080p" -> {{targetResolution}}
    "maxOutputPixels": 8294400,                     // optional; a choice whose output exceeds this is greyed out (8294400 = 4K)

    // ---- The input. Image tools take exactly one picture:
    "acceptsReferenceImages": { "max": 1 },         // fills {{ref_image_1}} (and the {{image}} shorthand)
    // Video tools need NO acceptsReference* field: the clip arrives as {{video_file}},
    // plus {{VIDEO_FRAME_RATE}}, {{VIDEO_DURATION_SECONDS}}, {{VIDEO_START_SECONDS}}, {{VIDEO_START_FRAMES}}.
    // "videoFrameRate": 24,                        // video only, optional: overrides the fps the app assumes
    // "chunk": false,                              // video only, app 1.97.0+: send the whole clip in one pass
    // "outputMultiple": 16,                        // app 1.97.0+: the node rounds its output to multiples of N; the app's expected size follows

    // ---- Models. Same download keys as generate presets; the app downloads ONLY what is declared here (§13):
    "upscaler": "<file>.pth", "upscalerUrl": "...",           // goes to models\upscale_models\ ; exposed as {{upscaler}}
    "checkpoint": "...", "checkpointUrl": "...",              // or unet/clip/vae + their Url fields, or unets[] / clips[]
    "extraModels": [ { "dir": "SEEDVR2", "filename": "<file>", "url": "..." } ],   // anything in a custom models\<dir>\
    "extensions": [ { "name": "<repo>", "url": "https://github.com/...", "pinnedCommit": "<sha>", "description": "..." } ],

    "requirements": { "minVramGB": 8, "recommendedVramGB": 12, "minRamGB": 16, "sizeGB": 3.2,
                      "gpu": "nvidia-rtx" }         // optional gate: "nvidia-rtx" or "nvidia"; anything else = no gate
  }
}
```

Rules that differ from generate presets:
- **No `template`, no `ui.visibleFields`, no `resolutionOverrides`, no `steps`/`cfg` controls.** The Enhance page shows a preset picker, the input, and the scale/target picker. Nothing else is rendered, so nothing else is read.
- **One preset can carry both `image` and `video` blocks** (the RTX preset does not; SeedVR2 did). The Enhance page filters on whichever block matches the file the user opened.
- **`supportedScales` vs `targetResolutions` are exclusive in effect.** If `targetResolutions` is a non-empty array the picker switches to target mode and ignores `supportedScales`. Target mode computes the output from the short edge and respects aspect; `{{targetResolution}}` is the chosen number (720, 1080 …), `{{scale}}` is *not* set in that mode.
- **The Enhance page adds these to the context for every tool job** (from the job payload, 1.59.2): `scale` (scale mode) or `targetResolution` (target mode); `resolution`; `outputWidth` / `outputHeight` (the exact size the picker showed); `inputWidth` / `inputHeight`; `sourceName` (input filename without extension); `tool`. Measured on 2026-09-10 with a two-node probe preset (941×1672 portrait input), values as stored in the job:

  | mode | `scale` | `targetResolution` | `resolution` | `outputWidth`×`outputHeight` | `inputWidth`×`inputHeight` |
  |---|---|---|---|---|---|
  | scale, 2x | 2 | (absent) | 1882 | 1882×3344 | 941×1672 |
  | target, 1440p | (absent) | 1440 | 1440 | 1440×2559 | 941×1672 |

  So `resolution` is the output **short side** in both modes, and a workflow that uses the other mode's key fails preflight with `missing render settings`.
- **The app overwrites `SaveImage`/`SaveVideo` `filename_prefix`** with its own `<project>/<pack><preset>/<source>_upscaled` path (generate presets get their own scheme too). Do not encode anything you need in the prefix; it never survives.
- **`{{resolution}}` is set in both modes:** the Enhance page sends it as the output short side; the local renderer also has a fallback (1080 below 4x, 2160 at 4x and up) that only fires when no `resolution` arrived, which the Enhance page never leaves empty. It exists for SeedVR2-style nodes that take an absolute short side. In *target* mode the page sends `resolution` itself alongside `targetResolution`. Summary: scale mode gives `{{scale}}` + `{{resolution}}`; target mode gives `{{targetResolution}}` + `{{resolution}}`; `{{outputWidth}}`/`{{outputHeight}}` are the safest choice when a node wants exact pixels.
- **Video tools are capped at 60 s of input** by the app, and a video tool may be chunked by VRAM; keep the workflow a straight single pass. A model that must see the whole clip at once (a temporal upscaler) sets `"chunk": false` in its `video` block (app 1.97.0) to skip the chunker, and `"outputMultiple": N` when its node rounds the output size to multiples of N, so the size the app expects matches the file it gets. Reference: the Kandinsky VSR card in `packs/kandinsky-sr-upscale/` (1.0.1, both flags). The agent's enhance tool also respects `maxOutputPixels` since 1.97.0.
- **A tool preset still needs `localReady`**: every model file it uses must be declared with a URL (`upscaler`/`checkpoint`/`unet`/`clip`/`vae`, the `unets[]`/`clips[]`/`loras[]` arrays, or `extraModels[]`). A filename that is only *in the workflow* is never downloaded, and on any PC that lacks it the engine rejects the job with `Value not in list` before it starts. `tests/check_declared_weights.py` catches this (§13).

**8.2 Placeholders: where every `{{key}}` actually comes from.** This is the part the guide never spelled out, and it is why an AI "guessing the parameters" keeps failing. At render time the app builds one flat context and substitutes it into the workflow text:

```text
context = { ...preset.<image|video> block,      // EVERY key in the media block, verbatim
            ...job metadata,                    // scale / targetResolution / sourceName / inputWidth / inputHeight ...
            ...user inputs }                    // prompt, seed, steps, aspectRatio ... (generate presets)
          + computed: width, height, latent_width, latent_height, hires_width, hires_height,
                      DURATION_FRAMES*, negative_prompt, and defaults for checkpoint/unet/cfg/denoise/steps
          + assets:   ref_image_1..N, image, video_file, audio, driving_video  (uploaded filenames)
          + video:    VIDEO_START_SECONDS, VIDEO_DURATION_SECONDS, VIDEO_FRAME_RATE, VIDEO_START_FRAMES
```

Consequences worth memorising:
- **Any field you put in the media block becomes a placeholder of the same name.** `"seedvr2_dit": "seedvr2_3b_fp16.safetensors"` in the block makes `{{seedvr2_dit}}` resolve. That is how a workflow can name a model in a custom folder — but the *download* still needs a matching `extraModels[]` entry, because the block field only substitutes, it does not fetch.
- **A placeholder the context lacks is rejected before the engine sees it.** After substitution the app scans for any remaining `{{name}}` (optional reference slots excepted) and fails the job with `Could not prepare this preset for generation: missing render settings {{a}}, {{b}}` — listing *every* unfilled key, and logging them under `Unfilled workflow placeholders` in the session log with the media-block keys it had. That message is your checklist: for each key named, add the block field, use the computed value, or drop the placeholder.
- **Quoted vs bare placeholders both work, but not interchangeably.** `"{{steps}}"` (quoted) substitutes a number as a string, `{{steps}}` (bare) substitutes a bare number. Nodes that type-check their inputs (`ComfyMathExpression`, most `INT` widgets in newer nodes) need the bare form; string inputs need the quoted form. The official templates use bare `{{width}}`/`{{height}}` for exactly this reason — keep them bare, and keep the file valid JSON by only using bare placeholders where a number is legal.
- **The negative prompt arrives empty unless the user types one.** The media block's `negativePrompt` is not applied as a default (confirmed through the agent API on 2026-09-22: a card with a 180-character `negativePrompt` rendered with `negative_prompt: ""`). If a preset depends on a negative, build it into the workflow and append the user's: `StringConcatenate(string_a="<built-in negative>", string_b="{{negative_prompt}}", delimiter=", ")` into the encoder.
- **A node with `validate_inputs` cannot take a link on the inputs that method reads.** Validation runs before execution, a linked input is `None` there, and `float(None)` kills the graph with `Exception when validating inner node`. Read the node class before wiring a computed value into a widget; if it validates, pass a substituted `{{placeholder}}` instead.
- **Seed:** `{{seed}}` comes from the user input; tool presets get one too, so a restoration workflow with a sampler can keep its `{{seed}}`.

**8.3 The minimum image-restoration workflow (API format)** — an "load model, load picture, upscale, save" graph is four to six nodes:

```text
LoadImage(image: "{{ref_image_1}}")  →  <model loader>(model_name: "{{upscaler}}" or "{{checkpoint}}")
                                     →  <upscale/restore node>(scale: {{scale}} where the node takes a number)
                                     →  SaveImage(filename_prefix: "simpligen")
```
Export from ComfyUI with **Save (API format)**, then replace the literal filenames with the placeholders above. No `simpligen_lora_1` marker is needed unless the tool takes user LoRAs (it usually should not). If the model needs a prompt internally (some diffusion-based restorers do), hard-code the prompt in the workflow — a tool preset has no prompt box.

**8.4 Verify like a fresh install.** Move (do not delete) the model files the preset uses out of your models folder, install the pack, open Enhance, pick the preset: the app must download every file itself and the run must finish. If a file has to be put back by hand, the pack is incomplete for everyone else — that is exactly how Krea Flux 1.1.0 shipped broken (the author's PC already had the encoders).

---

## 8b. Audio presets: songs and speech (app 1.100.0+)

From app 1.100.0 a card can make sound instead of a picture: an **`audio`** block takes the place of `image`/`video`, the Generate screen shows the card's own text boxes and pick lists, and the result plays in the Library's song player (fixed for long songs in 1.101.0). References, all shipped 2026-12-16: `packs/ace-music/` (song from style + lyrics), `packs/yue2-audio/` and `packs/minimax-music3-audio/` (the same with other models), `packs/indextts-speech/` (speech in a voice from a sample), `packs/voxcpm2-voice-design/` (speech in a described voice).

```json
{
  "id": "<slug>-pack", "name": "<name>", "version": "1.0.0", "nsfw": false,
  "minAppVersion": "1.101.0",                 // 1.100.0 added audio; 1.101.0 added ui.negativePrompt and the player fix
  "minComfyuiVersion": "v0.49.0",             // whatever engine first has the model's nodes
  "credits": [ { "label": "ACE Music", "url": "https://acemusic.ai" } ],   // pack-level; copied to every card (§6)
  "presets": [{
    "id": "<preset-id>", "name": "...", "tagline": "...", "icon": "🎵", "description": "...",
    "previewImage": "previews/<preset-id>.jpg", "tags": ["Music", "Audio", "Local"], "enabled": true,
    "audio": {
      "supports": ["local"], "provider": "comfyui",
      "displayModel": "<model and format>",
      "workflow": "workflows/audio_<preset-id>.json",
      "checkpoint": "<file>", "checkpointUrl": "...",          // or unet/clip/vae + Url, extraModels[], extensions[] as in §7.1
      "ui": { "promptLabel": "Style", "negativePrompt": false },
      "acceptsReferenceAudios": { "min": 1, "max": 1, "slotLabels": ["Voice sample"] },   // only if the card takes a sound file
      "controls": {
        "seconds": { "min": 10, "max": 600, "step": 5, "default": 120, "label": "Song length (seconds)", "note": "..." },
        "lyrics":  { "kind": "text", "multiline": true, "maxLength": 4000, "label": "Lyrics", "default": "",
                     "placeholder": "...", "note": "...", "inserts": ["[Verse]", "[Chorus]", "[Bridge]"] },
        "language": { "kind": "choice", "label": "Language", "default": "EN",
                      "options": [ { "value": "EN", "label": "English" }, { "value": "ZH", "label": "Chinese" } ] }
      },
      "requirements": { "minVramGB": 8, "recommendedVramGB": 12, "minRamGB": 16, "sizeGB": 6.9, "notes": "..." },
      "sizes": { "<download url>": <bytes> }
    }
  }]
}
```
- **The main box is `{{prompt}}`**, labelled by `ui.promptLabel` (Style, Text to speak). `"negativePrompt": false` hides both negative boxes. `{{seed}}` comes as usual.
- **A control named `x` fills `{{x}}`.** Three shapes: a number slider (`min`/`max`/`step`/`default`, no `kind`), `"kind": "text"` (one line, or `multiline`; `inserts` adds buttons that put a tag such as `[Chorus]` on its own line) and `"kind": "choice"` (a pick list of `options`). Give every control a `default`, as every shipped audio card does (the same rule that a switch needs a card-level value, §7.1). Text and choice values must never feed a file input such as a model name.
- **A voice sample** goes in through `acceptsReferenceAudios` and reaches the workflow as `{{ref_audio_1}}` on a `LoadAudio` (`"audio": "{{ref_audio_1}}"`).
- **Quoting follows §2.6:** text quoted (`"lyrics": "{{lyrics}}"`), and a number bare where the node checks its type (`"duration_factor": {{speed}}`). The official ACE example quotes its `{{seconds}}` and `{{seed}}`, which works because those nodes convert; copy the form from a pack that already runs the same nodes.
- **Save as MP3** with core `SaveAudioAdvanced` (`"format": "mp3"`, `"format.quality": "V0"`), as all five reference packs do.
- **Local only for now**, and no `simpligen_lora_1` marker unless the model really takes LoRAs.
- **Say how the length behaves.** Each model treats its length setting differently, and users judge the card by it: ACE fills the whole length (past the lyrics it plays on or sings again), MiniMax Music 3 stops at the limit and can sing invented words after the last line, YuE2 often ends early. Give a rule of thumb in the control's `note` (ours: about 5 s per lyric line plus 20 for ACE, 7 s plus 20 for Music 3).
- **Testing through the agent tools** works from app 1.102.0 with `@simpligen/mcp` 0.14.0: `generate` with `mediaType: "audio"` and every control inside `options` by its key (`lyrics`, `seconds`, `seed`). Before that, test from the Generate screen. Check a sung or spoken result by transcribing it (§13), on a vocal stem split off first for songs: a plain-mix transcript of a dense song can miss almost every word.
- **A core node newer than the store's list holds the pack.** ACE Music's nodes are core ComfyUI 0.49, and the first sync held the pack with `undeclared-node-class` until the store maintainer updated the list (2026-12-16). If a new model's nodes are core, tell the maintainer before the push.

---

## 9. Reference settings by family (examples)
| Family | Sampler / scheduler | Steps | CFG | Notes |
|---|---|---:|---:|---|
| SDXL realism | dpmpp_2m / karras (or dpmpp_2m_sde) | 30 | 6–7 | no clip skip, baked VAE, natural language |
| Illustrious | euler_ancestral / normal | 28–30 | 5–6 | CLIP Skip 2, quality-tag prefix |
| Pony V6 | euler_ancestral | 25 | 7 | CLIP Skip 2, score-tag prefix |
| SD 1.5 anime | dpmpp_2m / karras | 30 | 7 | CLIP Skip 2, external kl-f8-anime2 VAE, 512-base |
| Anima (Cosmos) | er_sde / simple, ModelSamplingAuraFlow shift 3 | 16 (turbo ~12) | 1 | UNet + Qwen 0.6B encoder + Qwen-Image VAE, preamble |
| Krea-2 turbo | euler / simple | 8 | 1 | DiT, Qwen3VL encoder, Qwen-Image VAE, ConditioningZeroOut negative |
| MiniMax H3 (video) | res_multistep / simple | 20 (turbo LoRA ~6-8) | 1 | UNet + 32B Qwen3VL encoder + video/audio VAE, synced stereo audio; frame count must be 17n+5 |
| MiniMax H3 PDD Acc (video) | euler, sigmas from the Apply node (NOT res_multistep: multistep samplers flicker and glitch with this and any turbo distill) | 8 (fixed, refused otherwise) | 1 | Alibaba's official distill; own node pack + `pdd_acc` model dir; sigma shift 12.0/3.0 enforced. Distills do NOT stack with a turbo/lightx2v LoRA |
| MiniMax H3 Video Refine (V2V) | euler, PDD scheduler denoise 0.25 | 8 grid (2 run) | 1 | Source clip via `{{ref_video_1}}`, audio from GetVideoComponents (the soundtrack slot is empty from the agent API), H3 VAE encode, LBH 3D latent upscale to the tier, MMH3SplitUpscale 73/22 windows, source audio muxed back |
| LTX 2.5 Video Refine (V2V, MSR) | euler, manual sigmas 0.85/0.725/0.4219/0 | 3 | 1 | Source scaled to half the tier, LTX VAE encode, 2x latent upsampler, MSR guide (pic1 required), audio latent masked, source audio muxed back |
| VOSR 2.0 Video Refine (V2V) | one-step, no sampler | 1 | - | Per-frame `VOSR2Upscale` x2, tile 512 / VAE tile 1024, source audio and fps from GetVideoComponents. Declares NO extraModels: the node reads only `<engine>/models/vosr2` and self-downloads 7 GB on first run (converts DINOv2 itself), so installer downloads to the data root would never be seen |
| Qwen-Image 2.1 (text to image / edit) | seeds_2 / sgm_uniform, with `APG` (eta 1, norm 10, momentum 0.3) → `FreSca` (1 / 2 / cutoff 8) on the model | 20 | 3 | Comfy's template ships CFG 1, which garbles lettering; CFG 3 with APG + FreSca and a negative prompt fixed signs and menus without the oversaturation plain euler at CFG 3–4 gives (2026-09-22, 2 prompts × 3 seeds + edit tests). About 2.4× the time of CFG 1. Outputs RGBA: drop alpha with `SplitImageWithAlpha` before video |
| Wan 2.2 (video, dual-expert) | euler / simple, dual KSamplerAdvanced pass | 4 (2 high + 2 low, lightx2v LoRA) | 1 | GGUF dual high/low-noise UNets, shared clip/vae |
| LTX 2.5 (video) | — (two-pass, latent spatial upscaler) | — | 1 | Gated HF repo (§12); INT8 ConvRot build; separate video and audio VAEs |

---

## 10. Prompt conventions
- **SDXL realism:** pass `{{prompt}}` directly; put defect terms in `negativePrompt`.
- **Illustrious anime:** `masterpiece, best quality, amazing quality, ultra detailed, ... {{prompt}}` + CLIP Skip 2.
- **Pony V6:** `score_9, score_8_up, score_7_up, score_6_up, score_5_up, score_4_up, {{prompt}}` (photoreal Pony mixes often need NO score tags). Don't force a `source_*` tag globally.
- **SD 1.5 anime:** `masterpiece, best quality, highly detailed, anime, {{prompt}}`.
- **Anima/Krea:** use the model preamble (§4). Don't apply it to plain SD/SDXL checkpoints.
- **Video (MiniMax H3 style):** prompts describe a timeline, not a single frame — shots, camera motion, dialogue/speaker tags, and separate `overall_soundscape`/`non_diegetic_music` fields if the model supports audio. Treat it as writing a short shot list, not an image prompt. **Claim the time after a spoken line**, or H3 fills it with invented words: `From 0 to 3 seconds she says "...". At 3 seconds her lips close. From 3 seconds to the end of the shot she is silent, lips closed, and <an observable action>.` Meta-instructions ("don't pad", "keep it short") have no effect.
- **Figure/age safety:** avoid words like "tiny" (with fairy/wings themes they skew childlike); add explicit adult framing ("tall, full-grown adult, 21"). Note: uncensored realism mixes may ignore clothing prompts even with strong negatives — that's a model bias, not a prompt bug.

---

## 11. Thumbnails — 640×640 JPEG (q90), keep them small (~0.1 MB)
Center-crop "cover" to 640×640, JPEG q90. Never store full-resolution previews (they bloat the pack and slow the store). Resize with System.Drawing, loading from a **MemoryStream** so the source file isn't locked (lets you overwrite in place). When converting PNG→JPG, update the `previewImage` reference in both source (relative) and installed (absolute) and delete the old PNG. No text/logos/watermarks; one coherent image. **Give every card a subject of its own.** A store page where several cards show near-identical pictures gives a user nothing to choose by, and previews cut from one shared test prompt (the same knight, the same cafe) are what produce them. Pick a subject that suits the model, render it through the card's own workflow, and before shipping compare the new previews with every preview already in the catalogue (an image-similarity script over `previews\` finds near-duplicates faster than looking). **The store card banner shows only the top strip of the 640×640 preview**, so put the subject's eyes (or the thing that sells the card) near the top, around y≈100, and fill the frame edge to edge. For NSFW models, pick a low-`nsfwLevel` showcase image, an earlier clean version, or a neutral placeholder. **For video presets**, extract a representative frame from a real test-generation output with `ffmpeg` (`-ss <timestamp> -vframes 1 -vf "scale=640:640:force_original_aspect_ratio=increase,crop=640:640"`) rather than redistributing a frame from someone else's showcase video.

Source uses a relative path; the **installed** pack must use an absolute local-file URL:
```text
local-file:///C:/Users/<user>/AppData/Roaming/simpligen/presets/previews/<preset-id>.jpg
```
The installer rewrites this dynamically (relative paths render as broken cards).

---

## 12. BOM-safe, portable installer (`install-<slug>.cmd`)
Uses `%~dp0` so it restores from anywhere it's placed, rewrites `previewImage` to an absolute URL, and writes JSON UTF-8 **without BOM**.

**Install into `<data_dir>`, not `%APPDATA%\simpligen`.** The example below hard-codes `%APPDATA%\simpligen` for brevity; the `install.ps1` files `build-zips.py` generates read `data_dir`, `models_dir` and `engine_dir` from the database the way the app does (`LOCATE_PS1`, through Windows' own `winsqlite3.dll`), but zips built before 2026-12-27 do not. On a PC whose data folder was moved in Settings (§1) such an installer copies the pack where the app never looks, and the pack simply does not appear. Read `data_dir` from the `settings` table of `%APPDATA%\simpligen\simpligen.db`, or ask the user for their presets folder, and use `<data_dir>\presets`. Models go in the first `models_dir` folder if that setting exists (one path or a JSON list, used as written), else `<data_dir>\models`, else `%APPDATA%\simpligen\engine\models`. Model files can also be left to the app: if the manifest declares every download URL (§6.1, §13), the card's "Install preset locally" button fetches them.

**Never select cards by menu position.** A menu that maps `[3]` to "the third card" breaks as soon as someone adds or reorders a card: a user who inserted a card into one of our zips got another card's files under his card's name (2026-11-10). Key the menu on preset ids read from the JSON.
```bat
@echo off
setlocal
set "SOURCE=%USERPROFILE%\Downloads\<checkpoint>.safetensors"
set "ENGINE=%APPDATA%\simpligen\engine\models"
set "PRESETS=%APPDATA%\simpligen\presets"
if not exist "%SOURCE%" goto :missing
if not exist "%ENGINE%\checkpoints" mkdir "%ENGINE%\checkpoints"
if not exist "%PRESETS%\workflows" mkdir "%PRESETS%\workflows"
if not exist "%PRESETS%\previews"  mkdir "%PRESETS%\previews"
echo Installing <model name>...
copy /Y "%SOURCE%" "%ENGINE%\checkpoints\<checkpoint>.safetensors" >nul || goto :error
copy /Y "%~dp0<pack>.json" "%PRESETS%\<pack>.json" >nul || goto :error
copy /Y "%~dp0workflows\<preset-id>.json" "%PRESETS%\workflows\" >nul || goto :error
copy /Y "%~dp0previews\<preset-id>.jpg" "%PRESETS%\previews\" >nul || goto :error
powershell -NoProfile -ExecutionPolicy Bypass -Command "$p='%PRESETS%\<pack>.json'; $u=New-Object System.Text.UTF8Encoding($false); $j=[IO.File]::ReadAllText($p,$u) | ConvertFrom-Json; foreach($pr in $j.presets){ $leaf=Split-Path ($pr.previewImage -replace 'local-file:///','') -Leaf; $pr.previewImage='local-file:///'+(Join-Path ('%PRESETS%\previews') $leaf).Replace('\','/') }; [IO.File]::WriteAllText($p,($j | ConvertTo-Json -Depth 30),$u)"
echo. & echo Done. Restart SimpliGen. & echo. & pause
exit /b 0
:missing
echo Checkpoint not found in Downloads. & pause & exit /b 1
:error
echo Installation failed. & pause & exit /b 1
```
**Encoding warning:** PS 5.1 `Set-Content -Encoding UTF8` writes a **BOM**, which SimpliGen rejects (`Unexpected token '﻿'`). Always use `[IO.File]::WriteAllText` + `New-Object System.Text.UTF8Encoding($false)`. Don't change `|` to `^|` inside the quoted `-Command`.

### Distributable packs (share with other users)
For sharing with others, build a self-contained zip per pack: `readme.html` + `install.cmd` + `install.ps1` + `<pack>.json` + `workflows/` + `previews/`, then host the zips wherever suits you (GitHub Releases, Dropbox, etc. — being able to update the same link in place, rather than a versioned one-off, keeps a Discord/announcement post from going stale). The `readme.html` lists each model's download link **and destination subfolder**, flags shared/gated/Civitai/HF models, and shows VRAM + sizes. The `install.cmd` wraps `install.ps1`, offers a menu (`[0]` all presets, `[1..N]` a single preset), copies files, rewrites `previewImage` to an absolute `local-file:///` URI, and can **auto-download models**.

If you're using a generator script like this repo's `build-zips.py`: it detects required custom nodes by scanning each workflow JSON for `class_type` values against a hardcoded registry (`CUSTOM_NODES` dict). **A pack whose custom node isn't in that registry doesn't get flagged** — the generated readme just silently omits any "you need to install X first" warning, and the resulting zip installs a preset that will fail the first time someone tries to generate with it. When you add a pack that needs a custom node, register its `class_type`(s) there too, not just in the pack JSON's own `extensions[]` field — the two are separate and both matter. Also make sure the generator can parse workflows that use bare numeric placeholders (`{{width}}`, `{{seed}}`, §2.6): substitute them with a sentinel before `json.loads`, never by quoting them in the workflow itself. A generator that can't parse the workflow can't detect its custom-node needs either, and may silently produce an incomplete or misleading readme instead of erroring loudly.

Auto-download gotchas (these will bite the recipient, not you):
- **Civitai requires an API token.** Bare `civitai.com/api/download/models/<id>` returns **HTTP 401** with no token. Prompt the user for a token (made at `civitai.com/user/account` → API Keys) and append it as a query param: `?token=<t>` (use `&` if the URL already has a `?`). HuggingFace uses an `Authorization: Bearer <token>` header instead.
- **Gated HuggingFace repos need a licence acceptance, not just a key.** Some repos (e.g. `Lightricks/LTX-2.5`, `gated: "auto"`) serve their repo page to anyone but return **401** on the model files unless the requesting account has accepted the licence. **App 1.54.0 routes every HuggingFace 401/403 to the "Model Access Required" dialog with a link to the repo, whether or not a key is on file** (`const gated = service === 'huggingface'`) — on the reasoning that public HF weights never 401, so any auth failure there means a gate. Before 1.54.0 a keyless 401 went to the API-key prompt instead and the user just watched a download restart forever; if you support older app versions, that is what a bug report of "download never finishes" means. **Accepting the licence is not enough on its own: the app also needs a Hugging Face token in Settings.** A gated repo keeps answering 401 until the request carries a token from an account that accepted, and the app's gate dialog tells the user to accept the licence but does not ask for the token (seen on app 1.73.1, 2026-10-11, where the log showed only `downloadPresetModels called` and `installing into ...`, hundreds of times, with no HTTP status). A classic read token works; a fine-grained one needs "Read access to contents of all public gated repos you can access", which is off by default. Either way, **say it in the pack description** with the repo URL and the token step — a description is the only thing that reaches someone before they hit the wall. Approval on `gated: auto` is instant, and partials are kept across the failure, so a retry resumes. Check a repo's gate state with `https://huggingface.co/api/models/<owner>/<repo>` and read the `gated` field before shipping. One caveat outside anyone's control: the licence link on the gate form is the *publisher's* to get right — Lightricks' pointed at a `LICENSE.md` that does not exist, 404ing for everyone, while the actual file is `LICENSE` in a different repo. A 404 there does not block acceptance; the link and the Accept button are separate controls.
- **Report failures honestly.** A `try/catch` around the download isn't enough — also verify the file exists and is non-zero (`throw` otherwise), collect every failed/skipped model, and print that summary at the end. Never print "Installed" unconditionally; a 401 that's swallowed makes the user think the model downloaded when it didn't.
- **The single-preset menu choice is destructive by design.** Picking `[3]` rewrites the installed `<pack>.json` to contain *only* that preset (so the pack shows one card). To get the whole pack back, the user must re-run and choose `[0]`. Document this so it's not mistaken for a wipe bug.
- **Models go in `engine\models\<sub>\`, not `engine\ComfyUI\models\`** — make sure both the installer copy target and the readme's manual-install instructions use the correct path.

---

## 13. Validation
- Parse pack + workflow JSON. Confirm **no BOM** (`bytes[0..2] != EF BB BF`) and emoji/icon intact.
- Cross-refs: workflow file exists; `previewImage` resolves; primary model present (checkpoint in `checkpoints\`, unet in `diffusion_models\`, encoder in **`clip\`**, vae in `vae\`, LoRAs in `loras\`).
- Run `uv run python tests/check_declared_extensions.py` with SimpliGen's engine running: it asks the engine which package every workflow `class_type` comes from and lists any custom-node package a preset block uses but does not declare in `extensions[]`. It must print `gaps: 0`.
- Run `uv run python tests/check_declared_weights.py` (or `python …`): every weight filename literally present in a workflow must also appear in the pack manifest, or the app never downloads it and a fresh install fails with `Value not in list` — the exact bug Krea Flux 1.1.0 shipped with (fixed in 1.1.1, 2026-09-10).
- Every workflow `{{placeholder}}` has a pack value or is a runtime value (the full list of what the context contains is in §8.2). Common mistakes: `{{vae}}`/`{{unet}}` with no matching pack field; filename case; wrong workflow folder; a CLIP-skip node present but one encoder still on raw CLIP; sampler display name instead of machine id; missing `simpligen_lora_1`; (video) reference placeholders with no `acceptsReference*` declaration (§7.5); a boolean switch with a `controls` entry but no card-level value (§7.1); a checker of your own that feeds a workflow with bare `{{placeholders}}` to a strict JSON parser without substituting them first (§2.6).
- **Model-presence checks must follow directory junctions.** If model folders were relocated (§1), `engine\models\diffusion_models` and friends are reparse points, and both PowerShell's `Get-ChildItem -Recurse` and a naive `os.walk` **skip them by default** — every relocated model reads as missing. Resolve each junction's target (`(Get-Item <path> -Force).Target`) and scan those roots explicitly. The mirror-image error is just as easy: walking *both* the junction path and its target double-counts every file, which will inflate any size total you report by 2×.
- After install: restart SimpliGen, check the newest `session-*.log` for "Loaded N preset packs" and no "Failed to load preset pack". Run a test generation **through the app** (not only by posting the workflow to the engine: the app's substitution, pruning and defaults are what break things) and confirm real output (an image file, or for video, a playable file with the requested duration — check via `ffprobe`, since duration sliders often get frame-quantized and don't land on the exact requested number of seconds).
- **Time the card in the app, at every tier you ship.** Take the time from the job (`createdAt`/`completedAt`) or the log's `Prompt executed in Ns`, skip the first render after a restart (§7.8), and run a few jobs in a row rather than one, since leftover memory from earlier jobs is part of what users get. On a card near the limit of its VRAM, the spread matters more than the best run: report it as a range in the notes and the description, and set the tier's `minVramGB` from it (§7.1). Engine-direct times run faster and are not a substitute (§7.7).
- **For a card that speaks or sings, check the words.** Transcribe each test clip (faster-whisper or WhisperX) and compare with the line in the prompt; an accelerator, a resolution or a second pass can garble speech while the picture looks fine.

---

## 14. Organization conventions (optional, for large collections)
- **Group by purpose within architecture** (e.g. SDXL Realism vs SDXL Art & Anime; Illustrious Realism vs Anime). Packs cannot be nested — a pack holds a flat preset list.
- **To group your own packs on the selection screen, use a common name prefix** (e.g. `MyTag — <name>`). SimpliGen's store search matches pack **name / description / base-model / preset-name — NOT the `tags` array** (tags are cosmetic chips). So a prefix is searchable and clusters packs together; a leading non-typeable symbol is not useful (you can't search it).
- **But a prefix only survives a manual install.** Packs installed from a catalogue have the `Community — ` prefix **stripped**, deliberately: the store card carries its own "Community" badge, and stripping makes packs sort by subject instead of clustering every community pack under "C". Keep the prefix in your source (it still helps people installing the zip by hand), and expect it to disappear for everyone else. **App 1.54.0 also badges community packs in the model pickers**, not just on store cards, so a stripped name is no longer ambiguous against an official pack of the same name — that had made a community "Krea 2" indistinguishable from the official one. Two packs can still share a display name, so if yours collides with an official pack, a distinguishing name is still kinder than relying on the badge.
- **Store-installed and hand-installed copies of the same pack coexist.** A catalogue install lands under id `community--<slug>-pack`; the repo's own installer lands under `<slug>-pack`. Different ids, so the app treats them as unrelated and shows both, with the hand-installed one frozen at whatever version it was. After moving a pack into a catalogue, remove the local copy or you accumulate stale duplicates — and be aware the local copy may be the *newer* one until the catalogue ingests your release. When you remove the local copy by hand, delete **only** its manifest and its rows in `preset_packs` and `presets` (app closed, DB backed up): the store copy references the same `workflows\*.json` and `previews\*.jpg` **by filename**, so deleting the local pack's files breaks the store copy. Never hand-place a manifest under the store's `community--<slug>-pack.json` filename with the bare id inside: the app registers it as a `bundled` pack and re-creates its DB row on every start until the file is overwritten by a real store install.
- **A hand-installed test copy shares its workflow files with the store copy.** If your new version adds a placeholder (say `{{unlock}}`), copying its workflows into the presets folder also changes what the older store copy runs, and the store copy's manifest does not supply the new key. Test with the hand-installed copy only until the store syncs the new version. A new manifest file is only picked up after an app restart.
- **To test new cards for a pack that is already installed from the store, install them as a separate test pack.** Give it its own pack id, prefix the preset ids, and copy the workflow and previews under `test_`-prefixed filenames, so nothing is shared by name with the store copy. A changed manifest needs an app restart; a changed workflow file does not, because the app reads the workflow at each run. Remove it afterwards with the app closed and the database backed up: delete the manifest, the `test_` files, and the pack's rows in `preset_packs` and `presets`.
- Give every preset a short `tagline` (shown under the name in recent app versions).
- **Keep packs to nine cards, twelve at most** (this repo's rule since 2026-11-15). A pack that keeps growing becomes a wall of look-alike cards; start a new pack instead. Do not split or remove cards from a shipped pack without the maintainer's call, because removing a card takes it away from existing users.

---

## 15. Failure guide
- **"A preset pack is corrupted and could not load. Open the Preset Store to reinstall it."** — a `.json` file in the presets folder failed `JSON.parse`. Nothing about the schema is checked at that point; the file is not valid JSON at all. From app 1.88.0 the Preset Store lists the file with the reason (saved as UTF-16, a BOM, a typo at line N) and, for a pack that did not come from the store, a "Show file" button; ask a user for that message first. It does not catch a null placeholder or a wrong URL, which are valid JSON. On older apps the newest `session-*.log` names the file and the parser's message (`Preset pack <file>.json is CORRUPTED (not valid JSON) … (<reason>)`) — read that line before anything else. Usual causes: a UTF-16 file (`Out-File` in Windows PowerShell 5.1 writes UTF-16 by default), a BOM, a truncated copy, a project/save file that is not a pack dropped next to the packs, or a UI-format ComfyUI export renamed to `.json`. Every `*.json` directly in the presets folder is parsed as a pack — keep only packs there.
- **Icons and names turn into `â€”`, `âœ¨` after your installer runs:** the pack was read with `Get-Content` in Windows PowerShell 5.1 without `-Encoding UTF8`, which decodes UTF-8 as ANSI, then re-saved. The JSON stays valid so the app loads it, with garbage text. Copy the file with `Copy-Item` and do the `previewImage` rewrite in a real JSON library, or read with `-Encoding UTF8` / `[IO.File]::ReadAllText($p,[Text.Encoding]::UTF8)` — see §12.
- **Preset missing:** check newest log. Causes: BOM, malformed JSON, duplicate/bad id, missing required fields, app not fully restarted. `Unexpected token '﻿'` = BOM.
- **Broken thumbnail:** installed `previewImage` must be an absolute `local-file:///` URL and the JPG must exist in `presets\previews`. A plain file-copy sync from source→installed silently reverts this — always reapply the absolute-path rewrite after any sync, image or video pack alike.
- **`Value not in list: <input>: '<file>' not in [...]` on a loader node:** the engine cannot see that file. Either it was never declared in the pack (so never downloaded — the list in the error is what IS installed, compare it), or it sits in a folder the engine does not scan, or the app has not been restarted since it was added.
- **Tool preset does not appear on the Enhance page / appears in the generation pickers instead:** missing `"kind": "tool", "tool": "upscale"` (§8).
- **Generation fails immediately:** wrong checkpoint name/folder; checkpoint vs UNet mismatch; missing VAE/encoder; node class not in the installed ComfyUI; unsubstituted placeholder; wrong sampler id; CLIP-skip miswire; (video) a required custom node was never actually cloned in, or imports but its own further dependency (e.g. a compiled Python package) isn't installed — check the session log for an `ImportError`/`ModuleNotFoundError` near engine startup, not just at generation time. Also: the engine **caches its model list at startup**, so a newly added model file, or a newly cloned custom node, isn't visible until SimpliGen is fully restarted.
- **"Missing render settings {{ref_image_1}}, {{ref_2_enabled}}":** the workflow has reference slots the preset doesn't declare — add the `acceptsReference*` fields (§7.5). Nothing is wrong with the workflow.
- **"Failed to convert an input value to a FLOAT" on `h3_duration`:** a duration was never supplied, so `{{duration}}` resolved to nothing. Slider defaults are not applied when generating through the MCP — pass `durationSeconds` explicitly.
- **Subject's head cut off in an image-to-video result:** aspect mismatch, not a model failure. First/last frame plates are centre-cropped to the output shape (§7.5).
- **Downloads that restart forever:** a gated HuggingFace repo with no API key configured (§12). Check the repo's `gated` field.
- **Poor quality:** verify CLIP skip, the creator's prefix/negative, native resolution, sampler/scheduler/steps/CFG, correct VAE, and whether the creator used a hi-res second pass you haven't implemented. Don't mask a missing hi-res pass by inflating steps/CFG.
- **`Required input is missing: image` on `chain_prev_count` / `chain_tail` (or any node fed by an `sgopt_ref_video_*` loader), preceded by `No video uploaded (skipping video_file)`:** the job was submitted with no clip in the reference-video slot, so the app pruned the loader and the nodes downstream lost their input. User error (clip goes in Reference Video 1), surfaced as "the preset may need updating" because app <= 1.59.2 did not gate Generate on `acceptsReferenceVideos.min`. Fixed in the next build.
- **Every card of a pack stuck on "Install preset locally" with all weights present, and the engine log shows `Extension 'x' is at <a>, pack pins <b>`:** an extension pin mismatch, not a model. On <= 1.59.2 this includes a `commit` the store wrote for a node you left unpinned (§7.6). Declare `pinnedCommit` and ship a version bump.
- **A pack you pushed never appears in the store while later packs do:** same id + version as something the store already ingested (typically a withdraw-and-return). Bump the version.
- **`Node '<title>' not found` / `Cannot execute because a node is missing the class_type property`, while the pack works on your PC:** a custom node the workflow uses is not declared in `extensions[]`, so the app never installed it for that user (§7.6). Your machine has it from another pack.
- **A card that worked stops downloading for new users with a 404:** the model's Hugging Face URL used `/resolve/main/` and the owner moved or renamed the file. Repin to a commit (§6.1) and bump the version.
- **Output ignores the negative prompt you set in the manifest:** it was never sent (§8.2). Build it into the workflow.
- **The store copy of a pack breaks right after you install a test copy:** shared workflow files (§14).
- **A GGUF card takes a minute or more per step with the GPU at 100% and VRAM full, while the log says `loaded completely ... full load: True`:** the legacy `UnetLoaderGGUF` filled the card and the render spilled into shared memory. Switch the workflow to `UnetLoaderGGUFDynamicVRAM` and set `reclaimVramBeforeSampling` (§7.6c). It will not reproduce on plain ComfyUI.
- **`Unexpected architecture type in GGUF file: '<arch>'`:** the engine's ComfyUI-GGUF checkout is older than the model's architecture. Check which commit the folder is on; it moves only when a card pinning the newer commit is prepared or run (§7.6).
- **A user's render takes twice as long at one aspect ratio and the output is `1152x768` although a lower resolution was selected:** the ratio (3:2 or 2:3) is not in the tier's `aspects`, on an app older than 1.70.1 (§7.1). Not a pack fault; the workaround is a ratio the tier lists.
- **A pack shows "Update available" to the version it already has, or to a version ending `+g<commit>`:** the store re-served it after a re-pin (§6.1). Updating is harmless and re-downloads nothing when the file hashes are unchanged. Before blaming the store, read the repo's `git log` for a bump of your own.
- **Small or distant faces come out smeared on an H3 card:** sparse attention, either switched on in the Generate screen or built into the card's workflow (§7.7).
- **`Cannot read reference image ... <sha256>.png ENOENT`:** the reference was uploaded before an app restart and the handle no longer exists. Upload it again (§7.8).
- **An H3 render "stuck at 10%" or at `0/N ... Model Initializing` with the elapsed time climbing:** the first render after an engine restart is loading its models. Let it finish; do not start a download on the same disk meanwhile (§7.8).
- **A gated model that will not download although the user accepted the licence, with only `downloadPresetModels called` and `installing into ...` repeating in the log:** no Hugging Face token in Settings (§12).
- **`missing render settings {{<switch name>}}` from the agent route only:** the card declares a boolean in `controls` but has no card-level value for it (§7.1).
- **A video card that runs in about 3 minutes at one size takes 4 to 20 minutes at the next tier or at double the length on the same GPU, with the second pass's last step stalling:** the job is at the edge of the card's memory. Not a fault in the graph; label the tier with a higher `minVramGB` and give the expected time in the description (§7.1).
- **A pack update never reaches users and the sync report says `pin resolution failed on re-sync; keeping the previous live version`:** one model URL stopped downloading (§6.1).
- **`Value not in list` on the first run after "Install preset locally" finished, for a model in a new folder (`frame_interpolation`, `pdd_acc`):** the engine maps model folders only when it starts. Restart SimpliGen (or call `restart_engine`) once; say so in the card description (§7.1).
- **A Studio clip set to continue the movement fails in about a second with `this graph cannot carry motion across a cut: it needs one start picture reaching LTXVImgToVideoInplace`:** the H3 R2V card has no `sgopt_guide_tail__` chain (§7.9).
- **Loop is on but the clip does not loop (no `Loops:` line in the session log):** the graph is one the loop cannot take, or the run was on the cloud (§7.10). The log line says which.
- **A pack held with `undeclared-node-class` for nodes that are core ComfyUI:** the store's list of core classes is older than the engine. Ask the store maintainer to update it (§8b).
- **A pack held with `unresolved-pins` whose links all work for you:** a gated Hugging Face repo the store's own account has not accepted (§6.1).
- **Uninstalling a pack never deletes model weights.** `deletePresetPack` removes the pack JSON, its DB rows, previews and workflows, then returns — it does not touch `engine\models\`. It guards shared previews and shared workflows, but has no equivalent guard for models because it never deletes them. So reinstalling a pack costs nothing in re-downloads; and reclaiming model space is always manual, and always needs a check that no *other* installed pack references the file first.

---

## 16. Agent working practices
- Do JSON edits and file deletions in a real language (e.g. Python `json` with `ensure_ascii=False`, `os.remove`, `shutil.rmtree`) rather than fragile shell one-liners.
- Keep source and installed copies in sync on every change (source = relative `previewImage`, installed = absolute).
- Pack `id` stays stable; only the display `name` carries any grouping prefix.
- After adding/removing model files, or cloning/removing a custom node, the user must fully restart SimpliGen before the engine sees the change.
- Before promising a speed/quality claim from a community workflow or node, verify it against the actual installed engine (imports cleanly, runs on real hardware, produces real output) rather than relaying the claim — see §7.3/§7.7.

---

## 17. Final principle
Treat a preset as a small integration, not a label on a checkpoint. The checkpoint, prompt encoding, model sampling, VAE, resolution, workflow graph, LoRA marker, installer encoding, thumbnail URL, and SimpliGen loader must all agree. Most failures come from one layer being locally correct but incompatible with the next.
