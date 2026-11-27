# Porting Plan

## Phase 0 — Feasibility (current)

- Identify the exact POSTAL 2 release/build and engine lineage using trustworthy public sources.
- Determine whether source code or a supported SDK is publicly and lawfully available.
- Identify whether a native port, an engine-level port, or a compatibility runtime is technically plausible.
- Document Android CPU architecture, graphics API, audio, input, storage, and memory requirements.

**Exit criteria:** a sourced feasibility report with explicit unknowns and a recommended path. No APK claims.

## Phase 1 — Minimal technical prototype

Only after Phase 0 establishes a plausible path:

- Create a minimal Android project and build environment.
- Validate the required graphics and input path with an original test scene.
- Validate audio and filesystem access independently.
- Capture logs and performance on a real Android device.

**Exit criteria:** reproducible prototype build and documented device test.

## Phase 2 — Compatibility investigation

- Map engine/platform APIs and dependencies.
- Determine how user-provided, legally obtained game data could be located without distributing it.
- Implement compatibility components incrementally, using original code and permitted interfaces.
- Track unsupported features and performance limitations.

## Phase 3 — Integration and testing

- Add automated checks where possible.
- Test launch, rendering, input, audio, save/load, and stability separately.
- Record Android versions and device specifications.
- Do not distribute copyrighted game data or imply official endorsement.

## Risks

- Engine source or SDK may not be available.
- The original game may depend on Windows-specific APIs and legacy graphics/audio components.
- A compatibility layer may be substantially more practical than a native port, but could still be difficult on Android.
- Performance and input translation may be limiting on mobile devices.
