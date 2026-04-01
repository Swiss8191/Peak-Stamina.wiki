# Weight System
This page details how the Weight System calculates inventory burden and applies stamina penalties. These settings are primarily located in `config/peak_stamina/lists.toml` there are a few configs in `config/peak_stamina/common.toml` aswell.

The weight system tracks the total burden of items in a player's inventory and applies a stamina penalty when they exceed their capacity. This penalty scales linearly between the threshold and the limit.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file), or you can manually force an instant refresh using the `/stamina reload` command. [Version 1.8.15+ only]

## Core Settings

* `enableWeightSystem` (Default: `true`): Master toggle for inventory weight calculations.
* `weightPenaltyThreshold` (Default: `125.0`): The weight at which stamina penalties begin (0%).
* `weightPenaltyLimit` (Default: `400.0`): The weight at which the penalty reaches its maximum (100%).
* `maxWeightPenaltyAmount` (Default: `40.0`): The maximum amount of stamina reduction at full burden.
* `autoWeightBase` (Default: `10.0`): The fallback weight for items that are not explicitly defined in the lists below.

---

## How Weights are Calculated

The mod determines an item's weight using a priority system (highest priority wins):

1. **Explicit Item Weights:** Defined in `customItemWeights` (Supports standard item IDs and Virtual NBT IDs).
2. **Tag Weights:** Defined in `customTagWeights`.
3. **Advanced NBT Extraction:** Defined in `nbtWeightPaths` (Extracts hidden IDs to check against explicit weights).
4. **Auto-Weigher:** A fallback calculation based on stack size: `(autoWeightBase / MaxStackSize) * Count`.

Using the default `autoWeightBase` of `10.0`, a single sword (stack of 1), a stack of 16 ender pearls, and a stack of 64 dirt blocks all weigh `10.0` total. This ensures that carrying stackable items does not unfairly multiply weight.

---

## Customizing Weights

### Explicit Item Weights

Format: `"modid:item;weight"`
Note: Weight is applied per individual item, not per stack. This list also accepts **"Virtual IDs"** extracted by the Advanced NBT system (see below).

```toml
customItemWeights = [
    "minecraft:netherite_chestplate;15.0",
    "minecraft:diamond_sword;4.0",
    "minecraft:obsidian;1.2",
    "tacz:9mm;0.05"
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

### Advanced NBT Weight Extraction (For Complex Mods)

Most items in Minecraft use a standard Item ID (e.g., `minecraft:apple`). For those, you do NOT need this list; just put them directly into the Explicit Item Weights list. 

However, some complex mods (like TACZ) use a single base item (e.g., `tacz:ammo`) and store the ACTUAL specific item ID (like `tacz:9mm`) hidden inside NBT folders. This list tells the weight system exactly where to look inside the NBT data to find that true "Virtual ID".

Once you define a path here, the weight system will extract the hidden Virtual ID. You must then put THAT extracted ID into your **Explicit Item Weights** list to assign it a specific weight!

Format: `"base_item_id ; nbt.path.to.id ; fallbackWeight ; applyFallbackIfMissing"`

>**fallbackWeight**: The weight to apply if the extracted ID is NOT found in your Explicit Item Weights list.<br>
>**applyFallbackIfMissing**: `true` or `false`. Determines if the fallback weight should be applied if the NBT folders are completely empty.
>   * Use `true` for the core item itself (e.g., Ammo). If the tag is missing, the physical bullet still exists and needs weight.
>   * Use `false` for optional add-ons (e.g., Scopes). If the tag is missing, it means no scope is equipped, so you shouldn't add phantom weight for it.

```toml
nbtWeightPaths = [
    # Example 1: Ammo (Uses 'true' for the fallback flag)
    # Looks inside 'tacz:ammo' for 'AmmoId'. If it finds an ID like 'tacz:9mm', it checks Explicit Weights.
    # If 'tacz:9mm' isn't explicitly configured, it adds 0.05 weight. 
    # If the AmmoId tag is missing entirely, it still adds 0.05 because the flag is true.
    "tacz:ammo;AmmoId;0.05;true",

    # Example 2: Attachments (Uses 'false' for the fallback flag)
    # Digs through a gun's NBT folders (opens AttachmentSCOPE, then tag, to read AttachmentId) to check for an equipped scope.
    # If a scope is found, it checks Explicit Weights, else adds 0.5.
    # If no scope is equipped (the folder is empty), it adds 0.0 weight because the flag is false.
    # (If the flag was true, it would add 0.5 phantom weight even if the gun had no scope!)
    "tacz:modern_kinetic_gun;AttachmentSCOPE.tag.AttachmentId;0.5;false"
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

* [[PS: Combat, Sleep, and Elytra]] (Previous)
* [[Peak Stamina Home]]
* [[PS: Items and Consumables]] (Next Section)