# Starlink Touch Demo

A small, source-first LÖVE 12.0 game used as the first Starlink vertical slice.

## Play on Android

1. Install Love2Droid from its official release page.
2. Create a project or import this folder as a project.
3. Open the project and tap **Play**.
4. Export a game APK from the project menu when ready.

The demo contains only Lua source and the LÖVE project configuration; it does not bundle engine binaries, assets, credentials or signing keys.

## Controls

- Touch and drag, or tap, to steer the player.
- Tap **PAUSE** in the top-right corner to pause/resume.
- Keyboard arrows/WASD work on desktop.
- Press **P** or Escape to toggle pause on desktop.
- After the 75-second round, tap anywhere or press **R** to restart.

## Implemented vertical-slice features

- Portrait-first, responsive rendering with letterboxing.
- Touch and mouse input plus keyboard fallback.
- Delta-time movement and screen-boundary clamping.
- Static obstacle collision, collectible spawning and score tracking.
- Pause/resume, timed game-over and restart loop.
- Persistent best score in the game's private LÖVE save directory.
- No third-party assets or external Lua dependencies.

## Verification still required

This project has been added as source code only. The GitHub Actions Lua 5.1 syntax workflow has passed for the earlier source revision; the latest collision/save changes are awaiting their own workflow result. It has not yet been executed in Love2Droid or on a physical Android device. Before treating it as release-ready, verify:

- Project import and Play launch in Love2Droid.
- Touch coordinates on different screen aspect ratios.
- Obstacle collision and collectible respawn.
- Pause/resume and restart.
- Audio, lifecycle pause/resume and exported APK installation (audio is not yet implemented).
- APK package ID, signing certificate and ABI metadata.

## Scope

This is a compact reference game, not a full commercial game. Next increments can add audio, sprite animation, level progression and runtime/device regression checks.
