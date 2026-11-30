# Chaos Rush: Evolution

Chaos Rush: Evolution is a browser-based arena survival game with multiple playable characters, boss encounters, level-up upgrades, character-specific abilities, music, and keyboard/mobile controls.

## Play

Open `index.html` directly in a modern browser, or serve the repository with a small local static server:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

For the best experience, use a desktop browser in landscape orientation. Mobile devices can move with the on-screen joystick and activate abilities with the mobile buttons.

## Controls

| Action | Keyboard |
| --- | --- |
| Move | `WASD` or arrow keys |
| Aim | Mouse |
| Primary ability | `Space` |
| Secondary ability | `R` |
| Ultimate ability | `F` |
| Pause | `Escape` |
| Toggle music | `M` |

The game includes settings for difficulty, ability targeting, display options, auto-pause, and music volume. Character abilities and upgrade details are available from the in-game **INFO** menu.

## Features

- Several normal characters and variants, including secret characters
- AI Bro, a secret cyber-themed character with a damaging Neural Network, Firewall Breach, and System Reboot ultimate
- Primary, secondary, and ultimate abilities
- Noglin mind-control gameplay
- Randomized upgrades and upgrade tiers
- Normal enemies and multiple boss patterns
- High score and total-kill tracking
- Character-specific music, with persistent mute and volume settings
- Desktop and mobile controls
- Landscape orientation prompt for mobile portrait mode

## Saving

Progress data and settings are stored in the browser's `localStorage`. Clearing site data removes saved high scores, kill counts, and preferences.

## Project structure

- `index.html` - The complete game: markup, styles, assets, game loop, characters, UI, audio, and gameplay logic
- `README.md` - Project documentation

No build step or package installation is required.
