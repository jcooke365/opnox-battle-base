# Backups

## stable-v2 (current stable, saved 16 Dec 2026)

Includes the round report on every phone, the live score bar on the instructor screen, the double-tap guard on host buttons, and the social preview image.

- **Play this backup:** https://jcooke365.github.io/opnox-battle-base/backup-v2/
- **Git branch:** `stable-v2` (commit 5fbc53f).
- **Restore it as the main game:** ask Claude to "restore stable-v2", or copy `backup-v2/index.html` over the main `index.html`.

## stable-v1 (older)

Saved 14 Dec 2026, before the UI and look changes. Game logic and networking were working at this point.

- **Play the backup:** https://jcooke365.github.io/opnox-battle-base/backup/
  This frozen copy stays the same even when the main game changes.
- **Git branch:** `stable-v1` holds this version (commit 3adc566: the original 535a8b9 plus one fix so the 50-point bonus only goes to a team that destroys every enemy facility).
- **Restore it as the main game:** ask Claude to "restore stable-v1". Or do it yourself: open `backup/index.html` on GitHub, copy all of it, and paste it over the main `index.html`.
