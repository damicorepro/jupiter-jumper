# Jupiter Jumper — Your Beats (v9.0)

The built-in music is **gone**. The game now plays **your beats** — one
looping track per planet, plus a menu track and a boss track. If a file
is missing, that part of the game is simply silent (sound effects and
character voices still work). No replacement music was generated.

## Files to give us

Send one audio file for each of these (any you have — missing ones stay
silent until you send them):

| File name | Plays |
|---|---|
| `menu.mp3` | Menus, shop/store, settings, challenges board |
| `boss.mp3` | Inside boss arenas |
| `planet-pluto.mp3` | Pluto levels 1–10 |
| `planet-neptune.mp3` | Neptune levels 11–20 |
| `planet-uranus.mp3` | Uranus levels 21–30 |
| `planet-saturn.mp3` | Saturn levels 31–40 |
| `planet-jupiter.mp3` | Jupiter levels 41–50 |
| `planet-mars.mp3` | Mars levels 51–60 |
| `planet-earth.mp3` | Earth levels 61–70 |
| `planet-venus.mp3` | Venus levels 71–80 |
| `planet-mercury.mp3` | Mercury levels 81–90 |
| `planet-sun.mp3` | The Sun levels 91–100 |

## Format guidance

- **Format:** MP3 is best (small + plays everywhere). OGG/WAV also work
  if you tell us — the file names above just need to match.
- **Length:** 30 seconds to 2 minutes, made to **loop seamlessly**
  (end flows back into the start — no long silence at either end).
- **Volume:** normal mastered volume; the game plays beats at up to
  80% and has a **Beat volume** slider in Settings (also the `N` key).
- **Size:** keep each file under ~5 MB if you can, so the game loads fast.

## How they get into the game

1. Send Kevin the files (chat upload is fine) and say which planet each
   one is for — or name them exactly as above.
2. They go into a `music/` folder next to the game:
   - **Web/Render:** `music/planet-pluto.mp3` etc. in the repo — live on
     the next deploy.
   - **Windows:** drop them in the `music/` folder in the game folder.
   - **Android:** they get baked into the next APK build.
3. That's it — the game switches tracks automatically per planet,
   menu, and boss fight, and loops your beat.
