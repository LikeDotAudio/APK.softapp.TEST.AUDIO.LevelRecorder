# Manual: Audio Level Strip Chart Recorder

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

WARNING: This page is a scaffold. It does not measure a signal. Do not use it for a decision about a signal.

The launcher text says that the page will plot audio dBFS levels against time over adjustable time windows.
The code does not do this yet. It draws an animation from the clock.
It does not read audio. It does not keep a history. It has no time window control.

## Before you start

- Use a current browser.
- No microphone, camera, file or server is necessary.

## Start

1. Open `index.html` from a web server.
2. On a portal, open `/APK:Softapps/TEST/TEST.AUDIO.LevelRecorder/index.html`.

The page starts the animation immediately.

## The screen

![The page as it opens](../%F0%9F%93%B8Shots/page.png)

The picture shows the real page in headless Chrome. The trace is the animation, not a measurement.

| Part | What you see |
|---|---|
| Title bar | Icon, name, group badge and the word `INIT · STANDBY` |
| **▶ Generator** | Stops and starts the animation |
| **⧉ Media Capture** | Does nothing. No code is connected to it |
| **↺ Reset** | Does nothing. No code is connected to it |
| Drawing area | A grid of five rows and a single sine-shaped line that moves |
| RATE | Screen redraws for each second |
| STATUS | Always `ACTIVE`, also when the animation is stopped |
| TOPIC | A topic name. The page does not publish to it |

## Operate

1. Press **▶ Generator** to stop the animation. The status word becomes `PAUSED`.
2. Press **▶ Generator** again. The status word becomes `STREAMING`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The trace does not follow your signal | The page reads no signal | Use a tool that reads the signal |
| **Media Capture** does not ask for permission | The button has no handler | None. This is the present state of the code |
| `STATUS` stays `ACTIVE` | The code never changes this field | Read the status word at the top right |
| The drawing area is empty | JavaScript did not run | Serve the folder over HTTP, then reload. `js/app.js` is a module |

## Limits

- No measurement of any kind.
- No data goes to the message bus or to a server.
- The page keeps no setting.
