# sunrise-2027

A short New Year piece where every pixel of the frame is a character.

The scene is drawn only out of text. Brightness picks the glyph from a phrase, so the sky spells the phrase and the year spells the year. The zero of the year is the sun itself: it sets, night comes, then it rises back into the zero slot and the day spreads out from it. A small code panel at the bottom scrolls through the Python that would render it, with the line that is "running" highlighted.

Live: https://dakkarri.github.io/sunrise-2027/
Preview video: [preview.mp4](preview.mp4)

## Run it

Open `index.html` in a browser. No build, no dependencies, one file.
Add `?t=6.0` to the URL to freeze one frame (handy for stills).

## Change it

Everything editable is the `CFG` block at the top of the `<script>`:

```js
const CFG = {
  handle: 'ziad',              // name shown in the code panel header
  file: 'sunrise.py',          // file name shown next to it
  from: '2026',                // year it starts on
  to: '2027',                  // year it changes to
  headline: 'happy new year',  // the line above the digits
  message: 'a new light a new light ...', // the phrase the sky is made of
  duration: 11.0               // loop length in seconds
};
```

- The phrase is the texture: it is repeated and read out by brightness, so a short phrase with one space reads best.
- The year must be four characters; the sun always sits in the `0` slot.
- Timing lives in `sunH()`, `dayAt()` and `revealAt()` if you want a longer or slower day.

## Notes

- Silent by design. Add the music in Instagram/CapCut when posting.
- Made with canvas 2D and plain JavaScript. Rendering is roughly 9,700 glyphs a frame at 30fps.
