# Spinning Wheel recipes

Use `mods.witchery.SpinningWheel` to add, edit and remove Witchery 0.24.1 recipes. Supports both CurseForge and GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.SpinningWheel;

// Recipe ID, main input, modifiers, output
SpinningWheel.addRecipe("custom:thread",
    <minecraft:wool> * 2,
    [<minecraft:redstone>, <minecraft:glowstone_dust>],
    <minecraft:string> * 4);

SpinningWheel.addRecipe("custom:diamond",
    <minecraft:stick> * 3, [], <minecraft:diamond>);
```

## Ingredients and output

- The main input supports a stack count, up to its stack limit.
- Supply zero to three modifiers. Their order does not matter. Each entry requires a separate modifier slot and consumes one item. Repeat an ingredient to require it in multiple slots; a single larger stack cannot satisfy multiple entries.
- Extra modifiers are ignored and left in the machine, following native matching behavior.
- Inputs and modifiers use exact item metadata. Input NBT requirements, wildcard metadata, ore dictionary ingredients and transformations are unsupported. Modifiers must have a count of one.
- The output supports quantities and NBT, within its stack limit. Different NBT in the existing output blocks processing instead of merging incompatible items.
- Ingredient containers are not returned.

The machine retains its native **300 working ticks**, or **15 seconds at 20 TPS**, at **0.6 altar power per working tick**. That is approximately **180 power per craft**. Inputs are consumed together when the output is produced. Power loss pauses progress; missing ingredients or blocked output reset it.

Custom ingredients work with the native inventory and shift-click handling. NEI displays input/output quantities and every matching recipe. Output stacks are not listed as ingredients.

## Editing, removing and listing

```zenscript
SpinningWheel.setInput("custom:thread", <minecraft:wool> * 3);
SpinningWheel.setModifiers("custom:thread", [<minecraft:redstone>]);
SpinningWheel.setOutput("custom:thread", <minecraft:string>.withTag({special: 1}) * 8);
SpinningWheel.removeRecipe("custom:diamond");
SpinningWheel.dump();
```

Use `/mt witcherySpinningWheel` or `SpinningWheel.dump();` to list IDs, ingredients and outputs in `minetweaker.log`.

Built-in IDs use `builtin:<output registry name>/<metadata>/<alternative number>`. For example, the vanilla cobweb output is `builtin:minecraft:web/0/0`. These IDs remain stable when a recipe is edited or another recipe is removed. The same setters and removal method work on built-ins.

New IDs must start with `custom:` followed by letters, digits, underscores, dots, slashes or hyphens. The most recently added matching custom recipe takes priority; setters keep its existing position. A selected recipe with insufficient main-input quantity or blocked output waits instead of falling back to a cheaper recipe.

## Reload and configuration

Removing script lines and reloading restores the previous recipes. Identical definitions preserve progress across script reloads and save/load. Changing the active recipe resets progress; inputs remain, and power already spent is not refunded. Older saves without a recipe signature start a fresh cycle once.

Install scripts on the server; MineTweaker synchronizes them to clients. Single-player scripts belong in the instance's `scripts` directory.

Set `features.witcheryspinningwheel.enabled=false` and reload scripts to disable this integration. Invalid definitions log an error without partially changing a recipe, and later script lines can still run.
