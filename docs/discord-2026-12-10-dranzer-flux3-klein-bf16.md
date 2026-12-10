Sorry this sat so long. Your logs show exactly where it breaks, and you're right about the cause.

All five failures are **FLUX 3 Image Klein Edit**, and every time it dies in the same step: the **prompt upsampler**, the extra 9B text model (`qwen3.5_9b_flux3_prompt_upsampler_w4a8`) that rewrites your prompt before the picture starts. Part of it runs in BF16, and the RTX 2080 Ti (like every card before the RTX 30 series) has no BF16, so the attention step gets mixed number types and stops. Everything else you ran in those sessions finished fine, including Flux 2 Klein right after.

What to do:
1. Update SimpliGen and the FLUX 3 Image Klein pack in the Preset Store (your logs show app 1.84.0 and pack 1.12.0).
2. In the current pack the Klein presets have an on/off setting for the prompt upsampler (its note says it loads a 6.7 GB model of its own). Switch it **off** and generate again. The image model itself is int8 and should run on your card.
3. With it off, write the full prompt yourself: framing, subject, background, lighting, and for Edit, the finished image with your change folded in. Short prompts come out more generic without the upsampler.

If it still fails with the upsampler off, send a fresh diagnostics export from Settings and I'll look at the new logs.

Until then, Flux 2 Klein ran without problems on your card, so it's a safe fallback.
