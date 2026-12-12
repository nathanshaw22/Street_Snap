# Street Snap

A party game for friends: vote on a prompt, drop onto a random street in a big city, snap the best shot, and rank everyone's finds.

**Play:** open `Street_Snap.html`, host a game, and share the 4-digit code or QR code.

## Files

| Path | What it is |
| --- | --- |
| `Street_Snap.html` | The live game. Always the newest version. |
| `CHANGELOG.md` | What changed in every version. |
| `versions/` | Every past version, kept exactly as released, named `Street_Snap_vX.Y.Z.html`. |
| `versions/index.html` | A page listing all versions so you can play any of them. |

## Releasing a new version

1. Bump the version number shown at the bottom of Settings in the game.
2. Replace `Street_Snap.html` with the new build.
3. Copy the same file into `versions/` as `Street_Snap_vX.Y.Z.html`.
4. Add an entry at the top of `CHANGELOG.md` and a line in `versions/index.html`.

Version numbers: the middle number goes up for a big change, the last number for fixes and tweaks.
