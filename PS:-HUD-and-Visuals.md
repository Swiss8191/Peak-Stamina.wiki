
# HUD and Visuals

This page explains how to customize the appearance, animations, and behavior of the stamina bar. These settings are located in `config/peak_stamina/client.toml`.
> You do not need to restart your game or server when tweaking the mod! The new values will automatically apply in-game within a few seconds after saving the changes (saving the file). [Version 1.8.15+ only]

### Auto HUD System

The Auto HUD system allows the stamina bar to hide itself when not needed.

* `autoHudMode`: Determines how the bar enters and exits the screen.
    * `FADE`: Bar changes transparency.
    * `SLIDE`: Bar moves physically on/off screen.
    * `BOTH`: Bar fades and slides simultaneously.
* `autoHudSlideDir`: The direction the bar travels when hiding (`UP`, `DOWN`, `LEFT`, `RIGHT`).
* `autoHudLingerTime` (Default: `100`): How many ticks the bar stays visible after your stamina stops changing.
* `autoHudThreshold` (Default: `1.0`): Automatically shows the bar if stamina drops below this percentage (1.0 = 100%).
* `autoHudShowOnPenalties` (Default: `true`): Forces the bar to remain visible as long as any active penalty (Weight, Fatigue, Poison, etc.) is present.

---

### Animation and Easing

You can customize the "feel" of the HUD animations using different easing curves.

* `autoHudEasing`: The mathematical curve used for the slide/fade transitions.
    * `LINEAR`: Constant speed.
    * `SMOOTHSTEP`: Slow start and end, fast middle.
    * `EASE_OUT_SINE`: Decelerates towards the end.
    * `EASE_OUT_EXPO`: Rapidly slows down.
* `autoHudFadeInSpeed` / `autoHudFadeOutSpeed`: Controls how quickly the bar becomes transparent.
* `autoHudSlideInSpeed` / `autoHudSlideOutSpeed`: Controls the movement speed of the bar.
* `autoHudSlideDistance` (Default: `40`): The number of pixels the bar moves when sliding.

---

### Custom Tooltips 

This system allows you to define which stamina related statistics appear on item tooltips in game.
-   `enableTooltips` _(Default: `true`)_: Master switch to enable or disable stamina information on item tooltips.
-   `advancedTooltipsOnly` _(Default: `false`)_: If true, stamina tooltips will only appear when F3+H (Advanced Tooltips) is active in game.

**Format:** `"CONTENT_TYPE;PLACEMENT;LABEL_COLOR;VALUE_COLOR"`

| Parameter | Description |
| :--- | :--- |
| CONTENT_TYPE | The specific stamina stat or effect to display (e.g., `WEIGHT`, `INSTANT_STAMINA`). |
| PLACEMENT | Where the tooltip appears: `BOTTOM` (end of tooltip) or `BELOW_NAME` (immediately under the item name). |
| LABEL_COLOR | The color of the stat name (e.g., "Weight:"). See color list below. |
| VALUE_COLOR | The color of the numerical value or effect (e.g., "15.0"). See color list below. |

#### Available Content Types

-   `WEIGHT`: Displays the item's weight.
-   `ATTACK_COST`: Shows stamina drain per successful swing.
-   `MISSED_ATTACK_COST`: Shows stamina drain when swinging at air.
-   `USE_COST`: Shows instant cost on right-click.
-   `TICK_COST`: Shows continuous drain while holding/using.
-   `BLOCK_COST`: Shows stamina drain when blocking with a shield.
-   `INSTANT_STAMINA`: Displays how much stamina is restored upon consumption.
-   `BONUS_STAMINA`: Displays the amount of gold "Bonus Stamina" granted.
-   `REGEN_MODIFIER`: Shows the percentage boost or penalty to recovery speed.
-   `CURES`: Lists which penalties (Fatigue, Poison, etc.) the item removes.
> You can configure what will show in the tooltips for each of them as well.

#### Color Palette

You can use the following standard Minecraft color names for both labels and values:

`BLACK`, `DARK_BLUE`, `DARK_GREEN`, `DARK_AQUA`, `DARK_RED`, `DARK_PURPLE`, `GOLD`, `GRAY`, `DARK_GRAY`, `BLUE`, `GREEN`, `AQUA`, `RED`, `LIGHT_PURPLE`, `YELLOW`, `WHITE`.

#### Examples
The order in which you list these entries determines the order they appear in your tooltips. 

```
customTooltips = [
    "WEIGHT;BOTTOM;DARK_GRAY;WHITE",
    "ATTACK_COST;BOTTOM;DARK_GRAY;WHITE",
    "INSTANT_STAMINA;BOTTOM;DARK_GRAY;GREEN",
    "BONUS_STAMINA;BOTTOM;DARK_GRAY;GOLD",
    "CURES;BOTTOM;DARK_GRAY;WHITE"
]
```

> **Note:** Tooltips will only appear on items that actually possess the corresponding stat or effect. For example, a `WEIGHT` tooltip won't show on an item with 0 weight unless explicitly configured.

----------

## Visual Indicators

The stamina bar uses dynamic colors and icons to represent different states and external mod integrations.

### Penalty Overlays
When a penalty is active, a portion of your maximum stamina bar is "blocked" by a specific color:
* **Fatigue:** Dark Grey
* **Hunger:** Orange/Brown
* **Food Poisoning:** Purple
* **Weight:** Dark Blue
* **Universal Penalties:** Custom colors defined in `lists.toml`.

### Bonus Stamina
When Bonus Stamina (overflow) is active, the bar stacks on top of itself.
* **Overflow Shading:** Each new tier of bonus stamina is shaded slightly darker than the previous one.
* **Multipliers:** A label (e.g., `2x`, `3x`) appears on the left side of the bar to indicate how many "layers" of stamina you currently have.

### Penalty Icons
If `showIcons` is enabled, small symbols or text (defined in your Universal Penalties config) will appear on the bar to indicate exactly what is draining your capacity (e.g., 💧 for thirst or 🔥 for heat).

***

### Navigation
* [[PS: Universal Integrations]] (Previous)
* [[Peak Stamina Home]] (Home)
* [[PS: Commands and Attributes]] (Next Section)
