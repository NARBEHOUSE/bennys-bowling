# Benny’s Bowling — Accessible Edition

A community modification of the original “Benny’s Bowling” by iliagrigorevdev, created to support players with severe mobility disabilities through single‑switch controls, clear visuals, and speech feedback. These small games can make a mega difference in someone’s life. We deeply appreciate the work done on the physics engine and other open‑source components that made this possible.

- Original project: https://github.com/iliagrigorevdev/bowling/
- Accessible Edition by NARBE LLC
- Modified: October 2025
- License: GNU GPLv3 (see LICENSE)
- Dedicated to @BEAMINBENNY

## What’s new in this Accessible Edition
- In Hub Settings, choose your Scan and Select buttons and whether actions happen on press or release. Space and Enter are the defaults.
- Scan to **Bowling ball** or **Pause** and use Select to choose. With Auto Scan, the highlight moves for you.
- Use Select to lock the ball position and again to lock the angle. With hold shortcuts and two switches, hold Scan to move or aim. In tap play or Auto Scan, watch the sweep. Step-by-step controls let you adjust the aim yourself.
- Choose **Bowl**, **Pause** or **Re-aim**. With hold shortcuts, hold Select on Bowl and release to throw. With tap controls, select Bowl to start charging, then use Select again to throw. Power starts at zero, rises to full, waits there for a second, then falls to zero and repeats. For smaller adjustments, turn on step-by-step aiming and charging in the Hub.
- Text‑to‑Speech: English voices only (up to 8). Speaks menu focus, settings changes (ball style, alley theme), outcomes (“Strike!”), frame announcements, and final score. TTS cancels prior utterances to stay clear.
- You can pause before selecting the ball or after locking your aim. Continue returns you to a locked aim without throwing. You can also click or tap Pause. The pause menu offers Continue, Settings, Main Menu and Help.
- 1–4 Players: hot‑seat on the centre lane. Each player picks a ball colour and keeps their own scoresheet; the game names whose turn it is, skips finished players, and ranks everyone at the end. Keyboard scanning works on menus.
- Visuals: retro green/black UI; high‑contrast focus highlight; strike celebration banner.
- Themes: 10 alley themes with animated walls/backdrops and cohesive lighting; alley tint adapts to theme.
- Environment: gutter‑aware floor (center + recessed gutters), aligned side/back walls and scenic backdrop; original alley mesh hidden.
- Pins readability: pins stay bright white with very subtle lighting effects.
- Audio:
  - Ambient background playback is disabled; the unused recording is no longer shipped.
  - Rolling SFX on throw: sound/rolling‑ball.wav, looped for the length of the roll and tracking the ball's speed, at 70% volume so it sits under the pin hits.
  - Aim cues (Settings → Aim Sound): soft sine blips that speed up, rise in pitch and pan towards centre as the aim converges, with a chime the moment the line will strike a pin. Tracks the pins still standing, so on a spare it rewards aiming at what's left rather than at the centre of the lane.
  - Charge cues (Settings → Charge Sound): a rising five‑note ladder, one note per 20% of power, plus a repeating chirp at full charge.
  - Per‑pin drop SFX: sound/single‑pin.mp3.
  - Music toggle uses music/music (1).mp3; respects Settings → Music.

## Run locally
Serve the folder over HTTP (some browsers restrict local file access):

```powershell
python -m http.server 8000
```

Open http://localhost:8000/ in your browser.

Ensure the following files exist:
- `music/music (1).mp3`
- `sound/rolling-ball.wav`
- `sound/single-pin.mp3`

## Accessibility notes
- One‑switch navigation across menus and pause.
- TTS limited to English voices; announces key actions and outcomes.
- High‑contrast focus styling and larger aiming guide.

## Credits and thanks
- Original author: iliagrigorevdev (see upstream repository above).
- Thanks to the authors and maintainers of the physics engine and rendering libraries used by this project.
- Sounds/music per file names in `sound/` and `music/` folders.
- Dedicated to @BEAMINBENNY.

## License
This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License v3. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; see LICENSE for details.

© 2025 NARBE LLC — Modifications  
© Original authors (see upstream repository)
