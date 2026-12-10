It is not a you thing. Nothing in your setup causes it, and there is nothing for you to configure. It is a mismatch between how Antigravity loads tools in the panel and how big SimpliGen's tool list has become. Either side could fix it, and yes, SimpliGen can do it from its end. The notes above are there for the devs.

Two small corrections to what Antigravity told you, so the wrong thing does not get fixed:

- I did not find an "87-tool cap". 87 is just what was left. The cut follows size, not count: the nine missing tools are exactly the nine with the largest definitions. So merging the 96 tools into 25 or 30 bigger ones only helps if each merged definition stays small. Trimming the nine big definitions may be the shorter road.
- I tested Codex on update_clip and a handful of other tools, and asked Claude Code about five. That is enough to say clip edits work there. I did not check all 96 on either.

On timing: my own machine had the same nine tools missing on 1.97.0, a few days before 1.97.3 came out. So I do not think 1.97.3 broke it. Antigravity's command-line tool updates itself, so an update on that side may be what changed for you. I cannot tell from here.

For now, Codex in the panel is the one to try. I do not pay for Codex either and it worked for me, and your diagnostics showed it already signed in. If it does not, keep doing the clip edits from desktop Antigravity the way you found.
