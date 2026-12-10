# Deepwatch

A single-screen arcade space shooter that runs entirely in the browser. No build step, no dependencies.
Swooping formations, dive attacks, power-up capsules, smart bombs, bonus stages and a chiptune soundtrack.

**Play:** https://jgreene510.github.io/Deepwatch/

## Controls

| | Move | Fire | Bomb | Pause |
|---|---|---|---|---|
| Keyboard | Arrows or A / D | Space | B or X | P |
| Mouse | Move the cursor | Hold left click | Right click | P or the on-screen button |
| Touch | Drag anywhere | Automatic while touching | Top-right button, or tap a second finger | Top-right button |

`M` toggles music, `N` toggles sound effects.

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
- `manifest.webmanifest`, `icons/`, `favicon.ico`: install-to-home-screen / desktop app metadata and icons
- `sw.js`: service worker so the game works offline after the first visit
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Publishing on GitHub Pages

1. Put these files at the root of a repository named `Deepwatch`.
2. In the repository, open **Settings > Pages**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. The game goes live at `https://<your-username>.github.io/Deepwatch/` within a minute or two.

When you change the game, edit `VERSION` at the top of `sw.js` (for example `deepwatch-v2`) so returning players receive the update.
