# Medical Vending Machine

The **Medical Vending Machine** (`antidote:medical_vending_machine`) is an uncraftable 2-block tall medical dispensary that spawns naturally in **Village Churches** and serves as the hub of the mod's healthcare economy.

---

## Natural World Generation

- **Where to Find:** Spawns naturally near the Brewing Stand altar inside Village Churches across **Plains**, **Desert**, **Savanna**, **Taiga**, and **Snowy** village biomes.
- **Placement Logic:** Uses a structure piece placement mixin (`PoolElementStructurePieceMixin`) to locate the church altar and place the 2-block machine cleanly against a wall on solid ground.
- **Harvesting:** Requires an **Iron Pickaxe or higher** to collect. Mining with bare hands or wood/stone pickaxes safely prevents item drops to preserve economy balance.

---

## User Interface & Features

### 4 Store Tabs
1. **Antidotes** — Purchase any of the 30 standard condition-specific antidotes.
2. **Ingredients** — Purchase raw crafting ingredients (Ghast Tear, Glistering Melon, Spyglass, Honey, Slimeball, etc.).
3. **God Tier** — Purchase **Nether Star**, **Totem of Undying**, and **God Antidote**.
4. **Recipe Library** — Browse all 31 antidote recipes with visual **2×2 crafting grids**, thematic lore descriptions, and a direct **Buy** button showing live currency costs.

### Real-Time Smart Search
- Located in the **top-right header** of the vending interface.
- Filters whichever tab is currently active in real time (case-insensitive).
- Cross-matches **item names**, **condition names**, **lore descriptions**, and **component ingredients** (for example, searching `"Carrot"` surfaces the Blindness Antidote recipe).
- **Input Isolation:** Typing keys like `E` or `Q` will not accidentally close the menu or drop held items.
- **Quick Clear:** Press `Escape` (when text is present) or **right-click** the search box to clear the query.

### Direct Inventory Checkout
- No coin deposit slots required—the machine scans your player inventory directly for **Emeralds** and **Diamonds**.
- **Affordability Borders:** Items display a **green border** when affordable and a **red border** when you lack the required currency.
- If your inventory is full upon purchase, dispensed items drop safely at your feet.

### Built-In ATM (Ingot-to-Emerald Exchange)
Convert surplus metal ingots directly into Emeralds with **x1** and **x64** quick-exchange buttons:

| Ingot | Default Rate (Configurable) |
| :--- | :--- |
| **Copper Ingot** | `16 Copper` → `1 Emerald` |
| **Iron Ingot** | `4 Iron` → `1 Emerald` |
| **Gold Ingot** | `2 Gold` → `1 Emerald` |

### Hero of the Village Discounts
- Players holding the **Hero of the Village** effect automatically receive percentage discounts across the entire catalog and Recipe Library.
- **Defaults:** `20%` per effect level, capped at `60%` max discount (configurable in `config/antidote.json`).
- Purchasing while under this discount awards the **Universal Coverage** (`antidote:subsidized_healthcare`) advancement.

---

## Default Pricing

| Category | Offerings | Default Price |
| :--- | :--- | :--- |
| **Raw Ingredients** | Standard ingredients (Golden Carrot, Slimeball, Note Block, etc.) | `32 Emeralds` |
| **Raw Ingredients (Rare)** | Ghast Tear, Spyglass | `36 Emeralds` |
| **Standard Antidotes** | Any of the 30 condition-specific antidotes | `48 Emeralds` |
| **God Tier** | Nether Star | `100 Emeralds + 10 Diamonds` |
| **God Tier** | Totem of Undying | `120 Emeralds + 20 Diamonds` |
| **God Tier** | God Antidote (Full Cure-All) | `200 Emeralds + 20 Diamonds` |
