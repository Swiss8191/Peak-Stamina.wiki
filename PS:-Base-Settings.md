
# Base Settings

This page covers the fundamental gameplay values for Peak Stamina, primarily located in `config/peak_stamina/common.toml`. There is not much to explain here...

> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file) with the exception of a few configs that require you to leave the world and rejoin the world. [Version 1.8.15+ only]

## Master Switches

* `enableStamina` (Default: `true`): Master toggle for the entire stamina system.
* `disableInCreative` (Default: `true`): Excludes players in Creative mode from stamina drain and penalties.
* `disableInSpectator` (Default: `true`): Excludes players in Spectator mode from the system.
* `initialMaxStamina` (Default: `100.0`): The base maximum stamina for all players before modifiers are applied.

## Action Costs

Action costs define how much stamina is consumed for specific movements. Setting a value to `0` disables the cost for that action. Using a negative value will cause the action to restore stamina instead of draining it.

* `depletionSprint` (Default: `0.15`): Drain per tick while running.
* `depletionJump` (Default: `0.85`): Instant drain on jump.
* `depletionAttack` (Default: `3.45`): Instant drain on a successful weapon swing.
* `depletionMissedAttack` (Default: `1.0`): Instant drain on a missed swing.
* `depletionBlockBreak` (Default: `1.1`): Instant drain when a block is broken.
* `depletionBlockPlace` (Default: `1.1`): Instant drain when a block is placed.
* `depletionClimb` (Default: `0.7`): Drain per tick while on ladders.
* `depletionSwim` (Default: `0.05`): Drain per tick while in water.
* `itemInterruptionCooldown` (Default: `120`): Ticks an item remains unusable if you run out of stamina while using it.

## Recovery

Recovery settings control how quickly players regain stamina when not performing exhausting actions.

* `recoveryPerTick` (Default: `0.36`): Base regeneration speed per tick.
* `recoveryRestMult` (Default: `1.45`): Multiplier applied when the player is standing still.
* `recoveryClimbMult` (Default: `0.7`): Multiplier applied when resting on a ladder.
* `recoveryDelay` (Default: `50`): Ticks (2.5 seconds) before regeneration begins after performing a stamina-draining action.

## Enchantments
> These values act as multipliers. For example, `0.15` means a 15% reduction, and `0.60` means a 60% reduction.

- `lightweightLvl1` _(Default: `0.25`)_: Weight reduction multiplier for the Lightweight I enchantment.
- `lightweightLvl2` _(Default: `0.50`)_: Weight reduction multiplier for the Lightweight II enchantment.
- `lightweightLvl3` _(Default: `0.75`)_: Weight reduction multiplier for the Lightweight III enchantment.
- `tirelessLvl1` _(Default: `0.20`)_: Stamina cost reduction multiplier for the Tireless I enchantment.
- `tirelessLvl2` _(Default: `0.40`)_: Stamina cost reduction multiplier for the Tireless II enchantment.
- `tirelessLvl3` _(Default: `0.60`)_: Stamina cost reduction multiplier for the Tireless III enchantment.

## Penalties and Limits

These values define the "floor" and "ceiling" of the stamina system and how fatigue functions.

* `minMaxStamina` (Default: `10.0`): The hard floor for maximum stamina. Penalties can never reduce your max stamina below this value.
* `fatigueThreshold` (Default: `0.25`): Stamina percentage at which fatigue begins to accumulate.
* `fatigueDurationToPenalty` (Default: `180`): Ticks spent below the threshold before the fatigue penalty activates.
* `maxExertionPenalty` (Default: `30.0`): Maximum stamina reduction caused by fatigue.
* `maxHungerPenalty` (Default: `30.0`): Maximum stamina reduction caused by low food levels.
* `hungerPenaltyThreshold` (Default: `6`): Food level (3 shanks) where hunger penalties begin.

---

### Navigation

* [[Peak Stamina Home]]
* [[PS: Combat, Sleep, and Elytra]] (Next Section)

---