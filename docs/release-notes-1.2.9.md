# Meteor Blitz 1.2.9

- **Full `Gas Physics` GPU fluid simulation now playable in the browser (WebGL / WASM):** Implemented a zero-extension WebGL 1 `RGBA8` toroidal Navier-Stokes fluid solver (`128×128` velocity with exact `128/255` zero bias, 16-bit `(R, G)` packed curl/divergence/Jacobi pressure, and `512×512` clamped MacCormack HDR dye) in `src/gpu_fluid.rs` and `src/gfx.rs`.
- **Enabled by default on the website:** `Options > Particle style` now exposes all three modes (`Classic` / `Physics` / `Gas Physics`) on web and desktop, with `Gas Physics` active out of the box when playing in the browser.
