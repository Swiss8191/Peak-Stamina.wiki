
# Items and Consumables

This page explains how to assign stamina costs to specific items and how to create complex effects for food and potions. These settings are located in `config/peak_stamina/lists.toml` once again, there are a few configs in `config/peak_stamina/common.toml`.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file) with the exception of a few configs that require you to leave the world and rejoin the world.

## Item Depletion Costs

Assign stamina costs to any item. Multiple cost types can be stacked on a single item (e.g., a shield that drains stamina to hold and to block). Using a negative value will restore stamina during the action.

### Cost Types

* `TICK`: Drains stamina continuously while the item is in use. Cancels the action if stamina hits 0.
* `BLOCK`: Drains stamina when a shield blocks damage. Format: `BLOCK;BaseCost;DamageMultiplier`.
* `USE`: Drains stamina instantly on right-click.
* `USE_ON_BLOCK`: Drains stamina only when the tool successfully modifies a block state (e.g., tilling soil).

**Examples:**

```toml
# Shield: 0.2/tick to hold; when hit, 2.0 flat + 80% of incoming damage
"minecraft:shield;TICK;0.2;BLOCK;2.0;0.8"

# Bow: 0.5/tick to draw
"minecraft:bow;TICK;0.5"

# Fishing Rod: 3.0 stamina to cast
"minecraft:fishing_rod;USE;3.0"

```

---

## Consumables System

You can chain multiple effects onto a single item to create complex interactions.

### Effect Types

* `INSTANT;Amount`: Instantly restores stamina.
* `BONUS;Amount`: Grants Bonus Stamina (gold bar) that decays over time.
* `POISON;Amount`: Applies a food poisoning penalty (purple bar) that blocks max stamina.
* `REGEN;Amount;Seconds`: Modifies regeneration speed. (`0.2` = +20%, `-0.3` = -30%.)
* `PENALTY;Amount`: Grants Resistance to penalty accumulation for a set duration.
* `CURE;Target;Amount`: Removes a specific penalty. Valid targets: `FATIGUE`, `HUNGER`, `POISON`, `WEIGHT`, `ALL`, or custom NBT keys.

**Examples:**

```toml
# Golden Carrot: Grants ~50% Resistance to penalty gain
"minecraft:golden_carrot;PENALTY;20.0"

# Herbal Tea: Removes 50 Poison and 20 Fatigue
"modid:herbal_tea;CURE;POISON;50.0;CURE;FATIGUE;20.0"

# Golden Apple: Removes 50 from all active penalties and grants ~55% Resistance
"minecraft:golden_apple;CURE;ALL;50.0;PENALTY;25.0"

```

---

## Global Consumable Settings

* `penaltyReliefDuration` (Default: `25`): Seconds the Resistance buff lasts after eating a relief item.
* `maxPoisonPenalty` (Default: `40.0`): Maximum stamina blocked by food poisoning.
* `poisonDecayDelay` (Default: `45`): Seconds after eating before the poison penalty begins to heal.
* `poisonDecayRate` (Default: `0.05`): How fast the poison bar drains after the delay expires.

---

### Navigation

* [[PS: Weight System]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[PS: Universal Integrations]] (Next Section)

---