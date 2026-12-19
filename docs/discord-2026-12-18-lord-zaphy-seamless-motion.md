Nice work, the fireball looks great. I went through it frame by frame:

**Motion:** no jumps. Inside each shot the movement runs straight through, with no freezes, skips or sudden colour shifts. If any of your joins sit in the middle of a shot, I can't find them.

**The cuts:** this is the one thing to fix. At all 7 camera cuts, the 60 fps step blended the old shot into the new one, so there are 2-3 smeared frames (her face melts into the next picture). At full speed it can show as a quick flicker. They're at about 2.85, 6.60, 12.02, 14.80, 16.05, 21.93 and 25.27 seconds. Pause there and step one frame at a time to see it.

**To fix it:** do the 60 fps step on each shot separately, then join the shots in DaVinci. The interpolation then never sees two different shots at once. For a quick patch on this version, cut out the smeared frames and hold the clean frame next to them to fill the gap.

**Sound:** there's a short dip at about 16.1 seconds. The fire sound drops almost to silence for a fraction of a second, then comes back. A short audio crossfade over that cut should hide it.
