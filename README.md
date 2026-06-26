# GodWave Mod 🌊

A Minecraft Forge mod for **1.20.1** that adds the **GodWave** — a single, all-powerful item that grants its holder a suite of permanent status effects and the ability to fly in Survival mode.

---

## Obtaining the GodWave

The GodWave can only be obtained in **Creative Mode** from the **Brewing** tab of the Creative Inventory. It is not craftable or obtainable in Survival through normal gameplay.

---

## Effects

While the GodWave is anywhere in your inventory, the following effects are applied permanently (they do not show particles or icons to keep the HUD clean):

| Effect | Level | Description |
|---|---|---|
| Regeneration | V | Extremely high rate of health regeneration |
| Resistance | V | Significantly reduces all incoming damage |
| Fire Resistance | I | Immunity to fire and lava damage |
| Saturation | I | Keeps hunger and saturation completely full |
| Conduit Power | I | Water breathing, night vision, and faster underwater mining |
| Dolphin's Grace | I | Increased swimming speed |
| Health Boost | V | Adds 20 extra points (10 hearts) to maximum health |
| Absorption | III | 8 extra absorption hearts that absorb incoming damage |
| Strength | XCI | Massively increases melee attack damage |

### Flying

Holding the GodWave in **Survival mode** also grants the ability to fly, identical to Creative flight. The ability is granted automatically when the item enters your inventory and removed immediately when it leaves.

---

## How It Works

Effects and flight are managed server-side on every player tick (`TickEvent.PlayerTickEvent`, `Phase.END`). The mod scans the player's full inventory each tick. If the GodWave is found, any missing effects are applied with a duration of `Integer.MAX_VALUE` and flight is enabled via `PlayerAbilities`. If the item is absent, flight is revoked and effects expire naturally.

---

## Requirements

- Minecraft **1.20.1**
- Forge

## Requirements

Link to download the mod: https://drive.google.com/drive/folders/1DZVKQe75dOgDi9y8Po57M5paa2Sh47VG?usp=sharing
 
