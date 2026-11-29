Hi! First, you don't need a different prompt field: the box under "Plan" is the prompt. The Studio wraps what you type into the format H3 was trained on, and "Ce que le modèle reçoit" just shows you that wrapped version. Yours is built correctly.

I tested your exact prompt on the same card (Singularity v2 Reference to Video, 8 s), twice in French and twice translated to English, using pictures of Léo and the bedroom from your screenshot. In all four clips Léo turns off the lamp and pulls up the blanket, and nobody speaks: just quiet room sound. So the text in your screenshot does not make H3 read aloud on my machine, and the cause must be something I can't see from the screenshot.

Can you send me:
1. the clip itself (or a short screen recording of it with sound), so I can hear what it says;
2. the resolution and duration you used;
3. a screenshot of the Léo and bedroom pictures in your cast.

Two small fixes worth making anyway:
- Léo's cast card tells the model he is "a man". Change his description to "a little boy".
- In the film's style, "Respecter les références de Léo, Pip et de la chambre" is an instruction to the model rather than something on screen. Describing only what we see is safer: "Family 3D animation, expressive acting, soft night lighting".
