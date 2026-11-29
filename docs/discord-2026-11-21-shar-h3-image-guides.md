Shar, a question about the new Improve button and our H3-Image presets.

16 of our presets have no promptFamily on purpose, so Improve gives them the generic guide. When we built them, the minimax-h3-image and minimax-h3-image-edit guides described your Image Studio wrapper, not a plain prompt, so we left them off. Now that every user can press Improve, I'd rather ask than guess. They split into two groups:

1. 6 presets run their own prompt writer inside the graph (TextGenerateV2 expands the user's text before the model sees it): H3-Image Open t2i, t2i 16 MP, Edit and Edit 16 MP, and P-H3-Image t2i and Edit. Improve would rewrite a prompt that the graph then rewrites again. Should these get minimax-h3-image / minimax-h3-image-edit, stay generic, or get no-prompt so Improve leaves them alone?

2. 10 character sheet presets (the 9 in H3-Image Character Sheets, plus Character Sheet in H3-Image Open) have no writer. The user only describes the character, and the graph adds that text to a fixed layout block (views, poses, background). A rewrite that adds camera, lighting or composition would fight the layout. Is there a guide that fits "describe a character for a sheet", or should these stay generic?

If you'd rather have a dedicated guide for either group, I can draft one like the five I sent before.
