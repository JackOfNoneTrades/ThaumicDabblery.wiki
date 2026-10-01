> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Thaumic Horizons creature infusion recipes

Requires Thaumic Horizons, MineTweaker/CraftTweaker, and either CurseForge or GTNH ModTweaker.
Put these calls in ordinary `scripts/*.zs` files. Changes can be reloaded with `/mt reload`.

### Find recipe keys

Run `/mt creatureInfusions` to list the available keys, research requirements, instability, essentia costs,
pedestal items and active/removed status in `logs/minetweaker.log`.

Creature upgrades have keys such as `upgrade:4` (Diamond Skin). Transformations include both entity IDs,
for example `transform:Cow->ThaumicHorizons.ChocolateCow`. Keys are case sensitive.
Including the input creature distinguishes recipes such as the sheep and spider routes to a Sheeder.
These upgrade IDs are separate from [player self-infusion IDs](Self-Infusions).

### Add a custom mob transformation

```zenscript
import mods.thaumichorizons.CreatureInfusion;

CreatureInfusion.addRecipe(
    "custom:pig_to_pigman", "MY_RESEARCH",
    "Pig", "PigZombie",
    2, "exanimis 8",
    [<minecraft:rotten_flesh>]
);

CreatureInfusion.addPage(
    "MY_RESEARCH", "custom:pig_to_pigman",
    <minecraft:spawn_egg:90>, // Central display: pig
    <minecraft:spawn_egg:57>  // Output display: zombie pigman
);
```

Create `MY_RESEARCH` first with the usual [research scripting](Research), or use an existing research key.
`addRecipe(key, research, inputEntity, outputEntity, instability, aspects, components)` registers a new
transformation. Keys must be unique and begin with `custom:`; the remaining name can contain letters,
numbers, underscores, dots, slashes and hyphens. Both entity names are case sensitive registered IDs.
Vanilla and registered modded creatures are supported. Input matching uses the exact entity class, so a
`Zombie` recipe does not also match `PigZombie`. Multiple recipes for the same input/output pair can use
different keys and ingredients.

Custom recipes are appended after existing recipes. The first matching recipe wins; remove or change an
earlier conflicting recipe if necessary. `setRecipe` and `removeRecipe` also accept custom keys. Editing
a custom recipe preserves its input and output species. Duplicate `addRecipe` keys are rejected.

The output is a fresh creature with its own default attributes and the source's custom name. Source health,
equipment, ownership, age, potion effects, existing infusions and other NBT are not copied. The new creature
records this transformation's essentia cost and is marked persistent. This does not run natural-spawn
initialization, such as random equipment or jockey generation.

Undead inputs are enabled only for explicit custom recipes; native upgrades remain unavailable to undead
mobs. Players, non-mob entities, golems, merchants/NPCs and Horizons-banned input classes are rejected.
Output entities must be registered concrete mobs with a standard world constructor.

### Choose the book icons

`addPage(research, recipeKey, inputIcon, outputIcon)` appends a native infusion diagram to the chosen research.
The two icons are independent display-only item stacks; they are not ingredients or item rewards. Spawn
eggs are just one option. Other items, metadata and NBT display names work too. Each icon must be one
concrete item without wildcard metadata.

The recipe must already be active when adding its page. Pages can reference custom or native recipe keys
and can be placed in multiple researches. Their costs and ingredients follow later edits; removing the
recipe hides the associated pages. Removing the page call and reloading removes that page. These diagrams
do not register ordinary item-infusion crafting recipes.

### Edit a recipe

```zenscript
import mods.thaumichorizons.CreatureInfusion;

// Diamond Skin: retain its native effect, but change the recipe.
CreatureInfusion.setRecipe(
    "upgrade:4", "infusionVat", 3, "tutamen 8, terra 4",
    [<minecraft:diamond>, <minecraft:iron_ingot>]
);

// Cow to Chocolate Cow: retain the required creature and transformation.
CreatureInfusion.setRecipe(
    "transform:Cow->ThaumicHorizons.ChocolateCow", "cowInfusion", 1, "victus 4",
    [<minecraft:cookie>, <minecraft:cookie>]
);
```

`setRecipe(key, research, instability, aspects, components)` replaces an existing recipe. It also restores
and redefines a recipe removed earlier in the script. Its position in the native recipe list is preserved;
when several recipes match, Horizons still selects the first match.

- `key`: an existing key from `/mt creatureInfusions`.
- `research`: an existing research key, or `""` for no research requirement.
- `instability`: an integer from 0 through 33. Higher values would crash Horizons' native instability calculation.
- `aspects`: comma-separated aspect tags and positive amounts, or `""` for no essentia cost.
  Custom registered aspects are supported. Repeated tags add their amounts together.
- `components`: at least one item. Each entry represents one pedestal item. Repeat entries to require
  multiple items; stack multipliers do not increase the number of required pedestal items. Metadata,
  NBT and the native Horizons matching rules are preserved.

The creature requirement, resulting creature or upgrade, and native restrictions stay attached to the recipe.
`setRecipe` edits existing effects. Use `addRecipe` for new mob transformations; creating new upgrade effects
is not supported. Unknown or ambiguous keys and invalid costs are rejected before changing the recipe.

### Remove a recipe

```zenscript
mods.thaumichorizons.CreatureInfusion.removeRecipe("upgrade:4");
mods.thaumichorizons.CreatureInfusion.removeRecipe("transform:Cow->ThaumicHorizons.ChocolateCow");
```

Removal also hides the corresponding native recipe page. Other pages and the research entry remain.
Removing the same recipe twice has no additional effect.

### Thaumonomicon and reloads

Edits update the corresponding native Thaumonomicon recipe pages, including their ingredients, essentia and
instability. Pages stay in their original research entry, even if the recipe's research requirement changes.
Removing these calls and reloading restores the original recipes, priority and pages exactly, including any
original differences between Horizons' displayed and actual costs. Pages deliberately replaced or cleared
before an edit are left alone.

Install the same scripts on the server and clients. An infusion already started in a vat keeps its captured
recipe through a script reload; edits affect future infusions. Custom transformation outputs are saved with
the vat, so an infusion can finish after its script is removed or after a restart, including when MineTweaker/ModTweaker is absent. Thaumic
Dabblery, Horizons and the output mob's mod must still be installed. If a saved output cannot be created, the
source creature is retained and an error is logged; already paid ingredients and essentia are not refunded.

Verified with Thaumic Horizons 1.8.24, GTNH ModTweaker 0.14.0 and CurseForge ModTweaker 0.9.6.
