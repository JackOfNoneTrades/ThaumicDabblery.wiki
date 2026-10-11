# Witches' Kettle recipes

Use `mods.witchery.Kettle` to add, edit and remove kettle recipes. Supports Witchery 0.24.1 with either CurseForge or GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.Kettle;

Kettle.addRecipe("custom:diamond", [
    <minecraft:dirt>, <minecraft:cookie>, <minecraft:apple>,
    <minecraft:coal>, <minecraft:stick>, <minecraft:wheat>
], <minecraft:diamond>, 1000);
```

Arguments are recipe ID, six ingredients, output and optional altar power. Omit power for a recipe that needs no altar. New IDs must start with `custom:` and contain only letters, digits, underscores, dots, slashes or hyphens after that prefix.

New recipes default to a purple brew, any dimension, no required familiar, no clothing bonus and inclusion in **Witchcraft: Brews and Infusions**. Recipe edits also appear in NEI, including all output alternatives, ingredient usages, altar costs and collection requirements.

## Ingredients and collection

- Exactly **six** single, exact item stacks are required. Order does not matter. Repeat an item in the array to require it more than once.
- Input quantities, ore dictionary ingredients, wildcard metadata, NBT and transformations are unsupported. Glass bottles are reserved for collecting the output and cannot be ingredients.
- Outputs support quantities and NBT, within the item's stack limit.
- Drop ingredients **individually**. Witchery consumes a whole dropped stack as one ingredient slot. A stack of six dirt is not six separate ingredients. Ingredient containers are not returned.
- The kettle needs a full bucket of water and fire below it. Invalid ingredients or missing fire spoil the contents as usual. Insufficient altar power makes it wait.
- Power is charged once when the recipe completes. Cauldron chalk-circle discounts do not apply.
- Collect with glass bottles, even when the result is an ordinary item. Each right click exchanges one bottle for one result item. Automation needs bottles in the kettle and spends one per extracted item. The water clears after the last result is collected.

If recipes overlap, the most recently added custom recipe takes priority over earlier custom and native recipes. Setters keep a recipe's position in that order. During incomplete brewing, the color follows the first recipe that still matches the ingredients present.

## Editing recipes

```zenscript
Kettle.setIngredients("custom:diamond", [
    <minecraft:dirt>, <minecraft:dirt>, <minecraft:apple>,
    <minecraft:coal>, <minecraft:stick>, <minecraft:wheat>
]);
Kettle.setOutput("custom:diamond", <minecraft:diamond>.withTag({special: 1}) * 2);
Kettle.setPower("custom:diamond", 500);
Kettle.setColor("custom:diamond", 0x8844FF);
Kettle.setDimension("custom:diamond", 0);
Kettle.clearDimension("custom:diamond");
Kettle.setFamiliar("custom:diamond", "cat");
Kettle.setBonus("custom:diamond", 1);
Kettle.setInBook("custom:diamond", false);
```

| Method | Meaning |
| --- | --- |
| `setIngredients(id, ingredients)` | Replace the six required items. |
| `setOutput(id, output)` | Change result, quantity and optional NBT. |
| `setPower(id, power)` | Set a finite, nonnegative altar cost. Zero requires no altar. |
| `setColor(id, rgb)` | Set RGB from `0x000000` to `0xFFFFFF`. Black is valid. |
| `setDimension(id, dimension)` | Require that dimension: `0` is the Overworld, `-1` is the Nether. |
| `clearDimension(id)` | Allow any dimension again. |
| `setFamiliar(id, name)` | Require `cat`, `toad` or `owl`, or use `none` to remove the requirement. |
| `setBonus(id, amount)` | Extra output per successful native clothing bonus roll. Zero disables bonus output. |
| `setInBook(id, visible)` | Show or hide the recipe in Witchery's book. Does not hide it from NEI. |
| `removeRecipe(id)` | Remove one recipe. |

A dimension restriction applies during brewing; attempting that combination in another dimension can spoil it. This API deliberately treats dimension `0` as the Overworld, unlike Witchery's internal unrestricted sentinel.

Familiar requirements apply when **collecting** the result. A required familiar prevents automated extraction. Clothing bonuses retain Witchery's existing probabilities and interactions with hats, robes and familiars. Two bonus rolls can succeed, so the configured amount must fit the result item's stack limit even when both succeed.

Each newly finished batch saves its own familiar requirement and bonus. Recipes can share an output without borrowing each other's collection rules. Finished batches retain those rules through script edits, removal and save/load. Older saved batches without this data fall back to Witchery's original output lookup.

## Native recipe IDs and removal

Run `/mt witcheryKettle`, or call:

```zenscript
Kettle.dump();
```

The dump in `minetweaker.log` lists IDs, ingredients, output, power, RGB color, dimension, familiar, bonus and book visibility. Native IDs use the original output registry name, metadata and alternative number; they stay the same when a recipe is edited.

```zenscript
Kettle.setPower("native:witchery:ingredient/121/0", 1000);
Kettle.removeRecipe("native:witchery:ingredient/121/1");
Kettle.removeRecipe("custom:diamond");
```

These two native IDs identify separate Infusion Base alternatives. Removing one leaves the other intact. Changes are undoable through MineTweaker reload; removing script lines restores the previous definitions.

Set `features.witcherykettle.enabled=false` to disable this integration, then reload scripts. Already finished batches retain their saved collection rules.
