Hi francis, here's how the two buttons next to Subject & Action work:

**Guide** opens the prompt guide for the selected model (how it reads a prompt, structure, length, examples). It is only a page to read and needs no agent.

**Improve** hands your text to the SimpliGen Assistant (the chat panel), which reads that same guide, rewrites your prompt and puts it back in Subject & Action. Undo restores yours. If no Assistant agent is set up, it sends you to Settings instead.

You're right that SimpliGen has no AI model of its own: the Assistant borrows one of four agents, Claude Code, Codex, Hermes or Antigravity. But you don't have to set it up outside: Settings > Assistant agents installs and signs in the one you pick, and after that everything stays inside SimpliGen. Antigravity is free with a personal Google account. Goose is not on that list, so the button cannot call it. I'll pass the request on.

**If you'd rather stay with Goose (no copy and paste):** your connector already has the tools. `get_app_context` reads the screen, `get_prompt_guide` gives the model's guide, and `fill_generate_form` with `keepForm: true` puts the new prompt back, keeps your other settings and does not generate. In Goose, type:
> Improve the prompt on my SimpliGen Generate screen. Read it with get_app_context, follow get_prompt_guide for that preset, then put the result back with fill_generate_form and keepForm true. Do not generate.

I tried exactly that with Goose 1.60.2 here: the new prompt landed in Subject & Action, and the reference picture, duration and ratio stayed as they were.

If Goose says it has no get_app_context: update SimpliGen to 1.96.1, then fully quit and reopen Goose so it loads the newest @simpligen/mcp (0.13.0).
