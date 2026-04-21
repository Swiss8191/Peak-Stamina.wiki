# Combat, Sleep, and Elytra

This page covers the combat & dynamic weapon weight mechanics, fatigue recovery mechanics, and the elytra stall system. These settings are located in `config/peak_stamina/common.toml`.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file). [Version 1.8.15+ only]

----------

## Combat & Dynamic Weapon Weight

Peak Stamina separates combat into two distinct actions: Successful Attacks (hitting an entity) and Missed Attacks (swinging at the air). You can toggle on or off the Dynamic Weight Scaling system.

#### The Weight Scaling Formula

When weight scaling is enabled, the stamina drained by an attack is multiplied by a calculated weight factor based on the weapon you are holding.

The formula used by the mod is:

`Multiplier = 1.0 + (((WeaponWeight - Normalizer) / Normalizer) * ScaleFactor)`

-   **Normalizer:** This is your base value. If a weapon's weight exactly matches the normalizer, the multiplier is exactly `1.0x` (meaning it costs the base stamina amount).
    
-   **Scale Factor:** This controls the intensity of the weight curve. A factor of `1.0` means linear scaling (a weapon twice as heavy costs twice as much stamina). A factor of `0.5` means a weapon twice as heavy only costs 50% more stamina.
    
-   **Min/Max Bounds:** After the formula runs, the multiplier is clamped between your configured minimum and maximum limits so light weapons don't become completely free, and heavy weapons don't instantly drain your entire bar.
    

**Example Calculation:**

> _Base Attack Cost = 3.45 | Normalizer = 3.0 | Scale Factor = 1.0_
> 
> -   **Holding a Stone Sword (Weight 3.0):** Multiplier is 1.0x. Cost = 3.45 stamina.
>     
> -   **Holding a Heavy Greatsword (Weight 6.0):** Multiplier is 2.0x. Cost = 6.9 stamina.
>     
> -   **Holding a Dagger (Weight 1.5):** Multiplier is 0.5x. Cost = 1.72 stamina.
>     

#### Hit Attack Settings

These settings apply when your swing successfully connects with a target.

-   `depletionAttack` (Default: `3.45`): Base stamina drained per successful attack.
    
-   `attackCostScalesWithWeight` (Default: `true`): Enables or disables the dynamic weight formula for successful hits.
    
-   `attackWeightNormalizer` (Default: `3.0`): The baseline weapon weight that results in exactly a 1.0x stamina cost multiplier.
    
-   `attackWeightScaleFactor` (Default: `1.0`): How intensely weight affects the attack cost.
    
-   `attackWeightMinMultiplier` (Default: `0.4`): The absolute minimum stamina cost multiplier.
    
-   `attackWeightMaxMultiplier` (Default: `5.0`): The absolute maximum stamina cost multiplier.
    

#### Missed Attack Settings

You can configure missed attacks to drain different amounts of stamina, and scale differently with weight, compared to successful hits.

-   `depletionMissedAttack` (Default: `1.0`): Base stamina drained when swinging at the air.
    
-   `missedAttackCostScalesWithWeight` (Default: `true`): Enables or disables the dynamic weight formula for missed attacks.
    
-   `missedAttackWeightNormalizer` (Default: `3.0`): The baseline weapon weight for a 1.0x multiplier on missed attacks.
    
-   `missedAttackWeightScaleFactor` (Default: `1.0`): How intensely weight affects the missed attack cost.
    
-   `missedAttackWeightMinMultiplier` (Default: `0.4`): The minimum possible stamina cost multiplier for missed attacks.
    
-   `missedAttackWeightMaxMultiplier` (Default: `5.0`): The maximum possible stamina cost multiplier for missed attacks.
    

----------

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