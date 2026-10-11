# Witches' Cauldron recipes

Add, edit and remove item-producing recipes in Witchery 0.24.1's cauldron with either CurseForge or GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.Cauldron;

Cauldron.addRecipe(
    "custom:diamond",
    [<minecraft:nether_wart>, <minecraft:dirt>],
    <minecraft:cookie>,
    <minecraft:diamond>,
    1000
);
```

Fill the cauldron with three buckets of water and bring it to a boil. Drop in one nether wart, then one dirt, then one cookie. The cookie is the **final trigger**. Crafting uses Witchery's normal ritual animation, altar check, chalk-circle modifiers, effects and water consumption.

## Adding a recipe

```zenscript
Cauldron.addRecipe(id, ingredients, trigger, output, basePower);
```

- `id` must be unique and start with `custom:`.
- `ingredients` is an array of zero to five ordinary ingredients, in an order Witchery will accept.
- `trigger` is the single item added last to start crafting.
- `output` supports stack quantities and NBT, within its stack limit.
- `basePower` is optional and defaults to `0`. Zero requires no altar.

An empty ingredient array makes a trigger-only recipe, like native meat cooking:

```zenscript
Cauldron.addRecipe("custom:cookie", [], <minecraft:cookie>, <minecraft:diamond>);
```

The examples are independent. Installing both makes the second cookie-trigger recipe take precedence.

### Ingredients and triggers

Inputs and the trigger must be single, exact item stacks. Wildcard metadata, ore entries, input NBT, multipliers and repeated ingredients are rejected. The trigger cannot also be an ordinary ingredient.

**Drop ingredients individually.** Witchery consumes an entire dropped stack but counts it as one ingredient; these recipes preserve that native behavior. Output multipliers do work.

Existing brewing ingredients retain their native behavior and conditions. For example, dirt needs an appropriate preceding ingredient such as nether wart. The supplied order is validated, including whether ingredients cancel each other. A newly supported item receives a neutral brewing action with no effect or power cost.

A trigger may be a new item or an existing item-crafting trigger. An item already used for another brewing role, such as diamond, cannot become a trigger. Ordinary ingredients cannot trigger other rituals. Gypsum, quicklime and ingredients with special removal behavior are rejected.

Recipe matching uses the required ingredient types, regardless of their admission order. Additional accepted ingredients do not prevent matching and are also lost when the cauldron empties.

## Editing and removing recipes

Run `/mt witcheryCauldron`, or call `Cauldron.dump();`, to list recipe IDs, ingredients, triggers, outputs and base costs in `minetweaker.log`.

Native IDs identify one alternative under a trigger, using registry names, metadata and the original alternative index. For example, `native:minecraft:porkchop/0/0` identifies cooked pork. IDs do not shift when another recipe is removed.

```zenscript
Cauldron.setIngredients("custom:diamond", [<minecraft:nether_wart>, <minecraft:dirt>]);
Cauldron.setTrigger("custom:diamond", <minecraft:wooden_hoe>);
Cauldron.setOutput("custom:diamond", <minecraft:diamond>.withTag({ritual: 1}) * 2);
Cauldron.setPower("custom:diamond", 500);

Cauldron.setOutput("native:minecraft:porkchop/0/0", <minecraft:cookie> * 2);
Cauldron.removeRecipe("native:minecraft:beef/0/0");
```

Each setter changes only that property. Removing a native alternative leaves its siblings intact. Invalid changes log an error without applying a partial edit, and later valid script lines can still run.

Custom recipes take precedence over native recipes sharing their trigger. Among custom recipes, the last matching addition wins. Setters do not change that priority. Native alternatives retain their original order.

## Altar power

`basePower` and `setPower` specify the **total recipe cost before chalk-circle modifiers**. Ingredient power costs are not added on top. Accepted values are integers from 0 to 1,073,741,823.

Without circles, Witchery multiplies the base by 1.4: a base cost of 100 needs and consumes 140 power. Native white and infernal circles apply their normal reductions and risks. NEI labels the configured amount as **Base power**.

Native recipes retain their normal accumulated ingredient costs until `setPower` is applied. Changing a recipe's power does not change the costs of sibling recipes or ordinary potion brewing.

## NEI, reload and configuration

The native cauldron category shows custom and edited recipes, hides removed or fully overridden recipes, and displays base power. Hover the last ingredient for the trigger reminder. Other ingredients explain their admission order.

Install multiplayer scripts on the server; MineTweaker synchronizes them to clients. Single-player scripts go in the instance's `scripts` directory. Removing definitions and reloading restores native recipes and removes unused temporary brewing actions.

Once a recipe has been triggered while this integration is active, its output and cost are saved in the brew. It can finish after scripts change or disappear, including after saving and loading the cauldron. Untriggered mixtures use the currently loaded definitions.

`features.witcherycauldron.enabled` defaults to `true`. Reload scripts after changing it. Already-captured crafts can still finish after the integration is disabled.

This feature handles item-producing recipes. Potion effects and other world-changing cauldron rituals retain their native behavior.
