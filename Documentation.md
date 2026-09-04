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

## Minimum Vis cost

The `viscosts` category in `config/thaumicdabblery.cfg` controls the minimum final Vis cost for wand, staff, and sceptre
use, including Thaumic Bases bracelets:

```properties
viscosts {
    I:minimumVisCostPercent=10
}
```

This integer accepts values from `0` to `100`. The default `10` preserves Thaumcraft's 10% minimum cost (a maximum
90% discount). For example, `5` permits a 95% discount, `25` limits discounts to 75%, and `0` allows free use when the
combined discounts reach 100%. It sets a lower bound after all applicable bonuses; it does not grant a discount.
Both casting and arcane crafting use this limit, independently of the scripting feature toggles. Addon items that
replace Thaumcraft's consumption calculation may require separate compatibility support.

Use the same setting on the client and server. Restart after editing the config file; `/mt reload` reloads scripts,
not this config setting. The in-game configuration menu can also apply changes.

## Wand component Vis discounts

The Vis discounts supplied by wand caps can be replaced independently for each primal aspect. Cap targets use their
Thaumcraft registry ID rather than the item used to craft them:

```zenscript
// Make a Thaumium cap 15% cheaper for Aer and 10% more expensive for Ignis.
mods.thaumcraft.WandComponents.setCapVisDiscount("thaumium", <aspect:aer>, 15);
mods.thaumcraft.WandComponents.setCapVisDiscount("thaumium", <aspect:ignis>, -10);
```

The six accepted aspects are Aer, Terra, Ignis, Aqua, Ordo, and Perditio. Positive values reduce Vis consumption and
negative values increase it. Each aspect that is not mentioned retains the cap's native modifier. The built-in cap
IDs are `iron`, `gold`, `thaumium`, `void`, `copper`, and `silver`; addon cap IDs work when the addon has registered
them before scripts load. Thaumcraft registers `copper` and `silver` only when their corresponding metals are present.

Fixed casting items can be targeted directly. This is primarily intended for items such as Thaumic Bases bracelets,
where the metadata selects a complete non-modular casting device:

```zenscript
// Change only the Thaumium Bracelet (metadata 3).
mods.thaumcraft.WandComponents.setCastingVisDiscount(
    <thaumicbases:castingBracelet:3>,
    <aspect:aer>,
    20
);

// A wildcard applies to every bracelet variant unless a specific metadata overrides it.
mods.thaumcraft.WandComponents.setCastingVisDiscount(
    "thaumicbases:castingBracelet",
    <aspect:ordo>,
    5
);

// Registry-name form for addons whose item brackets are unavailable when scripts compile.
mods.thaumcraft.WandComponents.setCastingVisDiscount(
    "thaumicbases:castingBracelet",
    11,
    <aspect:perditio>,
    25
);
```

A casting-item rule takes precedence over the underlying cap rule for that aspect. Different bracelet metadata values
can therefore have different discounts even when Thaumic Bases assigns them the same cap. Bracelet rules preserve the
addon's inherent casting bonus; the scripted value replaces the cap modifier before Thaumic Bases applies that bonus.

These operations are undoable and safe to use with `/mt reload`. The final cost multiplier is clamped to the configured
[minimum Vis cost](#minimum-vis-cost), which defaults to 10%, after all applicable modifiers have been combined.
Scripts must be installed on both the client and server so displayed and charged costs agree. When Salis Arcana's
wand-part stat tooltips are enabled, loose wand caps also display the effective scripted discount for each primal aspect.

## Equipped warp and runic shielding

An item's equipped warp value can be replaced with any integer, including a negative value:

```zenscript
mods.thaumcraft.WarpingGear.set(<minecraft:diamond_sword>, -5);
```

Runic shielding can be given a scripted base value, or an item can be made eligible for the Runic Shielding
Augmentation without receiving any base shielding:

```zenscript
// Base shielding also makes the item eligible for augmentation.
mods.thaumcraft.RunicShielding.setBase(<minecraft:diamond_chestplate>, 3);

// Tag-only: starts at zero shielding but can be augmented normally.
mods.thaumcraft.RunicShielding.enableAugmentation(<minecraft:diamond_boots>);
```

Hardening added by the infusion is combined with the scripted base. The final runic shielding value is clamped to
zero, so a negative base never produces negative shielding. These operations are undoable and safe to use with
`/mt reload`.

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

The Default IDs are as follow:
Quicksilver Limbs: 1
Morphic Fingers: 2
Awakened Blood: 3
Diamond Flesh: 4
Silverwood Heart: 5
Synthskin: 6 
Amphibious Breath: 7
Warped Tumor: 8
Spider Climb: 9
Chameleon Skin: 10
Mystic Hands: 11

The Mystic Hands integration also adds a creative-only Self item. Right-click it to apply the self-infusion directly.

## Thaumcraft research edits

Thaumic Dabblery makes ModTweaker's existing research movement and removal operations safe. Moving a non-virtual
research onto an occupied position is rejected with a descriptive MineTweaker error instead of losing the entry.
Removing research also detaches its key from parent, hidden-parent, and sibling links so the Thaumonomicon remains
usable. Undoing the action during a script reload restores both the research and its links.

### Research tab appearance

The display name, background, and icon of any existing Thaumonomicon category can be replaced without removing or
recreating the category:

```zenscript
// Apply this replacement regardless of the active language.
mods.thaumcraft.ResearchTabs.setName("BASICS", "Fundamentals");

// Or replace the name only when a specific language is active.
mods.thaumcraft.ResearchTabs.setName("BASICS", "en_US", "Fundamentals");

mods.thaumcraft.ResearchTabs.setBackground(
    "BASICS",
    "examplemod",
    "textures/gui/research_background.png"
);
mods.thaumcraft.ResearchTabs.setIcon(
    "BASICS",
    "examplemod",
    "textures/gui/research_icon.png"
);
```

The first argument is the category ID, not its translated display name. Texture arguments are a resource domain and
path; the referenced PNG must be supplied by a client-side mod or resource pack. Categories must already exist when
the calls run, so place an `addTab` call before its appearance setters when creating a new category. Do not call
ModTweaker's `addTab` for an already registered category as an overwrite workaround.

All three setters are undoable. Removing a call and running `/mt reload` restores the name, background, or icon that
was present before the script changed it. In a dedicated pack, distribute the script and its texture assets to the
clients because the Thaumonomicon is rendered client-side.

### Research tab order

Existing Thaumonomicon categories can be moved to the front in a specific order:

```zenscript
mods.thaumcraft.ResearchTabs.setOrder(["ALCHEMY", "BASICS", "ARTIFICE"]);
```

Categories named in the array appear first, in the given order. Categories not named in the array retain their
relative order afterward, so listing every tab is optional. Categories may be named before their ModTweaker `addTab`
calls; missing categories are skipped until they are registered, then moved into their requested positions
automatically. Empty arrays and duplicate category IDs are rejected.

The order is reload-safe and is reapplied after TC4Tweaks sorts its own tab list, making the scripted order
authoritative when both features are present. Reloading also safely skips stale ModTweaker page actions whose tab or
research has already been removed. Removing the call and running `/mt reload` restores the previous order. Distribute
the script to clients because the Thaumonomicon is rendered client-side.

### Focus upgrades

Focal Manipulator choices can be removed or extended for any compatible wand focus. Tiers are numbered from 1 through
5, and upgrades are identified by their global numeric IDs.

```zenscript
// Remove the Excavation focus's complete native upgrade path.
mods.thaumcraft.FocusUpgrades.remove(<Thaumcraft:FocusExcavation>);

// Offer Potency or Frugal at tier 1, then Potency at tier 2.
mods.thaumcraft.FocusUpgrades.add(<Thaumcraft:FocusExcavation>, 1, [0, 1]);
mods.thaumcraft.FocusUpgrades.add(<Thaumcraft:FocusExcavation>, 2, [0]);

// Alternatively, clear only one tier before rebuilding it.
mods.thaumcraft.FocusUpgrades.remove(<Thaumcraft:FocusFire>, 3);
mods.thaumcraft.FocusUpgrades.add(<Thaumcraft:FocusFire>, 3, [0, 1]);

// A registry-name string also works. This is useful for addons that register
// their items too late for MineTweaker's item bracket cache.
mods.thaumcraft.FocusUpgrades.remove("ThaumicTinkerer:focusFlight");
mods.thaumcraft.FocusUpgrades.add("ThaumicTinkerer:focusFlight", 1, [0, 1]);
```

Calling `add` without first calling `remove` appends the listed choices to the focus's native choices at that tier.
Multiple `add` calls accumulate and duplicate IDs are ignored. The target must be a focus accepted by Thaumcraft's
Focal Manipulator, every tier must be between 1 and 5, and every upgrade ID must be registered when scripts load.
The focus argument can be an item bracket or its exact `modid:itemName` registry string.

Script-added choices are authoritative and bypass the focus's normal compatibility check. This deliberately permits
unusual or broken combinations: an upgrade only has an effect when the focus's own implementation recognizes its ID.
The pack author is responsible for testing the resulting path. Scripts must be installed on both the client and
server so they display and validate the same choices.

Run `/mt focusUpgrades` to dump every focus upgrade registered by Thaumcraft and its addons to `minetweaker.log`.
Each entry includes its numeric ID, localized display name, and localization key.

Removing these calls and running `/mt reload` restores the native choices, but does not erase upgrades already stored
on existing focus items. Base Thaumcraft registers the following IDs; addons may register more:

| ID | Upgrade | ID | Upgrade |
|---:|---|---:|---|
| 0 | Potency | 11 | Scattershot |
| 1 | Frugal | 12 | Ice Boulder |
| 2 | Treasure | 13 | Bat Bombs |
| 3 | Enlarge | 14 | Devil Bats |
| 4 | Alchemist's Fire | 15 | Nightshade |
| 5 | Alchemist's Frost | 16 | Seeker |
| 6 | Architect | 17 | Chain Lightning |
| 7 | Extend | 18 | Earth Shock |
| 8 | Silk Touch | 19 | Vampire Bats |
| 9 | Fireball | 20 | Dowsing |
| 10 | Fire Beam | | |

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
