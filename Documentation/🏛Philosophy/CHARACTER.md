# Character: TEST.AUDIO.LevelRecorder

This is a scaffold that wears the finished instrument's name. It cares, for now, about looking and launching like its place in the test bench: tile, title, grid, dark ground, one yellow button.

## Voice

- The script header: "Standalone real-time canvas renderer conforming to APK Softapps SDK." (`js/app.js:2`)
- Its own honest comment at the drawing code: "Signal Simulation / Visualization" (`js/app.js:51`)
- The status word it boots with: `INIT · STANDBY` (`index.html:108`)

## Odd choices

- One file draws for many instruments. `js/app.js` carries branches for parades, polar displays, needle meters and bar meters, and a constant picks one (`js/app.js:54`). The seven other-named scaffolds in the TEST family differ only in that constant, the titles and the tile. This one uses the waveform branch (`js/app.js:149`).
- The buttons for media capture and reset are drawn before there is code behind them.

## Scars

The git history holds two commits: the initial scaffold and one "push outstanding work". No bug fix is recorded, so there is no scar to tell yet.
