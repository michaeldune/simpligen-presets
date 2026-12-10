I tracked this down and reproduced it on my own machine on 1.97.3. It is not the tool schemas and it is not the read_file rule. It is how Antigravity loads the panel's tools.

When the Assistant panel runs on Antigravity, Antigravity gives its model only 87 of SimpliGen's 96 tools. The nine it leaves out are the nine with the largest definitions:

`update_clip`, `generate`, `create_character`, `compose_recipe`, `validate_recipe`, `apply_film_plan`, `add_text`, `add_image`, `import_clip`

So the Assistant is right when it says update_clip is not in its list. That matches what you saw: add_clip, move_clip, trim_clip and set_cast_member are there, and update_clip, generate, create_character and compose_recipe are not.

Why your desktop Antigravity works: there it loads MCP tools "lazy". It keeps only the names, reads `update_clip.json` when it needs the tool, then calls it. That is the "Analyzed update_clip.json" step you saw. In the panel it loads every tool in full instead, and the biggest ones are dropped without a word.

On the two theories:
- Schemas: move_clip, add_clip and trim_clip use the same $ref, anyOf and type arrays as update_clip, and they load fine. Changing the schemas would not bring it back.
- settings.json: SimpliGen rewrites that file every time a chat starts, so an edit there will not stick. I would leave it alone.

What works today:
- Switch the Assistant panel to Codex, which your diagnostics show signed in. I tested it on 1.97.3: it made a film, added a clip and changed the clip's shot with update_clip, and the edit was saved. Claude Code listed all of those tools too, but yours is not signed in and I have not run an edit through it.
- Or keep doing clip edits from your outside Antigravity over MCP, as you already found.

One question: when it worked in the panel earlier, do you remember which agent the panel was on?
