# Mars Invaders: Game Manual

## 🚀 Overview
**Mars Invaders** is a classic fixed-screen shooter where the player pilots a small craft defending against waves of hostile, alien insectoid formations descending from the sky. The objective is simple: survive as many waves as possible and achieve the highest score.

---

## 🕹️ Controls

| Action | Key | Description |
| :--- | :--- | :--- |
| **Move Left** | `A` | Moves the player ship horizontally to the left. |
| **Move Right** | `D` | Moves the player ship horizontally to the right. |
| **Fire Weapon** | `Space` (hold) | Fires projectiles upwards automatically while held, with a 400ms cooldown between shots. |
| **Restart** | `R` | Available on the Game Over screen; resets the round to Wave 1. |
| **Quit** | `Esc` | Available on the Game Over screen; exits the game. |

---

## ⚙️ Game Mechanics

### 1. Core Objective
The player must survive the onslaught of enemies across multiple waves. Each wave presents a new, tougher formation. Score and health are displayed in the top-left corner of the screen.

### 2. Player
*   **Ship:** A red square near the bottom of the screen, moving at 10 pixels per frame within the screen edges.
*   **Health:** Starts each round with **3 Health Points (HP)**. Reaching 0 HP ends the game.
*   **Healing:** Clearing a wave restores **1 HP**, up to the 3 HP maximum.
*   **Auto-Fire:** Holding `Space` fires a yellow bullet every 400ms (2.5 shots per second). Each shot plays a short, soft descending blip synthesized in memory; if audio is unavailable, the game runs silently.

### 3. Enemies
*   **Formation:** Each wave spawns a grid of **4 rows × 10 columns** of enemies, drawn as colored bug-shaped polygons (sky blue, green, magenta, and deep blue from top to bottom).
*   **Health:** Enemies in the front (bottom) row take **2 hits** to destroy. All other enemies take **1 hit**.
*   **Firing:** Enemies fire red bullets straight down from a randomly chosen active enemy. The base interval between enemy shots is randomly re-rolled between **500ms and 1500ms** after every shot.
*   **Fire-Rate Ramp:** Every **10 seconds** within a wave, enemy firing speed increases by **10%** (compounding, so the interval is divided by 1.1 for each 10-second step). The ramp **resets at the start of every wave**, so each wave begins at the full base interval.

### 4. Enemy Movement & Waves
*   **Formation Movement:** The entire enemy formation moves laterally across the screen. When the formation reaches within 20 pixels of either edge, it reverses direction and executes a synchronized downward drop.
*   **Wave Progression:** Defeating every enemy in a wave announces completion, increments the wave counter, restores 1 HP, and spawns a fresh formation.
*   **Difficulty Scaling:** With each subsequent wave, the formation's horizontal speed increases by 0.25 and its drop speed increases by 0.2 per frame. The fire-rate ramp and formation position reset at the start of each wave.

### 5. Damage and Collisions
*   **Player Bullet (Yellow):** Travels upward at 5 pixels per frame. Colliding with an enemy removes the bullet and deals 1 damage to that enemy. Colliding with a barrier chunk removes the bullet without damaging the barrier.
*   **Enemy Bullet (Red):** Travels downward at 8 pixels per frame. Colliding with an active barrier chunk destroys that single chunk and removes the bullet. Colliding with the player removes the bullet and reduces player HP by 1.

### 6. Scoring
Points are awarded only when an enemy is destroyed:
*   **Destroy Enemy:** +10 Points
*   Damaging a 2-hit enemy without destroying it awards no points.

### 7. Barriers (Cover)
*   **Layout:** Three stationary bunkers sit between the player and the enemy formation, each built from an 8×4 grid of 15×15 pixel chunks.
*   **Behavior:** Enemy bullets chip away one chunk per hit. Player bullets are absorbed harmlessly by barriers.
*   **Persistence:** Barrier damage persists across waves within a round and is fully repaired only when a new game starts.

### 8. Game Over
When player HP reaches 0, a darkened Game Over overlay displays the final score and wave reached.
*   Press `R` to restart with a fresh score, 3 HP, Wave 1, fully repaired barriers, and a reset fire-rate ramp.
*   Press `Esc` to quit the game.

---

## 📝 Summary Flow
1.  **Start:** Player is spawned with 3 HP, three barriers, and a 4×10 enemy formation on Wave 1.
2.  **Wave Active:** Enemies march horizontally, dropping and reversing at the screen edges, while firing speed ramps up 10% every 10 seconds.
3.  **Combat:** Player moves with `A`/`D`, holds `Space` to auto-fire yellow bullets (400ms cooldown, with fire sound), and targets enemies — the front row requires two hits.
4.  **Interaction:** Enemy bullets strike barriers (deactivating one chunk each) or the player (losing 1 HP). Player bullets are blocked harmlessly by barriers.
5.  **End of Wave:** When all enemies are destroyed, the player recovers 1 HP (max 3), the wave counter increments, and a faster formation spawns with the fire-rate ramp reset.
6.  **Game Over:** If player HP reaches 0, the Game Over screen shows the final score and wave count; press `R` to restart or `Esc` to quit.
