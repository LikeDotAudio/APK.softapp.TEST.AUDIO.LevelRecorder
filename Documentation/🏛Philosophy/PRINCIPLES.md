# Principles: Audio Level Strip Chart Recorder

## Kept by the code

- **Autonomous.** One page and one script, no framework, no dependency, no network request (`index.html`, `js/app.js`).
- **The house dark look.** Colours are CSS variables in the page (`index.html`, `:root`).
- **Declared, not discovered.** `display.json` is the launcher tile.

## Stated before, not kept yet

The earlier page said "all measurements derive from true frame pixels and audio PCM buffers". This repository has no measurement: the trace comes from `Math.sin` of the frame time (`js/app.js:52-161`).

The house rule in the APK.audio monorepo is that an unproven value must look unproven. This page does not mark its animation as simulated. The title bar says `INIT · STANDBY` and the footer says `STATUS: ACTIVE` (`index.html:108`, `:123`).
