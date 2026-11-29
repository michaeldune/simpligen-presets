Thanks for 1.95 and 1.96. One thing about the new custom size: it shows on cards whose output size comes from the input picture, so a size typed there does nothing.

Two of yours: FireRed Image Edit 1.1 and the H3-Image Detail Refiner. Their workflows have no width or height placeholder. On our side it's 22 cards: the H3-Image character sheets, five Qwen 2.1 edit tools (cutout, head swap, outfit swap, pose studio, enhance 4MP), the Open and P-H3-Image edit cards, Ming masked edit, SenseNova edit, H3 face refine, two-person swap and VOSR2 x2.

The aspect ratio buttons on these cards already did nothing before 1.96, so it isn't new. But a box where you type the exact size makes it much more likely someone expects it to work.

Is there a way for a pack to say "this card's size comes from the input"? The only lever I found is ui.visibleFields without aspectRatio, and since that's a whitelist I'd rather not use it to hide one control. A flag for it, or the app hiding the size picker when the workflow uses no size placeholder at all, would cover your cards and ours. (The LTX cards use latent_width and latent_height, so those count as size placeholders.)

Also, from now on our new packs declare sizes in each preset block, so the 1.95 short-file check works for them. We're leaving the existing packs alone for now, since each would need a version bump.
