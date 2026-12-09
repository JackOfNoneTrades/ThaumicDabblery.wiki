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
a custom recipe preserves its input and output species, NBT settings and breach strength. Duplicate `addRecipe` keys are rejected.

By default, the output is a fresh creature with its own default attributes and the source's custom name. Source health,
equipment, ownership, age, potion effects, existing infusions and other NBT are not copied.
You can explicitly set output NBT as described below. The new creature
records this transformation's essentia cost and is marked persistent. This does not run natural-spawn
initialization, such as random equipment or jockey generation.

Undead inputs are enabled only for explicit custom recipes; native upgrades remain unavailable to undead
mobs. Players, non-mob entities and inputs that Horizons excludes from infusion are rejected, unless the
species is first permitted with [`allowTarget`](#allow-excluded-mobs-as-infusion-targets).
Output entities must be registered concrete mobs with a standard world constructor.

### Require input NBT and customize output NBT

After adding a custom transformation, optionally configure its entity tags:

```zenscript
CreatureInfusion.setEntityNBT(
    "custom:pig_to_pigman",
    {CustomName: "Subject"},
    {CustomName: "Experiment", IsBaby: 1 as byte}
);
```

`setEntityNBT(key, inputNBT, outputNBT)` applies to active `custom:` recipes. Both arguments are NBT compounds;
use `{}` or `null` for no input requirements or no output overrides. Calling it again replaces both settings.

- **Input:** every supplied tag must match. Nested compounds match only their supplied keys; unspecified tags
  are ignored. Lists and arrays match exactly, including their order, and numeric tag types must match.
  For example, use `1 as byte` for a byte tag, rather than the integer `1`.
- **Output:** nested compounds merge into a fresh output mob's default NBT. Lists, arrays and scalar values
  replace the corresponding tag. The source's custom name remains unless overridden with `CustomName`.
  Other source data is not copied. Tags must be understood by the output mob's own NBT reader.

The output's entity ID, UUID, position, rotation, motion, dimension and riding entity are controlled by the
transformation. Output tags `id`, `UUIDMost`, `UUIDLeast`, `Pos`, `Rotation`, `Motion`, `Dimension` and `Riding`
are rejected. The result remains persistent and records the transformation's essentia cost.

NBT requirements are checked before the infusion starts. If they do not match, the vat tries the next recipe
in the usual order. Existing recipes without these settings keep their previous behavior.

### Explode the vat and release the result

```zenscript
CreatureInfusion.setBreach("custom:pig_to_pigman", 4.0);
```

`setBreach(key, strength)` applies to active `custom:` recipes. A positive strength enables breach completion;
`0` disables it and leaves the result inside the vat normally. Strength must be finite and between 0 and 32.
Existing recipes default to disabled.

On completion, the result is constructed and its NBT applied first. Then, within the same server tick:

1. The original occupant is detached and the vat is disassembled into its ordinary component blocks.
2. Both central water blocks are removed.
3. A normal terrain-damaging explosion occurs at the center of the former water chamber, without igniting fires.
4. The new mob is spawned at the lower water block's position, after the explosion so the blast cannot damage it.

Glass-breaking and water sounds accompany the breach. The modified runic matrix above the vat is also
broken; its item drops after the explosion so the blast cannot destroy it. This follows normal block-drop
rules, including the `doTileDrops` game rule.

The normal failure routine that kills the subject and releases flux is skipped. Explosion damage to the vat's
component blocks and surroundings follows the chosen strength and normal explosion rules; a small blast need
not destroy every component or provide enough clearance for a very large mob. The result is never left inside
the vat for another infusion. Book icons remain independently configurable with `addPage`.

Breach completion does **not** automatically prohibit taming, recapture, or further infusions. Configure those
recipe restrictions separately with `blacklistInfusion` below.

### Blacklist an infusion for a mob species

```zenscript
// Instilled Loyalty and Diamond Skin, respectively.
CreatureInfusion.blacklistInfusion("Pig", "upgrade:7");
CreatureInfusion.blacklistInfusion("Pig", "upgrade:4");

// Native and custom transformations can also be blocked.
CreatureInfusion.blacklistInfusion("Cow", "transform:Cow->ThaumicHorizons.ChocolateCow");
CreatureInfusion.blacklistInfusion("Pig", "custom:pig_to_pigman");
```

`blacklistInfusion(mob, recipeKey)` takes a registered entity ID and an existing recipe key from
`/mt creatureInfusions`. Register custom recipes before referring to their keys. It applies to all mobs of
that **exact species**, regardless of how they were created; subclasses and other species are unaffected.
Multiple calls can block multiple recipes or species. Repeating the same pair is harmless.

The vat skips blocked recipes before consuming ingredients or essentia, and may select a different matching
recipe. Restrictions survive `setRecipe` edits and removal/redefinition of the same key. Removing the blacklist
call and reloading restores eligibility. Unknown entity IDs or recipe keys are rejected.

This only restricts starting the specified vat infusion. It does not prevent capturing the creature, block
unrelated taming systems, remove existing upgrades, or cancel an infusion already in progress. No breach setting
is required to use the blacklist, and blacklisting a recipe does not remove its Thaumonomicon page.

### Allow excluded mobs as infusion targets

```zenscript
CreatureInfusion.allowTarget("Ghast");
CreatureInfusion.allowTarget("VillagerGolem");
CreatureInfusion.allowTarget("Thaumcraft.Pech");
```

Thaumic Horizons refuses some mobs as vat infusion targets:

- golems (iron golems, snow golems and Thaumcraft golems), villagers and other merchants or NPCs, and undead
  mobs, together with every mob based on them;
- Ghasts, Endermen, Witches, Blazes, Magma Cubes, Pechs and Wisps. Horizons checks this list backwards:
  mobs based on these species are accepted, while plain Slimes are refused because Magma Cubes are listed.

`allowTarget(mob)` takes a registered entity ID and lets that **exact species** receive creature infusions
anyway: native upgrades, native and custom transformations, and Thaumic Horizons' creative Infusion Cheat.
Allowing a species does not allow related ones; allowing `Slime` leaves `LavaSlime` excluded. Call it before
an `addRecipe` that uses the mob as its input. Repeating a call is harmless. Removing the call and reloading
restores Horizons' exclusion. Unknown entity IDs and non-mob entities are rejected; players cannot be allowed.

Allowed mobs still follow `blacklistInfusion` and each recipe's normal conditions. For example, Instilled
Loyalty only starts on mobs with AI tasks, which Ghasts do not have.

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
recipe through a script reload; edits affect future infusions. Output NBT and breach strength are captured
when the infusion starts and saved with the vat. Custom transformation outputs are saved with
the vat, so an infusion can finish after its script is removed or after a restart, including when MineTweaker/ModTweaker is absent. Thaumic
Dabblery, Horizons and the output mob's mod must still be installed. If a saved output cannot be created, the
source creature is retained and an error is logged; already paid ingredients and essentia are not refunded.

Verified with Thaumic Horizons 1.8.24, GTNH ModTweaker 0.14.0 and CurseForge ModTweaker 0.9.6.
