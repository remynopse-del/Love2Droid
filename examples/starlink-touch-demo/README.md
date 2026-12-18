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
- Automatic pause when the app loses focus; manual resume is required after returning.
- Persistent best score in the game's private LÖVE save directory.
- No third-party assets or external Lua dependencies.

## Automated verification completed

GitHub Actions passed the following checks on the current implementation (including Android background/focus handling):

- Lua 5.1 syntax validation for `conf.lua` and `main.lua`.
- Headless regression checks for score persistence, pause/timer behaviour, loading a saved best score, obstacle collision recovery, and manual resume after app focus loss.
- Creation and upload of an importable `.love` archive.

[View the latest successful CI run](https://github.com/remynopse-del/Love2Droid/actions/runs/50297759233).

Run the headless checks locally from this directory with:

```sh
lua5.1 tests/test_game.lua
```

## Verification still required

Automated checks do not replace runtime testing. The game has not yet been launched inside Love2Droid or on a physical Android device. Before treating it as release-ready, verify:

- Project import and Play launch in Love2Droid.
- Touch coordinates on different screen aspect ratios.
- Obstacle collision and collectible respawn.
- Pause/resume and restart.
- Audio, lifecycle pause/resume and exported APK installation (audio is not yet implemented).
- APK package ID, signing certificate and ABI metadata.

## Android packaging branch

The source has also been copied into the dedicated Android packaging fork, using the preferred loose-file embed layout:

- [Starlink Android APK branch](https://github.com/remynopse-del/love-android/tree/starlink/android-apk)
- [Embedded game source](https://github.com/remynopse-del/love-android/tree/starlink/android-apk/app/src/embed/assets)
- Package ID: `org.starlink.touchrunner`
- Display name: `Starlink Touch Runner`
- Portrait orientation; no-record build variant.

The packaging branch includes a CI task to produce an unsigned APK, but its GitHub Actions run has not yet been observed. The APK is not built or installable yet.

## Scope

This is a compact reference game, not a full commercial game. Next increments can add audio, sprite animation, level progression and physical-device regression checks.
