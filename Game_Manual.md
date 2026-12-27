# Mars Invaders: Game Manual

## 🚀 Overview
**Mars Invaders** is a classic fixed-screen shooter where the player pilots a small craft defending against waves of hostile, alien insectoid formations descending from the sky. The objective is simple: survive as many waves as possible and achieve the highest score.

---

## 🕹️ Controls

| Action | Key | Description |
| :--- | :--- | :--- |
| **Move Left** | `←` (Left Arrow) | Moves the player ship horizontally to the left. |
| **Move Right** | `→` (Right Arrow) | Moves the player ship horizontally to the right. |
| **Fire Weapon** | `Space` | Fires a projectile upwards. Cooldown applies to prevent spamming. |

---

## ⚙️ Game Mechanics

### 1. Core Objective
The player must survive the onslaught of enemies across multiple waves. Each wave presents a new, tougher formation.

### 2. Health and Damage
*   **Player Health:** The player starts with **3 Health Points (HP)**. Taking damage from enemy bullets reduces this count. When HP reaches 0, the game ends.
*   **Enemies:** Enemy formations are organized into rows. The last row of enemies has increased durability, requiring multiple hits to deactivate.
*   **Damage System:**
    *   **Player Bullet (Yellow):** Colliding with an enemy deactivates that enemy unit and awards points to the player.
    *   **Enemy Bullet (Red):** Colliding with the player ship reduces player HP.

### 3. Enemy Movement & Waves
*   **Formation Movement:** The entire enemy formation moves laterally across the screen. When the formation reaches either edge of the screen, they execute a synchronized downward drop.
*   **Wave Progression:** Upon successfully defeating all enemies in a wave, the game announces the completion, and the system prepares for the next wave.
*   **Difficulty Scaling:** With each subsequent wave, the overall speed of the enemy formation increases, making the game progressively more challenging.

### 4. Scoring
Points are awarded by destroying enemies:
*   **Hit Enemy:** +10 Points

### 5. Special Elements
*   **Barriers (Cover):** The arena features three stationary protective barrier structures.
    *   **Function:** These chunks absorb incoming enemy fire.
    *   **Interaction:** If an enemy bullet collides with an active barrier chunk, the chunk is deactivated (and remains deactivated). This provides temporary visual cover and is critical for survival.
*   **Bullet Cooldown:** The player's rate of fire is limited by a cooldown period to prevent spamming and encourage strategic shooting.

---

## 📝 Summary Flow
1.  **Start:** Player is spawned with 3 HP.
2.  **Wave Active:** Enemies spawn and begin their pattern (move horizontally $\rightarrow$ drop vertically $\rightarrow$ move horizontally).
3.  **Combat:** Player uses controls to move and shoot projectiles, targeting enemies.
4.  **Interaction:** Enemy bullets strike the player or the barriers.
5.  **End of Wave:** If all enemies are defeated, the player survives, recovers minor health, and the next wave begins with increased difficulty.
6.  **Game Over:** If player HP reaches 0, the game ends and displays the final score and wave count.
