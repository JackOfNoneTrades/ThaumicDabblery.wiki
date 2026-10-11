# Witches' Distillery recipes

Use `mods.witchery.Distillery` to add, edit and remove recipes. Supports Witchery 0.24.1 with either CurseForge or GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.Distillery;

Distillery.addRecipe("custom:diamond",
    [<minecraft:dirt>, <minecraft:cookie>],
    [<minecraft:diamond> * 2, <minecraft:emerald>,
     <minecraft:coal> * 3, <minecraft:redstone> * 4],
    2);

Distillery.addRecipe("custom:emerald",
    [<minecraft:stick>], [<minecraft:emerald>]);
```

Arguments are recipe ID, inputs, outputs and optional empty-clay-jar cost. Omit the last argument for zero jars. New IDs must start with `custom:` and contain only letters, digits, underscores, dots, slashes or hyphens after that prefix.

## Inputs, outputs and costs

- Specify one or two single input items. Their order does not matter. A one-input recipe requires the other input slot to be empty.
- Repeat an item twice to require one in each input slot. One stack in a single slot cannot satisfy both entries.
- Custom and edited recipes match exact item metadata. Input quantities, ore dictionary entries, wildcard metadata, NBT requirements and transformations are unsupported. Empty clay jars belong in the jar slot, not the input list.
- Specify one to four output stacks. Output quantities and NBT are supported within stack limits. The output array maps to the four result slots in order: top-left, top-right, bottom-left, bottom-right.
- Jar cost can range from zero to the clay jar stack limit. It is independent of the number of outputs.
- The native processing time and altar drain remain **800 working ticks**, or **40 seconds at 20 TPS**, at **0.6 altar power per working tick**. That is approximately **480 power per recipe**. A zero-jar recipe still needs altar power. These values are not configurable per recipe.
- One item from each occupied input slot and the configured jar count are consumed together when processing completes. Ingredient containers are not returned.

All required output slots must have space and matching item metadata/NBT before processing can run. An incompatible, full or differently tagged stack blocks the entire recipe; results are not silently discarded. Unused output slots do not need to be empty.

Recipes appear in NEI and **Witchcraft: Distilling**. NEI lists every matching recipe for an ingredient, jar or output, including secondary outputs. Custom and edited book pages show output quantities. Shift-click recognizes registered distillery ingredients and puts empty clay jars in their dedicated slot.

## Editing and removing recipes

```zenscript
Distillery.setInputs("custom:diamond", [<minecraft:dirt>, <minecraft:apple>]);
Distillery.setOutputs("custom:diamond", [<minecraft:diamond>.withTag({special: 1}) * 2]);
Distillery.setJars("custom:diamond", 1);
Distillery.removeRecipe("custom:emerald");
```

Use the same methods for native recipe IDs. Run `/mt witcheryDistillery` or call:

```zenscript
Distillery.dump();
```

The dump in `minetweaker.log` lists each ID, its inputs, outputs with quantities/NBT, and jar cost. Native IDs have the form `native:<first-output registry name>/<metadata>/<alternative number>`. They stay the same when you edit the recipe. Removing one ID removes only that recipe.

When inputs match multiple recipes, the most recently added custom recipe wins over earlier custom and native recipes. Setters retain the recipe's position. If the selected recipe needs more jars or its output slots are blocked, the machine waits; it does not fall back to a cheaper recipe.

Changes are undoable through MineTweaker reload. Removing script lines restores the previous recipes. Identical recipes preserve in-progress work through reload and save/load. Changing or removing the active recipe resets its unfinished cycle; the inputs and jars remain, but power already spent is not refunded. Power interruptions pause progress. Missing ingredients/jars or blocked outputs reset progress, following the native processing rules. Old saves without a recorded recipe signature start a fresh cycle once.

Set `features.witcherydistillery.enabled=false` and reload scripts to disable this integration.
