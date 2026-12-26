# YaJarvis 0.11.7 + Lite 2 Music RGB + Screen Editor

This source tree is based on the attached YaJarvis 0.11.7 sources. The version in
`jarvis/Cargo.toml` remains `0.11.7`.

## Included changes

- Lite 2 screen editor with one physical-channel map shared by the UI and Rust runtime (`config/lite2-segment-map.json`).
- Per-frame duration support (`frame_durations_ms`, 17–1000 ms); legacy FPS and fixed-duration animation files remain readable.
- Loading an existing system event edits that event in place. Lite 2 events are persisted separately in `lite2-display-animations`; old common display events are copied forward on first access, without deleting their originals.
- Plugin screen API protected by `permissions: ["display"]`; Lua exposes `jarvis.display.play/show/stop`, Rust API v2 exposes `display.*` requests.
- Lite 2 Plum RGB ring music output using the verified three RGB ring groups, with ownership/handoff checks that avoid clock and mute LEDs.

## Checks performed

- `displayLite2.test.js`: 6/6 tests passed with Node.
- `config/lite2-segment-map.json`: parsed successfully.
- `git diff --check`: clean; no patch reject/original files or merge-conflict markers remain.
- Rust unit tests and Svelte/Vite production build were not run in this environment (Cargo/Rust are unavailable; local Node is 22.16.0 while this project requires `^22.17.0 || >=24`).

## ARM64 build in WSL

Use Node.js 22.17+ or 24+, plus the Rust toolchain and the target:

```bash
npm ci
rustup target add aarch64-unknown-linux-musl
bash scripts/rs-build.sh
```

The script builds the panel and the ARM64 Rust binary at `build/jarvis-arm64`.
