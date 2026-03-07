```markdown
# Experimental Features

The features on this page are considered experimental. They may impact game balance or performance depending on your server size and mod list. These settings are located in `config/peak_stamina/lists.toml`.

## Entity Stamina

Entity Stamina brings exhaustion mechanics to non-player entities, allowing mobs to run out of energy and suffer combat debuffs.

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

Mobs must be explicitly added to this list to participate in the stamina system.
**Format:** `"EntityID;MaxAttacks;ExhaustionTicks;ProfileName"`

* `MaxAttacks`: The number of hits or shots a mob can perform before becoming exhausted.
* `ExhaustionTicks`: How long (in ticks) the exhaustion state lasts.

> **Note:** For ranged mobs, attack damage reduction in a profile will also reduce their arrow velocity while exhausted.

---

## ParCool Compatibility

Peak Stamina includes alpha-level support for the **ParCool** mod. As long as you have at least 1 stamina remaining, you can initiate a ParCool action. If the action costs more than your current stamina, you will drop to 0.

* `parCoolActionCosts`: Defines stamina costs for specific parkour moves.
**Format:** `"ActionName;START;Cost;CONTINUE;Cost"`

```toml
# Vault: 8.0 stamina instantly
"Vault;START;8.0"

# Wall Run: 15.0 to start, then 0.5/tick to maintain
"WallRun;START;15.0;CONTINUE;0.5"

```

(Note: Use a negative cost value to cause a parkour action to restore stamina instead.)

---

## Elytra Mechanics

Controls how flight is affected when a player runs out of stamina mid-air.

* `depletionElytra` (Default: `0.25`): Stamina drain per tick while flying.
* `disableElytraWhenExhausted` (Default: `true`): If true, the Elytra will aerodynamically stall and force-close when stamina hits 0.
* `exhaustedElytraDrag` (Default: `0.86`): Horizontal speed retained per tick during a stall.
* `exhaustedElytraGravity` (Default: `-0.025`): Extra vertical pull applied when stalled.
* `exhaustedElytraMinSpeed` (Default: `0.5`): Speed threshold below which the player is dropped from flight.

---

### Navigation

* [[PS: Commands and Attributes]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[Light Dust Home]] (Next Mod)

```

Would you like me to start on the **Light Dust** wiki pages next, or do you need any final tweaks to the Peak Stamina documentation?

```