# Universal Integrations (aka Universal Compats)

This page will explain how to use each of the systems inside this section as well as provide documentation on what is accepted as each argument. These settings are located in `config/peak_stamina/lists.toml`
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file). [Version 1.8.15+ only]

----------

#### How to Find Player NBT Data In-Game

To link Peak Stamina to another mod, you need to know exactly what the other mod calls its data. You can find this out easily in-game using vanilla commands:

1.  Join your world with the target mod installed.
    
2.  Type the following command in chat: `/data get entity @s`
    
3.  Press Enter. This will dump all of your player's data into the chat. Because there is so much data, it is highly recommended to open your `.minecraft/logs/latest.log` file in a text editor to read it easily.
    
4.  Search through the data for the name of the mod you want to link. Most modded player stats are saved near the bottom inside a section called `ForgeCaps` but not always (make sure to check).
    
5.  Once you find the stat (e.g., `"thirstLevel": 15`), look at the "folders" it is inside to build your NBT Path.
    

#### Nested NBT Paths

Use `.` to navigate inside nested NBT tags, chaining as many levels as needed to reach the value you found using the command above:

```
# ForgeCaps tag → legendarysurvivaloverhaul:thirst tag → hydrationLevel value 
"ForgeCaps.legendarysurvivaloverhaul:thirst.hydrationLevel" 

# ForgeCaps tag → legendarysurvivaloverhaul:temperature tag → temperature value 
"ForgeCaps.legendarysurvivaloverhaul:temperature.temperature" 

# ForgeCaps tag → somemod:player_stats tag → skills tag → mining_level value 
"ForgeCaps.somemod:player_stats.skills.mining_level"
```

> **Troubleshooting Forge:** If the correct path still doesn't work, try prefixing with `ForgeCaps.` followed by the rest of the path. Example: `"NBT;ForgeCaps.legendarysurvivaloverhaul:temperature.temperature;*<;12;40;2.0;65535;❄"` and vice versa.

> **Troubleshooting NeoForge:** If you are on NeoForge 1.21.1 and a simple path doesn't work, ensure you are prefixing it with neoforge:attachments (not forgecaps). followed by the rest of the path.

```
# neoforge:attachments tag → legendarysurvivaloverhaul:thirst tag → hydrationLevel value 
"neoforge:attachments.legendarysurvivaloverhaul:thirst.hydrationLevel" 
```

----------

## Universal Penalties (NBT & Status Effects)

Link any mod's data: thirst, temperature, radiation, magic: to the stamina system using comparators. Supports gradual buildup or instant application.

-   `universalPenalties`: The list of rules defining external penalties.
-   `showIcons` _(Default: `true`)_: Toggle penalty icons on the HUD. _(Located in `peak_stamina-client.toml`. Check your version's config comments for availability.)_

**Format:** `"Type;Key;Comparator;Threshold;WorstValue;MaxPenalty;ColorInt;IconText"`

| Parameter  |Description                                                                                                           |
| ---------- |--------------------------------------------------------------------------------------------------------------------- |
| <strong>Type</strong> |<code>NBT</code> (checks player data) or <code>EFFECT</code> (checks potion amplifier/level).                         |
| <strong>Key</strong> |The NBT path (e.g., <code>thirstLevel</code>) or Effect ID (e.g., <code>minecraft:poison</code>).                     |
| <strong>Comparator</strong> |Logic for calculating the penalty. See comparator modes below.                                                        |
| <strong>Threshold</strong> |The safe value where penalty starts (0%).                                                                             |
| <strong>WorstValue</strong> |In SCALE mode: The value where penalty reaches 100%.<br>In MULTIPLIER mode: The Maximum total penalty allowed (Hard Cap). |
| <strong>MaxPenalty</strong> |In SCALE mode: Total penalty amount at WorstValue.<br>In MULTIPLIER mode: Penalty amount per 1 unit of difference.    |
| <strong>ColorInt</strong> |Decimal color code for the HUD overlay (e.g., <code>16711680</code> is Red).                                          |
| <strong>IconText</strong> |Emoji or text to display on the bar. Write <code>none</code> to disable. 

> `EFFECT` checks the amplifier, not the displayed level. Amplifier `0` = Level I.

#### Scale Modes

| Operator | Behavior |
| :--- | :--- |
| `>` | Linear penalty as value rises above Threshold, maxing at WorstValue. |
| `<` | Linear penalty as value falls below Threshold, maxing at WorstValue. |


#### Multiplier Modes

| Operator | Behavior |
| :--- | :--- |
| `*` | Each point above Threshold adds MaxPenalty, capped at WorstValue. Formula: `(Current - Threshold) * MaxPenalty` |
| `*<` | Each point below Threshold adds MaxPenalty, capped at WorstValue. Formula: `(Threshold - Current) * MaxPenalty` |

Prefix any operator with `!` (e.g., `!>`, `!*<`) to apply the penalty instantly rather than building up gradually.

The 8th argument (IconText) sets what appears on the bar. Type any character or emoji directly (e.g., `💧`, `🔥`), or use `none` to hide it.


#### Examples
```
# Linear penalty as thirst level falls below 6
"NBT;thirstLevel;<;6;0;20.0;38143;💧"
```

**Cold Sweat (Heat & Cold):**
```
# Linear penalty for extreme heat (> 2) or extreme cold (< 2)
"NBT;targetTemperatureLevel;>;2;4;20.0;16724016;🔥"
"NBT;targetTemperatureLevel;<;2;0;20.0;65535;❄"
```

**Multiplier (Thirst):**
```
# Each point below 6 adds 2.0 penalty, capped at 30
"NBT;thirstLevel;*<;6;30;2.0;38143;💧"
```

**Multiplier (Poison Effect):**
```
# Each amplifier level adds 5.0 penalty, capped at 50
"EFFECT;minecraft:poison;*;0;50;5.0;4488448;☣"
```

**Instant Application:**
```
# Instantly applies the penalty using the ! prefix
"EFFECT;hordes:infected;!*;0;80;10.0;8388736;🦠"
```

----------

## Universal Buffs (NBT & Status Effects)

Works identically to Universal Penalties, but grants Bonus Stamina instead of penalizing the player.

* `universalBuffs`: The list of rules defining external buffs.
* `universalBuffRegenWhileActive` *(Default: `false`)*: If false, Bonus Stamina from PASSIVE/BOTH modes pauses regeneration while the player is actively draining stamina or on regen cooldown.

**Format:** `"Type;Key;ActionMode;Threshold;LimitOrCooldown;Amount;BurstAmount;ScalingFactor"`

> `BurstAmount` is exclusive to `BOTH` modes. `ScalingFactor` is exclusive to `MULTIPLIER` modes.

**Action Modes:**

| Action Mode | Behavior |
| :--- | :--- |
| `PASSIVE_OVER` / `PASSIVE_UNDER` | Regenerates Bonus Stamina per second while the stat is above/below Threshold. |
| `BURST_OVER` / `BURST_UNDER` | Instantly grants Bonus Stamina once when the stat crosses Threshold. |
| `BOTH_OVER` / `BOTH_UNDER` | Grants a one-time burst when crossing Threshold, then regenerates passively up to the hardcap. |

Append `_MULTIPLIER` to any mode (e.g., `PASSIVE_OVER_MULTIPLIER`) to scale the effect based on how far past the threshold the player is.

**LimitOrCooldown** is context-dependent: for PASSIVE/BOTH modes it sets the Bonus Stamina hardcap; for BURST modes it sets the cooldown in ticks before the burst can re-trigger.

**Examples:**

**Passive (Regeneration Effect):**
```toml
# Generates 1.0/sec while active, cap 20.0
"EFFECT;minecraft:regeneration;PASSIVE_OVER;-1;20.0;1.0"
```

**Burst + Passive (NBT Mana Stat):**
```toml
# Burst of 30.0 when mana exceeds 50, then 2.0/sec passively up to cap 100.0
"NBT;player_mana;BOTH_OVER;50;100.0;2.0;30.0"
```

**Multiplier (Strength Effect):**
```toml
# Strength I (Amp 0): 1.25x -> 2.5/sec, cap 25.0
# Strength II (Amp 1): 1.50x -> 3.0/sec, cap 30.0
"EFFECT;minecraft:strength;PASSIVE_OVER_MULTIPLIER;-1;20.0;2.0;1.25"
```

## ParCool Compatibility

Peak Stamina includes support for the **ParCool** mod. As long as you have at least 1 stamina remaining, you can initiate a ParCool action. If the action costs more than your current stamina, you will drop to 0.

* `parCoolActionCosts`: Defines stamina costs for specific parkour moves.
**Format:** `"ActionName;START;Cost;CONTINUE;Cost"`

```toml
# Vault: 8.0 stamina instantly
"Vault;START;8.0"

# Wall Run: 15.0 to start, then 0.5/tick to maintain
"WallRun;START;15.0;CONTINUE;0.5"

```

> **Note:** Use a negative cost value to cause a parkour action to restore stamina instead.

---

## Combat Roll Compatability

You can only use a roll when you have sufficient stamina to initiate one. Otherwise you can't.

- `combatRollCost`: How much each roll costs.

----------

### Navigation

* [[PS: Items and Consumables]] (Previous)

* [[Peak Stamina Home]] (Home)

* [[PS: HUD and Visuals]] (Next Section)