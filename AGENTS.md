# AGENTS.md

## Cursor Cloud specific instructions

### Overview

**country-slice** is a single-binary Rust desktop application (OpenGL 4.3+, Bevy ECS 0.5, glutin). There are no external services, databases, or containers. Build and run commands are in the `README.md`.

### Build / Run / Test / Lint

| Action | Command |
|--------|---------|
| Build (release) | `cargo build --release` |
| Run | `DISPLAY=:99 cargo run --release` |
| Test | `cargo test` |
| Lint | `cargo clippy` |

### Non-obvious caveats

- **Virtual display required**: The app opens an OpenGL window (1600x1200). In a headless cloud VM, start Xvfb first: `Xvfb :99 -screen 0 1600x1200x24 +extension GLX &` then export `DISPLAY=:99`.
- **System libraries**: Requires `libx11-dev`, `libxi-dev`, `libgl1-mesa-dev`, `libxrandr-dev`, `libxcursor-dev`, `libxinerama-dev`, and `mesa-utils` / `libgl1-mesa-dri` for software OpenGL rendering.
- **OpenGL 4.5 via Mesa**: The cloud VM provides OpenGL 4.5 (Mesa software renderer), which is sufficient for the app's compute shader requirement (4.3+).
- **Pre-existing clippy error**: `cargo clippy` fails with one deny-level lint (`approx_constant` — approximate PI value in existing code). This is a known issue in the codebase and does not affect compilation or runtime.
- **Profiling server**: The app starts a `puffin_http` profiler on port 8585 automatically; this is optional and informational only.
- **Interaction**: Default brush mode is Wall (key `1`). Press `2` for Path mode, `3` for Eraser. Click-and-drag on the terrain to draw.
