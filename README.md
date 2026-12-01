# EDU-450 rotor animation: native editor evidence

Source: elodin-sys/elodin main 7034a4d plus avahsueh1/elodin branch codex/drone-spinning-rotors, commit f9c7f2731660f839d3d6fa30e49fbadfd8dbbd21.

These are native screenshots from the source-built Elodin editor. The same close-up schematic and selected simulation time are used. RPM is simulated. No flight physics is changed.

- before.png: original fixed propellers at 12.123 s.
- after-12.123.png: animated propellers at 12.123 s.
- after-12.124.png: animated propellers 1 ms later, within the same 10 ms telemetry interval. The body pose stays held while rotor phase interpolates.

Validation: 64 impeller-bevy Rust tests, strict clippy, 11 Python tests, and matched 30-second original/candidate simulations for both EDU-450 and Talon. All 10 compared flight signals have maximum absolute difference 0.0.

This branch contains review images only and is not part of the feature PR diff. Implemented and tested with Codex assistance.
