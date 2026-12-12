# Changelog

## v2.0 — Checkerboard Performance Edition

- Automatically select the existing 1080p checkerboard rendering mode.
- Retain frame-lock and triple-buffering overrides.
- Include a checkerboard-only diagnostic, native Base Mode fallback and FPS-only rendering-mode diagnostic.
- Remove unsuccessful custom-resolution and half-resolution experiments.
- Physical PS4 Pro testing: smooth gameplay near 60 FPS reported, with occasional busy-scene slowdowns and camera-dependent terrain shadow artifacts.

The public standalone XML preserves the four custom v2.0 presets and their memory writes. Metadata is updated for publication; unrelated upstream patches are omitted.

## Development history (not distributed)

| Version | Approach | Observed result |
| --- | --- | --- |
| v1.0 | Frame-lock and buffering changes | Variable FPS |
| v1.1 | Direct resolution-table overrides | Launch crash |
| v1.2 | Separate diagnostics | Diagnostic baseline |
| v1.3 | Base Mode selector | Improved performance |
| v1.4 | Forced 720p dimensions | Black screen |
| v1.5–1.6 | Half-resolution and buffering diagnostics | Improved performance, flashing, ghosting and pixel boxes |
| v1.7 | Custom Native mode | 1080p control worked; 720p stalled |
| v1.8–1.9 | 900p setting and dimension candidates | Stable launch; actual lower resolution not established |
| v2.0 | 1080p checkerboard | Best observed performance; selected release baseline |

Later v2.1 buffering diagnostics did not resolve the shadow issue. Higher checkerboard resolution testing crashed. Development returned to v2.0.
