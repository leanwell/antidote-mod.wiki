# The Wandering Monk

The **Wandering Monk** (`antidote:wandering_monk`) is a peaceful, Franciscan-style traveling hermit clad in earthen robes and a rope belt. Unlike village merchants, he rejects Emeralds and Diamonds, offering sacred cleanses in exchange for humble sustenance.

---

## Sacred Offerings & Stock Limits

Each visit, the Monk carries a limited stock. Once a trade is exhausted, it is struck through with a red **X** for the remainder of that visit.

| Offering | Item ID | Cost | Stock / Visit | Effect on Consumption |
| :--- | :--- | :--- | :--- | :--- |
| **Blessed Bread of Relief** | `antidote:blessing_of_relief` | `5 Bread` | **3 uses** | Edible even when full. Cures **1 random active disability** with green sparkle particles. |
| **Fruit of Enlightenment** | `antidote:grand_enlightenment` | `20 Bread` + `2 Honey Bottles` | **1 use** | Edible even when full (enchanted glint apple). Cures **all active disabilities**, resets the disability timer, refunds **2 empty Glass Bottles**, and plays a holy totem resonance. |

---

## Behavior & Pilgrimage Lifespan

- **40-Minute Stay:** Remains in the area for up to **40 real-time minutes** (`48,000` ticks) before quietly departing.
- **Departing Ceremony:** After a player finishes trading and closes the trade screen, the Monk tolls a church bell, swirls incense smoke and golden totem sparkles, and departs after a 3-second delay.
- **Pacifist Defense:** If attacked, the Monk never retaliates. He deploys a holy smokescreen that temporarily blinds and slows attackers for 5 seconds, then teleports up to 16 blocks to safety. Witnessing this awards the **Smoke and Mirrors** (`antidote:monk_escape`) advancement.

---

## Spawn Schedule & Multi-Dimension Spawning

- **One Pilgrim Per Dimension:** Up to **1 Wandering Monk** can be active at a time per enabled dimension (**Overworld**, **Nether**, and **End**).
- **Dimension Defaults:**
  - **Overworld:** Enabled (`1.0x` rate)
  - **Nether:** Enabled (`0.25x` rate) — scans near the player's Y level below the bedrock ceiling (`Y < 120`) and avoids lava/voids.
  - **End:** Enabled (`0.25x` rate) — requires solid End Stone.
- **Fair Player Selection:** When the spawn threshold is met, one online player in that dimension is randomly chosen to receive the visit.
- **Zero-Lag Architecture:** Bounding box checks run once per minute (`1,200` ticks) and scale proportionally with `/tick rate`.

### Escalating Spawn Curve (2.5 Minecraft Day Cycle)

At default `1.0x` rate (`50` real-time minutes at 20 TPS):

| Real Time (20 TPS) | In-Game Time | Cumulative Spawn Chance |
| :--- | :--- | :--- |
| **0 – 2 min** | 0.0 – 0.1 MC days | **0%** (Grace period) |
| **4 min** | 0.2 MC days | **10%** |
| **6 min** | 0.3 MC days | **25%** |
| **10 min** | 0.5 MC days | **35%** |
| **20 min** | 1.0 MC day | **50%** |
| **30 min** | 1.5 MC days | **75%** |
| **40 min** | 2.0 MC days | **80%** |
| **50 min** | 2.5 MC days | **99%** |
| **> 50 min** | > 2.5 MC days | **100% (Guaranteed)** |
