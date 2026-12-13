# Blade Ball / Havoc

A Luau experiment in automated parry timing, ball tracking and interface integration for Roblox Blade Ball.

**Build:** auto-parry-1 · **Status:** Published experiment; current compatibility unverified.

## Overview

The implementation includes match and lobby parry automation, trajectory estimation, configurable timing, latency handling and diagnostic logging. It is a client modification, not an official game feature.

## Repository

[`bladeball.luau`](bladeball.luau) contains the client implementation, input handling, timing logic and UI integration.

## Compatibility and limitations

- The script references a separate UI dependency under the author's `ui` repository path. Its availability has not been verified.
- Persistent configuration is disabled in the current source (`CONFIG_ENABLED = false`).
- Game updates and differences between client environments may affect behavior.
- Use only in environments where client modifications are permitted. No compatibility or performance guarantees are made.

Report reproducible problems with the relevant error message and environment details.
