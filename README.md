# foam

A small, deliberately unproductive breathing game by the sea. You breathe with the waves until you slow down enough to become the water.

By Amina, [amina-io.com](https://amina-io.com).

## Play

Live at https://amina-io.github.io/foam/ (deployed by the Pages workflow on every push to main).

To run it locally, serve the folder and open it:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Audio has to be served over HTTP; opening `index.html` straight from disk won't play the music.

## What's inside

- `index.html` contains the whole game. That covers the WebGL shoreline shader, the breath engine, English and Japanese text, and sound.
- `audio/nova.mp3` and `audio/sheep.mp3` are the music. Nova plays for Rise, Release and Tsunami. SHEEP plays for Sleep, Reset and Deep dive.

## Sound

Tap **Sound** (next to About, or during a session) to choose how the sea sounds:

- **Shoreline** (default): each wave rolls in as you breathe in and draws back as you breathe out.
- **Open sea**: waves keep their own time, and only the tide leans faintly with the breath.
- **Shore and glass**: Shoreline plus a soft glass tone that swells with each breath.
- **Original**: the first sound design, kept for comparison.

Ocean, Music and Breath cues each have their own slider, and Silent turns everything off. Settings are remembered on the device.

## Tides

| Tide | Technique |
| --- | --- |
| Rise | Balanced 4-4 breathing, then Wim Hof-style rounds |
| Release | Cyclic sighing (the physiological sigh), then connected breathing |
| Sleep | Resonance breathing at 6 a minute, then 4-7-8 |
| Reset | Physiological sighs, then resonance breathing |
| Tsunami (hidden) | Wim Hof-style breathing with breath retention |
| Deep dive (hidden) | Free-diving-style breath holds |

The hidden tides unlock once all four core tides are finished.

Breath timings are prototype placeholders. This is not medical advice.

## Testing switches

Add these to the URL when testing:

- `?night=1` or `?night=0` forces night or day. By default the sky follows local time, with night from 8 pm to 6 am.
- `?unlock=1` shows the hidden tides.
- `?grow=0` to `?grow=3` sets how much of the sea has grown in. That's the glowing foam, then the lighthouse, then manta rays.

In the browser console, `__nagi.TEST.ts = 40` speeds time up and `__nagi.TEST.auto = true` presses along with the breath.

## Shared breath counter

The opening screen's total of everyone's breaths uses the Claude Artifacts database. It only works when the page runs as a Claude artifact, and it hides itself anywhere else.
