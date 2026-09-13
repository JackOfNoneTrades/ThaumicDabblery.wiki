## Baubles Expanded slot customization

Use ordinary files in `scripts/` to change which Baubles Expanded slot types an item can occupy.
Both GTNH ModTweaker 0.14.0 and CurseForge ModTweaker 0.9.6 are supported.
The feature is enabled by default through `features.baubleSlots.enabled`.

```zenscript
import mods.baubles.Baubles;

// replace all allowed types so dirt can go on your fingers or around your neck
Baubles.setSlots(<minecraft:dirt>, ["ring", "amulet"]);

// add a type without removing the existing ones
Baubles.addSlot(<minecraft:diamond>, "belt");

// remove one type from the list
Baubles.removeSlot(<minecraft:dirt>, "amulet");

// prevent this item from being equipped in any bauble slot
Baubles.remove(<minecraft:stick>);
```

`setSlots(item, string[])` replaces the allowed types; an empty array is equivalent to `remove(item)`.
`addSlot(item, string)` adds a type and `removeSlot(item, string)` removes a type.
`remove(item)` blocks Baubles equipment, including an item's native bauble types; it does not delete the item.
Removing a script and running `/mt reload` restores the preceding/native behavior.

Type names include `ring`, `amulet` (the necklace slot), `belt`, `head`, `body`, `charm`, `cape`,
`shield`, `quiver`, `gauntlet`, `earring`, `wings`, and `universal`, plus types registered by addons.
Names are case-insensitive and unknown names are rejected. A registered type does not necessarily have a
physical slot assigned: configure the layout in Baubles Expanded. These operations do not create slots.
Multiple allowed types mean a choice of where to wear each item, not one item occupying several slots.

Baubles Expanded's universal-slot configuration still applies. A `universal` item type permits all slot types;
to exclude individual types from such an item, use `setSlots` with an explicit list instead of subtracting
a type from `universal`.

Rules match item IDs and metadata. Wildcard edits run first, then metadata-specific edits; `setSlots` can
replace a wildcard's entire list while `addSlot` and `removeSlot` edit it. Damageable items are matched
independently of durability. NBT-tagged script targets are rejected because these rules do not match NBT.
Equipped items themselves keep their original IDs, counts, and NBT.

```zenscript
// all wool is a ring except red wool which is an amulet
Baubles.setSlots(<minecraft:wool:*>, ["ring"]);
Baubles.setSlots(<minecraft:wool:14>, ["amulet"]);

// move a witching gadgets double jump charm onto your fingers
Baubles.setSlots(<WitchingGadgets:item.WG_Baubles:0>, ["ring"]);
```

Normal slot interaction and shift-clicking respect slot/item stack limits. The slot-hover tooltip and an item's
allowed-slot tooltip reflect the rules. Existing baubles keep their equip, unequip and worn-tick callbacks,
including native restrictions on equipping or removing them. The shared Baubles Expanded right-click helper
respects the new types; ordinary blocks retain their placement behavior rather than gaining right-click equip.
Other mods' custom right-click handlers or direct inventory writes may need individual compatibility work.

After a reload or restart, an equipped item that no longer fits is returned to the player's main inventory.
If there is no room, or a native unequip restriction prevents removal, it stays in place and a message asks the
player to resolve that condition. Recovery retries automatically. An item left waiting may retain its effects
until it can be removed. The mod records managed slots in player data so removing a script does not strand
previously moved baubles after a restart. Keep the mod installed while recovering such items.

### Witching Gadgets compatibility

The Baubles Expanded-aware GTNH Witching Gadgets implementation is supported; tested with 1.8.49-GTNH.
Its special integration is detected separately, so legacy non-Expanded Witching Gadgets layouts do not receive
these version-specific mixins.

- Double-jump charms and haste vambraces are found in any Baubles slot.
- Sniper-ring zoom and the bow movement bonus work from any slot; this also corrects WG's old title-item metadata check.
- Cloak effects and storage work with moved cloaks and kamas. Storage GUI selection distinguishes cloaks from kamas.
- Vis consumption checks amulets throughout the expanded inventory.
- Equipped focus-pouch containers search all slots. Storage updates synchronize the actual pouch/cloak object,
  without copying its contents over a different same-metadata item in the belt slot or the player's hand.
- Raven cloak/kama glide toggles send the actual equipped slot, including the client keybind path.

This feature makes items wearable, not automatically useful or visibly rendered on a new body part.
Ordinary items gain no armor protection, bauble effects, or worn model just from their slot assignment.
For example, existing Vis discount scripting can separately give wearable dirt a benefit.
Other addons may hardcode particular slots, and native effects using shared attribute IDs may not stack when
multiple copies are worn. Those behaviors are not universally rewritten by this feature.

## Custom aspects

Create new **compound** aspects using startup ZenScript files in `config/thaumicdabblery/aspects/`.
Both GTNH ModTweaker and CurseForge ModTweaker 0.9.6 are supported. This feature is enabled by default through
`features.customAspects.enabled`; changing that setting requires a full restart.

For example, save this as `config/thaumicdabblery/aspects/time.zs`:

```zenscript
import mods.thaumcraft.CustomAspects;

// tempus is the id and displays as Tempus
CustomAspects.register(
    "tempus",
    0xB68CFF,
    "mypack:textures/aspects/tempus.png",
    "ordo",
    "vacuos",
    "Time, Moment, Eternity"
);
```

Arguments are the aspect ID, RGB color, icon resource location, first component ID, second component ID, and
description. IDs are normalized to lowercase and must be 1–64 letters, digits or underscores, starting with a
letter. Colors accept `0x000000` through `0xFFFFFF`. Each aspect must have exactly two components; using the same
aspect twice is allowed. Components may be existing aspects or custom aspects defined elsewhere in this directory,
including later files. Cyclic definitions are rejected.

Supply a 32×32 PNG for the icon. The example resource location corresponds to
`assets/mypack/textures/aspects/tempus.png` in an enabled client resource pack; a resource-loader mod can supply
the same resource. Existing mod textures also work, for example `thaumcraft:textures/aspects/ordo.png`.
The script references an image; it does not download or generate one. A missing image displays Minecraft's
missing texture. The description is fallback text; a `tc.aspect.tempus` translation in a language file or through
`game.setLocalization` overrides it. Language files survive resource reloads; if Minecraft clears a
`game.setLocalization` override during a resource reload, the startup description remains available and `/mt reload`
reapplies the override. The description does not create special gameplay powers.

Definitions are read once during mod initialization, before ordinary MineTweaker scripts compile. Only `.zs` files
directly inside the directory are loaded, in filename order. This early pass exposes `CustomAspects` and ordinary
ZenScript expressions, variables, functions and imports, but **not** item/aspect brackets, recipes, `game`, or other
MineTweaker operations. Use string IDs for components. Startup files do not share variables with ordinary scripts.
Existing addon components must already be registered when the early pass runs.

After restarting, use normal scripts in `scripts/` to assign the new aspect to items, recipes or research:

```zenscript
// brackets work on the first startup too
val time = <aspect:tempus>;

// give clocks four tempus
mods.thaumcraft.Aspects.set(<minecraft:clock>, "tempus 4");

// an optional english description override
game.setLocalization("en_US", "tc.aspect.tempus", "Time, Moment, Eternity");
```
In order to add a hint message to the Thaumometer when the aspect is still unknown, use something like this
```
// Displays for the aspect with the ID tempus "To understand this you need to study [the passage of time]"
game.setLocalization("en_US", "tc.aspect.help.tempus", "the passage of time");
```

These are real aspects: normal research-table combinations, discovery, essentia containers and centrifuge
decomposition use their registered components. Registration alone does not assign item values or add recipes or
research. New primal aspects, replacement/removal of existing aspects, and extra spell effects are not supported.
Addons that maintain their own fixed aspect lists may need separate compatibility work.

Duplicate IDs and component pairs are rejected, including reversed pairs. **Magic Bees already adds `tempus`
using Ordo + Vacuos**: use its existing aspect instead of the definition above when that integration is enabled.
Invalid definitions stop startup with details in `minetweaker.log` and the normal game log, before a world loads;
the definition batch is validated before any of its aspects are registered.

Install identical startup definitions on the client and server; MineTweaker's normal script synchronization does
not distribute these files or their images. Changes require restarting both. `/mt reload` still reloads ordinary
item/recipe/research scripts, but never removes or recreates custom aspects—even if their definition file was
edited or removed. Do not rename/remove aspect IDs used by an existing world: stored essentia and player research
reference those IDs. Back up the world before making such changes.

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

## Wand crafting costs, capacity, and abilities

These operations extend `mods.thaumcraft.WandComponents` and are controlled by
`features.wandComponentStats.enabled` (enabled by default). They support both GTNH and CurseForge ModTweaker.
Install the same scripts and feature setting on the client and server. All operations are undoable with `/mt reload`;
removing a script restores the previous rules and component values.

### Crafting costs

```zenscript
import mods.thaumcraft.WandComponents;

WandComponents.setCapCraftingMultiplier("gold", 4);
WandComponents.setCoreCraftingCost("greatwood", 11);
```

This makes a gold-capped Greatwood wand cost `4 × 11 = 44` Vis of **each primal aspect** to assemble, before
discounts. Sceptres cost an additional ×1.5, rounded down. Staff assembly uses the same formula but a separate core ID.
Cap multipliers and core costs are non-negative integers, not percentages or Vis-use discounts.

The controls change the assembly recipe, not the recipe for making a loose cap/core. The starter iron-capped wooden
wand has its own ordinary crafting recipe and is not affected. Bracelet recipes also have their own explicit costs;
edit them using ModTweaker's existing arcane/infusion recipe operations. Infusion recipes use essentia, not stored Vis.
Thaumcraft also derives some wand item aspects from component crafting costs, so those can change too.

Costs must be between 0 and 32767. Cap and core edits are accepted independently: unrelated components,
including creative-only ones, do not restrict them and are not modified automatically. Thaumcraft also stores
assembly cost in item metadata, so an actual assembly recipe is unavailable if its combined cost exceeds 32767.
The additional ×1.5 check applies only to sceptre recipes, not wand/staff recipes. Unsafe combinations produce
no crafting output; they do not prevent scripts from loading or other combinations from being crafted.

### Capacity

```zenscript
WandComponents.setCoreCapacity("greatwood", 80);
WandComponents.setCoreCapacity("greatwood_staff", 160);

// Only the iron bracelet; other variants are unaffected.
WandComponents.setCastingCapacity("thaumicbases:castingBracelet", 0, 18);

// Concilium Warpwood bracelet, metadata 6.
WandComponents.setCastingCapacity("ThaumicConcilium:CastingBracelet", 6, 25);
```

Capacity is displayed Vis **per primal aspect**, not a total shared pool. A core capacity of 80 gives wands 80 per
aspect and sceptres 120; staff cores are independent. Casting-item capacity is an absolute final capacity, with no
sceptre multiplier. Thaumic Bases and Concilium bracelets have independent capacities, so changing their underlying
core capacity alone does not change their storage.

Valid capacities are 1 through 7158278 Vis; the upper bound leaves room for Thaumcraft's integer arithmetic.
Existing items immediately use the new limit. Excess stored Vis is discarded when a capacity-overridden item next
ticks in a player's inventory. Restoring the capacity does **not** refund discarded Vis or fill newly added capacity.

Built-in wand core IDs are `wood`, `greatwood`, `silverwood`, `obsidian`, `blaze`, `ice`, `quartz`, `bone`, and
`reed`. Staff IDs append `_staff` (except there is no `wood_staff`); the primal staff is `primal_staff`.
Addon IDs work once registered, provided the addon uses Thaumcraft's corresponding component properties.

### Regeneration

```zenscript
// Arguments: core ID, primal aspect, interval in ticks, Vis per interval, ceiling percent.
WandComponents.setCoreVisRegeneration("blaze", <aspect:ignis>, 40, 0.5, 20);
WandComponents.setCoreVisRegeneration("blaze", <aspect:aer>, 100, 1.0, 50);

WandComponents.setCastingVisRegeneration(
    "thaumicbases:castingBracelet", 8, <aspect:ignis>, 20, 0.25, 100);

// Explicitly disable vanilla self-recharge, or remove the override and inherit again.
WandComponents.disableCoreVisRegeneration("ice");
WandComponents.resetCoreVisRegeneration("ice");
WandComponents.disableCastingVisRegeneration("thaumicbases:castingBracelet", 12);
WandComponents.resetCastingVisRegeneration("thaumicbases:castingBracelet", 12);
```

The first `set...VisRegeneration` call for a target starts a custom regeneration program that replaces its **entire
base-TC self-recharge behavior**. Further calls on that target add aspects or replace that aspect's settings.
Unspecified aspects in that program do not regenerate. Each aspect has its own interval, amount, and ceiling.

Intervals must be at least 1 tick (20 ticks is normally one second). Amounts accept decimals, rounded to 0.01 Vis,
and must be between 0.01 and 7158278. Ceilings range from 1 to 100 percent of the item's current capacity. The last
increment is clamped to the ceiling. Vis charged by another source is not discarded merely for exceeding the
regeneration ceiling.

Regeneration runs server-side while the item is in a player's ticking inventory, including when it is not selected.
It does not run for loose cores, dropped items, chests, or offline players. Intervals use the carrying player's
tick counter; picking up an item does not start a separate timer.

Without overrides, native behavior is preserved: elemental cores restore 1 Vis every 200 ticks while below 10%;
the primal staff restores 1 Vis to one randomly chosen low aspect every 50 ticks. Custom multi-aspect programs
run each configured aspect independently, not the primal staff's random selection.

Only Thaumcraft's base self-recharge callback is replaced or disabled. Addon callbacks such as mana/LP conversions,
Infernal-core effects, and Warpwood regeneration are preserved and can run alongside custom regeneration.
The custom ceiling does not limit those independent sources.

### Innate Potency

```zenscript
WandComponents.setCorePotency("greatwood", 2);
WandComponents.setCorePotency("primal_staff", 0);
WandComponents.setCastingPotency("thaumicbases:castingBracelet", 0, 1);
```

Sets the innate bonus, from 0 through 32767, added to the focus's own Potency upgrades. A value of 0 removes the
native +1 rune bonus where present; it does not remove the focus's upgrades or change rune visuals.
A zero bonus adds no Potency tooltip line, and Salis Arcana's obsolete native +1 description is still removed.
This is not a new Focal Manipulator upgrade and does not alter saved focus NBT. Foci that ignore Thaumcraft's
Potency getter may not benefit; other addon bonuses and special casting behavior are outside this feature's scope.

### Casting-item targeting and tooltips

All casting operations above accept the same three target forms:

```zenscript
WandComponents.setCastingCapacity(<thaumicbases:castingBracelet:0>, 18);
WandComponents.setCastingCapacity("thaumicbases:castingBracelet", 0, 18);
WandComponents.setCastingCapacity("thaumicbases:castingBracelet", 20); // all metadata
```

The remaining arguments for regeneration and Potency are unchanged. The disable/reset operations also accept
all three forms. Prefer the registry-name forms for bracelets: some addon items are registered after MineTweaker
builds its item-bracket cache, causing brackets to fail during initial script compilation.
Item count and NBT are ignored. Rules resolve in this order:
exact item/metadata → item wildcard → core rule → native behavior. Regeneration chooses a **whole program** at
the first matching level; it does not merge aspects from different levels. Disabling stores an empty program,
which blocks inheritance. Reset removes that program, allowing inheritance again.

Capacity hooks cover Thaumcraft wands/staves/sceptres, Thaumic Bases bracelets, and Thaumic Concilium bracelets.
Other casting subclasses that replace Thaumcraft's methods may need separate compatibility hooks.
Concilium variants that require missing addons are not made available by these operations.

Assembled-item capacity tooltips use the effective capacity. Scripted innate Potency and regeneration are shown on
casting items and loose cores. Salis Arcana's loose-part numeric costs/capacities read the updated component values;
its obsolete base-TC regeneration and +1 rune descriptions are removed when replaced by scripted abilities.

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
