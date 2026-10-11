# Witches' Oven recipes

Add, replace or disable Witchery 0.24.1 oven recipes with either CurseForge or GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.Oven;

Oven.addRecipe("custom:diamonds", <minecraft:dirt> * 2, <minecraft:diamond> * 3);
Oven.setByproduct("custom:diamonds", <minecraft:cookie> * 2, 2, 1.0, false);
Oven.setRequireJars("custom:diamonds", true);
```

This cooks two dirt into three diamonds and two cookies, consuming two empty clay jars. It waits until those jars and enough room for both outputs are available. Fuel and cooking speed follow the native oven rules.

## Main recipe

```zenscript
Oven.addRecipe("custom:my_recipe", input, output);
```

Each recipe needs a unique ID beginning with `custom:`. Inputs accept item stacks, wildcard metadata (`<minecraft:log:*>`), or ore entries (`<ore:logWood>`). Multipliers set the number consumed per craft. Tagged item inputs require exactly matching NBT; untagged inputs accept any NBT. Ore inputs use ore-dictionary item/metadata matching.

Outputs accept concrete item stacks with optional NBT and stack counts. Quantities must fit a single stack. Empty clay jars are reserved for the oven's jar slot and cannot be recipe inputs. Ingredient predicates, alternatives, transformations and input-container returns are not supported.

A new recipe has **no byproduct**. To change a native recipe, add a custom recipe matching its input and specify the desired outputs. Native recipes for unmatched inputs remain active, including their original fumes.

## Byproduct and jars

```zenscript
Oven.setByproduct("custom:my_recipe", <minecraft:cookie>);
Oven.setByproduct("custom:my_recipe", <minecraft:cookie> * 2, 2, 0.30, true);
Oven.clearByproduct("custom:my_recipe");
```

Arguments after the output are optional, in order:

| Argument | Default | Meaning |
| --- | --- | --- |
| `jars` | `1` | Empty clay jars consumed when the byproduct is produced, from 0 to 64. |
| `chance` | `0.30` | Base chance per completed craft, from 0 to 1. |
| `funnelBonus` | `true` | Apply Witchery's native side-funnel chance bonuses, capped at 100%. |

Ordinary side funnels add 25 percentage points each. Filtered funnels follow Witchery's configuration. The top funnel affects cooking speed, but does not increase the byproduct chance. Disabling the chance bonus does not disable funnel speed improvements.

Jars are consumed only when a byproduct is actually produced. Set `jars` to `0` for a byproduct that needs no jar. Set `chance` to `1.0` for guaranteed production when it can be collected. To guarantee no production, use `clearByproduct`, or set chance to zero **and** disable funnel bonuses.

```zenscript
Oven.setRequireJars("custom:my_recipe", true);
Oven.setRequireJars("custom:my_recipe", false); // Default
```

By default, the oven continues cooking if jars are missing or the byproduct slot is full; that craft's byproduct is lost. With `true`, it waits for enough jars and room for the byproduct before cooking. The chance still applies, so this does not guarantee a byproduct or consume jars on a failed roll. Define a byproduct with a positive jar cost before enabling this option.

Clearing the byproduct also clears the required-jar setting. The main output must always have enough space. Both output slots compare NBT before merging stacks.

## Removal and priority

```zenscript
Oven.removeInput(<minecraft:log:*>); // Disable those inputs in the oven only
Oven.addRecipe("custom:oak", <minecraft:log:0>, <minecraft:diamond>);

Oven.removeRecipe("custom:oak"); // Remove this custom definition
```

The **last matching add or exclusion wins**. Here all vanilla logs are blocked, then oak is given a custom recipe. Removing `custom:oak` exposes the earlier exclusion. With no matching rule, the oven uses its native recipe. Setters change a recipe in place without changing its priority.

Selection happens before checking quantities, jars or output space. A custom recipe that cannot currently run never falls back to another recipe. `removeInput` matches the input type regardless of its stack count. Neither removal operation changes ordinary furnace recipes.

## NEI, reload and configuration

NEI's native Witches' Oven category includes custom recipes and hides overridden or excluded native inputs. Custom entries show input/output quantities, byproducts and jar counts. Hover the byproduct or jars for the chance and collection policy. Main outputs, byproducts and inputs can all be used to look up recipes.

Run `/mt witcheryOven`, or call `Oven.dump();`, to write the ordered custom rules and remaining native furnace candidates to `minetweaker.log`.

Install multiplayer scripts on the server; MineTweaker synchronizes them to clients. Single-player scripts belong in the instance's `scripts` directory. Editing or removing definitions and reloading restores the appropriate previous rules. Reloading resets an active custom recipe's cooking progress; it does not refund fuel already burned.

`features.witcheryoven.enabled` defaults to `true`. Reload scripts after changing it. Invalid definitions log an error without applying a partial change.
