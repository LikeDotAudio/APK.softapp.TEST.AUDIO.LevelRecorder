# Development ideas: TEST.AUDIO.LevelRecorder

Ideas that are visible in the code. This is not a plan. Roadmap items live only in the root `roadmap.htm` of the APK.audio monorepo; this code cites none.

## The split from the SPOG meter bench

The README says the app is "decoupled from the monolithic SPOG test bench (`meter-input`)". The idea: one instrument, one repository, one tile, usable inside SPOG or alone. The reference implementation stays in `PODS/POD.THIN/WEB.SPOG/src/editors/meter-input/`.

## What the name asks for

A strip chart needs a level detector, a time-stamped sample store, a time axis and a window control. The page has none of these.

## A shared scaffold

The same drawing script serves several names. The direction it shows: give each tile a working shell first, then replace the simulated branch with the real input and the real arithmetic, repository by repository. The Goniometer, dBFS meter and analog VU siblings have already made that step for audio.

## A declared topic

`display.json` reserves `APK.audio/Test/LevelRecorder`. It points to a bus output that the code does not have yet.
