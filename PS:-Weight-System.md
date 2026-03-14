

# Weight System
This page details how the Weight System calculates inventory burden and applies stamina penalties. These settings are primarily located in `config/peak_stamina/lists.toml` there are a few configs in `config/peak_stamina/common.toml` aswell.

The weight system tracks the total burden of items in a player's inventory and applies a stamina penalty when they exceed their capacity. This penalty scales linearly between the threshold and the limit.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file) with the exception of a few configs that require you to leave the world and rejoin the world.

## Core Settings

* `enableWeightSystem` (Default: `true`): Master toggle for inventory weight calculations.
* `weightPenaltyThreshold` (Default: `125.0`): The weight at which stamina penalties begin (0%).
* `weightPenaltyLimit` (Default: `400.0`): The weight at which the penalty reaches its maximum (100%).
* `maxWeightPenaltyAmount` (Default: `40.0`): The maximum amount of stamina reduction at full burden.
* `autoWeightBase` (Default: `10.0`): The fallback weight for items that are not explicitly defined in the lists below.

---

## How Weights are Calculated

The mod determines an item's weight using a priority system (highest priority wins):

1. **Explicit Item Weights:** Defined in `customItemWeights`.
2. **Tag Weights:** Defined in `customTagWeights`.
3. **Auto-Weigher:** A fallback calculation based on stack size: `(autoWeightBase / MaxStackSize) * Count`.

Using the default `autoWeightBase` of `10.0`, a single sword (stack of 1), a stack of 16 ender pearls, and a stack of 64 dirt blocks all weigh `10.0` total. This ensures that carrying stackable items does not unfairly multiply weight.

---

## Customizing Weights

### Explicit Item Weights

Format: `"modid:item;weight"`
Note: Weight is applied per individual item, not per stack.

```toml
customItemWeights = [
    "minecraft:netherite_chestplate;15.0",
    "minecraft:diamond_sword;4.0",
    "minecraft:obsidian;1.2"
]

```

### Tag Weights

Format: `"tag;weight"`
Note: This applies the specified weight to every individual item within that tag.

```toml
customTagWeights = [
    "forge:ores;0.25",
    "forge:storage_blocks;0.15",
    "forge:ingots;0.2"
]

```

---

## Mod Compatability

### Container Support

Containers like Shulker Boxes, Curios, and PackedUp are supported automatically. The system scans the contents to include their weight in the total.

* `maxWeightRecursionDepth` (Default: `3`): How many levels deep the system will scan nested containers (e.g., a backpack inside a shulker box).
* `customContainerPaths`: Used for modded backpacks that store data in unique NBT paths.
* Format: `"modid:item;path.to.list"`



### Carry Capacity

A player's carry capacity can be increased using the following attribute:

* `/stamina attr weight_limit <value>`
Each point of `weight_limit` adds `+0.5` to the threshold and `+1.0` to the limit.

---

### Navigation

* [[PS: Sleep and Elytra]] (Previous)
* [[Peak Stamina Home]]
* [[PS: Items and Consumables]] (Next Section)

---