Define Thaumic Horizons Planar Vortex conversions with MineTweaker scripts. Both CurseForge and GTNH ModTweaker are supported.

```zenscript
import mods.thaumichorizons.PlanarVortex;

// Two iron ingots produce one diamond.
PlanarVortex.addItemRecipe(
    "custom:diamond",
    <minecraft:iron_ingot> * 2,
    <minecraft:diamond>
);

// Four rotten flesh summon one zombie.
PlanarVortex.addEntityRecipe(
    "custom:zombie",
    <minecraft:rotten_flesh> * 4,
    "Zombie"
);
```

Throw the input into a stabilized vortex. By default, item outputs stay inside and are retrieved with a wand, one queued stack per right-click; creature outputs appear immediately. Neither default behavior costs vis. Recipes run on the server. Use `setCompletion` below to change either output type.

Normal vortices require six attenuator beams. Creative vortices and vortices in the pocket dimension retain Horizons' exceptions. Crafting stops after the vortex becomes a pocket-plane portal. Primordial pearls are reserved for pocket-plane creation and cannot be used as custom recipe inputs.

## Crafting animation

Releasing a result takes a short contraction-and-expansion animation. The vortex contracts and dims,
rotating violet-white rays build and fade away completely, then it expands with a slight overshoot
and releases the result. This also applies to native creature conversions and wand item retrieval.
`instant` still means no wand is required; its output appears at the animation's release beat.
Accepting ingredients for a wand recipe does not start the release animation until the wand is clicked.
An opening sound plays at the start and fades out before expansion. A closing sound plays as the
vortex expands. These replace the previous crafting and completion sounds for both native and custom recipes.

Inputs and vis are consumed at the release beat, not when the animation starts. Repeated clicks during
an active animation do not queue extra completions. You can select another hotbar slot, but the wand must remain in the clicking player's inventory. Disconnecting, removing that wand, losing stabilization or
unloading the vortex interrupts completion without consuming the queued result or charging vis.
Instant-craft inputs are pulled into the center during contraction and disappear from view once absorbed.
They are consumed only when the result is released. If crafting is interrupted, the unconsumed input
becomes visible and falls normally again. Items being absorbed cannot be picked up or merged with other stacks.

To hide the rays, set this in your **client's** `config/thaumicdabblery.cfg`, or disable
**Client Visuals > Show Vortex Crafting Rays** in the mod's config screen:

```properties
client {
    B:showVortexCraftingRays=false
}
```

The default is `true`. This is a local visual preference; it is not controlled by the server and does
not change contraction, brightness changes, sound, or recipe timing.

## Thaumonomicon recipe pages

After registering a recipe, append its conversion page to any existing research:

```zenscript
PlanarVortex.addPage("MY_RESEARCH", "custom:diamond");

// Optional item icon instead of the creature preview.
PlanarVortex.addPage("MY_RESEARCH", "custom:zombie", <minecraft:rotten_flesh>);

// Native conversions can also have pages.
PlanarVortex.addPage("voidPutty", "builtin:void_putty");
```

The page uses a vertical vortex diagram, like the stock smelting page: the input and quantity
at the top, the output below the arrow, and aspect icons with their base vis costs underneath.
A wand on the right, centered vertically beside the vortex, indicates that a right-click is required;
hover it for the instruction.
Automatic recipes have no activation label or wand icon. Free recipes omit the cost section.
Wand modifiers and player discounts still apply when crafting.
Creature outputs show a 3D preview with their name on hover (including a custom NBT name). Appearance NBT,
such as a baby zombie, is applied to the preview. You can supply an item icon to override it.
The optional icon changes only the display. It does not change the recipe or make that icon item
a craftable output. Item tooltips retain their normal information; tagged
inputs also show their required exact NBT, and creature outputs expose their configured NBT on hover.

Pages refer to the recipe key, so `setCompletion` changes their displayed behavior and costs.
`removeRecipe` also removes that recipe's attached conversion pages. If you remove and re-register
a recipe, call `addPage` again. Reloading or removing the script undoes its page changes.

A recipe can be displayed in several research entries, but cannot be added twice to the same one.
The research and recipe must exist when `addPage` runs; removed recipes are rejected. All four
`builtin:` keys listed below are supported. Native wisp pages show the random 1-4 output range;
void golem pages explain that the golem is bound to the player who throws the powder.

Existing text and recipe pages are preserved. To rebuild an entry entirely, call
`mods.thaumcraft.Research.clearPages("MY_RESEARCH")` before adding the new pages.
Adding a page does not impose a research requirement on the actual vortex recipe.

## Inputs and outputs

Each recipe accepts **one input item type**, with a required quantity. Five iron ingots in the example make two diamonds and leave one ingot. Only complete batches are consumed. Separate dropped stacks are processed separately; they can combine through Minecraft's normal item merging. The vortex does not collect different ingredients into a multi-item recipe.

Input and output quantities must be from 1 to 64. Output stacks are split when necessary to respect the item's stack limit. With the default item behavior, every completed batch queues its own output stacks; two diamond batches therefore take two wand clicks. Queued items, including their NBT, survive world saves and script reloads.

Inputs match item ID and metadata. Wildcard input metadata is supported, such as `<minecraft:wool:*>`. Inputs without an NBT condition accept any tags. Adding `.withTag(...)` requires an **exact match of the full input NBT compound**. Item outputs support `.withTag(...)` and require concrete metadata.

Recipe keys must start with `custom:` and be unique. The remainder may contain letters, digits, underscores, periods, slashes and hyphens. If several custom recipes match, the **last registered recipe wins**, including when its required quantity is not yet present. Matching custom recipes take precedence over native conversions, so a partial custom offering cannot accidentally trigger a native recipe.

## Instant completion, wand clicks and vis

Register the recipe first, then choose how it completes:

```zenscript
// Works for either item or creature recipes.
PlanarVortex.setCompletion("custom:diamond", "instant");
PlanarVortex.setCompletion("custom:zombie", "wand");

// Optional cost per batch, in whole vis units.
PlanarVortex.setCompletion("custom:zombie", "wand", "aer 5, terra 2");
```

- `instant`: items are released into the world immediately, just like creatures. No wand is involved, so this mode cannot have a vis cost.
- `wand`: the vortex accepts complete input batches and stores their results until clicked with a wand. One click releases one whole batch, including multiple item stacks if required.

The cost argument is optional and defaults to free. It uses comma-separated primal aspect tags and positive integer amounts, such as `"aer 5, terra 2"`. Each primal's total must be from 1 to 100000. Registered custom primal aspects are accepted too. Compound aspects cannot be charged as wand vis. An empty string removes the cost.

Payment uses Thaumcraft's normal crafting discounts and wand-cap modifiers. Creative-mode cost bypasses supplied by other mods, such as Salis Arcana, also apply. A base cost of 5 vis means 5 displayed units before modifiers, not 5 hundredths. All required aspects must be available: insufficient vis charges nothing and leaves the batch queued. A cancelled output spawn also retains the batch and refunds its vis.

While holding a wand and looking at the vortex, aspect icons below the crosshair show the next queued batch's actual costs for that wand, including discounts. Aspects the wand cannot afford pulse. Failed clicks play Thaumcraft's quiet wand-failure sound without adding routine messages to chat; technical errors remain in the log. Free native items ahead of a paid batch must be retrieved before that batch's costs appear.

Queued wand batches save their output, NBT and cost. Later script changes affect new offerings; existing batches keep the definition accepted when their inputs were consumed. They survive world saves and script reloads. The vortex must still be stabilized and not a pocket-plane portal when completing them. Older native item outputs are retrieved before custom wand batches.

Automatically released items and items released by explicit `wand` mode cannot be consumed again by the same vortex until collected and thrown back in. They also stay separate from fresh dropped offerings, preventing vanilla stack merging from creating a feedback loop. Their protection survives saving and loading and does not add tags to the inventory item.

`setCompletion` applies to custom recipe keys. Existing scripts and native conversions retain their original free behavior unless replaced with a configured custom recipe.

## Creature NBT

The optional fourth argument configures the spawned creature:

```zenscript
PlanarVortex.addEntityRecipe(
    "custom:visitor",
    <minecraft:diamond>,
    "Zombie",
    {CustomName: "The Visitor", PersistenceRequired: 1 as byte, IsBaby: 0 as byte}
);
```

Use an exact registered creature ID. Outputs must be living mobs, including bosses; item entities, projectiles and players are not supported by this method. Each completed batch produces one creature with a fresh identity, immediately or when its wand completion is triggered. Normal spawn initialization runs before the supplied NBT is applied. Use the NBT types expected by that creature.

NBT cannot override `id`, `Pos`, `Motion`, `Rotation`, `Dimension`, `UUIDMost`, `UUIDLeast` or `Riding`. The creature appears at the vortex. For instant recipes, a failed or cancelled spawn leaves that batch's input intact. For wand recipes, it leaves the accepted batch queued. There is no automatic ownership or taming for custom recipes; the original void-golem conversion keeps its native ownership handling.

## Remove or replace recipes

```zenscript
PlanarVortex.removeRecipe("builtin:void_putty");
PlanarVortex.removeRecipe("builtin:wisps");
PlanarVortex.removeRecipe("builtin:crystal_wand");
PlanarVortex.removeRecipe("builtin:void_golem");

// Also accepts a custom recipe registered earlier in the script load.
PlanarVortex.removeRecipe("custom:diamond");
```

Removed recipes leave their inputs untouched. Add a custom recipe for the same input to define its replacement. Native recipes that remain enabled keep their original behavior, including random wisp counts and fully charged disposable wands.

Changes support MineTweaker reload undo: removing a definition from the script and reloading restores the previous recipes. Already crafted items and creatures remain. This API does not add recipe-book pages or a player research requirement; progression can be controlled through the input items.
