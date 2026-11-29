Yes, 0.13.0 has them, and the problem is on the Goose side. I started `@simpligen/mcp@0.13.0` on Windows the way Goose does (`cmd /c npx`) and it lists 96 tools, including get_app_context, get_prompt_guide and fill_generate_form. That's also why the generate description mentions get_prompt_guide: it's in the same package.

Goose can be told to load only some of an extension's tools, with an `available_tools` line. I added this to my own Goose config:
```
available_tools: [generate, wait_for_result, get_result_image]
```
and Goose then listed exactly your three tools and nothing else. So my guess is your config has that line, maybe from when the extension was first set up.

To fix it:
1. Quit Goose and make a copy of `%APPDATA%\Block\goose\config\config.yaml` (Goose rewrites the file if it can't read it).
2. In the `simpligen:` block, delete the `available_tools` line, or make it `available_tools: []` (empty means all tools).
3. Start Goose again and ask it to list the simpligen tools.

If there's no such line: in Goose's tool permissions (the mode toggle or Settings), open simpligen and check that none of its tools is set to "Never allow".

Pinning `@0.13.0` is fine. The plain `@simpligen/mcp` is fine too, as long as Goose is fully restarted after an update.
