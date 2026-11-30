Apple_Ryan asked for the new Kandinsky upscalers (ImageSR 2.0 and 6.0 VSR 2.0, both MIT) next to RTX and SeedVR2. Before we build anything: neither of Kandinsky's own node packs installs through the extension installer.

Video (kandinskylab/kandinsky-video-sr, registry kandinsky6-sr 0.1.3): the node is in comfyui/, but tests/ has an __init__.py too, so flattenNestedExtension sees two candidates and leaves it. The registry zip is already flat. It also wants the Diffusers bundle layout under diffusion_models, with the JSON configs next to the weights.

Image (kandinskylab/kandinsky-image-sr, registry kandinsky-imagesr 0.1.0, out today): the git checkout imports its runtime from src/ and lists it only in pyproject.toml, so only the registry zip bundles it. Its dependencies need transformers 5.20+, huggingface-hub 1.32+ and diffusers 0.41+, and the engine's pip-constraints cap those below 5, 1 and 0.40. Its loader also takes a Hugging Face id or an absolute path, so it would download to the HF cache by itself.

There is a community option: PedroMarinhoDev/ComfyUI-KandinskySR (GPL-3, from 26 Nov). It runs both models natively on ComfyUI's memory management, has nothing to pip install, clones flat, and loads single-file repacks of the MIT weights from his HF repo. Video x2, x2.25 and x4, image x2 and x4. What it lacks is the image x1 clean-up.

Two questions:
1. Would you rather do these as official packs beside RTX and SeedVR2, or should we build a community pack on Pedro's node?
2. Would installing a node from the Comfy registry, or a pack naming the subfolder, be something you'd add to the installer?

Apple_Ryan also asks for a per-clip upscale in the Video Studio timeline, which is on your side.
