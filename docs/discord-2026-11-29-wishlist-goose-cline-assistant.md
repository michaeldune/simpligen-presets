**Wish: Goose and Cline as Assistant agents**

Both are already on the Connect an agent list, but the Assistant panel (and so the Improve button) only offers Claude Code, Codex, Hermes and Antigravity. Someone who drives SimpliGen from Goose or Cline today has to install and sign in to a second agent just to use Improve. francis ran into exactly that with Goose today.

Both speak ACP themselves, so no adapter is needed, the same as Hermes and Antigravity:
- Goose: `goose acp` (checked on Goose 1.60.2)
- Cline: `cline --acp` (checked on Cline CLI 3.0.76)

A bonus: both can run on any provider, including local models through Ollama or LM Studio, so this would also give the Assistant a fully local option.

One thing I haven't checked: how to switch off their own tools (terminal, files and so on) over ACP, the way the Hermes profile does, so a chat only gets the SimpliGen tools.
