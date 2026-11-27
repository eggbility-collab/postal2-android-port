# POSTAL 2 Android Compatibility Research

An independent, community-oriented research workspace exploring whether a lawful Android compatibility runtime or porting path is feasible for POSTAL 2.

> **Status: research only.** This repository does not contain POSTAL 2 source code, game assets, executable files, extracted data, or proprietary materials. You must own a legitimate copy of the game and supply any required files yourself, where permitted.

## Goal

Investigate the technical feasibility of running the original game on Android, identify the engine/runtime and platform constraints, and build only original compatibility tooling and documentation.

## Important distinction

This is not a ground-up recreation and is not yet a working port. A native Android APK cannot be produced merely by wrapping the Windows executable. The first milestone is to establish the original game's engine/version, available lawful source or SDK access, dependencies, and rendering/input/audio requirements.

## Start here

- [Porting plan](docs/PORTING_PLAN.md)
- [Claude project instructions](CLAUDE.md)
- [Legal and asset policy](docs/LEGAL_AND_ASSET_POLICY.md)

## Development principles

- Prefer verifiable upstream documentation and reproducible experiments.
- Do not commit proprietary game files, copyrighted assets, keys, or user data.
- Keep the original game files outside this repository.
- Record device, Android version, logs, and exact reproduction steps for every test.
- Do not claim compatibility until tested on real hardware.

## Current status

- [x] Public research repository created
- [x] Initial project documentation added
- [ ] Confirm engine/version and legal source availability
- [ ] Map platform dependencies
- [ ] Build a minimal Android feasibility prototype
- [ ] Test on physical Android devices
