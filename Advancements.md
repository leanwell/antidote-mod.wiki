# Advancements

Antidote adds a dedicated **"The Path to Healing"** advancement tab with **14 advancements** (root + 13 progression milestones) across curing, vending commerce, Wandering Monk pilgrimage, and corrupt alchemistry.

---

## Advancement Tree

| Title | ID | Frame | Parent | How to Unlock |
| :--- | :--- | :--- | :--- | :--- |
| **The Path to Healing** | `antidote:root` | Task | — | Automatically unlocked on entering the world. |
| **Road to Recovery** | `antidote:first_cure` | Task | `root` | Drink any condition antidote to cure an active disability. |
| **Field Medic** | `antidote:splash_cure` | Task | `first_cure` | Throw a Splash Antidote to cure an affliction in an area of effect. |
| **Clean Slate** | `antidote:cure_all` | Challenge | `first_cure` | Consume the **God Antidote** to cleanse all 30 afflictions at once. |
| **Automated Healthcare** | `antidote:vending_customer` | Task | `root` | Purchase any medical cure or ingredient from a Medical Vending Machine. |
| **Universal Coverage** | `antidote:subsidized_healthcare` | Goal | `vending_customer` | Purchase from a Medical Vending Machine while under the **Hero of the Village** discount. |
| **Sacred Alms** | `antidote:monk_trade` | Task | `root` | Trade bread with the **Wandering Monk** for a sacred blessing. |
| **Sigh of Relief** | `antidote:eat_blessing` | Task | `monk_trade` | Eat the **Blessed Bread of Relief** to cure a random affliction. |
| **Transcendence** | `antidote:enlightenment` | Challenge | `monk_trade` | Offer honey and bread for the **Fruit of Enlightenment** and cleanse your mortal vessel. |
| **Smoke and Mirrors** | `antidote:monk_escape` | Task | `monk_trade` | Disturb the peaceful Wandering Monk and witness his holy smokescreen escape. |
| **Corrupted Harvest** | `antidote:brew_corrupt` | Task | `root` | Ferment an Antidote with a Poisonous Potato into a **Corrupt Potion**. |
| **Curse of Your Own Making** | `antidote:drink_corrupt` | Task | `brew_corrupt` | Drink a Corrupt Potion and permanently inflict an affliction upon yourself. |
| **Bio-Hazard** | `antidote:splash_corrupt_hit` | Goal | `brew_corrupt` | Curse a target player with a **Splash Corrupt Potion**. |
| **Pandora's Box** | `antidote:pandemonium` | Challenge | `drink_corrupt` | Drink the **Corrupt God Potion** and unleash all 30 afflictions simultaneously. |
