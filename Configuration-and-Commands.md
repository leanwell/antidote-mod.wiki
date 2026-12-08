# Configuration and Commands

All pricing, discounts, ATM exchange rates, and Wandering Monk spawning options are stored in `.minecraft/config/antidote.json` and automatically synchronized from server to clients via `antidote:sync_config`.

---

## Configuration File (`config/antidote.json`)

```json
{
  "antidotes": {
    "baseEmeraldCost": 48,
    "priceMultiplier": 1.0
  },
  "godAntidote": {
    "baseEmeraldCost": 200,
    "baseDiamondCost": 20,
    "priceMultiplier": 1.0
  },
  "ingredients": {
    "baseEmeraldCost": 32,
    "priceMultiplier": 1.0
  },
  "godTierItems": {
    "priceMultiplier": 1.0
  },
  "raidDiscount": {
    "enabled": true,
    "discountPercentPerLevel": 20.0,
    "maxDiscountPercent": 60.0
  },
  "wanderingMonk": {
    "spawnRateMultiplier": 1.0,
    "spawnInOverworld": true,
    "spawnInNether": true,
    "spawnInEnd": true,
    "netherRateMultiplier": 0.25,
    "endRateMultiplier": 0.25
  },
  "exchange": {
    "copperPerEmerald": 16,
    "ironPerEmerald": 4,
    "goldPerEmerald": 2
  }
}
```

---

## Admin Commands (`/antidote`)

All `/antidote` commands require **OP / permission level 2** (`LEVEL_GAMEMASTERS`). Changes made via commands automatically save to `config/antidote.json` and broadcast to all connected clients.

### Config & Pricing

| Command | Description |
| :--- | :--- |
| `/antidote reload` | Reload `config/antidote.json` from disk and sync to all online clients |
| `/antidote price antidotes <emeraldCost>` | Set base Emerald cost for standard antidotes (`>= 1`) |
| `/antidote price ingredients <emeraldCost>` | Set base Emerald cost for raw ingredients (`>= 1`) |
| `/antidote price god_antidote <emeraldCost> [diamondCost]` | Set God Antidote base Emerald (`>= 1`) and optional Diamond (`>= 0`) cost |
| `/antidote multiplier <antidotes\|ingredients\|god_antidote\|god_tier\|all> <value>` | Set percentage multiplier (`>= 0.01`, e.g., `0.5` = 50%, `2.0` = 200%) |

### ATM Exchange

| Command | Description |
| :--- | :--- |
| `/antidote atm` | Display current ATM ingot-to-emerald exchange rates |
| `/antidote atm <copper\|iron\|gold> <amount>` | Set how many ingots (`1–64`) are required per 1 Emerald |

### Wandering Monk

| Command | Description |
| :--- | :--- |
| `/antidote monk spawn` | Immediately summon a Wandering Monk near the executing player |
| `/antidote monk status` | View live spawner status (enabled, elapsed time, rate, current chance, target) for Overworld, Nether, and End |
| `/antidote monk dimension <overworld\|nether\|end> <true\|false>` | Enable or disable natural Monk spawning in a dimension |
| `/antidote monk rate <multiplier>` | Set global Monk spawn rate (`0.0–100.0`; `1.0` = 50 min default, `0.0` = disabled) |
| `/antidote monk rate <nether\|end> <multiplier>` | Set Nether or End rate multiplier (`0.0–100.0`, default `0.25`) |
| `/antidote monk reset` | Reset the Wandering Monk spawn cycle back to 0 minutes |
