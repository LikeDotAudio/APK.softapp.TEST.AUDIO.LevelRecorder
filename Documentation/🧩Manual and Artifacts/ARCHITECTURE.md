# Architecture: Audio Level Strip Chart Recorder

One static page. No build step, no server part, no dependency.

| Part | File | Holds |
|---|---|---|
| Tile | `display.json` | name, group, path, declared topic |
| Page | `index.html` | header, toolbar, canvas, footer, inline CSS |
| Script | `js/app.js` | canvas sizing, frame loop, drawing, play and pause |
| Test | `test/smoke.test.mjs` | manifest and file presence |

## Flow

1. `resize()` sets the canvas to the container size times the device pixel ratio (`js/app.js:14-20`).
2. `render(time)` runs for each animation frame (`js/app.js:23`). It counts frames, clears, draws the grid, then draws the waveform branch (`js/app.js:149`).
3. **▶ Generator** clears the `running` flag; the pending frame returns and the loop ends. A second press starts it again (`js/app.js:168-172`).

There is no input stage: no `AudioContext`, no `getUserMedia`, no video element, no bus. The earlier architecture page named WebGL, WebAudio and MediaStream; the code has none of them.
