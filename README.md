# Deepwatch

A single-screen arcade space shooter that runs entirely in the browser. No build step, no dependencies.
Swooping formations, dive attacks, power-up capsules, smart bombs, bonus stages and a chiptune soundtrack.

**Play:** https://jgreene510.github.io/Deepwatch/

## Controls

| | Move | Fire | Bomb | Pause |
|---|---|---|---|---|
| Keyboard | Arrows or A / D | Space | B or X | P |
| Mouse | Move the cursor | Hold left click | Right click | P or the on-screen button |
| Controller | Left stick or D-pad | A, RB or RT | B, X, Y, LB or LT | Start (A resumes) |
| Touch | Drag anywhere | Automatic while touching | Top-right button, or tap a second finger | Top-right button |

`M` toggles music, `N` toggles sound effects. On a controller, Back/Select toggles music.

Controllers use the browser Gamepad API: Xbox, PlayStation, Switch Pro and MFi pads work on desktop, and over Bluetooth on iPhone, iPad and Android. Press any button once so the browser notices the pad. Rumble is used where the browser supports it.

## Power-ups

Shoot diving enemies. A diving warden always drops a capsule.

| Capsule | Effect |
|---|---|
| 2 | Twin fire: a wingman ship |
| S | Shield: absorbs one hit |
| R | Rapid fire for 10 seconds |
| 3 | Spread shot for 12 seconds |
| B | Smart bomb (store up to 3) |
| T | Time slow for 6 seconds |
| + | Extra ship |

Extra ships are awarded at 5,000 and 20,000 points, then every 30,000.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file)
- `manifest.json`, `icon-*.png`, `apple-touch-icon.png`, `favicon*`: install-to-home-screen / desktop app metadata and icons
- `sw.js`: service worker so the game works offline after the first visit
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Screen sizes

The playfield is always 224 units wide; its height follows the screen. Desktop windows and anything squarer than 7:9 get the original 224x288 world. Taller screens (phones) get a taller world, up to 224x540, so the game fills the display instead of leaving empty bars. Ship position, enemy paths, dive reach, projectile speeds and the centred title and message screens all scale with it, so timing feels the same on every device.

On touch devices the game also drops the frame, hides the keyboard hints (drawn in-game instead), respects notch and home-indicator safe areas, keeps the ship a thumb's width above the bottom edge, moves the buttons beside the game in landscape, and pauses when you leave the app. It detects installed (home-screen) mode and uses the full width there.
