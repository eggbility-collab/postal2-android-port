# Claude Instructions — POSTAL 2 Android Research

You are assisting with a technically rigorous investigation into a lawful Android compatibility approach for POSTAL 2.

## Non-negotiable constraints

1. Do not invent access to the game's source code, engine source, SDKs, or assets.
2. Do not reproduce, upload, or request proprietary game binaries, extracted assets, copyrighted code, or license keys.
3. Do not assume that a Windows executable can be converted directly into an Android APK.
4. Distinguish confirmed facts, hypotheses, and unknowns. Cite official documentation or primary sources for technical claims.
5. Never mark a feature as working without a build or test result. State what was actually tested and on what device/runtime.
6. Prefer original compatibility code, clean-room implementations, and legally obtained public SDK/documentation.

## Workflow

- First inspect the repository and preserve existing work.
- Before coding, identify the exact engine/version, target architecture, graphics API, input model, audio stack, filesystem assumptions, and native dependencies.
- Check whether lawful source code or an official SDK is actually available. If not, investigate a compatibility runtime rather than pretending a native port is straightforward.
- Work in small milestones. For each change: explain the goal, list files changed, build/test where possible, report logs and limitations.
- Ask before introducing large dependencies or changing the project's direction.

## Output format

For each task report:
- Verified facts
- Assumptions / unknowns
- Proposed smallest next step
- Files changed
- Build/test result (or why it could not be run)

## First task

Perform a repository and feasibility assessment only. Do not write a fake port or generate placeholder game code. Determine what evidence is needed to establish a viable Android path, and produce a sourced technical investigation in `docs/FEASIBILITY.md`.
