# Ideas to try later

Running backlog. Each entry: what to try, why, rough cost, source. Move an entry to "Done / dropped" with the
result when it is settled.

## Priority order (2026-12-29)

Ranked first to last, MiniMax H3 variants on top (Michael, 2026-12-23). Numbers are the item numbers below; unnumbered
sections are named. Within a group the ranking weighs what it does for users of the packs we ship, how close it is to
done, and cost on the 12 GB / 31 GB machine. The engine is ComfyUI v0.50.0 (checked 12-29). Items 97-112 come from the
12-27 and 12-29 sweeps, read on Hugging Face, Civitai and GitHub only; of these, 99 and 106 were tested on 12-29 and are
settled, the rest have not been rendered. 48, 90, 97, 98, 100 and 102 were re-checked on 12-29. Other items were not.

**H3 variants: test first**
1. **LMS v1.0 Repair (97):** second pass that repairs streaks and "cellophane" in fast motion, the fault DopeRef did not
   fix. A 106 MB LoRA on files we already have, core nodes only, no upscaling. Run it on the DopeRef sword and kick clips, and
   on the striped FeiHou v0.8 kick clips from 12-29 (81), which show the fault clearly.
2. **Motion Transfer v2.0 (98):** 395 MB LoRA, from the maker of the Character Swap LoRAs, against our Motion Transfer
   cards. The recommended setup needs the TARA-H3 node, so ask Michael before installing it.

**H3 variants: LoRAs and add-ons**
3. **Acting Natural / Crisp slider (102):** 10 MB user LoRA against overacting, Apache-2.0. Two or three shots beside the
   Master-Class Acting LoRA. Check first that the app's LoRA strength reaches the -15 to +15 it asks for.
4. **Face Motion v1.0 (83):** drives faces in reference photos from a video. 28-44 MB LoRA; fits beside our Motion
   Transfer cards, but needs the ComfyUI-MFM node.
5. **Natural Facial Motion LoRA (84):** a short user-LoRA test, but gated: Michael has to request access.
6. **TaoMate-RefVSR (85):** two-step upscale to 2K guided by reference photos. The makers' own run peaked at 19 GB
   of VRAM and 50 GB of RAM, so check the int8 route's memory before downloading.
7. **Temporal Upscaler 4x De-Smear v3 (86):** repairs smeared fast motion in about 1 GB of VRAM. Non-commercial licence.
    Same job as LMS Repair, so compare them on the same clips.
8. **H3 Causal Upsampler (109):** doubles the size of a clip before decoding. 0.73 GB, Apache-2.0, one node. Compare with
    the upscale step in our Two-Stage cards and with De-Smear.
9. **CrispVAE (87):** faster video decoder, 5.7-6.9 GB of VRAM. Decide together with the H3 pixel head and 57.
10. **AnimateDiff, Anim2D and StopMot motion LoRAs (88):** user LoRAs, MIT; one look each.
11. **10Eros Orthfix HQ (96):** LokkenJP's 17.9 GB version of the file our Orthfix pack ships (20.2 GB). Worth it only as a
    smaller download; the same maker's text encoder came out equal, not better (95).
12. **10Eros x Singularity v3 merges by QrusherZA (100):** no model card, no licence. Low; we ship two such merges.

**Other H3 work**
13. **LiteCa for H3 (107):** now has a ComfyUI node, inside WAS Node Suite. The "12x faster" is against 20 steps without a
    turbo LoRA; our cards run 4-8 steps, so expect far less. One A/B on an 8-step card, and one on a 20-step run.
14. **ReFrame LoRA (108):** changes a clip's shape or moves things in the frame, and H3 fills the gaps. We have no video
    outpaint card. Needs the author's mask node.
15. **Motion-Context v1.2.0 (48):** v1.0.0 on 12-25 was a big release, with chaining that hands the latent over
    unchanged and sound that carries on across the join. Our MV Chain and Clip Chaining packs pin seitanism's MultiRef
    version, last changed 09-05.
16. **PrefixStream (89):** long clips without drift, now v2.10.0; read against the Long Take card and MV Chain.
17. **H3 prompt extender (68):** read Wuli-art's comparison page, then one A/B against prompts from our
    minimax-h3-prompt skill before deciding on a card.
18. **Multi-shot H3 face refine (53)**: open the RunningHub workflow first; fixes clips with cuts.
19. **H3-AudioRefine (45)**, on a turbo card's dialogue take.
20. **Side-by-side character swap (70)**: one 8 s piece on 12 GB, no chaining, against our Character Swap pack.
21. **10Eros + Semantic Bridge + Ultimate Upscale (36)**, with the UltimateUpscale node from 48.
22. **Two-Stage preview card (37)**: measure stage 1's share of one Two-Stage log first; build only if it is under
    about a third.
23. **knishika62 MV workflow (58)**: read against the MV Chain and VRGDG builder. Derivative Work's sources (74) go
    in the same reading.
24. H3 prompt tips into the minimax-h3-prompt skill: user tips (59), SatoDive (3, 5, 6, 7, 8), prompting reading (33).
25. **Smooth-Derope (103):** slow the clip down 2x, redraw it for three steps, speed it up again. About doubles the time,
    and nobody has packaged it. Only if LMS Repair and De-Smear both fall short.
26. **H3-Hourglass (101):** one node, 1.7-1.85x faster sampling, but measured only at 2048x1152 on an RTX 5090, and softer.
    Only if a 2K card is wanted.
27. MiniMax H3 video pixel head (Michael: "not now", 2026-11-23); decide together with 57 and 87.

**Other models (a day or so each)**
28. **Ray Krea2 x Mid v2 (77):** out of paid access (checked 12-27). A new card beside v1 in `krea2-art-styles`; the
    workflow exists, so this is the quickest card on the list. 14.1 GB. It would be card 10 there (soft cap 9, maximum 12).
29. **Kandinsky ImageSR Prune 2.7B (52)** against our ImageSR card; needs its own node.
30. **MOSS add-ons (46):** 4-step distill and CharRef; SnapRef Moss v4 (91) does the same job as CharRef, so compare.
31. **Qwen 2.1 camera and storyboard LoRAs (47).**
32. **Ideogram 4.6 Restore LoRA (92)** on our Ideogram 4.6 Edit card.
33. **Pruna DWD heads (57)**: one crop test against the 11-23 pixel-head verdict before anything else.
34. **WinkyUpscaler 2 (112):** small, fast 4x picture upscaler, Apache-2.0. Check first whether ComfyUI's own upscale loader
    can read it.
35. **PrismVAE (111):** decodes very large FLUX.2 and Ideogram 4.6 pictures without tiles. Only if our big-picture cards show
    colour shifts or run out of memory.

**Small tests and reading (fit between bigger jobs)**
36. Reading: h3-explorations nodes (61), pixelaigc workflows (63), Qwen PE "Pocket" 2B (29), SongLRC (30), the Qwen
    and H3 add-on lists (31, 32), unread saves (34), direction and style references (74), colour grading (93), 3D
    blocking for H3 (105).
37. Audio: Splitsies (54), LibriVox character voices (64), the ACE-Step + YuE2 multi-pass song workflow (104).
38. **Card comparison chart (50):** a "which card for what" page generated from the manifests, after eXBonez's PDFs.
39. Anime framing by cropping wide renders (73): a tutorial idea, not a card.

**Standing habits (not one-off tasks)**
- Film our Studio packs when a Studio release changes how clips render (65); log every studioPreview push here until
  it is filmed and public (66). Nothing open on 12-29.
- New H3 checkpoints: use the shared test set from 12-29 (six shots, two seeds, with DaSiWa v5 and Pika Flex clips to compare
  against) in `F:\Claude-Work\h3-trio-20261229\shared\`. Compare models at the same final size.

**Waiting on someone or a date**
40. **SenseNova-Realita (90):** real-time talking character of any length, on H3. ComfyUI support is PR #18366, still an
    unfinished draft on 12-27, not touched since 12-14. Test as soon as it is merged and the engine has it.
41. **CodecOPSD on our R2V cards (67).** Tested 12-10: 3.6x faster with a reference video attached, no gain with
    pictures only. Shar said on 12-11: nothing until the authors agree on the licence, then a separate "R2V with
    reference video" card. No answer from the authors recorded yet. If they refuse, the fallback is the Fantastic
    reference cache (1.3x at 6 steps, tested 12-18).
42. StudioYebisu's H3 speed-up (62): RTX 50 parts plus engine work, a note for Shar.

**Parked until something changes**
43. **MAGI-2 (110):** new 482B video-with-sound model. The home version needs 150 GB on an NVMe drive (none of ours has that
    free), 32 GB of RAM or more, and is non-commercial. Wait for a smaller version or a native ComfyUI port.
44. Small H3 files for low-VRAM cards (94): each needs a custom node or its own engine. TriPrism TurboFusion Tiny W4A8 (71):
    only if low-RAM users ask.
45. Person-Remover (43): no card, colour shifts at each 22-frame window; wait for an akatz V2 or longer windows.
46. FeiHou Animate v2 (81): never downloaded; no description found, and its weights look like the official H3 file. Only if
    the author says what it is for. First frame + references test card on Pika Flex (99): works, held, do not release.
47. Viggle Meridian (18): gated VGGT model, not packable. T3-Video (38) and SANA-Video 2.5 (72): wait for a ComfyUI
    port. H3 Planner (23): only if long multi-cut videos are wanted. Calliope (20). Pixelle conventions (Recipes
    design, app side). FLUX 3 Dev (75): wait for BFL to release the weights.
48. agentmemory and OB1 items (10-17): ZCode's lane, not SimpliGen.

**Settled 2026-12-29, moved to "Done / dropped":** DaSiWa GXS3 v6 Turbo (106, shipped as `minimax-h3-dasiwa-v6`),
EverWorld-Omni Turbo (99, no pack), FeiHou H3 Remix v0.8 (81, no card), a two-pass DaSiWa card (dropped).

**Settled 2026-12-24 to 12-27, moved to "Done / dropped":** Singularity v3 x PRISM with Turbo Fusion (80, shipped as
`minimax-h3-prism-singularity-v3-turbo`), 10Eros Max 1.0 Orthfix (from 48, shipped as `minimax-h3-10eros-v1-orthfix`).

**Settled 2026-12-23, moved to "Done / dropped":** DopeRef (79, no card), DopeRef + 10Eros raw (82, dropped with it),
Silent Acting (84, a user LoRA at 1.0, no card), LokkenJP's Micro text encoder (95, equal to NVFP4, no switch).

**Settled between 2026-12-21 and 2026-12-23 (entries not moved yet):**
- Shipped: long clips with sequential context windows (69, `minimax-h3-long-take`, not in the Video Studio because it
  caps H3 clips at 15 s); the audio box (76, 130 of 164 H3 video cards; the reasons for the other 34 are in item 76).
- No card: H3-FunControl (78). Its idea led to Motion Transfer + Character (`minimax-h3-motion-transfer` 1.2.0).

**Settled between 2026-12-10 and 2026-12-21 (entries not moved yet):**
- Shipped: H3-Image Pose Transfer (51, `minimax-h3-image-open` 1.4.0).
- Tested, no pack: H3 reference caches (12-18, 1.2-1.4x with a reference video); Combat V3 (12-18, works as a user
  LoRA on TriPrism).
- Shipped, not backlog items: Loop switch on 69 H3 cards; AnyFlow 2.0 (`minimax-h3-anyflow2`); Ideogram 4.6
  (`ideogram-46`); ten December wishlist cards; songs as MP3 (ACE Music, YuE2, MiniMax Music 3); IndexTTS and VoxCPM2
  speech; frame interpolation (RIFE 2x and 4x); Singularity v3 and its PRISM merge. AnyFlow, Singularity v3 and the
  PRISM merge are public in the Video Studio.

**Settled between 2026-11-30 and 2026-12-10 (entries not moved yet):**
- Shipped: FLUX 3 Klein Outpaint (39, `flux3-klein-outpaint` 1.0.0), H3-Image clean-up (42, `minimax-h3-image-open`
  1.3.0), LTX2.5 Realism Remix (49, 1.0.1, public in the Video Studio), Ming-Image 0.2 (41, `ming-image` 1.1.0),
  Chatr Omni and Krea2 Noct (55, `qwen-image-21-chatr-omni` 1.0.0 and `krea2-finetunes` 1.6.0), Turbo Fusion R2V
  Lite (56, `minimax-h3-pika-flex` 1.1.1, public in the Video Studio).
- Tested, no change: H3 text-encoder swap (40). H3 Style Transfer (44) needs no card: it works as a user LoRA on the
  r2v cards.
- Not backlog items: pi-H3 1.5 shipped (`minimax-h3-pi` 1.2.0); S3 x 10Eros merge tested 12-09, no pack; H3 Midnight
  V3.2_B tested 12-04, no gain; Sulphur 3, 10Eros v1, TriPrism and Singularity v2 public in the Video Studio after
  the "Continue the movement" fix (db4ea4e).

**Settled since written, moved to "Done / dropped" 2026-11-30:** Ray Krea2 (shipped in krea2-art-styles, 2026-11-06),
Singularity v2 (pack `minimax-h3-singularity-v2`), DaSiWa v4 (pack shipped, v5 since), HyperFlow (25, pack
`minimax-h3-hyperflow`), MOSS-Image SFT (pack `moss-image`), motion speed sliders (tested, not a card), face-only
swap (tested; Head Swap shipped in Character Swap 1.2.0), Qwen GGUF card (19, verdict no), MV Chain push-in (22:
the re-roll text and anchored regex are in 1.1.4), Frame-Lock and Realign (26, 28), music-video tools (21).

## Open

### MiniMax H3 video pixel head (2026-11-23)
Source: https://huggingface.co/pocis/MiniMax-H3-Video-PixelHead (same author as the Qwen-Image 2.1 head; a
Krea-2-PixelHead also exists). The Qwen-Image 2.1 head was tested 2026-11-23 and not adopted: about 0.6 s saved per
image, visibly softer, worst on Turbo (`F:\Claude-Work\pixelhead-qwen21-20261123\VERDICT.md`). For H3, the VAE decode
is a much bigger share of each render, so the speed case may be different. To try: read its node and training range
first (check the last sigma of our 8-step H3 graphs against it), then run an A/B on vanilla ComfyUI the same way.
Michael said "not now" on 2026-11-23.

### Three conventions worth stealing from Pixelle-Video (2026-10-22)
Source: https://github.com/ATH-MaaS/Pixelle-Video (Apache-2.0, Pixelle.AI / AIDC-AI, read at `848b054e`; 29.3k stars
but dormant — last push 2026-06-14, and third-party trackers show it "updated today" only because `updated_at` moves
on every star). A topic-to-short-video orchestrator: LLM script -> one image or clip per narration line -> TTS -> HTML
frame templates screenshotted with Playwright -> moviepy stitch. Nothing in its output beats our H3 work and it is not
worth installing (reviewed, not run). Three structural ideas are worth lifting:

1. **Late binding by role, for Recipes.** Its pipelines never name a model, only a capability: `self.media`,
   `self.tts`, `self.video`. `utils/workflow_util.py` is the whole mechanism — `workflows/{source}/{service}.json`,
   where `source` is `selfhost` or `runninghub`, so switching a step from the local GPU to a cloud renderer is one
   path segment, and config names only a default per capability (`comfyui.image.default_workflow` etc.). Try: a
   recipe that declares roles (still / motion / voice) and resolves each to a preset id at run time, with a default
   and a one-field override, instead of baking preset ids into the flow steps. Makes "same flow, DaSiWa instead of
   Midnight" a launch parameter rather than an edit.
2. **A layout declares its own required inputs.** Template filenames carry a prefix the pipeline reads before it
   generates anything: `static_*` needs no generated media, `image_*` needs a still per line, `video_*` needs a clip
   per line (`templates/1080x1920/`, `1080x1080/`, `1920x1080/`). Cheap contract for recipe blocks and HyperFrames
   compositions: the layout states what it consumes, so an impossible pairing is refused up front instead of failing
   three steps in.
3. **Per-capability prompt prefix as a style lock.** `comfyui.image.prompt_prefix` / `video.prompt_prefix` are
   prepended to every generated shot in a run (theirs is a matchstick-figure style string). That is exactly the
   consistency problem a multi-step recipe has; one style string applied to every generative step in a flow.

Not worth copying: their parameter contract lives *inside* the graph, as node titles like `$prompt.text`,
`$width.value`, `$height.value` (comfykit convention, same trick Pixelle-MCP uses to expose workflows as MCP tools).
Self-describing and import-friendly, but it can only say "string" or "int" — it cannot express sliders with mins,
grouped reference-image rules, shot modes, engine-version gates or declared weights, which is what our manifests are
for. Mentioned here only because it is the design you would pick if workflow import ever mattered, which SimpliGen
deliberately does not support. Their renderer is also strictly worse than HyperFrames (screenshot per frame,
moviepy 1.0.3, no audio-accurate timing) — it is the thirty-layout style shelf organised by aspect ratio that is
interesting, not the renderer.

### From SatoDive's H3 Latent Continuation (2026-09-19)
Source: https://github.com/SatoDive/Minimax-H3-Latent-Continuation, tutorial https://www.youtube.com/watch?v=KkugNjrpXAc

1. **Lip sync across a Native Guide join.** PARTLY DONE 2026-09-19 (see Done section): speech and picture survive
   the join; lip sync itself could not be measured at 480p and needs Michael to watch
   `F:\Claude-Work\satodive-continuation-test-20260919\clip2_stitched_00001_.mp4`. If he wants a number,
   re-run at 768p with a tight face so the mouth is big enough to score.
1b. **Make the continuation cheaper.** It took 780 s vs 200 s for a fresh clip because the 8 s `seed_ref_video` is
   encoded as a reference. Try a 2 s tail, or no `seed_ref_video` when the framing does not change.
2a. **Audio-locked H3 lip sync as a SimpliGen card.** The singing test (Done section) showed the SatoDive pack's
   `digital_human` mode locks the real song into the audio latent instead of using it as a guide. Check whether
   our shipped H3 lip-sync presets can do the same with native nodes (set the audio latent + a zero audio noise
   mask) - it would give frame-true song audio in the output and make chained singing shots safe.
   **TESTED 2026-09-20: yes, with three core nodes already in engine 0.36.0** (`VAEEncodeAudio` ->
   `SetLatentNoiseMask` with a zero `SolidMask` -> `LTXVConcatAVLatent` onto the H3 AV latent). No gain on a single
   clip (the shipped card already carries a trimmed track: waveform corr 0.943 vs 0.951 locked, same lip sync). In a
   one-hop continuation the guide's audio falls to 0.827 while the lock holds 0.952; sync equal at one hop. So the
   card worth building is a locked-track CHAIN card, and 2c decides how much it matters. One seed, one span.
   `F:\Claude-Work\h3-native-audio-lock-20260920\VERDICT.md`.
2b. **Repeat the singing chain on two more song spans and a second singer** before trusting it (one-clip rule).
2c. **3-hop singing chain** (A + B + C) to see whether sync or brightness degrades with depth.
   **DONE 2026-09-20 on our native graph, guide vs lock:** audio does NOT compound on the guide path once the 22
   overlap frames are trimmed (0.94/0.90/0.92 vs 0.95/0.90/0.93 locked), so the audio lock buys nothing; the PICTURE
   compounds in both arms (sharpness x3 by hop 3, contrast +15%, crunchy skin) because the tail goes through pixels at
   every hop. Next idea worth testing: **2d. a LATENT tail hand-off with native nodes** (save the AV latent, feed its
   last latent frames as the next clip's prefix at noise-mask 0, no decode/re-encode) and re-run this 3-hop chain.
   Lossless-tail split run the same day: a lossless WebP tail instead of MP4 frames did NOT help (sharpening compounds
   faster, background still crushes), so the codec is ruled out and SaveVideo bitrate is not worth touching. 2d is
   now the only test that separates "VAE round trip" from "H3 over-commits to guide detail". First step can be
   SatoDive's relay over 3 hops in vanilla (already installed), before building anything native.
   **SatoDive relay x3 DONE 2026-09-20: it does NOT degrade** (sharpness 98 -> 128 vs 132 -> 406 on the pixel chain,
   background steady, join 0.997 at every hop, brightness steps +2 once and stays). So the pixel hand-off is the cause.
   **2d is now: a multi-hop LATENT chain as ONE workflow** (the app cannot pass a latent between jobs; SatoDive's
   save/load nodes are not packable). Starting point: our Director pack's `MiniMaxH3GeneratedAVMaskedContext`, which
   already hands the AV latent over inside one job; extend from 2 segments to N with a driving track per segment.
   **2d FIRST RUN 2026-09-20:** it already exists - seitanism's `MiniMaxH3SongMaskedAVContext` (in the engine, pinned by
   our chain pack) locks the master song and hands the latent tail over, N clips in one workflow. Ran 4 clips in vanilla:
   joins 0.998+, soundtrack perfect (one master-song slice), BUT on our ref2va + turbo v4 recipe clip 2 pushed in to an
   extreme close-up and brightened, and clips 3-4 still darkened and sharpened. So the hand-off is not the whole cause;
   SatoDive's clean relay also used another base/LoRA/sampler and a previous-clip reference video. **Next: the same
   4-clip graph on SatoDive's recipe (fl2va + fl2v turbo v1.2, res_multistep, 7 steps), then add a reference video.**
   **RECIPE SWAP DONE same day: the recipe was the difference.** Same graph on fl2va int8 + fl2v turbo v1.2 (euler then
   res_multistep, 7 steps): brightness 34-35 for all 27 s, no sharpening, joins 0.9988, audio 0.99 at zero lag, lip sync
   positive on all four clips, no reference video needed; softer and calmer than ref2va + turbo v4. Open: which of
   base / LoRA / sampler / steps carries it; whether the pixel-tail chain is also fine on this recipe; a second shot.
   **2e (card): "H3 Music Video Chain" - N clips in one workflow, master song in, `[Shot N]` prompt split, native
   assembly (no VHS), fl2va recipe.** Everything it needs is already in the engine.
   `F:\Claude-Work\h3-latent-mv-chain-20260920\VERDICT.md`.
   `F:\Claude-Work\h3-native-audio-lock-20260920\VERDICT.md`.
2. **Same test with singing.** DONE 2026-09-19, see Done section. If (1) holds for speech, repeat with a vocal stem + backing at -14 dB. This decides
   whether music-video singing shots can be chained instead of one 345-frame generation.
   **2b REPEAT DONE 2026-09-20:** two more spans (verse 2 with the lead, chorus with the guitarist as a second singer).
   Chain render time = one long generation; every deliverable's audio verified per second. Michael on verse 2: can't
   pick between chain and long, "both are spot on"; chorus/guitarist: "the same, both spot on". 3 of 3 spans now. Caveats: the continuation steps a few luma levels brighter at the
   join, and it inherits the previous clip's drift (the guitarist shot pushed in and brightened in BOTH arms), which
   will compound over more hops: that is what 2c has to measure. The lip metric is blind on continuous singing.
   Details: `F:\Claude-Work\satodive-singing-test-20260919\VERDICT.md` (REPEAT section).
3. **Separate context reference from the handoff clip.** Continue from a close-up while feeding an earlier wide
   master as `<Video 1>`, then ask for a wide. Check the room layout holds. Could fix cuts in the Clip Chaining
   and Two-Shot Director cards.
4. **Measure the pixel round-trip darkening on OUR Clip Chaining pack.** Confirmed on his nodes 2026-09-19 (-2.2%
   mean luma through pixels vs +0.3% through the latent, same seed). Still to do: 3 hops on our own pack; if it
   compounds, that is the argument for a latent hand-off there.
5. **New characters first in the prompt.** He says subjects listed first get more weight. A/B the same seed with
   the new character listed first vs last in a 3-subject r2v shot.
6. **Lower reference strength for returning characters.** Check whether our H3 conditioning nodes expose a
   per-reference strength, and whether dropping it for recurring subjects helps a newly introduced one.
7. **Phonetic respelling for words H3 mispronounces.** He wrote "coughs" for "cuffs". Try on any line that
   garbles; if it works, add it to the minimax-h3-prompt skill.
8. **res_multistep + simple on continuation clips.** His preferred sampler pair for continuations. Compare against
   our current continuation sampler on one join.
9. **Fixed-count latent relay as a pack.** His save/load-from-disk nodes are not packable (folder-scanned
   dropdown, JS UI). A fixed 2- or 3-segment in-graph chain is. Revisit when his v2 (one master prompt, 6+ clips,
   constant VRAM) ships. CHECKED 2026-09-26: v2 not out; main still 4142527 (09-18, what vanilla has). A side branch
   `claude/comfyui-lora-merge-nodes-owkv88` (9562b4e, 09-25, unmerged) adds an unrelated "LoRA Merge Studio" node pack
   with example workflows for Klein 9B, Krea 2, Qwen 2.1 Edit and Z-Image Turbo.

### From thedotmack/claude-mem (2026-09-19)
Source: https://github.com/thedotmack/claude-mem (README only, not installed). Verdict: covered by our agentmemory
setup; do NOT install it alongside (two hook sets capturing the same sessions, and its installer defaults to a
hosted account). Ideas worth borrowing for our own bridge:

10. **Compact-index injection instead of raw blobs.** Our agentmemory hook injects truncated JSON of old tool
    inputs (`{"file_path":...,"new_string":...`), which is mostly noise. claude-mem injects a one-line-per-item
    index with IDs (~50-100 tokens each) and fetches full detail only on request. Change the bridge/shim to inject
    titles + IDs and let the agent pull detail with `memory_recall`. Cost: an afternoon on bridge.mjs.
11. **Relevance gate on PreToolUse recall.** Today a Write to the ideas file recalled a GPU note and an
    agent-toolkit clone. Add a minimum-score cutoff, or inject only at SessionStart/UserPromptSubmit.
12. **`<private>` tag convention.** Text wrapped in `<private>` is never stored. Cheap to add to the bridge; useful
    for tokens and held Discord drafts.
13. **Typed observations.** claude-mem tags each as decision / bugfix / etc. and filters search by type. Check
    whether `memory_facet_tag` already gives us this before building anything.

### Memory-store audit findings (2026-09-19)
14. **agentmemory observations are raw tool records titled "Write"/"Edit".** 847 observations over 659 sessions
    (532 sessions hold zero); a search for "H3 latent chaining lip sync" returned five items all titled "Write"
    with scores under 0.02. Compact search mode already exists server-side, so idea 10 is mainly a TITLE problem:
    have the bridge send a meaningful title (file name + first line) or turn on server-side compression.
15. **Close sessions.** 539 of 659 sessions are still "active"; 533 diagnose warnings are all abandoned sessions.
    The Stop/SessionEnd hook is not ending them. Only 134 sessions have summaries.
16. **Run the project backfill** the diagnose asks for (`POST /agentmemory/migrate {"step":"infer-memory-projects"}`);
    20 of 20 memories have no project scope. Also project = last cwd segment, so scratch dirs become "projects".
17. **Make the OB1 daily digest say what was done, not just counts.** (OB1 itself: RESOLVED 2026-09-19, Supabase
    had suspended it for inactivity; ZCode restored it and HermesAgent now posts a daily digest from agentmemory.)
    The digest currently lists sessions/observations per project + cwd. Feed it agentmemory's session summaries
    (134 exist) so it carries one line of substance per project. Also dedupe: day one left 3 near-identical
    digests, a "failed to build a summary" entry and a connectivity-test thought. ZCode's lane.
18. **Viggle Meridian: re-camera an existing H3 shot (or a still).** https://huggingface.co/Viggle/Meridian, read
    2026-09-20 (card only, nothing run). Two 1.88 GB LoRAs (`comfyui/meridian_teacher_lora` + `meridian_turbo_lora`,
    load BOTH at 1.0, teacher first, never merge) on the H3 **fl2va** base (not ref2va), conditioned on two reference
    videos: the source clip and a point-cloud render of it along an authored camera path (grey holes where unseen).
    Orbit / slide / push, freeze-frame bullet time, play-hold-resume; 73-243 frames at 24 fps, 768-class. Turbo grid in
    ComfyUI: `MiniMaxH3SigmaShift` 3.0, steps 3, euler/simple, cfg 1; teacher alone shift 12, steps 49. Needs their two
    nodes (`meridian_embed.py` Frozen Prompt, `meridian_geometry.py`) and **VGGT-Omega**, which is gated + FAIR-NC
    (noncommercial) and runs in its own Python via subprocess: Michael has to request access himself. Vanilla only,
    NOT packable (gated model + subprocess; the no-geometry graph wants two pre-rendered videos). Open questions for
    a first test: (a) does it run at all on the 4070 Ti through ComfyUI's H3 path with our int8 convrot fl2va base
    (their numbers are 88-113 GiB on a B200, no offload support); (b) does the turbo LoRA survive an int8 base, given
    its delta is ~100x below bf16 rounding (if not, teacher-only at 49 steps is the fallback and will be slow);
    (c) cheapest first step needs no VGGT: their `meridian_workflow.json` + a `cond_source.mp4`/`cond_render.mp4`
    pair, if one can be had from their examples. Use: music-video orbit around a frozen beat of an existing shot,
    or a camera move from one still. Input must be one continuous take at constant 24 fps.
20. **Calliope (story-to-video studio) - LOW PRIORITY, no follow-up planned** (Michael 2026-09-20: "I don't know that we
    will follow up anytime soon"). https://github.com/benjiyaya/Calliope, MIT, 178 stars, 1.5.4 on 2026-09-18; read the
    README + example workflows only, nothing run. A standalone app (FastAPI + SvelteKit + an OpenAI-compatible LLM) that
    drives YOUR ComfyUI: idea -> beats/characters/locations -> per-scene script -> shot clips -> reference images ->
    one video per clip -> ffmpeg film export. NOT packable: it is an orchestrator, not a model or workflow; inside
    SimpliGen the nearest things are the UGC/Product studios and Recipes, and a full pipeline is an app feature for
    Sharmystic. Came up as a Discord request; close in spirit to aurangcool's "Music Video Studio" thread (his is
    song-driven, this is story-driven). Against SimpliGen's engine (node types only): the two Krea 2 workflows need
    nothing extra; the five H3 r2v examples miss only `VHS_VideoCombine`; the extend workflow also needs kat3ri's
    H3-Extend nodes; model filenames/folders differ (`minimax-h3\...`, an uncensored text encoder). Do NOT point it at
    SimpliGen's engine (bypasses the app, second client on one 31 GB machine); vanilla only if ever. Worth borrowing if
    we come back: its role-tag convention for discovering workflow inputs (`(Input:prompt)`, `(Output:video)`) and its
    LLM rewrite of a scene into the H3 six-section format with `<Subject N>` numbering tied to reference order.
23. **H3 Planner node suite (AI Jigyasa, YouTube PwV9Hvtr7EA, watched as transcript 2026-09-26).** 12 nodes on the Comfy
    registry ("H3 Planner", free; the ready workflow is a paid $4 extra). For LONG MULTI-CUT music videos on 8-12 GB cards:
    an LLM (Ollama Qwen3-VL 8B or an API) or a no-LLM slicer splits one long H3 prompt / an idea into ~6 s segments that all
    repeat the same subject definitions; librosa beat map puts cuts on the beat; per-segment slices of the song; draft pass
    (~0.5 MP) then final (latent upscale + refine); a "vault" tracks pending/done/locked segments with auto-advance, redo and
    range runs; ffmpeg stitches with the song or the clips' own audio. Segments are HARD CUTS, not continuations (no tail or
    latent hand-off), so it is the opposite trade to our Clip Chaining / MV Chain (one continuous take). Tested up to 3-4 min
    by the author. Not packable as a SimpliGen card (interactive timeline/vault UI, LLM step). Nearest SimpliGen equivalent
    would be a Recipe that fans one brief out into N card jobs. Only try if Michael wants long multi-cut videos.
    Side find: he runs a ~12 GB "W4A8 mixed" pruned H3 ref2va (vs our 21 GB int8). Not a Comfy-Org file; community builds
    exist (HF `koongrizzly/MiniMax_H3_int4_W4A8_ConvRot_Pruned`, `AX1Y2JP/MiniMax-H3-W4A8-ConvRot`,
    `cicalooo/MiniMax-H3-hybrid-b45-49-rtx3090-w4a8-int8`). Unchecked: licence, loader support in engine 0.37, quality and
    speed vs int8. Could ease the 31 GB RAM pressure behind the checkpoint-swap stalls.
24. **Songssx/ComfyUI-MiniMaxH3-TimelineDirector - HIGH PRIORITY to test (found 2026-09-26).** GitHub, GPL-3.0, 486 stars,
    main @ a81f13b (2026-09-22, v0.7+). Demo video: Smart Bobo, YouTube 0h1BK0h3NQY (35 s single-take shots, 8 min at
    1280x720 / ~10 min at ~1 MP on a 4090 24 GB, int8 + one accel LoRA, 8 steps). What it does in ONE execution:
    N overlapping segments of one continuous take, each started from the previous segment's AV-LATENT tail (no VAE round
    trip), "Drift-Control" masking (re-noises only the disposable prefix; adapted from ethanfel/ComfyUI-MiniMaxH3-Contex-Loop,
    GPL-3.0), "Soft AV" audio overlap, overlap trim + final AV assembly; per-segment prompts and per-segment reference
    images; "Locked Original Audio" slices an uploaded song/voice onto the timeline through the native AV mask/sigma path
    (lip sync stays audio-driven, the soundtrack is the untouched original); bundled SelfLift two-stage sampling (e.g. 6
    low-res steps + H3 latent upscaler + 2 high-res steps). Overlaps align down to H3's grid (24 -> 22, 48 -> 39), so the
    finished video is shorter than the sum of segments (4 x 10 s -> 35 s); write prompts knowing the overlap repeats.
    WHY IT MATTERS: it is ideas 2d (multi-hop latent chain in ONE workflow) and 2a (audio-locked singing/lip sync) already
    built, plus a drift fix we never had. It could supersede the MV Chain pack and extend Clip Chaining past 2 segments.
    OPEN QUESTIONS before any card: (1) the Material Planner is an interactive timeline widget whose state is saved in the
    workflow JSON; can a card drive a FIXED plan with {{placeholders}} for media/prompts, or via the split native-loop nodes
    (Initialize/Select/Plan Encoder/Prepare/Accumulate/Finish)? (2) two-stage needs an H3 latent-upscaler checkpoint; the
    LBH-123-AI upscaler we have in vanilla has NO LICENCE (not shippable), so a card would use one-stage unless a licensed
    upscaler exists; (3) VRAM/RAM on 12 GB / 31 GB at 480p. First test: vanilla ComfyUI, one-stage, 3 x 8 s at 480p with one
    reference image, then locked-song singing; compare the joins and drift with MV Chain on the same song.
    **TESTED 2026-09-26 (vanilla, one-stage, 864x480, 8-step ref2v turbo): it works on 12 GB.** 3x8 s take 680 s, joins
    invisible; 4x8 s locked-song singing 27.1 s in ~14-15 min, soundtrack = the original song (0.994). Reference pictures
    are centre-cropped to the output shape by the planner (portrait in 16:9 -> eyes cut off): pad them. Lip metric falls
    per segment in both runs (0.77->0.46 / 0.44->0.28), confounded with song content. Next: (a) Michael watches
    `F:\Claude-Work\timelinedirector-test-20260926\B2_sing_4x8_locked_169ref.mp4`; (b) control for the lip decline;
    (c) fair A/B vs MV Chain with the same singer; (d) card design (JSON plan from placeholders + auto-padding).
    **(a) DONE 23:49: Michael watched B2 - "the lipsync was perfect, I didn't notice any joins".** The metric's per-segment
    decline is not visible; (b) is dropped unless a later render shows a problem. Card design (d) is the next step.
    Details: that folder's VERDICT.md.

### From Michael's Recall saves (triaged 2026-10-02)
Source: app.recall.it/items, read through webcmd. Only H3 / Qwen-Image 2.1 / current-pipeline items that were not
already in TOOLING-STATE, memory or this file; older or off-topic saves (TTS lists, Wan 1.3B, FLUX/SDXL LoRAs) left out.
Titles are as saved; open the Recall item for the link.

27. **AnyAngle LoRA for Qwen-Image 2.1** (R@aiaicreate tweet): changes the camera angle while keeping the style. Possible
    new Qwen card; compare with the Character Sheet card's head angles.
    **READ 2026-10-02, PARKED:** lilylilith/QI_2.1_AnyAngle needs a coarse render from the target angle as picture 2,
    made via a Gaussian splat / 3D model + Blender. Untested shortcut: an H3 orbit-clip frame as that render.
29. **Qwen-Image 2.1 PE "Pocket" 2B and 0.8B** (HF `ML-Intern-lab/Qwen-Image-2.1-PE-T2I-Pocket-2B` / `-0.8B`): small
    versions of the official prompt enhancer. Changes the 2026-10-02 verdict on the PE (9B was too slow at 12 GB); a 2B
    in core Generate Text might be fast enough for a "write the prompt for me" Qwen card. Needs a with/without-PE image A/B.
30. **ComfyUI-SongLRC** (GitHub `TheAwaken1/ComfyUI-SongLRC`): timed .lrc lyrics from YuE2 / MiniMax Music 3 output.
    Compare with our demucs + whisperx lyric timing (lyric-video pipeline); could replace that step or become a card output.
31. **Other Qwen 2.1 add-ons:** Outpaint LoRA (Linoy Tsaban tweet), Relight Space (`linoyts`), Felldude `QWEN_2.1_HDR_VAE`,
    Ollin Boer Bohan's two Qwen 2.1 autoencoder variants (tweet; likely a tiny preview VAE), anime2real-2511 Qwen LoRA +
    the civitai "Anime to Real: 10 workflows compared" guide, NSFW Qwen 2.1 LoRA (civitai), uncensored Qwen 2.1 roundups
    (AI少年, Md Ismail tweets) plus the Heretic creator's PSA against heretic models as text encoders (Reddit; read before
    trying any). Index: GitHub `wildminder/awesome-qwen-image`.
32. **Other H3 add-ons:** BUNNY Motion Repair LoRA V2 (Stable Diffusion Tutorials tweet), "best H3 LoRA for high-action
    scenes" (AI Search tweet), AI Search's roundup (upscaler, head swap, style transfer), Ai-Hakase's "H3 as uncensored
    image editor" workflow, astropuzzo `ComfyUI-MiniMax-H3-Image-Studio`, Simply Advanced H3 workflows v1.5.3 (civitai).
    Index: GitHub `wildminder/awesome-minimax-H3`.
33. **H3 prompting reading** (feeds the minimax-h3-prompt skill, not cards): PromptSama "MiniMax H3 Prompting Field
    Guide", instasd "MiniMax H3 Claude Skill" and "H3 Text Encoders in ComfyUI: Files, VRAM, Myths", "How I write motion
    graphics prompts for MiniMax H3 Max", Reddit "Most important tip I've learned so far with MiniMax-H3", Reddit
    "turbo / fast / sla attention - best current method".
34. **Unread link-only saves:** toyxyz tweet, two R@aiaicreate tweets that are only a t.co link, a Matt Jaynes reply to
    @blizaine, an "Untitled" X post, a bare Reddit link, "You no longer need Grok Imagine" (Reddit). Open and sort.
35. **ethanfel/ComfyUI-MiniMaxH3-Context-Loop - check for usable updates** (Michael, 2026-10-02). GPL-3.0; the
    TimelineDirector node (item 24) adapted its "Drift-Control" masking from it. When there is time: read its commits
    since 2026-09-22 and see whether anything (drift control, loop/continuation nodes) improves Clip Chaining, MV Chain
    or a future TimelineDirector card. Not cloned yet.

### From the H3 preset test session (2026-10-09)

36. **10Eros + Semantic Bridge + Ultimate Upscale two-stage workflow** (Michael, 2026-10-09). A text/image-to-video
    graph by Wilderness_19 (v1.0, 2026-09-07) aimed at 8 GB cards. Stage 1: 10Eros TURBO-hybrid at 0.3-0.4 MP,
    6 steps, euler/simple, no extra speed LoRA. Semantic Bridge: an ~11 MB conditioning adapter blended into the H3
    text conditioning (alpha 0.10, per_token), claimed to tighten prompt structure. Stage 2: MMH3 Ultimate Upscale
    with the official H3 3D latent upscaler, tiled, denoise 0.18, to about 0.9 MP.
    Why: two questions from today's test. (a) Does the Semantic Bridge improve prompt-following on prose the way
    the structured rewrite did (same seed, 480p, 15 s snow-globe prompt, results in
    `F:\Claude-Work\h3-preset-test-20261009\`)? (b) Does low-res-then-latent-upscale get a 15 s clip to 768p-class
    output on the 12 GB card without the RAM stall the 1344x768 15 s Midnight run hit? Compare with our own
    Two-Stage Latent Upscale card before assuming it is new.
    Cost: two third-party custom nodes, neither reviewed: `bbaudio-2025/Comfyui-MMH3-UltimateUpscale` (GitHub) and
    the Semantic Bridge node, which ships as a zip on Hugging Face (`speach1sdef178/MiniMax-H3-Semantic-Bridge`,
    not in ComfyUI-Manager). Small weights (bridge ~11 MB, latent upscaler from `LBH-123-AI/Minimax_h3_latent_Upscaler`);
    the workflow names a 10Eros beta3 skip-edges INT8 file we do not have, so try our beta5 TURBO first. Vanilla
    ComfyUI only, not SimpliGen's engine. Nothing downloaded or installed yet.
    Source: https://civitai.com/models/2920367 (Michael's link was the civitai.red mirror of the same page).

### From foxydits' H3 Seed Hunter workflow (2026-10-10)
Source: https://www.youtube.com/watch?v=H8JSzhkOmXA, https://civitai.com/models/2881362 (v2.5.1). Same latent
upscaler node and weights as our Two-Stage and Refine packs (checked 2026-10-10); only the recipe around it differs.

37. **Pick-a-preview before the upscale ("seed hunting").** The workflow renders up to three small first-pass clips,
    the user picks one, and only that one goes through the latent upscale. A SimpliGen card cannot pause for a
    choice, so the in-app version is two cards: a "Two-Stage Preview" card that runs ONLY stage 1 of the Two-Stage
    graph (same model, steps, sampler and small size) and decodes it, then the existing Two-Stage card run with the
    seed of the preview the user liked. Same seed + same stage-1 settings should rebuild the same small clip, so the
    upscale lands on the clip that was picked.
    Why: on Two-Stage a bad seed costs the whole run (248-351 s at 768p, measured 2026-09-02). A preview costs only
    stage 1 plus a small decode.
    What decides whether it is worth building (measure FIRST, no build needed, read the two sampler times from one
    Two-Stage log): the share of the run that stage 1 takes. Stage 1 is paid again on the final run, so with three
    previews the cost is 4x stage 1 + 1x stage 2, against 3x (stage 1 + stage 2) for three full runs. If stage 1 is
    a quarter of the run this saves about a third; if stage 1 is half or more it saves little or nothing, and the
    answer is "just run Two-Stage three times".
    Second check: that the same seed really reproduces stage 1 across the two cards (3 seeds, compare the preview
    with a stage-1 decode from the full card; image-to-video and reference cards included, attention options equal).
    Not the route: Preview -> Refine card. Refine starts from the decoded video file, not the kept latent, so it is a
    different (already shipped) thing. A Recipe/flow has the same limit, it passes files between presets.
    Cost: one new workflow per mode (the Two-Stage graph cut after stage 1), no new weights or nodes. Half a day
    with the 3-seed in-app check. Lower-cost variant if it measures well: text-to-video only.

### T3-Video: native 4K text-to-video on Wan (watch, 2026-10-12)
Source: https://huggingface.co/APRIL-AIGC/T3-Video, code https://github.com/zhangzjn/T3-Video, paper
https://arxiv.org/abs/2512.13492 (ICML 2026). Read only on 2026-10-12; nothing downloaded or run.

38. **Watch for a ComfyUI port, then test whether 4K (or a smaller size) runs on 12 GB.** T3-Video retrains a Wan
    model with a changed attention pattern (multi-scale window attention) so it generates 3840x2176 directly; the
    paper claims more than 10x faster 4K generation than full attention. Two Apache-2.0 text-to-video weights, not
    gated: `T3-Video-Wan2.1-T2V-1.3B.safetensors` (2.8 GB) and `T3-Video-Wan2.2-T2V-5B.safetensors` (10.0 GB), HF
    commit b38f51b5. 81 frames, 50 steps, no audio.
    Why it is parked: the speed-up lives in the authors' modified DiffSynth-Studio code, so the weights alone in a
    stock Wan graph would not reproduce it; there is no ComfyUI node (repo issue #4 "ComfyUI native implementation?"
    is open and unanswered); the only inference script is `infer_multi_gpu.py` and the README gives no VRAM or
    timing figures; training code is not released; no image-to-video weights despite the tag.
    Trigger to pick it up: a ComfyUI port, or a reply on issue #4. First test then: the 1.3B file at a reduced size
    in the isolated `Projects\ComfyUI-v0.39`, VRAM and time measured, before attempting 4K (the 4K VAE decode alone
    may not fit 12 GB; that is an estimate, not a measurement).
    Cost now: none. Cost to try the authors' script directly: a separate environment plus the Wan base weights, with
    a real chance of ending at out-of-memory.

### FLUX 3 Image Klein variants (stock model goes official via Sharmystic; we wait for fine-tunes, 2026-10-15)
Sources: https://blog.comfy.org/p/flux-3-image-klein-in-comfyui-56b, weights
https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy (HF commit 8c99a01a), code
https://github.com/black-forest-labs/flux-3-image-klein. Read only on 2026-10-15; nothing downloaded or run.

39. **Community pack for FLUX 3 Image Klein: text-to-image plus editing with up to 10 references.** 5.6B DiT,
    Qwen3-VL-4B text encoder, the Flux 2 VAE. Two models: Klein (distilled, 16 steps, no CFG, the one to ship) and
    Klein Base (50 steps, guidance 3.5, for training). Comfy files: `flux3_image_klein_sd_int8_convrot` (5.83 GB,
    distilled) and `flux3_image_klein_int8_convrot` (5.81 GB, base), bf16 (~11.1 GB) and NVFP4 (~5.3 GB) of each,
    `qwen3vl_4b_int8_convrot` (4.86 GB) or bf16 (8.88 GB), `flux2-vae` (0.34 GB), optional prompt upsampler
    `qwen3.5_9b_flux3_prompt_upsampler_int8_convrot` (9.75 GB). Four official workflows in the repo's `workflows/`
    (t2i and image edit, base and distilled). BFL says the int8 files run on 8 GB GPUs; Comfy's blog quotes under
    9 s at 1024x1024 on an RTX 4070 for int8 + distilled. Also does bounding boxes in the prompt (JSON list of
    `{"id", "desc", "bbox": [x0, y0, x1, y1]}` on a 0-1 scale; edits use `from`/`src_bbox`/`tgt_bbox`) and native 4K.
    Why it is parked: ComfyUI added support on master on 2026-10-15 (commit 20b46065, "Support Flux3-image"), after
    the v0.40.0 release; the SimpliGen engine is on 0.38.0 and has no Flux 3 code. BFL's own CLI needs 25-31 GB of
    VRAM, so it is not a 12 GB route. Michael said not to update vanilla ComfyUI for this.
    Also: the HF repo is gated (users need an HF token in Settings after accepting the licence, see
    gated-hf-download memory) and the weights are under the FLUX Kommunity License (non-commercial, with a
    commercial-output exception for Qualifying Users); say both on the card.
    Trigger to pick it up: an engine release that contains commit 20b46065. Asked Sharmystic on 2026-10-15
    (`F:\Claude-Work\flux3-klein-20261015\sharmystic-flux3-engine.md`). Check first whether the official store
    already carries it, so the community pack does not duplicate an official one.
    First test then: distilled int8 + qwen3vl int8 t2i and one 2-reference edit in the app, 3 seeds each; check
    whether our Krea 2 `qwen3vl_4b_fp8_scaled` encoder is the same model (it would save a 4.9 GB download).
    UPDATE 2026-10-15, vanilla test (ComfyUI master 29e28e2b, 4070 Ti, `--lowvram`): distilled int8 + qwen3vl int8
    runs at 3.8-5.2 s per 1024x1024 and ~21 s at 2048x2048 (clean at native pixels). Lettering exact on 2 of 2
    seeds; a sign-text edit and a night-plus-scarf edit kept everything else; a 2-reference composite kept the
    character but not the requested style on the background. The `flux2-vae.safetensors` SimpliGen already ships
    gives pixel-identical output to BFL's, so the pack reuses it. Edit graph = `ReferenceMultiLatent` (resize to
    1 MP) feeding the KSampler's positive, negative and latent. Scripts and images:
    `F:\Claude-Work\flux3-klein-20261015\`. Still untested: bounding boxes, the prompt upsampler, the base model.
    DECISION 2026-10-15 (Michael): Sharmystic is updating the engine and has an OFFICIAL Flux 3 Klein pack ready,
    so we do NOT build a community pack of the stock model. Our job is the variants: community fine-tunes and
    LoRAs of Flux 3 Klein as they appear on Civitai/HF, built on top of the official pack's stack once it ships
    (check its file names and workflow first, and reuse its encoder/VAE ids so users download nothing twice).
    RENAMED UPSTREAM 2026-10-17 (HF main feef60b0, with ComfyUI v0.41.3's reworked templates): the old
    `flux3_image_klein_sd_*` (distilled) is now `flux3-image-klein-*`, and the old `flux3_image_klein_*` (BASE) is now
    `flux3-image-klein-base-*`. TRAP: old base `flux3_image_klein_int8_convrot` looks like new DISTILLED
    `flux3-image-klein-int8-convrot`; never map by name. Old names are gone from main, so URLs must stay pinned to
    8c99a01a (official pack 1.9.0 and our test outpaint card both are). New upstream defaults: distilled 16 steps,
    base 50 steps (pack 1.9.0: 15/16 and 25), prompt upsampler on in every template, now also a w4a8 file
    (`qwen3.5_9b_flux3_prompt_upsampler_w4a8`, ~7 GB). Upsampler on 12 GB and its effect on anatomy still untested;
    the official pack's steps and upsampler are Sharmystic's call. When he renames, re-point variant cards to his ids.
    OFFICIAL UPDATE 2026-10-18 (Sharmystic's @everyone): distilled 16 steps, Base 50, BFL's prompt upsampler built in
    (6.7 GB, runs before every image, reads edit references; no off switch yet), the model's own reference timestep
    shift instead of a resolution-derived one, and the 2 MP / 4 MP / 4K size picker is back (the duplicated anatomy was
    the old step counts + no upsampler, not the resolution). CONSEQUENCES FOR US: every Klein result in this file and
    in the MOSS poster comparison ("Klein garbled the Chinese") was made on the OLD settings; re-test before quoting it.
    Our test outpaint card and the 4-step LoRA idea need re-checking on the new graph (shift + upsampler), and check
    whether the update moved to BFL's renamed files before reusing his ids.
    OFFICIAL PACK 1.8.0 (2026-10-16, with app 1.75.0): the edit cards now size the output themselves. The latent is
    `EmptyFlux2LatentImage({{width}}, {{height}})`, and Flux2Scheduler uses the same size. Before, the latent was
    ReferenceMultiLatent's empty_latent, so the output followed the reference. References are resized on their own
    by `ReferenceMultiLatent` "resize" at `{{reference_megapixels}}` (image default 1, control 0.5-2 step 0.25).
    Sizes come from `image.resolutionOptions`: three tiers, 1 MP (minVramGB 8), 2 MP (12) and 4 MP (16), each with
    1:1, 16:9, 9:16, 4:3, 3:4 and 21:9 sizes (2 MP 1:1 = 1440x1440, 4 MP 16:9 = 2720x1536), with
    `defaultResolutionTier: 0`. Other controls: steps 8-20, cfg 1-2. Same weights and encoder/VAE ids as 1.7.0, and
    the t2i workflow is unchanged. Variant edit cards should copy this block and wiring. An outpaint card is the
    exception: its latent must match the padded canvas ("keep resolution" empty_latent), so it does not use the
    size tiers.
    APP TEST of the 1.8.0 Klein Edit card, 2026-10-16 (SimpliGen MCP, app 1.75.0, 4070 Ti 12 GB; images in
    `F:\SimpliGen\output\claude\flux3-klein-packflux3-klein-edit\`, sheet in `F:\Claude-Work\flux3-klein-edit-180-20261016\`).
    The agent route takes `options.resolution` = the tier label ("1 MP (native)", "2 MP", "4 MP") plus `aspectRatio`.
    Every output came back at exactly the chosen tier and aspect, confirmed in the engine graph: 1024x1024,
    1344x768, 1664x1248, 2720x1536. Job times: 16-18 s at 1 MP with one reference, 21 s at 1 MP 16:9 with two, 21 s
    at 2 MP, 51 s at 4 MP. The 4 MP tier says minVramGB 16, but it was accepted and finished cleanly on 12 GB (native crop sharp).
    Sign edit "SALT & CINDER" exact with the rest kept on 2 of 2 seeds. Two references into 16:9 (the anime girl in
    front of the bakery) worked on 2 of 2, but she stays anime in the photo, as in 1.7.0. Watch out: a shape
    different from the reference (1:1 anime picture -> 2 MP 4:3) makes the edit RECOMPOSE the scene (closer
    framing). Night + beanie were applied, but the falling snow was lost despite "everything else unchanged". For a
    faithful edit, keep the reference's own shape. One seed for the 2 MP and 4 MP runs.
    CANDIDATE 2026-10-16: https://huggingface.co/Muinez/flux3-klein-distil-4step (HF commit 56905ed), a 169 MB
    4-step distill LoRA for Klein BASE, not for the distilled Klein. Read only; nothing downloaded or run. The
    author calls it experimental and briefly trained. Settings from the card: 4 steps (2-3 also work), CFG 1, no
    negative prompt, euler/simple, LoRA 1.0 via LoraLoaderModelOnly, ModelSamplingFlux with max_shift = base_shift
    = 1.0986 (ln 3, so resolution stops mattering), trained at 1024x1024. FLUX Kommunity License like the base.
    Why it matters: stock distilled Klein already does 16 steps in ~4-5 s here, so speed alone is a small gain.
    The use is base-model fine-tunes and LoRAs trained on Klein Base: stacked with this LoRA they could run at 4
    steps instead of base's 50 with guidance 3.5. First test once the official pack ships: base int8 + this LoRA
    vs stock distilled, same 3 seeds and prompts (lettering, a face, a busy scene), then the same with one
    base-trained style LoRA stacked on top to see whether the two LoRAs fight.
    TESTED 2026-10-16 on the SimpliGen engine (8199, direct graphs, official pack 1.7.0 int8 weights), 1024x1024,
    4 prompts (fox, bakery sign, anime girl, Michael's castle) x 3 seeds x 6 arms, judged by Claude from sheets plus
    one native-pixel image. Median execution times: Klein card (15 steps) 3.9 s, Base card (25 steps, CFG 3.5)
    11.3 s, Base + LoRA 4 steps 1.6 s, Klein 4 steps with or without LoRA 1.4 s.
    - Base + LoRA works: clean on 12 of 12, lettering exact on 3 of 3 sign seeds ("FLOUR & EMBER", "Fresh sourdough
      7am"), anime linework clean, about 7x faster than the Base card. It looks more saturated and contrasty than
      the Base card, and seed variety is lower (the three fox seeds are near-identical poses; castles all frontal
      and symmetric).
    - Base at 4 steps WITHOUT the LoRA is grey fog on 12 of 12, so the LoRA is doing the work.
    - The LoRA on the DISTILLED Klein overcooks: gritty, over-busy, double signs and a stray glyph in the sign
      ("FLOUR&EMBER|"). Do not use it there. Plain Klein at 4 steps with the LoRA's shift-ln3 schedule is already
      usable (slightly softer than its 15-step card), which is the cheaper speed route for the stock model.
    - The castle seed 3 drew a fake signature/logo bottom-left on BOTH Base arms (card and LoRA), so that comes
      from the base model, not the LoRA.
    - Untested: the app route, stacking a base-trained style LoRA on top, edit cards. A card cannot use it through
      the app's LoRA slot alone: it needs its own workflow (ModelSamplingFlux 1.0986/1.0986 + BasicScheduler
      simple, 4 steps, CFG 1). Files: `F:\Claude-Work\flux3-klein-4step-lora-20261016\` (run.py, sheet.py, sheets);
      the LoRA is in `F:\SimpliGen\models\loras\`.
    CANDIDATE + TESTED 2026-10-16: ausboss Outpaint LoRA, https://huggingface.co/ausboss/FLUX-3-Image-Klein-Outpaint-LoRA
    (161 MB, rank 32, trained on Base, used on the distilled Klein at strength 1.5, FLUX Kommunity License). Pad the
    picture with flat #808080, give the padded canvas as the reference (ReferenceMultiLatent, keep resolution, no
    noise mask), 16 steps CFG 1 euler/simple, ConditioningZeroOut negative, then paste the original back. Prompt
    trigger first: "Outpaint the image: replace the solid gray areas with a seamless continuation of the scene,
    keeping the existing picture unchanged." then optional " Scene: <description of the picture>".
    The author's workflow needs AusBoss nodes (2.13.0+: Crop+Rotate+Pad, Crop for Inpaint, Stitch Inpaint with tone
    match, plus UI helpers). The SimpliGen engine has NO AusBoss nodes (vanilla has an old 2.5.2 copy), and nothing
    was installed. The sampling half is all core nodes; I did the padding, hand-written caption and a feathered
    paste-back in Python. Core ImagePadForOutpaint (0.5 grey fill + mask) and ImageCompositeMasked could probably
    replace the AusBoss pad/stitch in a card, untested; no tone match then.
    Test (bare engine 8199, distilled int8, 1024x1024, `F:\Claude-Work\flux3-outpaint-lora-20261016\`): 3 Klein
    renders with known continuations, greyed on the right 31% (castle), top+left 25% (bakery), both sides 19%
    (anime), LoRA 0 / 1.0 / 1.5 x seeds 3/1015/77. "Moved" = the kept part shifted or rescaled in the raw output
    (phase-correlation shift and kept-region PSNR under 20 dB). No LoRA moved on 3 of 9 (bakery 2, anime 1),
    1.0 on 2 of 9, 1.5 on 0 of 9. The castle (one-side pad) never moved, even without the LoRA, so the author's 36
    of 40 failure rate without it did not show on simple pads here. Continuations looked right at native pixels
    (platform roof posts, scarf ends, cliffs and waterfalls), seams invisible after the paste-back. ~8.5 s per
    image (the reference doubles the tokens) vs ~4 s for plain t2i.
    Gotcha: the bakery sign was half in the grey, and every arm rewrote it as gibberish ("FLOOR CF RIIO"), because
    my Scene caption did not give the words. Put any lettering that crosses the grey into the Scene text.
    Not tested: rotated pictures with grey corners, pads over 50%, real photos, the app route. A card would need
    pad controls (sides/amount or a target aspect); check whether the app has any outpaint/canvas input first.
    ALL-CORE-NODE GRAPH TESTED 2026-10-16 (`run_core.py`, same folder): LoadImage -> ImagePadForOutpaint (0.5
    grey, feathering 24) -> ReferenceMultiLatent -> KSampler (LoRA 1.5) -> VAEDecode -> ImageCompositeMasked
    (source = padded picture, mask = InvertMask(pad mask)). Runs on the engine as it is, no custom nodes. The 3
    repeat pads gave the same numbers as the Python pipeline (0 of 9 moved), and the in-graph paste-back left the
    kept pixels exactly as they were (max difference 0 away from the feather). With the words in the Scene text,
    the bakery sign came back as "FLOUR & EMBER". True extensions to 1536x1024 (castle +512 right, anime +256
    each side): 5 of 6 clean at about 15 s. FAIL on castle seed 3: the model re-centred the castle (212 px slide)
    instead of extending, and the paste-back then shows a hard seam with the castle drawn twice, the failure the
    author describes ("run it again with another seed"). A card has no way to retry by itself, so its description
    must say to change the seed when a seam or a double appears. Still untested: the app route.
    TILTED TESTED 2026-10-16 (`run_tilt.py`, `out_tilt\`): castle turned 8 deg, bakery -6, anime -11 on the same
    1024 canvas, grey corners, LoRA 0 vs 1.5 x 3 seeds. Core has no any-angle rotate node, so the turn was made in
    Python and saved as RGBA (alpha 0 over the grey, 16 px soft ramp); core LoadImage then hands the paste-back mask
    straight to ImageCompositeMasked. Moved (raw output): no LoRA 7 of 9, LoRA 1.5 2 of 9, both on the -6 deg bakery
    (seeds 3 and 77 reframed the shop). The castle and anime held on 6 of 6 with the LoRA. Those bakery corners are thin
    (about 50 px), so after the paste-back both moved runs still look clean at native pixels. Without the LoRA the
    big -11 deg corners show it: anime seed 3 has a diagonal seam where the rails break and do not line up; with the
    LoRA the rails run through. Fill time is the same as for pads (~8.5 s). A card that turns the picture itself
    would need a rotate node (AusBoss Crop+Rotate+Pad or another pack); a card that takes an already-turned RGBA
    picture would not.
    VERTICAL TESTED 2026-10-16 (`run_vert.py`, `out_vert\`, core graph, LoRA 1.5): anime 1024 +256 top +256 bottom
    and castle +512 bottom, both to 1024x1536, 3 seeds each. Held in place 6 of 6, and the seams are invisible at
    native pixels. Above the girl it adds the platform roof and lamp; below, her coat and scarf. Under the castle it
    continues the cliffs and waterfalls into cloud, but the bottom third gets darker and emptier than the picture
    (plausible, dull). ~15 s. The author's two documented misses (a big pad on top; 40% added under a seated person,
    who was redrawn lower with her knees twice) did not come up; no seated person was tested.
    TEST CARD BUILT 2026-10-16 (`F:\Claude-Work\flux3-outpaint-card-20261016\`: build_card.py, install_test_pack.py,
    engine_test.py; installed locally as pack `test-flux3-outpaint-pack`, card `test-flux3-klein-outpaint`, NOT in the
    repo). Michael's idea: an ANCHOR 1-9 laid out like a keypad (where the picture sits; 5 = centre) plus ZOOM OUT
    1.0-1.4, with the app's shape pill (1 MP sizes) as the canvas. The graph does the padding maths in
    ComfyMathExpression (fit, zoom out, floor at 45% coverage = the LoRA's training floor, multiples of 8, then
    ImageScale -> ImagePadForOutpaint), all core nodes plus the user LoRA slot. Gotcha: ComfyMathExpression's
    autogrow inputs must be named a, b, c... in order, or the graph fails validation ("values.a missing").
    Results: the placement maths is right for all 9 anchors (bare engine). Through the app (after a restart to load
    the pack), all placeholders were filled, including the slider defaults (5, 1.2) when they were left out, and the
    output was the canvas size, 15-20 s. 3 of 4 app results clean. On the 1:1 default the fill drew a wall where the
    picture shows a tree, and the 24 px feather left a ghost strip at native pixels.
    BIG LIMIT: adding space ABOVE a person draws a second head: 10 of 12 (anchors 7/8/9 and a 9:16 canvas, anime
    girl, seeds 3/1015/77) when the prompt only describes the picture. LoRA 1.0 instead of 1.5: still 3 of 3
    doubled. A prompt that says what fills the new space ("Only one person ... above her head there is only the
    roof, wires and sky; nothing else") cut it to 2 of 9. The card description tells users to write it that way,
    but it is not solved. Before any release: real photos, a person extended downward (seated), a fix for the
    top-extension doubling, and a look by Michael. Note to Sharmystic asking for a 3x3 anchor-picker control is
    drafted, unsent: `F:\Claude-Work\flux3-outpaint-card-20261016\sharmystic-anchor-grid-control.md`.
    DOUBLING FIXES TESTED 2026-10-16 (`doubling.py`, `engine_out\doubling\`, bare engine, card template): case A =
    9:16 anchor 8 (576 px on top), case B = 1:1 anchor 7 zoom 1.3, seeds 3/1015/77. Heads drawn twice, out of 6:
    plain caption (describes the girl) 6; plain + fixed guard sentence ("Every person appears exactly once... no
    extra people, heads or faces") 4; two passes of half the pad each, 1 head, but pass 2 drew the roof twice
    (offset) or left a dark band at the join on 2 of 3 in A; TRIGGER ONLY (empty Scene text) 1, with no new faults.
    So naming the person in the prompt is what makes the model draw them again. The card now says: leave the
    prompt empty, or describe only the surroundings, never the people. Feathering was not tested because it
    cannot help: ImagePadForOutpaint fills and places the picture the same way at any feather; feather only shapes
    the paste-back mask. Not yet tested: a surroundings-only prompt that does not name the person (the 7 of 9
    "guidance" caption still named her), and the 1 trigger-only miss (A seed 3, a partial head).
    REAL PHOTOS TESTED 2026-10-16 through the app (test card, EMPTY prompt, zoom 1.0, seeds 3/1015/77; Michael's
    own family scans in `C:\Users\micha\Pictures\real photos`, private, not to be committed; results in
    `F:\SimpliGen\output\claude\test-flux3-outpaint-packtest-flux3-klein-outpaint\` 00005-00019, sheets in
    `F:\Claude-Work\flux3-outpaint-real-20261016\`). Five photos: B&W woman and car -> 16:9 anchor 5; mother and boys
    SITTING on a rock -> 1:1 anchor 2 (adds below); three people cut at the waist -> 3:4 anchor 2 (adds legs); a
    couple cut at the knees -> 9:16 anchor 5 (adds 352 px above AND below); a porch group -> 1:1 anchor 5.
    13 of 15 usable, 0 doubled heads (including the 9:16 with space above two people), 0 double knees on the
    seated photo, and the waist seam is invisible at native pixels. The look matches old film: grain, fading, the
    colour cast. Faults: B&W seed 3 painted a blurred ghost figure and a bent arch on the left; couple seed 77 gave
    the woman stiff, mannequin-like legs and blob shoes. Minor: a pinker bottom on the rock photo seed 1015, and the
    scan's rounded white corners are kept as part of the picture. Legs, feet and clothes below the frame are
    invented and change per seed (trousers on one seed, a skirt on another), so the card should say so.

### FLUX 3 Dev (watch: no open weights yet, 2026-12-18)
Sources: https://civitai.com/models/2839203 (Civitai's official FLUX 3 page, which names Dev as the one to watch),
https://huggingface.co/black-forest-labs (where the weights should appear). Read only.

75. **FLUX 3 Dev: BFL's planned open-weight version of the full FLUX 3 model (image, video and audio in one).**
    Why: the hosted FLUX 3 Video makes up to 20 s clips with sound in one pass; a local version could be a new video
    family beside H3 and LTX. How close Dev will be to the hosted model is unknown.
    State on 2026-12-18: not among the 30 newest repos on BFL's Hugging Face page; press only says "later in 2026".
    The Civitai page itself (FLUX 3 / 3.1 Image and Video) is API-only, with no files, so there is nothing to pack.
    Not the same as Klein (39), the 5.6B image-only model that SimpliGen already carries.
    Trigger to pick it up: weights on BFL's Hugging Face page. Check then, in order: model size and whether an int8
    or smaller file fits 12 GB VRAM / 31 GB RAM, the licence and gating, ComfyUI support and the engine version that
    has it, and whether Sharmystic plans an official pack (as with Klein), which would leave us the fine-tunes.
    Cost now: none.

### From the Karakeep sweep (2026-11-30, bookmarks 2026-10-09 to 11-30)

Descriptions come from Karakeep's summaries and the post text; none of these links was opened yet. Full list with
the lower-priority finds: `F:\Claude-Work\karakeep-simpligen-20261130\shortlist.md`.

40. **H3 text-encoder swap ("Plato's Key" adapters).** GitHub `alisson-anjos/ComfyUI-H3-Text-Encoders`, HF
    `Alissonerdx/TE-PK-Minimax-H3` (bookmarked 11-30). Drop-in adapters that let Qwen 3.5/3.8, Gemma 4 or
    Inkling-2-Mini stand in for H3's stock text encoder; posts say H3 memory use drops. We are RAM-bound (one H3
    generation at a time), so measure peak RAM/VRAM and lip sync with the stock encoder vs an adapter, same seed.
    **Tested 2026-11-30: no, no card changes.** Vanilla 0.45.0, stock H3 T2V card graph at 864x480 5 s, seeds 4242
    and 101, stock vs Qwen 3.5 9B, Gemma 4 E4B and Qwen 3.5 2B (node v0.6.1, `pk_lora` keys). Whole-render peak RAM
    and VRAM did not drop: the dynamic loader fills whatever RAM is free, and at equal free RAM stock and Qwen 2B
    both peaked at 28.3 GB process memory, while sampling filled the 12 GB card in every arm. Only the encode step
    got lighter (Qwen 2B 9.5 GB RAM / 6.9 GB VRAM vs stock 22.0 / 11.8), and encoding takes 4-7 s of a ~150 s render
    either way. Free RAM rose from 4 to 18.7 GB during the run as other apps let go; a stock control run last
    settled that. All 10 clips spoke the line word for word, nothing extra, mouths closed after it. Prompt
    following: Qwen 9B closest to stock; Gemma drew the wrong glasses, Qwen 2B the wrong hair length. One prompt,
    T2V only, vanilla only. Files: `F:\Claude-Work\h3-text-encoder-swap-20261130\FINDINGS.md`.
41. **Ming-Image 0.2 Design** (Ant Ling tweet, 11-27): open-sourced, adds layer separation. Our `ming-image` pack is
    on 0.1 Design; check the weights, licence and engine support, then an update card or a second card.
    **Tested 2026-11-30: yes, two new cards in pack 1.1.0.** Comfy-Org/Ming-Image a9c56d4c, int8 ConvRot DiT + w4a8
    encoder (MIT), the same tensor layout and scheduler as 0.1, so it runs on the shipped graph on core nodes (engine
    0.46.2). Layer separation is not in 0.2: only 0.1-Design-Layer exists, with no core node or template, so no layer
    card. Same-seed A/B at 1 MP, six prompts x seeds 101/202, only the model files swapped, repeated 0.1 render
    pixel-identical: quoted-text slips about 5 for 0.2 against 13 for 0.1 (menu, poster date/URL, app list rows), equal
    on faces and product photos, equal speed (5-7 s warm). 0.2 regressions: one headline typo ("Kumo Driipper") and 3:2
    posters drawn as a portrait sheet inside the frame (2 of 2). In the app: 1 MP recipe card 16.5 s, all text exact;
    4MP trail map 38.2 s, one caption slip. The 0.1 cards are unchanged. Not committed. Files:
    `F:\Claude-Work\ming-image-02-20261130\FINDINGS.md`.
42. **H3-Image clean-up:** GitHub `PedroMarinhoDev/ComfyUI-H3-Image-EasyFix` (11-28, same author as the Kandinsky SR
    node) fixes grain and mush in H3-Image text-to-image; plasm0's 5-step recipe (tweet, 11-29) and Ostris's new
    H3-Image VAE HF `ostris/ostris_h3_image_vae` (PhotogenicWeekE tweet, 11-26) target the same fault. A/B against the
    `minimax-h3-image-open` cards.
    **Tested 2026-11-30: yes for the t2i cards; built as pack 1.3.0.** Vanilla 0.45.0, EasyFix a73c535, the card's
    weights, 6 steps, cfg 1, fixed hand captions (no expander), face / small text / night-market crowd, seeds 101
    and 202 at 4 MP and 101 at 16 MP, one variable per arm, each latent decoded with both VAEs. EasyFix's Re-Noise
    sampler (RNmid, s_noise 0.95, euler) is the big gain: it removes the stock crunch (gritty wrinkles, wet
    specks, melted small faces). Steering 0.7 alone leaves texture as is but fixes layout (the taped card lands on
    the board instead of below it, or twice). Steering + Re-Noise euler was the best arm. plasm0's euler_ancestral
    variant is a different look (cooler, flatter, waxy skin at 4 MP). The Ostris VAE is small: barely visible at
    4 MP, but at 16 MP it removes fine skin grain without blurring. None of them costs time (about 9.5 s at 4 MP
    and 40 s at 16 MP warm, every arm). The card's euler/simple schedule is within 0.001 of the official sigmas,
    close enough for Steering. Plan: Steering + Re-Noise on `t2i` and `t2i-16mp` (EasyFix pinned as an extension),
    Ostris VAE on `t2i-16mp`, edit cards untouched; first an in-app test on the engine with the expander on.
    In-app test 2026-11-30 (engine, expander on, test twin against the store 1.2.0 cards, same prompt and seed):
    EasyFix installed itself at the pinned commit, `gaps: 0`; face at 4 MP and 16 MP clean where the store cards
    are gritty and over-sharpened; small text spelled right by both, EasyFix with the straighter layout. Same time
    as the store cards (about 55 s at 4 MP and 83 s at 16 MP per run including the expander). Not tested: a user
    LoRA through the card. Files: `F:\Claude-Work\h3-image-cleanup-20261130\FINDINGS.md`.
43. **akatz MiniMax-H3 Person-Remover LoRA** (HF `akatz-ai/MiniMax-H3-Person-Remover-LoRA`, 10-09). Ref2VA, SAM 3.1
    mask filled green, needs a clean person-free first frame; V1, showcase is cherry-picked. Same author as the
    Character Swap LoRA that worked, so a "remove a person" card beside Character Swap.
    TESTED 2026-12-01 in-app (TEST pack, core nodes, a copy of Relay's first window): works only in short passes.
    22 frames 3/3 clean (café keeps the man, locked car shot, tracking night street), 56 2/2, 73 1/3,
    124 (one 5 s pass) 1/4; failures paint a new person, copy the green, or bring back a look-alike. Anything left
    out of the SAM mask (a held umbrella) stays. A 5-15 s card has to chain 22-frame windows: either
    Context-Loop's chain nodes (already in the engine, used by Two-Person Swap) or akatz H3 Relay 2.0 (GPL,
    a new custom node). Michael picked Context-Loop. CHAINED 2026-12-01 (22-frame windows carrying 5, 4 clips,
    8-9 min per 5 s): the person is gone everywhere, but the rebuilt area changes colour and shading at each
    window boundary (pink/green tint and moving table shadows in the cafe) and about 1 window in 10 leaks the
    green guide or a silhouette (the man behind the car). Michael saw it in the clips; NO CARD, held.
    A Lab colour match to the clean frame fixes only the tint. Revisit if akatz ships a V2 or a longer-window
    version. Files:
    `F:\Claude-Work\h3-person-remover-20261201\FINDINGS.md`.
44. **H3 Style Transfer LoRA** (HF `Ashmotv/H3-Style-Transfer-LoRA`, 11-27): Ref2VA adapter that restyles a clip
    from one reference picture. No card does this yet.
    **Tested 2026-12-03: no card needed.** Dropped into the LoRA folder, it loads as a user LoRA into the r2v cards'
    `simpligen_lora_1` slot. TriPrism r2v (8 steps, LoRA 1.5) takes graphic styles best and can restyle a photo
    (linocut); the official r2v card (28 steps) gives "looks like a painting" but ignores a painted style when a photo
    is among the references. A style picture on an unrelated subject works best, as plasm0 found (tweets 12-02/12-03,
    bookmarked). One seed per arm. Notes in memory `h3-style-transfer-lora-test`; files
    `F:\Claude-Work\h3-style-transfer-lora-20261203\`.
45. **ComfyUI-H3-AudioRefine** (GitHub `Adudeguyman/ComfyUI-H3-AudioRefine`, 10-07): freezes the video latents and
    keeps refining audio, aimed at weak dialogue from low-step turbo H3. Test on a turbo card's dialogue take.
46. **MOSS add-ons:** `lvladikov/MOSS-SFT-Distill-4step-LoRA` (11-21, 4 steps from 50 on MOSS SFT) and DEXTUNE's
    MOSS-Image CharRef LoRA (tweet, 11-08: same character in a new scene from one picture). Speed card and a
    character card for the MOSS packs.
47. **Qwen 2.1 camera and storyboard LoRAs:** QMA Camera Angles (R@aiaicreate tweet, 10-15; azimuth, elevation and
    distance, ComfyUI drag node; LoRA 1.0, 30 steps, CFG 3), the Next-Scene LoRA (R@aiaicreate tweet, 10-09; chain
    outputs into a storyboard) and `lightx2v/Qwen-Image-2.1-Lightning` (10-14). Unlike AnyAngle (27), QMA needs no
    coarse render.
48. **Updates for packs we ship:** 10Eros-Max "Orthfix" Ref2VA (SHIPPED 2026-12-27, see "Done / dropped") and the 12 GB
    "Micro" model (sep_is_heim tweets, 11-27/11-28); H3-Motion-Context v0.8 Chain Upscale (Reddit, 11-28); GitHub `sepiablue-ai/ComfyUI-PH3-Manga`
    (manga pages on P-H3 Image, 11-14); GitHub `bbaudio-2025/Comfyui-MMH3-UltimateUpscale` (11-29; may be the node
    item 36 uses); HF `FX-FeiHou/MiniMax-H3-Remix` (new dual-model H3 fine-tune, 11-24; tested
    12-29, see 81 in "Done / dropped").
    - Motion-Context UPDATE 2026-12-27 (two bookmarks): GitHub `NikoDemon80/ComfyUI-H3-Motion-Context`, GPL-3.0, 1,624
      stars. v1.0.0 (12-25) added "Nexus", one node for models, prompt, chaining and upscaling, and "Story", which writes
      the prompts with a local LLM; v1.1.0 (12-27) added a live preview. Both are interactive panels, so a card would use
      the separate chaining nodes. Not the pack we pin: Clip Chaining and MV Chain use
      `seitanism/ComfyUI-H3-Motion-Context-MultiRef` at a823ca7. To try: the same two-clip join on both.
    - 12-28: v1.1.1 (chain fixes), v1.1.2 (keeps the model in RAM on 24 GB and 32 GB cards) and v1.2.0 (online services).
49. **LTX2.5 Realism Remix v1.0** (Michael, 2026-11-30; not from Karakeep). Civitai model 3067918, version 3493636,
    an "LTX Video Checkpoint": https://civitai.red/models/3067918/ltx25-realism-remix?modelVersionId=3493636 .
    By KOVA Research Environment, LTX-2.x Community License. Int8 ConvRot file 3403970 (21,504,375,768 bytes;
    a 39 GB bf16 also exists). The header shows the stock LTX 2.5 AV transformer layout (48 blocks, same 7,229
    tensors as the stock distilled int8), built on ltx-2.5-22b-dev with the distilled LoRA, OmniNFT RL and a
    Sulphur 2 task vector merged in. The creator's settings (stock Gemma encoder, VAEs, CFG 1, 8 steps, two-stage
    upscale) are the official LTX 2.5 graph, so the A/B ran both transformers through that graph in the app
    (480p, 5 s, seeds 11/12; a talking fisherman for t2v, a market portrait for i2v). Results: t2v faces sharper and
    better lit on 2 of 2 seeds (stock gave a smeared face and wire-like hair on one); i2v identity as good or better
    on 2 of 2; spoken line word-exact on 8 of 8 clips for both; 104-110 s per clip against 127-131 s for stock. On
    1 of 2 i2v seeds it opened the cardigan into a bare neckline the prompt did not ask for, and a preview render
    ignored "grey-haired". BUILT 2026-11-30 as `packs/ltx-2-5-realism-remix/` 1.0.0 (t2v + i2v, official graphs with
    only the model swapped), validators pass (sizes: 10 "could not size", gated hosts), installed and rendered both
    cards in the app. Michael said yes to the Video Studio: both cards declare `shotModes` (t2v / i2v) with
    `studioPreview: true`; pushed 2026-11-30. FILMED in the Studio the same evening (t2v lighthouse keeper, then a
    continue shot on the i2v card): both ran on the Remix file (log), clip 2 starts on clip 1's last frame, both lines
    spoken. 1.0.1 drops `studioPreview` to make both cards public. Files and sheets:
    `F:\Claude-Work\ltx25-realism-remix-20261130\`.
50. **Card comparison chart** (eXBonez on Discord, 2026-11-30; not from Karakeep). A user had Claude read every card
    description and made two PDFs: one-line summaries of every video and picture card grouped by job (realistic,
    sharp and steady, everyday, stylized, fast, special jobs, other families, adult, music, edit, sheets, photoreal,
    anime), and a video chart scoring each card 1-5 on real people, scenery, identity, stylized, motion, speed and
    reference clip. Copies: `C:\Users\micha\Downloads\SimpliGen_Card_Summaries.pdf` and
    `SimpliGen_Video_Model_Guide.pdf`. Our long card descriptions do not answer "which card for this shot?" at a
    glance, and a user built that answer themselves. Idea: a maintained "which card for what" page in the repo (a
    `docs/` page or a README section), one line per card in groups by job, generated from the manifests so it stays
    current, with any ratings taken from our own test notes, not from how much a card says about itself. Their version
    gets two things wrong that ours must not: it says only H3 Midnight takes a reference video (misses the Sol-Attn +
    EasyCache R2V card and Motion Transfer), and it calls the local LTX packs (REDgraft) cloud-only. Its dot scores
    also rise with description length, and plain H3 gets 3s by construction. Cost: an afternoon for a first
    version plus a refresh step per release. Related: the "card descriptions too verbose" feedback (2026-11-01).
    He made them with Claude Sonnet 5.5, with a lot of coaching from him. A second version followed the same day
    (`..._Video_Model_Guide2.pdf`, `..._Card_Summaries2.pdf`) and fixed the reference-video and LTX points, but
    a second read still found stale or wrong lines: the "only card that takes a clip" claim was left in one PDF,
    Realism Remix was called "coming soon", local Wan 2.2 was called cloud-only, and Heptagram Turbo was called a
    stop-motion card when its own test drifted away from stop-motion. A model reading card text copies whatever the
    text leaves out or hedges, so a generated chart still needs a check against the cards.

### From the Karakeep sweep (2026-12-01, bookmarks 11-30 afternoon to 12-01)

51. **H3-Image Pose Transfer LoRA** (HF `supermansundies/Minimax-H3-Image-Pose-Transfer-Lora`, Wildminder tweet,
    12-01; Apache-2.0, 5.4k downloads). Adapter on the Comfy-Org H3-Image base, so it fits `minimax-h3-image-open`.
    Two pictures: Picture 1 is the pose, Picture 2 the person and background; no trigger word, fixed instruction "Put
    the person/character from Picture 2 into the reference pose shown in Picture 1. Preserve the background from
    Picture 2." A "Pose Transfer" edit card beside Character Swap; the H3-Image route to the parked VNCCS pose plan.
    - **Route (12-10):** this is the best fit for a card. It is one LoRA on the H3-Image graph we already ship, and it
      takes any pose picture: a photo, a stick figure or a doll from our pose gallery. Item 60 (GitHub
      `Arekejoker/qwen21-nsfw-pose-skill`) is an agent skill, not a card: author prompts, an NSFW LoRA and the same
      VNCCS doll poses our `qwen-image-21-pose-studio` card already uses. The parked VNCCS plan stays parked. Reddit
      `1yfddj4` ("Use character sheet pose with image edit models"): title only, not read.
    - **Source:** the author's repo was no longer public on 12-10 (the API refuses it, and the user page lists no
      models). The only public copy is the mirror `Z4z3/Minimax-H3-Image-Pose-Transfer-Lora` (commit fade097),
      and the card pins that. File `minimax-h3-image_pose-transfer_v2.safetensors`: 298 MB, rank 32, trained with
      fizgig on H3-Image at 1024 px, 40 epochs. Author workflow: LoRA at 1.0, 6 steps, cfg 1, lcm/simple, both
      pictures at 4 MP.
    - **Built 12-10:** `minimax-h3-image-open` 1.4.0, card "MiniMax H3-Image Pose Transfer", 7th in the pack.
      Picture 1 is the person (so a saved character fills it) and Picture 2 is the pose; the workflow swaps them back
      into the trained order. The person picture sets the output size. No `sizes` block (existing pack). Preview: a
      new subject, a forest ranger with her arms raised. Pushed 12-10 (56d72bd); the store copy reached the app at
      the 7:01 PM sync, and the test copy `h3imagepose-test-pack` was removed that evening.
    - **Tested 12-10 in SimpliGen**, 18 runs with an empty prompt (`F:\Claude-Work\h3-image-pose-transfer-20261210\FINDINGS.md`):
      - Pose taken 18 of 18. People: photos of four women and a man, and an anime character. Poses: seven gallery
        dolls including a side kick and a high kick, a stick figure, and a photo of another woman in a yellow
        leotard.
      - Face, hair, clothes and background held 18 of 18. The leotard never carried over (0 of 3).
      - Dropped: a held lantern 2 of 2 (both poses needed that hand), a backpack strap 1 of 3, a sleeve patch 2 of 2.
        One seed turned a neutral face into a smile.
      - About 60-80 s per picture at about 4 MP.
      - **Verdict: ship.** Michael decided on 12-10 to keep the Z4z3 mirror as the download source (Apache-2.0
        allows it), with the URL pinned to commit fade097 and the SHA256 in the pack checksums.
52. **Kandinsky ImageSR 2.0 Prune 2.7B** (HF `lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B`, R@aiaicreate tweet,
    11-30). Pruned and distilled version of the upscaler in our `kandinsky-sr-upscale` pack: claims about 44% less
    weight VRAM and 16% faster per image at the same 2x/4x detail. The model shape changed, so it ships its own
    ComfyUI node (PyTorch and MLX); A/B against our ImageSR card, not a drop-in weight swap.
53. **Multi-shot H3 face refine** (sunbaolong_2001 tweets, 12-01; workflow `H3_face_refine_multi_scenes` on
    RunningHub, files linked in the replies, not opened yet). PySceneDetect splits the clip at cuts, each shot gets
    its own ~1 MP face canvas, SAM 3.1 tracks through occlusion and head turns, one 4-angle face sheet keeps identity
    across cuts, then H3 latent inpaint and VOSR2. Targets what our `minimax-h3-face-refine` card cannot do: clips
    with cuts between wide and close shots.
54. **Splitsies** (VibeEverything tweet, 12-01): free, fully local tool that splits a video's sound into dialogue,
    music and effects, then by speaker, instrument and effect type, with names and timecodes. A tool for us, not a
    card: strip the stray music H3 sometimes adds under dialogue. Compare with StemXtract (Pinokio, 11-30 sweep) and
    our demucs step.

### From the Karakeep sweep (2026-12-04, bookmarks 12-01 afternoon to 12-04)

55. **Chatr Qwen-Image 2.1 Uncensored Omni and Krea2 Noct** (both found through the "Uncensored NSFW AI" directory,
    bookmarked 12-01). HF `chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized` (7B, 821k downloads, updated 12-04)
    plus `chatrlabs/Qwen-Image-2.1-Uncensored-Omni-LoRA-v0.1`; HF `Noctaluna/Krea2-Noct-Uncensored` (64.6k, since
    09-30). Neither is in any pack. Read what "Omni" covers (t2i and edit?), the files, the licence and the creator's
    settings, then same-seed A/B against Noct Q (`qwen-image-21-noct-q`) and the Krea 2 cards. Likely a checkpoint swap
    into graphs we ship. The same page lists a MOSS-Image NSFW LoRA: check it against `moss-nsfw-finetunes`.
    **Tested, built and committed 2026-12-04, not pushed** (`F:\Claude-Work\chatr-krea-noct-20261204\FINDINGS.md`). Three
    cards earn one, each tested once in the app.
    - **Krea Noct V4 (int8 ConvRot)** is the 8th card in `krea2-finetunes`, which goes from 1.5.0 to 1.6.0. Stock Krea 2
      Turbo dressed the nude prompt on 2 of 2 seeds; Noct rendered it as written and was close to stock on everything
      else. It takes about 30 s at 2 MP.
    - **New pack `qwen-image-21-chatr-omni`** (Mature) has two cards: Chatr Omni int8 with the creator's 8-step Turbo
      LoRA for text to image, and the same pair for edits.
      - Text to image runs at a median 12.7 s against Noct Q's 43.6 s. Text and anatomy are as good, but faces come
        out younger than asked.
      - Edit undressed as asked on 2 of 2 seeds; the stock Fast Edit card did 0 of 2. It is as fast as Fast Edit.
    - **No card:**
      - The creator's 35-step recipe: 59 s for no gain.
      - The Omni LoRA v0.1: an older adapter (step 32k) than the one merged into the int8 file (step 90k).
      - The MOSS NSFW LoRA: stock MOSS SFT already renders nudes. It works through the user LoRA slot (trigger
        `moss_xvstyle`, 0.8).
    - On the fused int8 Qwen file, `LoraLoaderBypassModelOnly` drops 64 of the Turbo LoRA's 224 tensors, so the cards
      use `LoraLoaderModelOnly`.
56. **LightX2V H3 Turbo Fusion** (HF `lightx2v/Minimax-H3-Turbo-Fusion`, 60.7k downloads; int8 copy
    `mcuo/Minimax-H3-Turbo-Fusion-INT8`; Linoy Tsaban tweet, 12-01). LightX2V's turbo LoRA, Pika Flex and Larry Turbo
    v4 EMA merged into one, in 4-step and 8-step versions, plus a "Lite r32" SVD version. We only tested it baked into
    TriPrism (11-27: no faster, softer). On stock H3 it may do the job of three turbo packs we ship
    (`minimax-h3-turbo-accelerated`, `minimax-h3-pika-flex`, `minimax-h3-turbo-larryvrh`): A/B against them at their
    own step counts, on faces, motion and the spoken line.
    - TESTED 2026-12-04 (`F:\Claude-Work\h3-turbo-fusion-20261204\FINDINGS.md`, 90 clips, 480p 5 s, two seeds):
      no t2v/i2v card. It is a Ref2VA-only LoRA (the `pruned/` files match our Ref2VA int8 base), so our FL2VA
      t2v/i2v turbo cards cannot load it, and on the Ref2VA base it is softer than all three packs. A control showed
      that is the base, not the LoRA: Pika Flex R2V with no references is just as soft. The spoken line was right on
      every arm. Lite 4-step is 27% faster than Pika Flex on the same base (51 s against 70 s) at about the same
      sharpness, so it is a candidate only for the Pika Flex R2V card. 8-step files are slower than everything we
      ship. The int8 copy is pickled Diffusers shards with no licence: not usable.
    - R2V A/B with reference pictures, same evening (12 clips, Lite 4-step against the store Pika Flex R2V card):
      27% faster (56 s against 77 s), the same identity hold (one and two people), the same lines and motion,
      slightly sharper; it framed the solo shot looser than asked. Michael: add it beside Pika Flex R2V, in the
      Video Studio. BUILT and pushed 2026-12-04 (27b3609): `minimax-h3-pika-flex` 1.1.0, card
      `minimax-h3-turbo-fusion-r2v` with `shotModes: ["r2v"]` + `studioPreview`; generated twice from the installed
      card (57-60 s, line exact). FILMED in the Studio 2026-12-05 (one Rosa clip, 480p 5 s: medium framing held,
      identity held, line word exact, 93 s). 1.1.1 drops `studioPreview` to make it public (2050c4b).
57. **Pruna decoder-free heads (DWD)** (HF `PrunaAI/P-Q-Image-2.1-DWD` and `P-Flux-2-Klein-4B-DWD`; Pruna tweet, 12-02).
    A 0.98B head writes the last step straight to pixels, with no VAE decode: Qwen 2.1 Turbo up to 1.16x faster and
    24 GB less memory at 2K, Klein 4B 1.35x faster end to end, editing kept, "finest textures slightly softer". It is
    the same idea as the Qwen pixel head we turned down on 11-23 (softer, worst on Turbo; see "MiniMax H3 video pixel
    head" above). So it needs one same-seed crop test on our Qwen 2.1 Turbo and `flux2-klein` cards before anything
    else. It needs a ComfyUI node.
58. **Music-video workflow with an agent skill** (GitHub `knishika62/ComfyUI-Workflow`, folder `ComfyUI-MV`;
    PhotogenicWeekE tweet, 12-02). Cuts the song into clips of 15 s or less, makes a Krea 2 keyframe per clip from its
    lyrics and a text description of the song, lip-syncs each keyframe with Pika H3 Flex, then joins the clips over the
    master audio. A `skill.md` lets an agent run all four steps. Same shape as our MV Chain and the VRGDG builder: read it
    for how it picks cut points and what the skill tells the agent.
59. **H3 prompt tips from users** (for item 15 and the minimax-h3-prompt skill). From Reddit r/StableDiffusion (12-04),
    for 45-90 s multi-clip videos:
    - Characters never swap left and right mid-scene.
    - Mention a detail only while it is visible.
    - Use names, not "Subject 1".
    - Give at least four dialogue lines per clip, or it invents a language.
    - Always name a camera move.
    - Preview the whole script at low resolution on a 4-step turbo card before the overnight render.

    Also plasm0's three-shot prompt (12-04): claymation shots 1 and 3 from a style picture, shot 2 real live action. Check
    each tip against our own tests before it goes in the skill; the four-line rule in particular does not match
    `h3-invents-voice-without-dialogue`.
60. **Qwen 2.1 pose skill** (`qwen21-nsfw-pose-skill`, shenxiankk tweet, 12-04; GitHub link not opened). 136 built-in 3D
    poses for text-to-image, edits and re-posing an existing character, with a LoRA and prompt recipes, callable from
    Claude Code. Weigh it against item 51 (H3-Image Pose Transfer) and the parked VNCCS plan before choosing a pose card.
61. **fblissjr ComfyUI-h3-explorations** (GitHub, 12-02). A research node pack for H3 with these node groups:
    - attention: Sage, INT8 channel rebalance, exact-block attention, sparse q/k/v capture;
    - editing: edit guidance, guide-latent conditioning, auto-edit prompts;
    - body analysis: SAM 3D body mesh, Sapiens2 body parts;
    - tools: preflight cost estimate, shot tables, sound-cue conditioning.

    Not a pack. Read it for nodes a card could use, mainly edit guidance and sound cues.
62. **StudioYebisu H3 speed-up** (tweet, 12-01). A 5 s 768x1344 clip went from 80.3 s to 35.7 s with these changes:
    - one GEMM with no-copy Sol-Attn instead of 4K-row QKV chunks;
    - INT8 ConvRot on the outer layers and fc2, NVFP4 in the middle;
    - Triton kernels that fuse RMSNorm, AdaLN and residual for SM120;
    - cached VAE geometry and RoPE (11.2 s down to 3.5 s);
    - NVENC export.

    A 3D latent upscaler then gives 1080p in 42 s. NVFP4 and the SM120 kernels need an RTX 50 card, not our 4070 Ti. The
    caching and export changes are engine-side, so this is a note for Sharmystic when Shar is back (about 12-13).
63. **pixelaigc ComfyUI-MiniMax-H3-Workflow** (GitHub, 700 stars; PixelAIGC tweet, 12-04). First-last-frame, i2v and t2v
    H3 workflows with a Turbo LoRA. A popular starter set: read once for anything our cards lack.
64. **LibriVox character voices** (HF dataset `RPGForgeAI/librivox-character-voices`, CC0, 3,710 clips; 12-04). Acted
    character voices, each tagged with gender, age and style and given a voice description. A source of voice
    references for the H3 r2v and TTS cards; a few could go into the voice samples library.

Not added from this sweep:
- Already covered: plasm0's style-transfer findings (in item 44's test) and pi-H3 1.5 (shipped as `minimax-h3-pi` 1.2.0).
- Already settled: compressed Inkling-2-Mini (item 40 is done).
- Not packs: Artegra Enhancer (Windows app), Vivix (API), OpenMotion, a Krea 2 editorial post, Seedream faces, and
  the Claude, plugin and scraping posts.

### From the Video Studio fixes (2026-12-05)

Two bugs today were found by users, not by us: saddypadaddy hit "Continue the movement" failing on every community
H3 R2V card (missing `guide_tail` nodes, fixed in db4ea4e), and eXBonez could not pick TriPrism because it, Sulphur 3
and 10Eros Max had sat in Studio preview, unfilmed, for up to 11 days (filmed and made public the same day).

65. **Film our Studio packs when Shar ships a Studio feature.** The day a Video Studio release adds or changes a way
    of rendering (a new link type, cast handling, a new shot mode), film one short clip on that feature for each of
    our Studio packs, or at least one card per graph shape, and fix what fails before users find it. Use the
    three-clip film (T2V with a line, motion R2V, frame-continue I2V with a line) and the checks in
    `F:\Claude-Work\simpligen-1973-20261205\` (`motion_cut.py`, `match_start.py`, `strip3.py`, `transcribe.py`,
    `vad_check.py`). About 10 minutes of renders per pack.
66. **Put "film it" on this list after every studioPreview push.** When a pack goes into the Studio in preview, add a
    one-line entry here naming the pack, the version and the push date, and remove it when the pack is filmed and
    public. Preview cards are visible only to Michael's and Shar's accounts, so a forgotten one is invisible to
    everyone else and nobody reports it.

### From the Karakeep sweep (2026-12-10, bookmarks 12-04 evening to 12-09)

67. **CodecOPSD: faster H3 reference-to-video** (Adobe Research and University of Virginia; tweets from
    eternityspring 12-07 and superfang119 12-06). LoRA on HF `HikariDawn/CodecOPSD-H3-Ref2VA` (2.6 GB, MiniMax H3
    Community License); code and ComfyUI nodes on GitHub `Kiteretsu77/CodecOPSD` (main @ c714689, `comfyui/` folder,
    Windows since 12-03). It re-encodes each reference with H.264 on the CPU, drops the tokens the codec spends
    nothing on (about 70% of them), and the LoRA keeps the quality on what is left.
    - It swaps two nodes in ComfyUI's Pika H3 Flex Reference to Video template, the graph our Pika Flex R2V cards
      already use: an encode node with codec pruning, and a CodecOPSD LoRA node.
    - Their numbers on a 12 GB laptop RTX 5070 Ti with 32 GB RAM, 480p, 124 frames: template 796 s, Standard 235 s
      (3.4x), Extra Accelerated 141 s (adds TAEH3 encode and Sol-VAE decode), Extreme 84 s (adds pi-H3 2-step,
      for drafts, less stable). Extra needs ComfyUI v0.44 or newer and Extreme v0.45; the engine is v0.46.2.
    - The gain grows with more and longer references (up to 8.4x with three reference videos). An H3-Image version
      exists too (since 12-08), about 2x faster with many reference pictures.
    - Catches: minimum 32 GB of CPU memory (we have 31); it changes the reference sizes (videos at the output size,
      pictures at a short edge of 1024-2048), which costs RAM; the node pip-installs its own codec reader and pins
      imageio-ffmpeg 0.7.0; superfang119 says the LoRA was trained on silent audio, so check dialogue and sound.
    - **Licence:** the LoRA follows the H3 licence, but the code is research-only, and commercial use needs a
      separate licence from the authors. A public card would make every SimpliGen user run that code. Ask the
      authors and Shar before shipping; a local test is fine.
    - First test: vanilla ComfyUI, their `CodecOPSD_anime_karate_flex6` Standard workflow against the stock template
      at 480p, then two of our own R2V test prompts (identity, a spoken line). Ask Michael before installing the node.
    - **Tested 2026-12-10** (`F:\Claude-Work\codecopsd-r2v-20261210\FINDINGS.md`; vanilla v0.45.0, 4070 Ti
      12 GB, 31 GB RAM, one seed per case):
      - Their karate example (2 pictures plus a reference video, 832x480): stock 597/589 s end to end (denoise 507/501
        s), Standard 172/159 s (121/115 s): 3.6x end to end, 4.3x denoise. Extra 81 s (7.3x); Extreme 43 s (13.8x),
        but it flickers about 4x more on a static wall.
      - Our picture-only R2V prompts (Anastasia and the lighthouse keeper, 864x480, one picture and one line):
        Standard was 0% to 12% slower than stock (91 vs 91 s, 98 vs 87 s). Pruning drops only 6-8% of the tokens,
        because the output video is most of them, and the node enlarges the picture to a 1024 px short edge.
      - Extra was 1.75x faster on both (51 and 53 s), but that comes from Sage, Sol-Attn, TAEH3 and the Sol VAE, not
        from CodecOPSD. Test those parts alone, without the research-only code, if we want that speed.
      - Quality the same in every arm: identity held at native pixels, both lines word for word (Whisper, not heard by
        ear), loudness within 0.4 dB. Silent-audio training cost no dialogue here.
      - RAM: every arm, stock included, used all the free RAM; graphics memory peaked at 11.4-11.7 GB.
      - It matters for any R2V job with a reference video: 48 of our R2V manifests accept 0-3
        (`acceptsReferenceVideos`). A video makes stock about 6.5x slower than one picture (593 vs about 90 s), and
        CodecOPSD cuts that by 3.6x.
      - Most jobs, and every Video Studio clip, are picture-only, and a card cannot switch nodes depending on
        whether a video is attached. So the shape is a separate R2V-with-reference-video card, or a CodecOPSD
        version beside the existing R2V, after the licence talk with the authors and Shar.
      - Same day on PRISM DMAD PDMD and Midnight (each card's own chain plus the CodecOPSD LoRA): karate 742 to
        178 s (4.2x) and 790 to 205 s (3.8x); pictures only 3-14% slower. Same picture and both lines word for
        word, so it is not tied to the Pika Flex base.
    - **Shar, 2026-12-11:** nothing until the authors say yes on the licence; then a separate "R2V with reference
      video" card. No answer from the authors recorded as of 2026-12-21.
    - **Fallback if they refuse (tested 2026-12-18):** two reference caches on the same karate clip, 1.2x to 1.4x at
      6 steps (`F:/Claude-Work/h3-accelerator-20261218/FINDINGS.md`). The Fantastic cache works at normal ComfyUI
      settings but takes 9.5 GB of RAM.
68. **H3 prompt extender** (HF `Wuli-art/Gemma4-for-MiniMax-H3-Prompt-Extend`, Apache-2.0; hiwise_aigc tweet,
    12-05). Gemma 4 12B fine-tuned (plus an abliterated twin) to turn a short idea into a full H3 prompt with camera,
    sound, first/last frames and reference numbering. One set of weights for FL2VA (t2v, i2v, first-last) and
    Ref2VA, with a ComfyUI workflow for each, in BF16, FP8 and Int8. It runs before H3's own text encoder, so on
    12 GB it must unload before H3 loads (the tweet's 8 GB card took 20 min for the whole workflow). Their demo page
    compares raw prompts, stock Gemma 4, MiniMax's official prompt enhancer, the lightx2v rewriter and theirs.
    Read that first, then A/B it against prompts written with our minimax-h3-prompt skill. If it wins, the choice is
    between a card option and a note for Shar (the app has its own prompt help). Gemma4 Creative (Reddit r/comfyui,
    12-08) is the same idea as an Ollama system prompt, not trained; skip it.
69. **Kijai's sequential context windows for long H3 clips** (ComfyUI PR #17993, merged as 4fecde5; sep_is_heim
    tweet, 12-06). The MiniMax H3 Context Windows node gets `sequential_steps` and `carry_frames`: for the first
    steps each window is sampled in turn and holds the last frames and audio of the one before, then the rest run
    jointly. Kijai's tests: 60 s and 3 min single-prompt shots with no cuts at the joins, and one prompt per window
    (`split_conds_to_windows`) with each action in its window. No extra models and no custom nodes. Related merged
    PRs: #17989 (slice the reference video per window), #18298 (lower H3 peak VRAM), #18317 (sparse attention on
    references only). Checked 2026-12-21: the engine (v0.49.0) has it, with `sequential_steps` (default 0, off) and
    `carry_frames` (default 5) on the MiniMax H3 Context Windows node. TESTED 2026-12-21 (vanilla, Pika Flex T2V,
    864x480, 13 takes of 30 s): worth a card. Best: `sequential_steps` 2, `carry_frames` 39, one prompt per window;
    a changing 30 s action in one shot on 2 of 2 seeds, about 525 s. Kijai's 4 / 5 drifts bright and harsh; 0 steps
    ghosts her face when the action changes. Limits: a spoken line survives the joins only at 4 / 5 (one seed), H3
    sometimes invents speech, free RAM falls below 1 GB (vanilla; 6.8 GB stayed free in SimpliGen). BUILT 2026-12-21
    on Michael's yes: `packs/minimax-h3-long-take` 1.0.0, one prompt box split into `[Part N]`. In the app: 12 s in
    208 s, 19 s in 336 s, 30 s in 554 s, no cut or jump at any join. Not tested: I2V, 768p, R2V at 2 / 39.
    `F:\Claude-Work\h3-long-clip-20261221\FINDINGS.md`.
70. **Side-by-side character swap** (GitHub `LucianoCirino/h3-side-by-side-chain`, 12-05). No character LoRA, no
    masking: the original video sits pinned in a strip at the top of a 1472x1280 canvas (noise mask 0), H3 draws
    the swapped character below while copying its motion and camera, and only the bottom is kept. The prompt
    describes both halves with timestamps. Long videos chain through Geiru Context (the last 22 latent frames,
    needs Geiru PR #10 from 12-01) and Keystone against darkening; those save latents to disk, so the chain is not
    packable (as with item 9). A single piece uses core nodes, VHS and KJNodes. 16 GB RTX 5070 Ti: 10-16 min per
    8 s piece, lcm 6 steps with Pika Flex FL2VA. Test one piece on 12 GB against our Character Swap pack.
71. **TriPrism TurboFusion Tiny W4A8** (SD_Tutorial tweet, 12-06): OliviaRossi's file
    `Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_h3tiny17b_w4a8_mixed.safetensors`, about 10 GB.
    The int8 Tiny was tested 11-27 (6-13% faster, softer, no pack) and W4A8 drifted on DaSiWa, so this is only worth
    one test if users with little RAM ask. A reply under the tweet calls these merges slop.
72. **SANA-Video 2.5** (GitHub `NVlabs/Sana`, 12-05): 16B text-to-video with synchronized stereo audio, 768p, up
    to 15 s, with 4- and 8-step models; their table puts the 8-step ahead of LTX-2.5 distilled. No ComfyUI support
    for it yet: NVlabs' ComfyUI nodes cover only the image models, and frutiemax92's `feature_sana` branch is image
    SANA on stock nodes, with no PR open. Weights licence not checked. Wait for a port, as with T3-Video (38).
73. **Anime framing from wide renders** (tazmannner tweet, 12-04). Render extra-wide or extra-tall H3 frames, then
    crop and pan in the edit, splitting characters, foreground and background into layers; no pans in the prompt.
    The workflow is not published. A tutorial idea; the LTX 2.5 Alpha-Gen matte could make the layers.
74. **Direction and style references** (reading, licences not checked):
    - Derivative Work (GitHub org, 12-08): 14 repos with the lyrics, prompts, shot lists and render code behind
      weekly AI music videos; code MIT, media CC BY-NC-SA. Read with item 58 against our music-video pipeline.
    - Melies cinematic techniques (melies.co, 12-06): 424 camera, lighting and editing techniques, each with a
      prompt. Vocabulary for the ai-filmmaker-director and minimax-h3-prompt skills.
    - Odysseus (GitHub `shihaanhussain/odysseus`, 12-07): about 4,800 animation and image styles, each with a prompt,
      negative prompt and video plan, installable as a skill. Compare with the artist-tag reference before using.

Not added from this sweep:
- Reddit posts known by title only. Reddit answered every read with its "blocked by network security" page
  (HTTP 403): the Browser pane, agent-reach's public route and its browser route (2026-12-10). Worth reading when
  one can be opened:
  - r/comfyui `1yd6ctz` "I benchmarked every 8-step MiniMax H3 merge": compare with our merge tests (TriPrism,
    S3 x 10Eros, Hybrid, PRISM).
  - r/comfyui `1ycr3p2` "H3 Continuity Studio v2.2, biggest update so far": a long-clip tool, for item 12.
  - r/StableDiffusion `1yfddj4` "Use character sheet pose with image edit models": for the pose card (51, 60).
  - r/aifilmmaking `1yf7um9` "Writing a full shot list before generating": prompt and skill reading (16).
  - r/StableDiffusion `1ya9l56` "Character swaps with H3, no LoRAs, no Viggle": the post for item 70.
  - Not SimpliGen: r/claudeskills `1yfeuqq` (Librarian skill), r/ObsidianMD `1yf34n9` (a plugin).
- Already covered: pi-H3 (no change on HF since 1.5, which we ship).
- Not packs: the three.js cinematic skill and tornado post, a prompting guide, glass-design and blueprint skills,
  a Qwen4 35B language model, Open Sourcebook, Conduit for Hermes, InvokeAI 7, a Bitcoin Seinfeld video, and the
  12-08 hermesagent watchdog alert.

### Added 2026-12-21 (from our own work, not Karakeep)

76. **Audio box on our other H3 cards.** Mr.Anderson asked on Discord (2026-12-20) why LTX Realism Remix and Midnight
    have an audio box and most community H3 cards do not. The cause is the manifest, not the model: a card needs
    `acceptsAudio: "optional"` and `guides: "minimax-h3"` in its `video` block, plus `lipSync: false` on T2V and I2V
    or `lipSync: true` on R2V, as official Midnight has. The app then pins the uploaded track itself, so the workflow
    does not change. Done on Singularity v3 (1.1.0, 5548f5b): the track was kept on all three cards.
    - On 2026-12-21, 159 of the 162 video presets in our H3 packs are without it.
    - Known flaw, official Midnight included: H3 adds a word or two where the track goes quiet, so tell users to give
      it whole sentences and a clip length close to the track's.
    - DONE 2026-12-22 (Michael: "Add to all 127"): 127 cards in 41 packs, patch bump each. 22 cards rendered in the
      app with the same voice track, 20 kept it. Results: `F:/Claude-Work/h3-audio-box-rollout-20261222/FINDINGS.md`.
    - Left out because it fails: Two-Stage I2V (the second pass has its own conditioning without the pin, so it
      re-makes the sound) and Long Take (the track holds about 4.5 s, then nonsense words). Both need a workflow change.
    - Left out by choice: 8+2 R2V (the track works, but `guides` lets the Studio pin pictures, which crashed two-pass
      R2V), Perfect Looper (its seam pass has no pin), Character PV (untested), and the cards built on a source clip.
77. **Ray Krea2 x Mid Aesthetic v2.** Paid access on Civitai until 2026-12-26. After that: a new card next to v1 in
    `krea2-art-styles`; v1 stays as it is.
    - PUBLIC, checked 2026-12-27 (the download itself was not tried). Version 3511939, one int8 ConvRot file of 14.1 GB
      (v1 is 12.8 GB), SHA256 46a33d1d7b43588ae44c2077637b16a45af5f4028bd53100593bcb5a319d9c71. The author's settings: er_sde
      / simple, 8-12 steps, CFG 1. A blend with their Niji checkpoint, for a more semi-realistic look.
78. **ComfyUI-H3-FunControl** (GitHub `wyzborrero/ComfyUI-H3-FunControl`, Apache-2.0; desk check 2026-12-21, nothing
    rendered). No card: core ComfyUI does the same job, Motion Transfer already uses it, and this pack cannot use our
    union 2.0 int8 weights.
    - Its idea (control on the video rows only) led to a test on 2026-12-21, 18 takes in vanilla: the stalled "Motion
      Transfer + Character" card needs NO node and NO engine change. Core keeps the picture's outfit on 3 of 3 seeds
      once the prompt says "Her face, her hair, and all of her clothes and shoes are exactly as in <Picture 1>."
      Without that sentence core still gave a lace dress.
    - Card rebuilt on Ref2VA, tested in the app and RELEASED 2026-12-22 (minimax-h3-motion-transfer 1.2.0): works with
      three characters, two clips and an optional location picture. Not in the Video Studio. Results: `F:\Claude-Work\motion-transfer-card-20261221\RESULTS.md`.
    - Results: `F:\Claude-Work\h3-funcontrol-20261221\TEST-RESULTS.md`.
    - Findings: `F:\Claude-Work\h3-funcontrol-20261221\FINDINGS.md`.

### H3 variants and the Karakeep sweep (2026-12-23, bookmarks 12-10 to 12-23)

Sources: Karakeep, plus a Hugging Face search for "minimax h3" (389 repos created or changed since 12-05; copies, personal
LoRAs and files we already ship were skipped). Read from model cards and file lists only; what was tested later has
moved to "Done / dropped". Quality and speed figures are the authors' own.

83. **Face Motion v1.0** (HF `Alissonerdx/Minimax-H3-ComfyUI`, 12-22; the author of the Motion Transfer LoRAs). Takes
    laughs, speech, gaze and head turns from a video and puts them on the people in reference photos. ComfyUI-MFM turns
    the source video into a head mesh, which drives Ref2VA. LoRA 44 MB (384p, the recommended one, one colour per
    person) or 28 MB (512p). One or two people; can also act as a head swap. Real human faces only, sensitive to prompt
    and clip, and the mesh must cover the whole head. Test beside the Motion Transfer cards. Node:
    `alisson-anjos/ComfyUI-MFM` (Apache-2.0); ask Michael before installing it. Read `docs/face-motion.md` first.
84. **Natural Facial Motion LoRA** (HF `SOLRICKS/Natural-Facial-Motion-MiniMax-H3`, 12-06; about 600 MB, gated with
    manual approval). Same author as Silent Acting, which was tested 12-23 (see "Done / dropped"). Trained on FL2VA. Test
    it at 1.0 first with the Master-Class Acting LoRA: Silent Acting changed the person at 1.4 on Ref2VA.
85. **TaoMate-RefVSR** (HF `TaoLiveAIGC/TaoMate-RefVSR`, 12-10, 27,753 downloads; ComfyUI version
    `Denoche/ComfyUI-TaoMate-RefVSR` with node `1Kynx/ComfyUI-TaoMate-RefVSR`). Two-step upscale straight to 2K on
    Ref2VA, guided by reference photos so small print and embroidery stay right. Community int8 workflow: 214 s for a
    480p clip to 2560x1440. Files: LoRA 0.16 GB plus upsampler 1.38 GB on the Ref2VA int8. The makers' own node peaked at
    19.2 GB of VRAM and 50 GB of RAM on a 121-frame clip to 2K, so on 12 GB / 31 GB expect to need a smaller target size
    or the int8 route. The ComfyUI page says "academic research and demonstration only", so settle the terms before any
    pack.
86. **Temporal Upscaler 4x De-Smear v3** (HF `BobMcoy/MinimaxH3_Temporal_Upscaler4x`, updated 12-22, 64 likes; node
    `HyRo34/Minimax-H3-Temporal-Latent-Upscaler`). Works on the latent and repairs fast limbs, spins and pans that smear.
    0.69 GB; about 12 s and 1.12 GB of VRAM for a 10 s clip on an 8 GB RTX 4060 Laptop. CC BY-NC 4.0. Goes after the same
    fault as DopeRef (79, tested) from the other end: use its sword duel and spin shots, with the clips already made in
    `F:\Claude-Work\h3-doperef-20261223\`.
87. **CrispVAE** (HF `indhic-ai/MiniMax-H3-CrispVAE`, 12-22; node `dheeai/ComfyUI-H3-CrispVAE`). A decoder built on
    NVIDIA's Sol-H3-VAE. 15 s of 1280x736 decodes in 10.4 s against about 29 s on an RTX 5090, at 6.9 GB of VRAM. It adds
    skin and hair detail to generated clips, so it does not look the same as the stock decoder. Needs its own loader
    node. Our gain depends on how much of a 480p render is decoding: read that from one log first.
    - `MeiGen-AI/LiveVAE` (12-23) is a streaming encoder and decoder for the same latents, research code, no ComfyUI
      node named on its card.
88. **AnimateDiff V2 and Anim2D motion LoRAs** (HF `kentskooking/MiniMax-H3-Motion-LoRAs`, 12-19, MIT, 90 MB each).
    Surreal morphing motion, and 2D-cartoon motion on photographic subjects. Triggers `AnimateDiff, ` and `Anim2D, `. The
    author runs them only in the first part of the schedule, through their own node; test whether a plain LoRA slot is
    enough. The bookmarked pixel-art LoRA (`inlineresearch/minimax-h3-pixel-art-lora`, trigger `inline-pixel,`, 1.0)
    goes in the same session.
    - 12-25: `H3_StopMot_Motion_V1` added (stop-motion and clay movement, trigger `StopMot, `, FL2VA), and a Ref2VA version
      of AnimateDiff V2 (trigger `admv2`).
89. **PrefixStream** (GitHub `knoic/ComfyUI-MiniMaxH3-PrefixStream`, MIT, 490 stars, v2.8.0, pushed 12-23; three
    bookmarks). Long H3 video in joined pieces, with corrections for the darkening, blotchy skin and jumps at the seams
    that chaining causes, plus a storyboard editor. The author's test is one 50 s talking scene in ten pieces at
    608x832. Read against Long Take and MV Chain. The storyboard needs its own screen, so only the anti-drift nodes could
    go in a card.
    - 12-27: v2.10.0, with two-pass rendering and more anti-drift work since 12-23. 506 stars.
90. **SenseNova-Realita V1.0** (HF `sensenova/SenseNova-Realita-V1.0`, 296 likes; ComfyUI file
    `Comfy-Org/SenseNova-Realita`, int8 20.97 GB, 16,010 downloads; Wildminder tweet, 12-11). An H3 fine-tune that
    makes a talking character from one picture, piece by piece with no fixed length, 4 steps per piece, from text, a
    recording or a reference voice. ComfyUI PR #18366 adds it: a draft with merge conflicts, last touched 12-14. The
    authors' own code needs Linux and four data-centre GPUs. For us it could be a long talking-head card beside Lip Sync.
91. **SnapRef Moss v4** (HF `0ppxnhximxr/SnapRef-Moss-v4`, 12-23). Reference adapter for MOSS-Image Base: character,
    character and style, style, or mix, through one ComfyUI node. Compare with CharRef in 46.
92. **Ideogram 4.6 Restore LoRA** (HF `Mayradai/ID4.6_Upscale_lora`, 12-23). Edit LoRA that turns small, blurry or
    JPEG-damaged pictures into clean ones at about 4 MP. Try it as a user LoRA on our Edit card, against Kandinsky ImageSR.
93. **Colour grading for H3 clips:** `promptmastery/ai-look-remover` (GitHub, MIT, local web app, 12-22) and
    superfang119's FFmpeg command (tweet, 12-15). Reading for tutorials, not cards.
94. **Small H3 files for low-VRAM cards:** `OrientLuna/MiniMini-H3-FL2VA` (9.97 GB) and `-Ref2VA`,
    `IHaBiS/MiniMax-H3-FITQ` (9.9-11.8 GB, pi-H3 versions included), `MATLOWAI/minimax-h3-e8-e2m1-hsvd-ldlq-alpha`
    (9.14 GB), `HelioAI/Helio-MiniMax-H3-Ultra` (6.74 GB, 8 GB VRAM). All need a custom node, and Helio
    its own engine. FITQ is the first to try if low-VRAM users ask: its node (`IHaBiS02/ComfyUI-FITQ`) keeps the standard
    model and text-encoder loaders, runs on Windows, and has a 10 s 640x384 workflow for 4 GB cards.
96. **10Eros Max v1 Ref2VA Orthfix, "learned v2d"** (HF `LokkenJP/TenEros_Max_optimized_learned`, updated 12-23, 189
    likes; same Discord post). TenStrip's 8-step Orthfix model from 48, compressed four ways: Micro 10.0 GB, Compact
    13.99 GB, HQ 17.92 GB (the maker's pick), Ultra 22.89 GB. The maker measures HQ's layer error at about half that of
    plain compression at the same size, and says that does not predict how clips look. Test HQ against TenStrip's own
    int8 Orthfix (20.2 GB) and the hybrid file our R2V card runs. Compact or Micro could make a low-VRAM card (see 94).
    Needs only the standard model loader; the custom nodes on the page belong to the maker's two-pass workflows.
    MiniMax H3 community licence.

**Seen in this sweep, no item:** MiniMaxH3-Accelerator (tested 12-18, no pack) and LiteCa (GitHub `samynhn/LiteCa`,
Apache-2.0, a memory-saving feature cache with H3 support; its page shows Diffusers only, so it waits for a ComfyUI
node). EverWorld-Omni 1.0 (gated, 12-23), DragAV and ContextRenderer are research releases without a ComfyUI workflow on
their cards. (EverWorld has since opened up: item 99.) `celery-man/swap-h3` (12-19, whole-subject and face swap LoRAs) covers what our Character Swap pack does.
Face-swap LoRAs for Qwen-Image 2.1 (mapte_fireball tweet, 12-17) were not looked up.

### Karakeep sweep (2026-12-27, bookmarks 12-24 to 12-27)

Sources: Karakeep, plus the H3 repos on Hugging Face changed since 12-23. Read from model cards, guides and file lists
only. Speed and quality figures are the authors' own.

97. **LMS v1.0 Repair** (HF `Alissonerdx/Minimax-H3-ComfyUI`, guide `docs/lms-repair.md`; NRDX tweet, 12-26). A second
    pass over a finished clip that repairs the comb-like streaks and "crumpled cellophane" Ref2VA makes in fast hair,
    fabric and limbs. Works at the clip's own size and keeps its sound and frame rate.
    - Files: 106 MB LoRA, or a 61 MB "Alternative" that keeps colours better. The workflow is core nodes only, on
      Comfy-Org's pruned Ref2VA int8 with Pika Flex: LoRA 1.0, lcm, 6 steps, shift 12 / 3, the clip in as a guide at frame 0.
    - Known limits: very fast hair turns into smooth blur, some streaks stay on fabric, the main version can shift colours.
    - Test: the broken sword blades and smeared boot in `F:\Claude-Work\h3-doperef-20261223\`, both versions, against
      De-Smear (86). If it works it is a repair card for any H3 clip; compare it with our Refine cards first.
    - MiniMax H3 community licence.
98. **Motion Transfer v2.0** (same repo, guide `docs/motion-transfer-v2.md`, 12-26). Makes the person, creature, object or
    vehicle in a picture do what a guide video does; up to four pictures. 395 MB LoRA (the 1.24 GB original gives almost the same result).
    - The guide video goes in as `<Video 1>`, and the timing is loose without the author's node `alisson-anjos/TARA-H3`
      (GPL-3.0). Settings: Pika Flex 6 steps, euler, shift 12 / 3, TARA "redistribute", strength 2, reference mass 0.8.
    - The author says the guide's look is not copied: anything to keep needs its own picture.
    - Our Motion Transfer pack uses pose ControlNet and no LoRA. Test on its clips, with and without TARA. The likely gain is
      animals and objects, which a human pose skeleton cannot drive.
    - Own licence: free, commercial use included; credit needed above 1 million USD revenue; no hosted service.
100. **10Eros x Singularity v3 merges by QrusherZA** (HF `QrusherZA/10ErosMaxV1_x_SingV3`, 12-26). Three 20.2 GB files:
    `Motion_SingV3`, `x_SingularityV3_int8`, `PureMotion`. No model card, settings or licence. Ask the author, or wait.
    Unchanged on 12-29.
101. **H3-Hourglass** (GitHub `alisson-anjos/ComfyUI-H3-Hourglass`, GPL-3.0; sep_is_heim tweet, 12-27). One node that merges
    tokens in the middle of the model. 2048x1152, 124 frames: 151 s down to 81.5 s of sampling on an RTX 5090. Softer
    detail, and weaker on tiny faces, fast motion and small text. Width and height must divide by 64; a smaller gain is
    expected at lower sizes, and our cards default to 480p.
102. **Acting Natural / Crisp slider** (HF `aheeshaman/H3_Acting_Natural_Crisp_Slider`, 12-25, Apache-2.0, 9.6 MB). A slider
    LoRA from -15 (restrained, slow) to +15 (sharp, decisive). Made without video training, on one layer of the text part,
    so the author expects no change to picture or likeness. Loads as a plain LoRA, no trigger. Test at -10, -5 and +10 on a
    dialogue shot, with Master-Class Acting at 0.6 and without.
103. **Smooth-Derope** (yu_ichi_suzuki tweet, 12-25; the post has the full recipe). Render normally, slow the clip 2x with
    RIFE, add noise back to 0.80, redraw 3 steps with a DMAD LoRA and lcm, keep every second frame. At 768p on an RTX 5090
    the fix took 114.5 s on top of a 110.5 s render. The author says some broken frames remain. No workflow file. Related:
    `MATLOWAI/MiniMax-H3-Variable-Clock` (MIT), whose author found on 12-24 that its own LoRAs did not help.
104. **ACE-Step + YuE2 multi-pass songs** (GitHub `ElmoBoz/ComfyUI-2-or-3-Step-AceStep_YuE2`, Reddit, 12-25). ACE-Step 1.5 XL
    writes the melody, then one or two YuE2 cover passes clean up the sound; meant to avoid samey vocal lines. 1.5-2 min per
    minute of song on a 16 GB 4060 Ti; the author recommends 16 GB. No licence given, so read it for the idea: an ACE song
    through our YuE2 cover card would test it without building anything.
105. **3D blocking for H3** (Reddit r/StableDiffusion, 12-25, with a full prompt; more on crisalida.pictures). Build a room
    once in Blender from coloured blocks, one colour per person, and give each camera move to H3 as `<Video 1>` beside a
    character sheet and a room picture. The room and camera then hold across cuts. Tips worth testing: a 144x256 block video
    is enough, give blocks a nose and arms, one shot of 5-8 s per clip. For the R2V cards, the prompt skill or a tutorial.
    - 12-29: `HankYang428/UniMundi-H3` is a 1.19 GB H3 LoRA for this job: an untextured "clay" video and a first frame in, a
      finished video out, 4 steps per piece. Research release; the card shows no ComfyUI workflow.

**Seen in this sweep, no item:** Pixel Perceiver (Adobe, 12-24: H3 without the VAE; paper and code "coming soon"). AmaFloat
(lossless compression, 27.9 GB for pruned H3: larger than our int8 files). LiteCa's own ComfyUI node covers FLUX.1 only
(WAS Node Suite has one for H3: item 107). `ModelsLab/MiniMax-H3-Looped` (12-25, Diffusers only). Jatraa, SenseNova-Skills, Deft, CinePrompt
and the Claude Code posts are not SimpliGen work.

### Karakeep sweep (2026-12-29, bookmarks 12-27 afternoon to 12-29)

Sources: Karakeep, plus the H3 repos on Hugging Face and GitHub changed since 12-27. Read from model cards, file lists and
one node's code. Speed and quality figures are the authors' own.

107. **LiteCa for H3** (WAS Node Suite, MIT, node "LiteCa Feature Cache", H3 defaults since 12-22; Reddit r/ComfyUIResources,
    12-29). Runs some steps in full and rebuilds the others from a small cache.
    - The Reddit test, on a 6 GB RTX 3060: 5 min 8 s against 60 min 10 s for 20 plain steps, AnyFlow 4 steps 8 min 24 s,
      H3 Accelerator 7 min. The poster saw it struggle with complex fights.
    - Under 20 steps the node caches every other step after the start, so the ceiling on our 8-step cards is below 2x. Our
      12-18 test of the Accelerator gave 1.2-1.4x at 6 steps, and no pack came of it.
    - It could make a slow 20-step "full quality" card bearable, which is the better use. The suite is very large (hundreds
      of nodes), so ask Michael before installing it.
108. **ReFrame video inpainting LoRA** (HF `VoidEclipseAI/MiniMax-H3-ReFrame-VideoInpainting-LoRA`, 0.6 GB, v1, 7,057
    downloads). Teaches H3 that flat grey means "empty, fill me": widen a clip, turn 16:9 into 9:16, or move or remove a
    subject. Ref2VA with Pika Flex, 6 steps, 768p; 4-5 min for 5 s on an RTX 4090.
    - The author's editor and mask node (`VoidEclipseAI/ReFrameVideo`) are AGPL-3.0. A "change the shape of a video" card
      needs only the mask node, and the grey borders can be made with core nodes. Check that before anything else.
    - Limits: trained on live action only, weak with strong camera moves, and it can put a new person in a large gap.
    - MiniMax H3 community licence.
109. **H3 Causal Upsampler 2x** (GitHub `WillWu111/H3-Causal-Upsampler`, weights HF `yunfengWu/H3_Causal_Upsampler`, 0.73 GB,
    Apache-2.0, 12-24). Doubles width and height of the clip before it is decoded, sound untouched, with a ComfyUI node and
    a 672x384 to 1344x768 workflow. Made to feed a light second pass, so test it with one and without.
110. **MAGI-2** (Sand.ai, HF `sand-ai/MAGI-2`; ComfyUI version `Alissonerdx/MAGI-2-ComfyUI`; three bookmarks, 12-29). A 482B
    model for video with sound, 540p or 720p, from text, a picture or references.
    - Home version: "QTIP 2-bit", 150 GB in all, for 12 GB cards, 32 GB of RAM or more and an NVMe drive, with a 6-step
      LoRA. Free on 12-29: E: 136 GiB, F: 95, D: 29.
    - `mesmertech/MAGI-2-NVFP4` is 272 GB; its clips took 8-13 min each on a 96 GB RTX PRO 6000.
    - Non-commercial licence, own nodes. Not a card for our users as it stands.
111. **PrismVAE** (HF `Patil/PrismVAE`, Apache-2.0, 0.17 GB, 12-28). The FLUX.2 / Ideogram 4.6 picture decoder rewritten to
    work in strips: a 4096x4096 picture in 2 GB of VRAM, with no tile colour shift. The page says ComfyUI's own decoder
    already does this and is faster when memory allows, so it only helps where ComfyUI would fall back to tiles.
112. **WinkyUpscaler 2** (GitHub `zyromay/WinkyUpscaler-2`, Apache-2.0, 12-28). Two 4x picture upscalers, 39 MB and 6 MB, up to
    23x faster than the usual ones. The author says the lead disappears on real camera photos. Own network type, so ComfyUI
    may not load it. Compare with the Kandinsky cards (52) on generated pictures only.

**Seen in this sweep, no item:** OliviaRossi's Singularity v3 x 10Eros (bookmarked again; unchanged since 12-20 and both files
are shipped). `Deno2026/MiniMax-H3-DenoMix` v3 (an older Singularity merge). `ModelsLab/MiniMax-H3-Native1088p-DWD` (built for
data-centre cards; goes with 57). `PotatoForge/minimax-h3-mini-turbo-loras` (12-29: known 4-step LoRAs cut from 1-2 GB to
15-79 MB; only a smaller download). `rootonchair/pi-H3-nunchaku-lite` (11-12 GB; goes with 94). H3Depth (depth maps from H3,
16 GB card). LoRA Dataset Studio (a trainer app, free for non-commercial use, 29 tools for members only): a possible tool for
Michael, not a card. Wan2.2-TI2V-5B (2025; MAGI-2 uses its VAE). creator-distill, SpaceTide and a Reddit photo prompt are not
SimpliGen work.

## Done / dropped

### H3 variants tested 2026-12-29

106. **DaSiWa GXS3 v6 and v6 Turbo** (Civitai 2877206, versions 3530508 and 3527449, 12-23/12-24). A merge of DaSiWa v5,
    Singularity v3, Afterglow "and more", with one Ref2VA file for all three modes, as before.
    - Turbo int8 is 20.97 GB: `dasiwa_minimax_h3_ref2va_v6_GXS3_pruned_graviton_ref2v_blend_turbo_int8_convrot.safetensors`,
      SHA256 7bd7b5435cf9f426eec784c06adce1db16a9be9777a30904c8c048cbaed98c56. W6A8 (16.8 GB) and W4A8 (12.5 GB) also exist.
    - Settings on the page: euler or lcm, simple, 4 or 8 steps, video shift 6-12, audio shift 3-5. No change notes.
    - Test against v5 Turbo on the same clips and seeds (`F:\Claude-Work\dasiwa-v5-20261112\`), and look at small faces and
      the opening frame, where v5 opened on the reference photo in 1 seed of 3. If it is better, it is its own pack.
    - TESTED 2026-12-29, SHIPPED as its own pack beside v5, `minimax-h3-dasiwa-v6` 1.0.0 (be8b34a), 8 steps; filmed and
      public in the Studio as 1.0.1 (7fc7ff9), dark in dim rooms. Same
      prompts, pictures and seeds as v5 Turbo at 480p, 16 clips each: face match higher in 10 of 12 comparisons (0.454 against
      0.401), a man at the right end of a telescope 6 of 6 against 0 of 6, lines right on 6 of 6 for both, same time (85 s
      against 84 s). It frames people closer and cut the legs off on 2 of 2 full-figure shots. Fast motion no better. At 4
      steps fast motion gets striped edges. v5 opened on a reference photo in 0 of 6 this time, so that fault stays unsettled.
    - Same v5 clips from drive E: took about 16% less time than from F: (one run). Results:
      `F:\Claude-Work\dasiwa-v6-20261229\VERDICT.md`.
    - TWO PASSES (4 + 6 steps, DMAD LoRA in pass 1, 864x480 to 1312x736) tried on v5 and v6: DROPPED (Michael). One pass
      straight at 1312x736 takes about the same time (v6 209 s against 217 s) and is level overall. For fast action on v6,
      pick a larger size in the existing cards; on v5 that cleaned up the face in the kick but not the vanishing swords.
99. **EverWorld-Omni 1.0** (HF `EverWorld/EverWorld-Omni-1.0-ComfyUI`, 12-24, 61,130 downloads; sep_is_heim tweet, 12-26).
    An H3 fine-tune where one file does text, first frame, first and last frame, and references. New is Compose2VA: a first
    or last frame together with reference pictures, clips or a voice. H3 itself needs two models for that.
    - Turbo runs 6 steps with no extra LoRA. Uses our text encoder and both VAEs and core nodes; four workflows supplied.
    - On 12-27 the snag was size: 34.0 GB int8, against 20-23 GB for the files we ship.
    - UPDATE 2026-12-29: solved. `diffusion_models/everworld_omni_1.0_turbo_pruned_int8_convrot.safetensors`, 21.14 GB,
      SHA256 f922a35c1c195929dfcb885e05971973e35db5b68a54d66071704ca44cbbe88f (v1.0.1, 12-28; 101,796 downloads). The
      makers call the pruning lossless. GGUF versions of 12.85 to 21.6 GB are in `EverWorld/EverWorld-Omni-1.0-GGUF`
      (12-29). Only Turbo has a pruned int8 file; the 50-step Base is pruned in GGUF only.
    - The makers aim it at 16 GB cards and up, and give no 12 GB time. No turbo LoRA on top: it is built in.
    - In ComfyUI the first frame takes no `<Picture>` number, so the first reference picture is `<Picture 1>`.
    - 24 of our R2V workflows already place the previous clip's ending at frame 0 beside references, for the Studio's
      "Continue the movement". So run first frame plus a character picture on a Pika Flex R2V graph too, as the baseline.
    - Test: T2V, I2V and R2V clips against our Pika Flex cards, then first frame plus a character picture.
    - MiniMax H3 community licence.
    - TESTED 2026-12-29, NO PACK. 49 clips at 480p, 26 of them EverWorld. Stray objects, colour patches or glows in 5 of 22
      clips, none in 23 Pika Flex clips; without the Acting LoRA 3 of 4 repeated seeds still had them. It took 12-18% less
      time and needs 21 GB instead of 46 GB. Only the int8 Turbo file was tested, so the fault may be the int8 version. If a new
      file comes out, repeat telescope 33 and falcon 1220 and 1221 first. Results: `F:\Claude-Work\everworld-omni-20261229\VERDICT.md`.
    - First frame plus a reference picture works as well on our Pika Flex files, with only the core node `MiniMaxH3AddGuide`:
      a woman turning round keeps the reference face. A local test card gave 14 of 14 usable clips. Held, not released.
    - The 21 GB file was deleted after the test.
81. **FeiHou H3 Remix, newer files** (HF `FX-FeiHou/MiniMax-H3-Remix`, already named in 48; bookmarked 12-22 with an X
    post comparing it with Singularity v3 on one dialogue scene). Now also `HSA_turbo_v0.8_int8_convrotHQ_pruned`
    (23.28 GB) and `Animate_v2_pruned` (20.97 GB, added 12-08). The card only describes v0.6: res_multistep / simple,
    8-12 steps, LoRAs fused in. Civitai: https://civitai.red/models/2879272/minimax-h3-remix (not opened). Check there
    what HSA and Animate mean and whether v0.8 loads without the author's Easy-H3 node.
    - TESTED 2026-12-29, NO CARD for v0.8. It loads without the author's node, but fast motion, its selling point, came out worst:
      striped edges and a broken face on 2 of 2 kick clips, about 11 of 20 swords visible, against 15 for DaSiWa v5 Turbo and 18
      for Pika Flex. The author's two-pass workflow repairs most of it at 227-258 s a clip, but DaSiWa v5 through the same two
      passes is better. Its weights are a blend of the official H3 files with a weak LightX2V turbo LoRA.
    - Animate v2 was not downloaded or tested. The v0.8 file was removed after the test. Results:
      `F:\Claude-Work\feihou-remix-20261229\VERDICT.md`.

### Shipped 2026-12-27

- **10Eros Max 1.0 Ref2VA Orthfix, int8** (from 48; HF `TenStrip/10Eros-Max`, 20.20 GB). SHIPPED as its own pack beside the
  hybrid, `minimax-h3-10eros-v1-orthfix` 1.0.0 (25523cf); filmed and public in the Studio as 1.0.1 (27bb2af). 28 clips at 480p, 14 per file: the woman's face
  matched better on 6 of 8, lines were right on 7 of 7 for both, clips took about 9% less time (93 s against 102 s). Results:
  `F:\Claude-Work\10eros-orthfix-20261227\VERDICT.md`. LokkenJP's HQ version (96) was not tested.

### H3 variants tested 2026-12-24

80. **Singularity v3 x 10Eros PRISM, Turbo Fusion 8-step version** (HF
    `OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA`, int8 21.05 GB). The repo behind
    `minimax-h3-prism-singularity-v3`, with LightX2V's Ref2V Turbo Fusion 8-step LoRA baked in at 1.0. Our pack uses the
    plain file at 8 steps.
    - Same parents, not worth a separate test: `darask0/MiniMax-H3-SingularityV3-10ErosRawV1-ref2va` (12-22), with its
      own pi-H3 2-step and 4-step adapters. The author tested it only in their own engine, not in ComfyUI.
    - TESTED 2026-12-24. It becomes its own pack beside the plain one (Michael), `minimax-h3-prism-singularity-v3-turbo`,
      on the author's settings; pushed as 1.0.0 on 2026-12-24. 51 clips on the engine and 19 in the app at 480p, results in
      `F:\Claude-Work\prism-turbofusion-20261224\VERDICT.md`. No speed gain: 76 s a clip on the T2V card for both files.
      On a kick shot that asks for the full figure, Turbo Fusion cut off the feet on 4 of 4 clips, the plain file on 0 of
      2, and it smeared the kicking boot more. Speech and likeness equal, no snapped blades seen on either. It moves more
      and shows more skin detail. On the author's settings (euler, shift 12 / 3) a hawk launch stayed clean on 4 of 4
      clips. Not covered: 768p, longer clips.

### H3 variants tested 2026-12-23

79. **DopeRef** (HF `CCP6/DopeRef`, 12-10; 52,580 downloads, 72 likes; Machinedelusion tweet, 12-16). A merge of
    Comfy-Org's pruned FL2VA and Ref2VA: blocks 0-24 stay FL2VA for clean motion, the reference handling comes from
    Ref2VA. It aims to remove the ghosting and "cellophane" ripples Ref2VA shows in fast motion while still following
    `<Picture>` and `<Video>`. No custom node.
    - Files: int8 ConvRot 20.97 GB, or a LoRA of 3.95 GB (6.31 GB full precision) at 1.0 on the pruned FL2VA int8.
    - The author's comparison is 20 steps, euler / simple, cache off, no LoRA. No turbo is baked in.
    - Test: stock R2V against DopeRef, same seeds, one fast-motion shot and one identity shot, first at 20 steps, then
      with a turbo LoRA. Also compare with `minimax-h3-hybrid-dmad-pdmd`, our existing merge of the same two models.
    - Related: `siraxe/h3_doperef_fusion` (12-22, 40-90 MB), a LoRA trained on DopeRef that blends references into the
      scene; the author calls it a test.
    - TESTED 2026-12-23, NO CARD. 49 clips on the LoRA route at 480p, results in
      `F:\Claude-Work\h3-doperef-20261223\VERDICT.md`. Broken sword blades over every duel, turbo LoRAs included: stock 2
      of 8, DopeRef 1 of 11, too close to call. Speech, likeness and speed about the same. With a reference video it
      smeared the kicking boot as stock does. One gain: with Pika Flex 6-step, stock did the kick of the spin shot half a
      second late on both seeds, DopeRef on time; the karate shot showed no gap. Not covered: 768p, a full-size reference
      video, the 21 GB file, the comparison with our dmad-pdmd hybrid.
82. **DopeRef + 10Eros v1 raw** (HF `degoeath/minimax-h3-doperef-10eros-v1raw`, 12-14; two int8 files, 20.97 GB each).
    DopeRef with 10Eros Max v1.0 raw's MLP weights: one plain, one with TaoMate-HD baked in. Only if 79 passes.
    - DROPPED 2026-12-23: 79 did not pass.
84. **Silent Acting LoRA** (HF `SOLRICKS/Silent-Acting-MiniMax-H3`, 12-16; 596 MB, gated, no trigger word, the author
    suggests 1.0-1.4 for T2V and I2V and does not guarantee closed lips).
    - TESTED 2026-12-23, USER LORA, NO CARD. 27 clips, results in `F:\Claude-Work\h3-silent-acting-20261223\VERDICT.md`.
      On the R2V pit-lane shot that talks although its prompt forbids it, the talking stopped on 2 of 2 seeds at 1.0 and
      at 1.4; with Master-Class Acting alone it talked on 2 of 2. At 1.0 the boy keeps his hair and headset microphone;
      at 1.4 his hair changed on both seeds. The mouth holds a smile rather than closing. One shot only. Use 1.0.
95. **Qwen3-VL text encoders for H3, "learned v2b"** (HF `LokkenJP/Qwen3-VL-H3_optimized_learned`, updated 12-20, 16,684
    downloads; LokkenJP's Discord post of 12-19, from Michael 12-23). The text encoder every H3 model uses, compressed
    again and tuned to match the original. Three sizes: Micro 13.10 GB, Compact 17.15 GB, HQ 22.25 GB. Most of our H3
    cards load Comfy-Org's NVFP4 file (15.69 GB). The maker's own figures, 40 text-only prompts: Micro's average error
    after H3's text processing is 9.9% lower than NVFP4's, better on 29 of 40, with nearly all of the gain on
    structured prompts, which is how we write. HQ against Comfy-Org's INT8 is only 4.9% lower, and worse in the worst
    case. No reference pictures were measured. Micro needs W3A8 and W5A8 support (Comfy Kitchen 0.2.42 or newer); the
    engine has 0.2.44 (checked 12-23), so it should load, not tried. Test: Micro and Compact against NVFP4, same seeds,
    on one T2V, one two-person R2V and one dialogue shot; note prompt-encoding time and peak RAM, since memory is the
    likelier win on 31 GB. MiniMax H3 community licence.
    - MICRO TESTED 2026-12-23, NO SWITCH. 16 clips against NVFP4 (fruit stall with a sign, two speakers, two-person cafe,
      sword duel; two seeds each), results in `F:\Claude-Work\h3-qwen3vl-micro-20261223\VERDICT.md`. Loads without an
      extra node. Details, lines, likeness and time equal; lowest free RAM 6.6-7.0 GB against 5.4-6.5. Most H3 cards
      already use NVFP4, so for most users a switch is a 13.1 GB download for the same picture. Compact and HQ are larger than
      NVFP4 and were not tested.

### Moved from Open 2026-11-30 (shipped or settled)

### Ray Krea2 x Mid Aesthetic card, after 2026-11-03 (2026-10-24)
Source: RHR's Nov/Dec Discord wishlist, https://civitai.com/models/3009760/ray-krea2-x-mid-aesthetic?modelVersionId=3415465.
Ray3780's Krea 2 checkpoint rebuilt from several of OnlyLemon's LoRAs (a moody, Niji / Midjourney-style gothic look).
Only build: version 3415465 'turbo v1 INT8ConvRot', file 3308391 `rayKrea2XMid_turboV1Int8convrot.safetensors`,
12,821,825,036 B, SHA256 554b9d48b93c7d4db698ba7f35cee3dc79e34b521557cbfea1f03ddbe84bd999. Author settings: er_sde /
simple, 8-12 steps (version page: 12), CFG 1. Not run: the download is Civitai Early Access (403 "Early Access",
paid with Buzz) until **2026-11-03 10:02 UTC**; Michael has told the user. Then: add an arm to
`F:\Claude-Work\krea2-wishlist-20261024\run.py` (same prompts, seeds and controls, so the stock-Turbo, FinalCut, Moody,
CyberRealistic and Nippon images there are reusable), compare against Moody especially, and if it earns a card it likely
goes in Krea 2 Art & Styles. Licence flags: Image, RentCivit, Rent.
SETTLED 2026-11-30: shipped as a card in krea2-art-styles 1.4.0 (2026-11-06).

### Motion speed slider LoRAs for H3 (2026-10-22)
Source: Beyond Frame AI, https://www.youtube.com/watch?v=hHoMM2NSF1Y (0:12-1:30; transcript at
`F:\Claude-Work\watch-hHoMM2NSF1Y-20261022\transcript-clean.txt`). Three LoRAs, all from the video description:
https://civitai.com/models/2951265/motion-speed-slider-for-h3-minimax-by-fos,
https://civitai.com/models/2985458/motion-speed-mmh3-slider (a second slider), and
https://civitai.com/models/2994324/progressive-acceleration-mmh3-slider-smoothly-accelerates-the-speed-of-any-action-or-motion-over-time.
Claim: the strength value is signed, so it reads as a direction rather than an amount - positive speeds motion up,
negative (he shows -4) slows it to full slow-mo on the same prompt and seed; the acceleration one ramps over the clip
instead of holding one speed (car launching, sprint, a punch that lands harder). Plain LoRA loader, stackable, toggled
per shot. Also claimed to clean up smearing on fast action. Not run. Why: a signed strength maps straight onto a card
slider, we ship nothing that controls motion speed, and it would give MV Chain shots a speed ramp without an editor.

Corrections after reading the Civitai metadata (2026-10-22, same day):
- **The usable range is +/-8, not +/-4.** The v1.1 author's note says min -8, max 8, default 4, and that a strength
  **below 4 largely keeps the no-LoRA content** - so the -4/-2/0/+2/+4 sweep this entry first proposed would have
  measured almost nothing. Sweep 0 / +/-4 / +/-8 instead.
- **It is two different sliders, not one.** Under the same model page, `motion_speed_slider_mmh3_v1.1` (0.18 MB) is
  *spatial displacement* (sprinting, dashing across the scene), and a newer `action_speed_slider_mmh3_v1` (4.11 MB,
  2026-10-16, not in the video's links) is *limb cadence* (punch flurries, sword swings, instrument playing, fast
  chopping) and claims to hold face, clothing and background stable. The author recommends stacking both at +1.5 for
  rapid strikes while sprinting. Two axes, so a single "motion speed" card slider may be the wrong shape.
- **The fos slider is paywalled.** `civitai.com/models/2951265` (the one the video demos first, and the only one with
  trigger words - `slow` / `fast`) returns `403 {"error":"Early Access"}` and needs Buzz. Not a token problem; the
  other three download fine with `CIVITAI_TOKEN`.
- Downloaded to `D:\SimpliGen-Models\loras\`: `motion_speed_slider_mmh3_v1.1` (8 tensors),
  `action_speed_slider_mmh3_v1` (184), `progressive_acceleration_slider_v1.0` (416).

**TESTED 2026-10-22, stage 1** (`F:\Claude-Work\h3-speed-loras-20261022\VERDICT.md`, 10 renders on vanilla 8188:
official ref2va pruned int8, 864x480, 124 frames, 20 steps, seed 101, one locked-camera prompt of a sprinter crossing
frame; control run twice). **The dial direction is real but these are not retiming controls - not a card slider.**

- **Every arm regenerated the scene.** Mean abs difference of frame 0 against the control's frame 0, before the runner
  enters: the second control scores 2.4 (same-seed rerun noise), every LoRA arm 11.5-35.4 - different stadium, trees,
  floodlights and lane geometry, confirmed on the contact sheet. The v1.1 note claims it "minimized the LoRA's impact
  on the overall framing and composition"; at the author's own recommended strengths it does not hold. A user nudging
  this slider gets a different shot, not a faster one. That alone rules out the card.
- **Signed direction holds, strongly.** Both controls crossed the frame in exactly 60 frames (noise floor 0), against
  Motion Speed -4 = 87 (1.45x slower), -8 = 79, +4 = 43 (1.4x faster); Action Speed -4 = 73, +4 = 37 (1.6x faster).
  Magnitude is NOT monotonic (-8 less slow than -4) and cannot be separated from scene geometry on one seed.
- **Motion Speed +8 overrode an explicit camera instruction**: the prompt said the frame never moves, no pan, no
  reframing; frames 0-40 are a locked wide and from frame 60 the camera tracks her with the background sweeping
  (`dense_ms_p8.jpg`). Picture quality fine - a direction failure, not corruption.
- **Progressive Acceleration did the opposite of its claim.** The plain shot already accelerates (2nd-half speed
  2.63x the 1st, identical on both controls); with the LoRA that drops to 1.14 at +4 and 1.08 at +8, i.e. it flattened
  the acceleration and made her slower overall. Caveat: apparent acceleration is perspective-driven and every arm has
  different perspective, so direction-opposite-to-claim is suggestive, not proven.
- Costs at the extremes: -8 is 19% darker with 26% less contrast; Progressive +8 picks up a green cast (green-minus-red
  +1.3 vs the control's -11.3).

Untested, so the verdict covers only the above: one prompt, one seed, 20 steps, 480p, no dialogue. Not covered -
whether any of this survives a 4-step distill; whether they cost dialogue or lip sync (the real card blocker); Action
Speed on a strike-in-place prompt, which is its actual use case and which a running prompt cannot separate from
displacement; stacking Motion + Action at +1.5 each as the author suggests; and the paywalled fos slider. Worth
keeping as a hand tool for ComfyUI iteration where re-rolling the scene is acceptable. Unrelated tip from the same
video section, worth keeping: the info icon beside a LoRA in ComfyUI's loader shows the author's own example clips, so
a strength can be picked without burning test renders.
SETTLED 2026-11-30: tested, not a card.

### MiniMax H3 Singularity v2 vs the v1.3 we ship (2026-10-22)
Source: same video (5:43-end), weights https://huggingface.co/WarmBloodAban/Minimax-h3_Singularity/tree/main.
**Not a new model to us.** We already ship `minimax-h3-singularity-pack` 1.1.1 (t2v/i2v/r2v) on
`Minimax-h3_Singularity_ref2va_Pruned_v1.3_int8` (19.53 GB), and the README row already carries a three-seed verdict
against the official checkpoint: close-up faces ~30% sharper and distant faces readable in action, but ~20 points
darker, lower contrast and a quarter to a third less motion - "a look, not a free upgrade". The video is a tutorial
for the pack we have; the only new thing is **v2** (repo last modified 2026-10-21).

So the question is v2 vs v1.3, and it is a narrow one. V2's release notes claim expanded action coverage and "more
varied motion sequences", stronger prompt adherence (recommends prompts under ~5,000 characters), an audio-reference
conditioning fix, and stronger style rendering with explicit style keywords (photorealistic / East Asian realism /
3D CG / cinematic CG). The claimed motion gain is exactly the fault we measured in v1.3. It claims **nothing** about
the darkness or the contrast, which were the other two.

Blocker on shipping it, independent of quality: **v2 is 31.67 GB unpruned int8 and there is no pruned v2.** Our pack
ships the pruned v1.3 for exactly that reason. 31.67 GB exceeds this machine's total 31.2 GB of RAM, so it may not
load here at all, and it would be out of reach for the 12 GB users the pack is for even if it wins. Downloaded and
verified anyway (1,035 tensors, I8/U8/BF16/F32, header consistent with the byte count) at
`D:\SimpliGen-Models\diffusion_models\Minimax-h3_Singularity_ref2va_v2_int8.safetensors`.

Cost: first one prompt, one seed, just to see whether it loads and how long a step takes. Only if that is viable,
3 prompts x 3 seeds x {v2, v1.3 pruned, Midnight} scored on the same axes as the original verdict - mean brightness,
contrast, optical-flow magnitude, and face sharpness on native-pixel crops. Note the comparison confounds version
with pruning (v2 full vs v1.3 pruned); HF has a full v1.3 int8 if that needs isolating later.
SETTLED 2026-11-30: shipped as pack `minimax-h3-singularity-v2`.

### H3 face-only swap LoRA (2026-10-19)
Source: AI Late to Class, https://www.youtube.com/watch?v=SzqMV4S1908 (0:30-4:15). LoRA:
https://huggingface.co/UntMods/FaceSwap_MiniMaxH3_REF2VA (from the video description; the CRT-Nodes author, Apache-2.0,
Ref2VA base, trigger word "Faceswap" at strength 1, pruned, 187 likes on 2026-10-19). He ran it on Ref2VA + Ref2V
turbo LoRA, 8 steps, prompt just "face swap". Why: our Character Swap card (akatz V1.5) replaces the whole person (face,
hair, clothes); a face-only swap would keep hair, outfit and accessories, which suits continuity across shots and
putting a recurring character's face on stock footage. His caveat: it still swapped the hair and added earrings, so
"face only" is the claim to test. **TESTED 2026-10-19** (`F:\Claude-Work\h3-faceonly-swap-20261019\VERDICT.md`,
14 renders): with our four-view sheet as reference it did not swap at all (talk/sea/geisha), went for the man on the
cafe shot and broke one seed (white patch + glasses); with a head-and-shoulders crop it swapped and picked the right
person, but copied hair and the sweater visible in the crop, so "keeps the original hair and outfit" did not hold.
Not worth a card now. If revisited: a tight face crop (little hair, no clothes), and the author's CRT sampler.
Also from the video, for a Discord example with our
existing card: edit the clip's first frame (e.g. blood on the face with Qwen Image) and use it as the Character
picture to carry an effect through the whole clip.
SETTLED 2026-11-30: not a card; Head Swap shipped in Character Swap 1.2.0 instead.

### DaSiWa H3 v4 + the smaller quants (2026-10-17)
Source: https://civitai.com/models/2877206 (Hybrid v4 3391862, Hybrid v4 Turbo 3392061, published 2026-10-09).
v4 Turbo is a 4-step distill (our v3 pack is 8-step). Its int8 file is structurally identical to v3's (drop-in). New:
engine 0.41.1 reads DaSiWa's W4A8 (12.5 GB) and W6A8 (16.8 GB) layouts natively (`comfy/ops.py` loads `weight_s_rel`
/ `weight_s_channel` / `weight_codebook`), so the earlier "engine cannot read W4A8" note is stale - not yet run.
**BAKED 2026-10-17** (`F:\Claude-Work\dasiwa-v4-20261017\VERDICT.md`, 48 clips): v4 Turbo at 4 steps is ~40%
faster than v3 at 8 (42-54 s vs 63-81 s), dialogue 11/12 word-exact, identity held. More contrast; lit a "dim studio"
backdrop. Defect: 1 of 3 seeds opened r2v set C with 1.7 s of the person reference photo, then hard-cut (v3 0/3).
w6a8 = int8 pictures, 4 GB smaller; w4a8 drifts. Michael watched all 48 clips: "everythings good". Next: a v4 pack
if he wants one.
SETTLED 2026-11-30: v4 pack shipped (`minimax-h3-dasiwa-v4`), v5 since.

### Numbered items moved 2026-11-30

19. **Low-VRAM GGUF card for the Qwen Image 2.1 pack (8 GB cards).** https://huggingface.co/abenzerps/Qwen-Image-2.1-Uncensored-GGUF,
    read 2026-09-20 (card + file list only, nothing downloaded). NOT a different model: GGUF quants (Q4_0 4.05 GB ...
    Q8_0 7.59 GB, Q4_K_M 4.6 GB recommended) of the SAME base weights as Comfy-Org's int8; "Uncensored" = no safety
    checker in the release, which is true of our int8 pack too (no abliteration, LoRA or retraining claimed). Its text
    encoder and VAE are byte-identical to Comfy-Org's (same sha256 as our manifest pins). Same Qwen Research licence
    (non-commercial). Only gain: VRAM, so a card for 8 GB GPUs with the encoder in system RAM; nothing for 12 GB (int8
    already runs in ~9.4 GB at 16 s). Blockers: (a) the card says it needs **leejet/ComfyUI-GGUF** (7-star fork, pushed
    the same day) while SimpliGen's engine has **city96/ComfyUI-GGUF** @6ea2651 (Jan 2026) - same node names, cannot
    coexist, and our shipped H3 GGUF pack depends on city96's; city96's loader does list a `qwen_image` arch, so the
    files MIGHT load unpatched - unknown until one is downloaded; (b) needs the 0.37 engine like the rest of 2.1;
    (c) a day-old personal upload (Comfy-Org-first rule). WHEN: after a 0.37 engine exists. Test in vanilla: download
    Q4_K_M, does city96's loader take it, speed vs the 16 s int8, quality at Q4 on the text-sign and edit prompts from
    `F:\Claude-Work\qwen-image-21-test-20260920\`. If it loads on city96, add ONE low-VRAM card to the held
    `feat/qwen-image-21` pack (new card, not a change to the others). Note H3 GGUF presets ran 3-10x slower in our bake-off.
    **Four sources compared 2026-09-21 (metadata + hashes only, nothing downloaded or run):**
    (1) `realrebelai/Qwen-Image-2.1_GGUFs` - Q2..Q8 "HQv3" MIXED precision (attention + img_mlp.out kept at Q8, so Q4 is
    5.96 GB), converted from the Comfy-Org BF16 with native Comfy tensor names, author A/B'd against Comfy INT8; model only;
    no licence field on the card. FIRST CHOICE to test. (2) `abenzerps/Qwen-Image-2.1-GGUF` - plain Q4_0..Q8_0 (Q4_K_M
    4.60 GB), 33k downloads; ALSO hosts the encoder + VAE, byte-identical (sha256) to the Comfy-Org files we already pin.
    It is the SAME repo as yesterday's `...-Uncensored-GGUF` link (renamed; both URLs resolve to it) and its card says
    "original upstream base weights ... uncensored version in development": nothing about it is uncensored. Its card now
    links `leejet/ComfyUI-GGUF`, a 3-week-old 22-star fork. (3) `0xSojalSec/Qwen-Image-2.1-Uncensored-GGUF` - a day-old
    COPY of (2) under the old name: 4 of 5 files same sha256, the Q8_0 is the pre-re-upload one, card still points at
    abenzerps. Skip. (4) Civitai 2952547 (molbal) - Q4_0 4.10 GB, Q8_0 7.51 GB and an "int8" GGUF 7.09 GB + two workflows;
    recommends his own loader fork `molbal/ComfyUI-GGUF` ("reboot"). Open question for ALL of them: SimpliGen's engine has
    city96/ComfyUI-GGUF @6ea2651 (2026-01-12, lists arch `qwen_image`); two of four authors point at forks, which hints the
    stock loader may not take 2.1. Test the loader first. Saving is small: our INT8 is 7.26 GB, the 9.35 GB encoder dominates.
    **RUN 2026-09-21 17:10 in SimpliGen's engine (0.37.0), same graph/prompts/seeds, files sha256-verified then deleted:**
    realrebelai Q4 LOADS on the stock loader and matches INT8 on composition, lettering and a nude prompt, but takes
    35-38 s vs 12-13 s warm at the same ~10.5-11 GB peak VRAM. abenzerps Q4_K_M does NOT load ("Unknown model
    architecture", 7 of 7). Verdict: no GGUF card on a 12 GB card's account; only an 8 GB-GPU request would justify one, with
    realrebelai's file, after an edit-with-references test. Write-up: `F:\Claude-Work\qwen-image-21-test-20260920\gguf_ab\VERDICT.md`.
    SETTLED 2026-11-30: verdict no GGUF card (see above).

21. **Music-video direction tools found on GitHub (Michael's search, checked 2026-09-20).** All six exist; three are live.
    - `guigulaoshi/music-video-director-skill` (53 stars, MIT, last push 2026-07): agent skill + `mvd` CLI that CUTS EXISTING
      FOOTAGE to a song (whisper/librosa/scenedetect -> edit decision list -> ffmpeg). Not installed: its setup edits the
      shell profile, pip-installs --user, assumes macOS/Linux paths, works in /tmp and burns a watermark into every
      render. Its ~220-line editorial knowledge base was the useful part: **DONE - adapted to generated shots in
      `C:\Users\micha\.agents\references\music-video-direction.md`** (section strategy, arc, lyric-to-image matching,
      shot grammar, beat-snapped cuts, colour, plus our own model/shot rules and a shot-list template).
    - `Blizaine/Maestro` (570 stars, active, **WanGP Non-Commercial licence**, installs via Pinokio): a full local studio
      on WanGP with a Director mode whose "Music Video" path analyses BPM/sections/energy, transcribes and diarises the
      vocal, plans shots on downbeats, makes consistent start frames and renders natively on MiniMax H3 (clips to 14.4 s),
      also LTX 2.5, Wan, YuE2. The closest existing thing to aurangcool's "Music Video Studio" request. Not installed: a
      second whole generation stack on a 12 GB / 31 GB machine. TRY LATER, only if we want to see how its planner
      decides shots; worth mentioning to people who ask for an automated studio.
    - `nebrass/hve-video-director` (105 stars, MIT, active): product/explainer videos as HyperFrames motion graphics for
      Claude Code, six human-approved phases. Not music video; overlaps the HyperFrames skills already installed.
    - Skip: `seme-org/open-director` (quiet since 2026-05), `sheagryphon/Gemini-Music-Video-Director-AI` (no licence,
      two days in 2025), `fresh-creations/tammy` (dead since 2023).
    NEXT, if we make another music video: fill the reference's shot-list template BEFORE rendering, and try the 2-second
    energy map (librosa) alongside the existing demucs + whisperx lyric timing.
    SETTLED 2026-11-30: reference written; nothing left to do.

22. **Music Video Chain: how often does a SEED push in?** (Michael 2026-09-21: "a little later".) On 2026-09-20 one of three
    same-seed 4-clip renders drifted into an extreme face close-up; on 2026-09-21 (engine 0.37.0, Reduce system RAM usage
    on) two same-seed renders were bit-identical and held their framing, so repeats are now pointless. Run 3-5 DIFFERENT
    seeds of the 4-clip card (13 min each, `pushin-check-20260921/run3.py` with the clip seeds changed), judge framing from
    a frame strip (the head-width proxy misreads the bobbed-hair singer). If some seeds drift: test a framing lock in the
    prompt, and say "re-roll the seed" in the card text. Also unresolved: which change made renders reproducible.
    **RUN 2026-09-21 22:20:** seeds 101/202/303/404 on the original 4-clip graph (`seed-test-20260921/seeds.py`,
    `strips_all.jpg`): seed 101 pushes in (head-and-shoulders -> face fills the frame by 26.5 s, gradual over clips
    3-4); 202, 303 and 404 hold. Counting yesterday's drifting control, 2 of 6 distinct seeds drift: about one in three.
    DONE (a) 22:42: a camera_lock paragraph in the header did NOT stop seed 101 - same creep, frame for frame. The drift is in
    the seed, not the wording. Remaining: (b) card text "if the shot creeps in, generate again with a new seed", and fix the
    prompt-split regex that cuts the header at any "[Shot 1]" mention (see memory), both in a 1.0.2. Was: (a) test a framing lock ("the camera does not move; the framing stays exactly as in the first
    second") on seed 101; (b) add "if the shot creeps in, re-roll the seed" to the three cards' text (1.0.2, text only).
    SETTLED 2026-11-30: re-roll text and anchored prompt-split regex are in MV Chain 1.1.4.

25. **HyperFlow 8-step H3 LoRA (Video Rebirth).** GitHub `Video-Rebirth/hyperflow`, HF `videorebirth/hyperflow`; built
    for the diffusers Modular Pipeline, so first check whether the LoRA loads in ComfyUI core. If it does, bake it against
    DaSiWa and TaoMate on 3 seeds x 2 prompts (sampler time, not wall clock). Highest-value H3 item here.
    **TESTED 2026-10-02 (vanilla, t2v, pruned fl2va int8, 480p 5 s, seeds 4242/5151/6262 x bake prompts).** Not a plain
    LoRA (two-time embedder our pruned bases lack); tried the plain-LoRA conversion (core nodes + ManualSigmas) and the
    Adudeguyman node with curve refit. Same cost as PDD Acc (~102-106 s vs 107 s; TaoMate 51 s), so no speed win. On
    frames, both held "camera locked off" 3/3 and tracked coherently 3/3, where PDD pushed in 3/3 and jumped 2/3. The node
    route crashes when run right after a PDD render (PDD's leftover final-layer patch); the plain-LoRA route does not.
    Michael watched pdd vs hfA (p2motion 5151): "pretty much the same except the pdd one had the turn in the middle".
    IN THE APP (test pack hyperflow-test-pack, same day): t2v 3 seeds 90-96 s (PDD Acc in-app 91 s), all coherent;
    i2v works (picture via referenceImages). Audio not listened to. Next: decide the card's home (new card beside PDD
    Acc), r2v on the ref2va base, then remove the test pack.
    Possible outcome: a core-nodes-only "HyperFlow 8-Step" card as a steadier alternative to PDD Acc.
    `F:\Claude-Work\hyperflow-test-20261002\VERDICT.md`.
    SETTLED 2026-11-30: shipped as pack `minimax-h3-hyperflow`.

26. **Qwen 2.1 Frame-Lock LoRA** (Wildminder tweet): pins edits to the original frame so nothing shifts. Directly targets
    the edit drift we fought on Ming mask-back; A/B on our Edit / Fast Edit cards with the same inputs.
    **TESTED 2026-10-02:** it is ausboss/Qwen-Image-2.1-Consistency-LoRA (step 1500, 159 MB, Qwen Research License).
    Shipped Edit card, 3 sources x 7 edits x 2 seeds: restyle drift median 44 px -> 5 px, local and head-turn edits
    pixel-locked (0.1 px), look unchanged, +32% time; it still turned the head. 2- and 4-picture edits also passed
    (all pictures placed, no extra time). SHIPPED as the "Qwen Image 2.1 Edit (Steady Frame)" card, Qwen pack 1.8.0.
    `F:\Claude-Work\qwen-drift-test-20261002\VERDICT.md`.
    SETTLED 2026-11-30: shipped (see above).

28. **Qwen 2.1 pixel-drift fix nodes** (R@aiaicreate tweet): two ComfyUI nodes, a plain re-alignment and one with colour
    correction + mask. Same problem as 26; check whether they are core-node-only or need a custom pack.
    **TESTED 2026-10-02 (AusBoss Realign to Source, MIT, no deps):** lines a drifted edit back up, but big restyle drifts
    leave stretched edge strips (up to 7%). The LoRA (26) avoids the drift instead; Realign stays a fallback.
    SETTLED 2026-11-30: tested, kept as a fallback (see above).

### MOSS-Image SFT (OpenMOSS text-to-image, TESTED in vanilla 2026-10-17)
Sources Michael sent: https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT,
https://huggingface.co/Abiray/MOSS-Image-SFT-INT8-convrot, https://huggingface.co/lodestones/MOSS-Image-SFT-8-steps-dmd.
- What it is: 5B DiT, Qwen3.5 9B text encoder, FLUX.2 VAE (same file as our `flux2-vae.safetensors`). Apache-2.0.
  Strengths claimed: rendered text (English and Chinese), tag or prose prompts, and JSON layout prompts with bounding
  boxes. Stock settings 50 steps, CFG 3, shift 5, Euler/sgm_uniform, SLG on the negative branch at layer 22.
- Weights: use **Comfy-Org/MOSS-Image** (per the Comfy-Org-first rule): `moss_image_sft_int8_convrot` 5.41 GB +
  `qwen3.5_9b_int8_convrot` 9.75 GB (or `w4a8_gptq` 7.34 GB). Abiray's int8 files are the same idea, third party.
- ComfyUI: core support merged on master 2026-10-16 (Comfy-Org/ComfyUI#17095, e087d8f6, + #17099), NOT in any release
  yet (v0.41.0 predates it; SimpliGen engine is 0.41.1). The `moss-image` registry node CANNOT load the Comfy-Org
  files (it expects separate q/k/v, Comfy-Org fuses them), so a store card waits for a ComfyUI release with native
  support, or Sharmystic may take the stock model as official (as with Klein).
- 8-step DMD (lodestones): WIP, update 2600 of 12000, author says "probably overcooked, lower the lora weights". Also
  new: toxicdog SFT-Turbo int8, darask0 4-step adapter LoRA, Kijai SFT-as-LoRA extracts (untested).
- **Result 2026-10-17** (vanilla master 5cc4b870, 4 prompts x 3 seeds, 1024², judged by Claude only):
  stock 50 steps 28.5 s; Kijai's 25-step graph (er_sde, CFG 2.5, SLG to 50%) 15.5 s with stock-level skin; DMD LoRA
  1.0 at 8 steps 4.9 s and 0.7 at 12 steps 5.7 s, composition and text hold but skin is smoothed (matches REBEL AI's
  video). Chinese handwriting exact on every MOSS arm incl. 8-step; Klein garbled it. Graph gotcha: no
  ModelSamplingSD3 (multiplier 1000 gives pure noise). Untested: layout/bbox prompts, anime, other sizes, w4a8 TE.
  Card idea when the engine supports it: a 25-step quality card plus a DMD fast card; text-heavy and Chinese text
  are its edge over Klein. `F:\Claude-Work\moss-image-test-20261016\VERDICT.md`.
- **ENGINE 2026-10-18**: the app's beta engine (ComfyUI master c06bf5f5) has native MOSS; the vanilla graphs give
  pixel-identical images there (36/36). Engine adds ~5 s per changed prompt (9.3 GB TE and DiT evict each other on
  12 GB; same prompt + new seed = 2.7 s): try the `qwen3.5_9b_w4a8_gptq` TE before building a card. lodestones' Base
  8-step DMD LoRA (update 12000, also the Civitai "Moss Image Turbo LoRAs" Base file, same sha256) on MOSS Base int8
  is WORSE than SFT + SFT LoRA (flat hazy light, red lighthouse came out white 3/3); on SFT it looks the same as the
  2600 LoRA. Keep SFT + SFT LoRA. `F:\Claude-Work\moss-image-engine-20261018\VERDICT.md`.
- **LOCAL TEST CARDS 2026-10-18** (`test-moss-image-pack`, not in the repo): Fast (DMD LoRA, 8 steps) and 25-step (Kijai
  SLG graph), both on the w4a8 TE (cuts the changed-prompt reload from ~10 to ~6 s on the engine, text holds). App route
  pixel-identical to the engine; ~9.5 s per new prompt in-app; Japanese menu text exact. Open: `supportsLoras` false,
  3:2/2:3 sizes just added. Civitai has a burst of MOSS LoRAs (styles, DeBand banding fix, DaSkin skin) to try on it.
  `F:\Claude-Work\moss-image-card-20261018\VERDICT.md`.
- **DeBand / DaSkin 2026-10-18**: MatlowAI's DeBand Main (.diff, SFT layers 37-41 -> Base, core LoraLoaderModelOnly,
  no time cost) only fades the faint vertical stripes on the 25-step card and does nothing visible on the Fast card;
  on our prompts the stripes show only with colour x5, so not added. Retest with both fixes (Quality+) on wide sky
  pictures. DaSkin is Civitai paid access (403), untested. `F:\Claude-Work\moss-deband-20261018\VERDICT.md`.
SETTLED 2026-11-30: shipped as pack `moss-image`.

### Settled before 2026-11-30

- **2026-10-01, LongLive-Plug 4-step LoRA for H3 (NVIDIA Efficient-Large-Model, Kijai conversion):** needs the lcm
  sampler (their scheduler re-noises with fresh noise each step) and sigmas 1.0, 0.973, 0.9231, 0.8, 0.0. Best of the
  four distills on seed 11, but over seeds 22/33/44 DaSiWa was sharper on every fisherman and better on one
  skateboarder, and TaoMate matched it ~12 s faster. DROPPED: no slot. Kit: F:\Claude-Work\pdmd-ab-20261001\.

- **2026-10-01, FlashGen 4-step LoRA for H3 (Beidouqixing, Kijai rank-13 conversion):** its model-card schedule
  [1.0, 0.7, 0.4, 0.15, 0.0] must be shift-12 converted for ComfyUI (1.0, 0.9655, 0.8889, 0.6792, 0.0) or the video
  smears. Clean once fixed; ~45 s sampling like PDMD, no ollie on the skateboarder, softer than DaSiWa, speech tied
  (Michael listened). DROPPED: no niche. Kit: F:\Claude-Work\pdmd-ab-20261001\.

- **2026-10-01, PDMD 4-step LoRA for H3 (pdmd2026, Kijai rank-57 conversion):** loads clean on the pruned fl2va base;
  T2V 1 seed x 3 prompts vs TaoMate 3-step and DaSiWa v1 4-step. Speech tied on all three (Michael listened), PDMD
  ~48 s sampling vs TaoMate ~36 s and DaSiWa ~60 s, weakest motion (no clear ollie) and less detail than DaSiWa.
  DROPPED: no niche. Kit: F:\Claude-Work\pdmd-ab-20261001\.

- **2026-09-22/23, M3_Unlocked_V2 LoRA on every H3 model (Shar's "Unlocked" cards):** same SFW prompt and seed, 480p,
  no LoRA vs 0.5, 11 models. Only Turbo Accelerated showed a real, pleasant variation at no time cost; it SHIPPED as an
  unlock slider (1.5.0, default 0, pixel-identical at 0). DaSiWa v1 reshuffled the scene and sexualised a background
  painting. SolAttn, Z-Image graft, SparseRef15, FastH3, 10Eros v1/beta5/beta5 Turbo, DaSiWa v2 and Singularity: near
  no-op (at most a changed painting, +0-16 s). Decision: add it nowhere else. Shar's sharper look was mostly his 768p
  default; at matched 768p DaSiWa won on hair. Untested: NSFW prompts, more seeds.
  `F:\Claude-Work\unlocked-lora-dasiwa-20260922\`.

- **2026-09-19, item 2 (singing):** BITB 9.5-24.58 s, lead close-up, stem + backing -14 dB, join mid-phrase.
  The pack's `digital_human` mode locks the supplied audio (output vs song waveform corr 0.976). Mouth-vs-vocal r:
  fresh clip +0.616, continuation after the join +0.573, single long generation +0.497/+0.340 (framed wider, so
  not a fair win). Chain 460 s = long 460 s; a 2 s context tail fixed the 4x continuation slowdown (item 1b DONE).
  Awaiting Michael's eyes. `F:\Claude-Work\satodive-singing-test-20260919\VERDICT.md`.

- **2026-09-19, item 1 (first pass) + item 4 (his nodes):** SatoDive pack @4142527 in vanilla ComfyUI, fisherman
  reference, 8 s clip + 10 s continuation. Both lines word-exact across the join, picture join corr 0.997, framing
  and identity carried, latent hand-off +0.3% luma vs -2.2% through pixels. Continuation ~4x slower. His
  `MiniMaxH3TurboLoRA` node did not apply the LoRA on our int8 base; stock loader used. Full write-up:
  `F:\Claude-Work\satodive-continuation-test-20260919\VERDICT.md`.

- **Qwen 2.1 Enhance to 4MP: note on textured backgrounds** (2026-09-24). In-app test on 1.65.1 (1344x768 edit output -> 2720x1536, info panel showed produced + requested sizes correctly) flattened the source's mottled paper grain to near-flat red while faces/armour improved. A one-line description warning ("smooths textured or grainy backgrounds") is a description-only 1.5.2 patch; deliberately NOT shipped unless a user reports it, to avoid an update badge for one sentence. Batch with the next Qwen 2.1 housekeeping if any.

- **Kandinsky 6 Lite distill: lip-sync to an existing song** (2026-10-06). K6 has no audio-input mode; it generates picture and sound together. Its image-to-video node already holds one stream fixed with a mask (the reference frame), and the audio mask is all ones. Idea: encode a real vocal with the MMAudio VAE (the extension loads it with `need_vae_encoder=False`, so that flag has to flip), put it in the audio half of the joint latent with mask 0, and let the sampler denoise only the video. Unknown whether the distilled PiFlow sampler honours an audio mask. Baseline facts: speech is reliable, generated singing is not (last sung word wrong on 4 of 4 clips), ~3 min per 5 s 480p clip in `Projects\ComfyUI-v0.39`. Details in TOOLING-STATE clones.md, kandinsky-6.

- **H3 Anti-Burn LoRA for long chains** (TESTED 2026-10-20, not shipped). Imagineer13/H3-Anti-Burn-LoRA
  (`h3_antiburn_universal_v1`, @b98eb1d3, rank 32, 310 MB, MiniMax H3 Community License) keeps continuation clips from
  getting crunchier; the card measures +44-61% face burn by clip 10 cut to about 0. On our 4-clip MV Chain card
  (engine-direct, same seed, LoRA on clips 2-4 only, base -> LoRA -> turbo_next): skin texture +11% by clip 4 without
  it, +3% at 0.5, +1% at 0.7, a little softer as strength rises, same render time. It does NOT fix our real chain
  drift: each continuation gets brighter and less saturated (luma 92 -> 111-115) with or without it. Four clips are
  too short for burn to matter; revisit if a chain of 6+ clips ships. Our continuations run on fl2va; the LoRA was
  trained on ref2va. `F:\Claude-Work\h3-antiburn-20261020\VERDICT.md`.

- **TurboDiffusion I2V (anveshane/Comfyui_turbodiffusion): TESTED 2026-10-22, DEAD END.** rCM-distilled Wan 2.2
  I2V-A14B at 4 steps with SLA attention; node @`ccf900c7` (last commit 2026-02-10), weights 2x 14.53 GB int8 `.pth`.
  Produced **zero frames in three attempts** on vanilla ComfyUI (torch 2.11, 4070 Ti 12 GB). (1) The compiled
  `turbo_diffusion_ops` CUDA kernels do not exist and the repo ships no build script, so the PyTorch int8 fallback
  runs; (2) that fallback dies at sampling step 0 with `mat1 and mat2 must have the same dtype, Float vs BFloat16`
  in `wan2pt2.py:660` — upstream issue #53, open since 2026-10-03, unanswered; (3) the default `comfy_native` offload
  mode segfaults the whole ComfyUI process inside `ops/core.py:501`. Separately, `layerwise_gpu` does not stream: it
  put 13.56 GB on a 12 GB card (`-1.60GB free`) at 640x640/65 frames. Also no `requirements.txt`, no LoRA support
  (#29), and its logger's `✓` raises `UnicodeEncodeError` through ComfyUI's cp1252 log handler and wedges the job
  silently. Same-seed control on our shipped `wan-22-i2v-gguf-q4` card: clean 65-frame clip, **127 s**, 11.58 GB peak,
  loaded partially (5.2 GB resident / 4.1 GB offloaded), 10 GB less download. Revisit only if #53 closes AND a build
  path for the CUDA ops ships AND real layer streaming lands. `F:\Claude-Work\turbodiffusion-test-20261022\VERDICT.md`.
