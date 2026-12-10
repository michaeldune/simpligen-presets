For the devs, so this does not need finding twice:

- Seen with the Antigravity panel agent on SimpliGen 1.97.0 and 1.97.3, agy 1.5.20, Gemini 4 Neon (High). Claude Code in the panel on the same 1.97.3 has all the tools, and Codex 0.166.0 reaches them through its exec tool (a real update_clip call worked).
- Where to look: the panel's Antigravity home, `antigravity-home\.gemini\antigravity-cli\conversations\<chat id>.db`. The stored system prompt has an `<mcp_servers>` block. It lists 87 tools under Eager, has no Lazy list, and leaves out the nine above.
- The nine are every tool whose definition is 1.8 KB or more. The largest one kept is 1.6 KB. All 96 together are about 86 KB, and about 60 KB get through.
- agy's own docs describe a "customization budget" shared by skills, workflows, subagents and MCP tools. I could not tell whether the cut is per tool or on the total.
- No schema file fails: all 96 are written to `antigravity-cli\mcp\simpligen_assistant\`, update_clip.json included.
