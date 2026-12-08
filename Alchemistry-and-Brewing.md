# Alchemistry and Brewing

Antidote integrates directly with the vanilla **Brewing Stand** (powered by Blaze Powder) via **93 data-driven brewing recipes** under `data/antidote/recipe/brewing/`.

```mermaid
flowchart LR
    A["Standard Antidote<br/>(30 Conditions + God)"] -->|"+ Gunpowder"| B["Splash Antidote<br/>(4-Block AoE Cure)"]
    A -->|"+ Poisonous Potato"| C["Corrupt Potion<br/>(Drinkable Curse)"]
    C -->|"+ Gunpowder"| D["Splash Corrupt Potion<br/>(4-Block AoE Curse Weapon)"]
```

---

## 1. Splash Antidotes (Positive Support)

- **Count:** 31 items (30 conditions + `antidote:splash_god_antidote`)
- **Brewing Recipe:** `Any Standard Antidote` + `Gunpowder`
- **Mechanics:**
  - Thrown as a custom projectile (`antidote:splash_antidote`).
  - Shatters on impact to create an alchemical cloud with a **4-block radius** that cures that condition for **all players** inside the area.
- **Splash God Antidote:** Cures all 30 conditions for every player in range and resets the disability timer.
- **Advancement:** **Field Medic** (`antidote:splash_cure`).

---

## 2. Corrupt Potions (Drinkable Curses)

- **Count:** 31 items (30 conditions + `antidote:corrupt_god_antidote`)
- **Brewing Recipe:** `Any Standard Antidote` + `Poisonous Potato`
- **Visuals:** Features a corrupted dark-purple color shift to distinguish curse potions from cures.
- **Mechanics:**
  - Drinking a Corrupt Potion permanently inflicts the corresponding disability on the drinker via the Disabilities mod (`/disability give <player> <condition>`).
- **Corrupt God Potion:** Inflicts **all 30 conditions simultaneously**, accompanied by soul flame particles and wither sound effects.
- **Advancements:**
  - Brewing one awards **Corrupted Harvest** (`antidote:brew_corrupt`).
  - Drinking one awards **Curse of Your Own Making** (`antidote:drink_corrupt`).
  - Drinking the **Corrupt God Potion** awards **Pandora's Box** (`antidote:pandemonium`).

---

## 3. Splash Corrupt Potions (Offensive PvP Weapons)

- **Count:** 31 items (30 conditions + `antidote:splash_corrupt_god_antidote`)
- **Brewing Recipe:** `Any Corrupt Potion` + `Gunpowder`
- **Mechanics:**
  - Throwable offensive potion.
  - On impact, shatters in a **4-block radius** splash cloud that permanently inflicts the corresponding disability onto all target players caught in the splash.
- **Splash Corrupt God Potion:** Inflicts all 30 conditions on every player caught in the splash radius.
- **Advancement:** Hitting a target player awards **Bio-Hazard** (`antidote:splash_corrupt_hit`).
