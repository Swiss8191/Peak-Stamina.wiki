# Experimental Features

The features on this page are considered experimental. They may impact game balance or performance depending on your server size and mod list. These settings are located in `config/peak_stamina/lists.toml`.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file). [Version 1.8.15+ only]

## Entity Stamina

Entity Stamina adds exhaustion mechanics to all non player entities that are defined in the whitelist. Allowing for mobs to get exhaustion debuffs of your choosing.

* `enableMobStamina` (Default: `false`): Master toggle for the mob stamina system.
* `enableExhaustionParticles` (Default: `true`): Toggles the visual "sweat" particle effect when a mob becomes exhausted.

#### Exhaustion Profiles
Profiles are reusable templates that define which attribute modifiers are applied to a mob when it hits 0 stamina.
**Format:** `"ProfileName;AttributeID=Multiplier,AttributeID=Multiplier..."`

```toml
# Example: Reduces movement speed and attack damage by 40%
"MeleeTired;minecraft:generic.movement_speed=-0.40,minecraft:generic.attack_damage=-0.4"

```

#### Custom Mob Stamina (Whitelist)

Mobs must be explicitly added to this list for them to be using the stamina system.
**Format:** `"EntityID;MaxAttacks;ExhaustionTicks;ProfileName"`

* `MaxAttacks`: The number of hits or shots a mob can perform before becoming exhausted.
* `ExhaustionTicks`: How long (in ticks) the exhaustion state lasts.

> **Note:** For ranged mobs, attack damage reduction in a profile will also reduce their arrow velocity while exhausted.

---

## Custom Stamina Actions

This system allows you to define specific triggers that consume or regenerate stamina. Each action follows a specific string format consisting of three main components.

**Format:** `"EVENT_TYPE;ARGUMENT;COST"`

| Parameter | Description |
| :--- | :--- |
| EVENT_TYPE| The specific category of interaction or event that triggers the cost (e.g., `MOUNT`, `HURT`). |
| ARGUMENT | Filters the event. Use a specific ID to target one object, or `ANY` to trigger the cost for all events in that category. |
| COST | The amount of stamina consumed. |

#### Available Event Types & Arguments
| Event Type | Argument | Description |
| :--- | :--- | :---|
| MOUNT | `entity_id` | Triggers when the player mounts an entity (e.g., `minecraft:horse`, `minecraft:boat`) |
| INTERACT_ENTITY | `entity_id` | Triggers when right-clicking an entity (e.g., `minecraft:villager`, `minecraft:pig`). |
| HURT | `damage_source` | Triggers when the player takes damage (e.g., `fall`, `onFire`, `mob`, `arrow`). |
| FISH | `damage_source` | Triggers when the player successfully catches something with a fishing rod. |

#### Examples
-   `"HURT;fall;10.0"` Losing 10 stamina when taking fall damage.
-   `"MOUNT;minecraft:horse;25.0"` A one time cost of 25 stamina to mount a horse.
-   `"FISH;ANY;-5.0"` Regenerating 5 stamina every time you catch a fish.
-   `"INTERACT_ENTITY;ANY;2.0"` A small stamina drain for interacting with any mob.
    
> **Note:** Use `ANY` for the argument if you want the stamina cost to apply regardless of the specific entity or damage source type. Negative values regen stamina instead.

---

### Navigation

* [[PS: Commands and Attributes]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[Light Dust Home]] (Next Mod)

```
