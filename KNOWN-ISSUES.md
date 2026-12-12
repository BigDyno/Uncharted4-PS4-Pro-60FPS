# Known issues

## Camera-dependent black terrain shadows

**Status:** Open; root cause unconfirmed.

Irregular black shadow patches can appear near rocks and terrain as the camera moves. Observed on a physical PS4 Pro with CUSA00341 update 01.33.

| Test | Result |
| --- | --- |
| 1080p checkerboard + unlocked FPS + forced triple buffering | Artifact present |
| Checkerboard + unlocked FPS without buffering override (v2.1 diagnostic) | Artifact present |
| Checkerboard without FPS or buffering overrides | Artifact present |
| Manual checkerboard selection through developer menu | Artifact present |
| Native Base Mode + unlocked FPS | Artifact absent in tested area |
| Higher checkerboard resolution through developer menu | Game crashed |

The observations strongly implicate the checkerboard configuration rather than the FPS unlock or automatic mode selector alone. Ambient occlusion, checkerboard depth-buffer sampling and temporal shadow reconstruction remain hypotheses, not established causes.

**Workaround:** Use the included Base Mode fallback if the artifacts are distracting; performance will be lower.

Changing experimental developer graphics settings during gameplay has also caused crashes.

## Performance drops

Busy scenes can fall below the 60 FPS target. Precise minimum FPS, frame-time distributions and comprehensive chapter benchmarks have not been recorded.

## Compatibility

Other title IDs, updates, consoles and multiplayer are untested. No PS5 or base PS4 compatibility is claimed.
