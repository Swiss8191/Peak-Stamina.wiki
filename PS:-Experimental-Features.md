# Experimental Features

The features on this page are considered experimental. They may impact game balance or performance depending on your server size and mod list. These settings are located in `config/peak_stamina/lists.toml`.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file). [Version 1.8.15+ only]

## Entity Stamina

Entity Stamina adds exhaustion mechanics to all non player entities that are defined in the whitelist. Allowing for mobs to get exhaustion debuffs of your choosing.

* `enableMobStamina` (Default: `false`): Master toggle for the mob stamina system.
* `enableExhaustionParticles` (Default: `true`): Toggles the visual "sweat" particle effect when a mob becomes exhausted.

### Exhaustion Profiles
Profiles are reusable templates that define which attribute modifiers are applied to a mob when it hits 0 stamina.
**Format:** `"ProfileName;AttributeID=Multiplier,AttributeID=Multiplier..."`

```toml
# Example: Reduces movement speed and attack damage by 40%
"MeleeTired;minecraft:generic.movement_speed=-0.40,minecraft:generic.attack_damage=-0.4"

```

### Custom Mob Stamina (Whitelist)

Mobs must be explicitly added to this list for them to be using the stamina system.
**Format:** `"EntityID;MaxAttacks;ExhaustionTicks;ProfileName"`

* `MaxAttacks`: The number of hits or shots a mob can perform before becoming exhausted.
* `ExhaustionTicks`: How long (in ticks) the exhaustion state lasts.

> **Note:** For ranged mobs, attack damage reduction in a profile will also reduce their arrow velocity while exhausted.

---

### Navigation

* [[PS: Commands and Attributes]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[Light Dust Home]] (Next Mod)

```
