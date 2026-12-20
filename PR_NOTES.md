## Summary
Live preview (hub_live) clicked/popped while playing. `syncAudio` in `ui/review/live.js` seeked the audio element whenever it was more than 0.2 s from the page clock. A seek makes the element rebuffer, so the sound fell behind again within the 0.5 s check interval and was seeked again: a self-sustaining loop of ~2 seeks per second. Drift is now corrected with a small `playbackRate` nudge (max ±4 %, pitch preserved, 0.03 s dead band) and only a gap over 1 s is jumped.

## Manual testing
1. Restart VideoHub (pick up the change; the UI is served from the repo).
2. `hub_live` the breezetest film, press play and listen for ~30 s: no ticks.
3. Scrub and pause/play still work; a seek by the user still lands on the right moment.
Headless Chrome harness (30 s playback of mix.wav): old code 60 audio seeks, 60 `waiting` events; new code 1 seek (the start), 1 `waiting`, 0.03 s final drift.

## Automated checks
- `node --test ui/review/live.test.js`: 13 pass (new test: rate steering, no seek, one jump over 1 s).
- `npm test`: 362 pass, 4 fail, unrelated to this change (missing `zod` in this fresh worktree's node_modules and installer/upload tests).
- `node --check ui/review/live.js`.
