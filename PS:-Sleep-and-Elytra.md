# Sleep and Elytra

This page covers fatigue recovery mechanics and the elytra stall system. These settings are located in `config/peak_stamina/common.toml`.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file) with the exception of a few configs that require you to leave the world and rejoin the world.
## Sleep and Fatigue Recovery

Fatigue accumulates when staying at low stamina, but it can be managed through rest and specialized food.

* `sleepMode` (Default: `DEFAULT`): Controls how fatigue decays.
    * `DEFAULT`: Fatigue decays naturally over time. Sleeping and eating fatigue-curing food both reduce it.
    * `HARDCORE`: Fatigue never decays on its own. You must sleep or eat fatigue-curing food to remove it.
* `sleepFatigueReduction` (Default: `20.0`): Flat amount of fatigue penalty removed after a successful sleep. Set to a high number to fully clear it.
* `penaltyRecoveryDelay` (Default: `100`): Ticks (5 seconds) before fatigue begins healing after your stamina returns to a safe level.

> Note: Only food tagged with `CURE;FATIGUE;value` will cure fatigue. See the Items and Consumables page for details.

---

## Elytra Mechanics

Controls what happens when a player runs out of stamina mid-air.

* `depletionElytra` (Default: `0.25`): Stamina drain per tick while flying.
* `disableElytraWhenExhausted` (Default: `true`): If true, the Elytra will aerodynamically stall and force-close when stamina hits 0.
* `exhaustedElytraDrag` (Default: `0.86`): Horizontal speed retained per tick during a stall. Lower values mean faster deceleration.
* `exhaustedElytraGravity` (Default: `-0.025`): Extra vertical gravity per tick during a stall.
* `exhaustedElytraMinSpeed` (Default: `0.5`): Speed threshold below which the Elytra force-closes and drops the player.
* `exhaustedElytraTickInterval` (Default: `3`): How often in ticks drag physics are applied.

***

### Navigation
* [[PS: Base Settings]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[PS: Weight System]] (Next)