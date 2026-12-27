# Mars Invaders

A classic fixed-screen arcade shooter built with Python and Pygame. Pilot a lone defender against waves of alien bug formations descending on a dusty Mars outpost — survive as long as you can and rack up the highest score.

## ✨ Features

- **Wave-based enemy formations** — 4×10 grids of color-coded bug enemies that march side to side and drop toward the player.
- **Tougher front row** — enemies in the bottom row take two hits to destroy; all others fall in one.
- **Auto-firing cannon** — hold Space to fire continuously at a steady 400ms cadence, with a soft synthesized shooting sound.
- **Enemy fire-rate ramp** — enemies fire randomly from active units, and their firing speed increases by 10% every 10 seconds within a wave (resetting when a new wave begins).
- **Destructible cover** — three chunk-based bunkers absorb enemy fire and persist their damage across waves.
- **Progressive difficulty** — each wave brings a faster formation; clearing a wave restores 1 HP.
- **Full game loop** — health, scoring, wave progression, Game Over screen, and clean restart/quit options.

## 🕹️ Controls

| Action | Key |
| :--- | :--- |
| Move left | `A` |
| Move right | `D` |
| Fire (hold) | `Space` |
| Restart (Game Over) | `R` |
| Quit (Game Over) | `Esc` |

## 🚀 Getting Started

**Requirements:** Python 3 and Pygame.

```bash
pip install pygame
python mars_invaders.py
```

Run the command from inside the `mars_invaders` folder. The game uses no external assets — graphics are drawn with Pygame primitives and the shooting sound is synthesized at startup.

## 🎮 How to Play

- Destroy every enemy in the formation to clear the wave. Enemies in the front row need two hits.
- Each destroyed enemy awards **10 points**; damaging a two-hit enemy without destroying it awards nothing.
- You start with **3 HP**. Enemy bullets that reach you cost 1 HP; barriers block shots but lose a chunk with every hit.
- Clearing a wave restores 1 HP (up to 3), speeds up the enemy formation, and resets the enemy fire-rate ramp.
- When your HP reaches 0, the Game Over screen shows your final score and wave reached.

## 📂 Project Structure

```
mars_invaders/
├── mars_invaders.py   # Game source (single-file Pygame implementation)
├── Game_Manual.md     # Detailed mechanics and rules reference
└── README.md          # Project overview (this file)
```

## 📖 Documentation

See [Game_Manual.md](Game_Manual.md) for the full breakdown of mechanics, scoring, barrier behavior, and game flow.

## 🗺️ Possible Future Additions

- Additional enemy types with unique movement or firing patterns
- More sound effects (enemy shots, hits, explosions) and background music
- Power-ups and alternate weapons
- Persistent high-score tracking
