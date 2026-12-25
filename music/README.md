# Jupiter Jumper — Your Beats (v9.2)

**Your new beat is in, edited your way.** Damien's `New_Project__1.wav`
(28s) replaced the old beat. It was trimmed to a clean ~24-second loop
(silence at the start/end removed, click-free fades, loudness balanced
under voices/SFX) and edited:

## Per-planet octave edits

Each planet plays your beat at a different pitch — dark and low on
Pluto, rising brighter toward the Sun (tempo preserved):

| Planet | File | Pitch edit |
|---|---|---|
| Pluto | `planet-pluto.mp3` | -12 semitones (full octave down) |
| Neptune | `planet-neptune.mp3` | -10 |
| Uranus | `planet-uranus.mp3` | -8 |
| Saturn | `planet-saturn.mp3` | -6 |
| Jupiter | `planet-jupiter.mp3` | -4 |
| Mars | `planet-mars.mp3` | -2 |
| Earth | `planet-earth.mp3` | original pitch |
| Venus | `planet-venus.mp3` | +2 |
| Mercury | `planet-mercury.mp3` | +4 |
| The Sun | `planet-sun.mp3` | +6 |

## Boss + menu

- **`boss.mp3`** — your beat **one octave down into deep bass**
  (-12 semitones + bass boost) with **faster tempo baked in (1.18x)**.
  Plays in every boss arena.
- **`menu.mp3`** — relaxed edit (-2 semitones, slightly slower).
- **`beat.mp3`** — base version, used as fallback.

## Adaptive tempo still applies on top

- Just walking: **0.85x** · enemies near: **1.0x** · combat: **1.08x**
- Close to dead: **1.24x to 1.42x** · boss arenas: **1.16x** extra
- Smooth ramps, pitch preserved, ducks while characters talk.
- Beat volume in Settings or the `N` key.

## Replacing beats later

Send Kevin a new file and say what it's for (boss / menu / a planet /
all planets). It replaces the matching file in `music/` — web/Render on
next deploy, Windows in the game folder, Android baked into the APK.
MP3/WAV/OGG all fine; a clean loop, 8s-2min, normal mastered volume.
