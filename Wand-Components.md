> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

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
[minimum Vis cost](Vis-Costs#minimum-vis-cost), which defaults to 10%, after all applicable modifiers have been combined.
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

### Cap abilities

Thaumcraft only lets wand cores have special abilities. These operations give caps their own Potency bonus and Vis
regeneration, either with every core or only with specific cores:

```zenscript
// +1 Potency with any core, +3 instead with a silverwood core.
WandComponents.setCapPotency("thaumium", 1);
WandComponents.setCapPotency("thaumium", "silverwood", 3);

// Void caps regenerate Perditio with any core, and Ordo instead with a greatwood core.
WandComponents.setCapVisRegeneration("void", <aspect:perditio>, 20, 1.0, 50);
WandComponents.setCapVisRegeneration("void", "greatwood", <aspect:ordo>, 10, 2.0, 100);

// No cap regeneration with a silverwood core; reset removes that override again.
WandComponents.disableCapVisRegeneration("void", "silverwood");
WandComponents.resetCapVisRegeneration("void", "silverwood");
```

Caps and cores use the same IDs as the crafting cost operations above. A rule with a core ID applies only to wands,
staffs and sceptres with that core, and **replaces** the cap's general rule for them; other cores keep the general
rule. This lets a cap work differently, or only, with a particular core.

- Cap Potency is added to the core's innate Potency (scripted or native) and the focus's own upgrades. It accepts
  -32767 to 32767, and the total never drops below 0. `0` cancels a general bonus for one core.
- Cap regeneration takes the same arguments and limits as core regeneration and runs **in addition** to the core's
  regeneration, native or scripted. The cap's program is chosen whole: the per-core program if there is one,
  otherwise the general one. Disabling stores an empty program, which blocks the general one for that core; reset
  removes the rule.
- Cap rules apply only to items built with a cap. Thaumic Bases and Thaumic Concilium bracelets are unaffected.

Loose caps list their rules in tooltips, including per-core rules. Assembled items show the combined innate Potency
and the cap's regeneration.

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

## Cap ability hook for mod developers

Thaumcraft lets a core run code every tick through `IWandRodOnUpdate`, but caps have no equivalent, which is why
addon cap abilities are usually written into one particular core. Thaumic Dabblery adds the missing hook:

```java
import org.fentanylsolutions.thaumicdabblery.api.WandCapHooks;

WandCapHooks.setOnUpdate("my_cap", (wand, player) -> {
    // Runs for every wand, staff and sceptre with this cap, whatever its core.
});
```

`WandCapHooks.setOnUpdate(capTag, handler)` takes Thaumcraft's own `IWandRodOnUpdate` and a cap tag as returned by
`WandCap.getTag()`. The handler runs on the server every tick the item is in a player's inventory, right after the
core's handler. Each cap has one handler; setting another replaces it, and `null` removes it. Items without a cap,
such as bracelets, are skipped. The hook works regardless of the wand component stats feature toggle.

Register during or after init. When Thaumic Dabblery is optional, call it from a class that only loads when
`Loader.isModLoaded("thaumicdabblery")` is true. Builds are published to the
[Angelic Maven](https://maven.angelic.industries/#/releases/org/fentanylsolutions/thaumicdabblery/ThaumicDabblery)
as `org.fentanylsolutions.thaumicdabblery:ThaumicDabblery`.

## Salis Arcana bracelet replacement fix

Thaumic Bases and Thaumic Concilium bracelets cannot be used as inputs to Salis Arcana's wand cap or core
replacement recipes. Their automatically generated replacement recipes are also excluded from NEI when
Aspect Recipe Index is installed. This applies to every bracelet variant and requires no ZenScript calls.

Bracelets are fixed casting items: their metadata selects the bracelet variant. Salis's ordinary wand replacement
logic writes the assembly cost into that same field, which can change the bracelet variant instead of its components.
The fix rejects those inputs before they can produce an output.

Normal wands, staffs and sceptres retain component replacement. Bracelets can still power the Arcane Workbench,
cast spells, and receive the scripted stat overrides documented above. Existing bracelet crafting recipes are not
removed. The fix does not attempt to repair bracelets already altered by a replacement recipe.

The integration covers Salis Arcana 1.1.71-GTNH and upstream v2.6.0. It is inactive when Salis Arcana is absent;
the NEI guard is client-only and does not require NEI on a dedicated server.
