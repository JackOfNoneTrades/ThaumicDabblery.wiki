## Vis Discounts

Vis discounts are integer percentage points. A scripted value replaces an item's native discount; the two values are
never added together. Aspect-specific values take precedence over the universal value for that aspect.

Negative values are also supported, incuring a penalty instead. if the discount is set to 0, the associated tooltip will be removed.

```zenscript
// Set a universal 5% vis discount.
mods.thaumcraft.VisDiscount.set(<minecraft:golden_helmet>, 5);

// Override only the Aer discount with 12%.
mods.thaumcraft.VisDiscount.set(<minecraft:golden_helmet>, <aspect:aer>, 12);
```

Only equipped armor and Baubles contribute. Expanded Baubles slots beyond the original four are supported.

## Thaumic Horizons self-infusion recipes

Player-vat recipes can be removed or added by infusion effect ID:

```zenscript
mods.thaumichorizons.SelfInfusion.removeRecipe(10);
mods.thaumichorizons.SelfInfusion.addRecipe(
    "chameleonSkin", 10, 7, "alienis 8", [<minecraft:diamond>]
);
```

`addRecipe` takes the research key, infusion ID, instability, essentia costs, and pedestal items. Use an empty research
key for no research requirement. Replacing an existing ID also updates its Thaumonomicon recipe page. New IDs are not supported.


Thaumic Horizons vat recipes can be replaced by infusion ID:

```zenscript
mods.thaumichorizons.SelfInfusion.removeRecipe(11);
mods.thaumichorizons.SelfInfusion.addRecipe(
    "thaumicdabbleryMysticBranch",
    11,
    10,
    "corpus 24, spiritus 32, humanus 16, motus 16, praecantatio 64",
    [<minecraft:cactus>]
);
```

The arguments to `addRecipe` are the research key, infusion effect ID, instability,
essentia costs, and pedestal items. An empty research key removes the research
requirement. Adding a new ID only defines its recipe; Java code must still implement
the corresponding player effect. Existing Thaumonomicon recipe pages are synchronized
with scripted removals and replacements.

The Mystic Hands integration also adds a creative-only Self item. Right-click it to apply the self-infusion directly.

## Thaumcraft research edits

Thaumic Dabblery makes ModTweaker's existing research movement and removal operations safe. Moving a non-virtual
research onto an occupied position is rejected with a descriptive MineTweaker error instead of losing the entry.
Removing research also detaches its key from parent, hidden-parent, and sibling links so the Thaumonomicon remains
usable. Undoing the action during a script reload restores both the research and its links.

### Research scan gates

Research can be hidden until the player completes one or more Thaumometer scans. Every `require...` call adds an
independent requirement, so calls for the same research key are combined with **AND**.

```zenscript
// BONEBOW is revealed only after scanning both a bow and a bone.
mods.thaumcraft.ResearchScanGates.requireItem("BONEBOW", <minecraft:bow>);
mods.thaumcraft.ResearchScanGates.requireItem("BONEBOW", <minecraft:bone>);

// MIRROR is revealed only after scanning an Enderman and an ender pearl.
mods.thaumcraft.ResearchScanGates.requireEntity("MIRROR", "Enderman");
mods.thaumcraft.ResearchScanGates.requireItem("MIRROR", <minecraft:ender_pearl>);

// Wildcards work too: any planks AND a cow.
mods.thaumcraft.ResearchScanGates.requireItem("TINYGLASSES", <minecraft:planks:*>);
mods.thaumcraft.ResearchScanGates.requireEntity("TINYGLASSES", "Cow");
```

Use `requireAnyItem` or `requireAnyEntity` to make one requirement accept alternatives. Alternatives within that one
call are combined with **OR**, while separate calls are still combined with **AND**.

```zenscript
// (red wool OR blue wool) AND (Cow OR Mooshroom)
mods.thaumcraft.ResearchScanGates.requireAnyItem(
    "BANNERS",
    [<minecraft:wool:14>, <minecraft:wool:11>]
);
mods.thaumcraft.ResearchScanGates.requireAnyEntity(
    "BANNERS",
    ["Cow", "MushroomCow"]
);
```

Clear every scripted requirement for an entry without deleting or recreating the research:

```zenscript
mods.thaumcraft.ResearchScanGates.clear("BANNERS");
```
 
While a gate is active, it replaces that entry's native item, entity, and aspect discovery triggers and hides it until
all gate requirements are met. Clearing or undoing the gate restores its original triggers and visibility flags.
Progress is stored per player, and a target scanned before a gate was installed may be scanned once more to recover
the missing requirement without awarding aspects twice. Entities still need registered Thaumcraft aspects to be
valid scan targets. Fully qualified calls such as the examples require no import. In a dedicated pack, distribute the
gate scripts to both client and server; the client copy is needed to recognize recovery scans of previously scanned
targets.

Please note that certain tomfoolery regarding the research being automatically hidden and lines not connecting properly 
are courtesy of base Thaumcraft and therefore probably wont be patched.
