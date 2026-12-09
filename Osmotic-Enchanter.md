Configure Thaumic Tinkerer's Osmotic Enchanter with MineTweaker scripts. Both CurseForge and GTNH ModTweaker are supported, with the original Thaumic Tinkerer 2.5-164 and the GTNH fork, including GTNH 2.13.x.

```zenscript
import mods.thaumictinkerer.OsmoticEnchanter;

// Add or replace Sharpness in the Osmotic Enchanter.
// Enchantment ID, base vis cost, icon texture, required research.
OsmoticEnchanter.setEnchantment(
    16,
    "ordo 10",
    "ttinkerer:textures/enchants/sharpness.png",
    "MY_RESEARCH"
);

// Set an exact cost for Sharpness III, without changing other levels.
OsmoticEnchanter.setLevelCost(16, 3, "ordo 40, aer 5");

// Change individual properties without redefining costs.
OsmoticEnchanter.setResearch(16, "OTHER_RESEARCH");
OsmoticEnchanter.setIcon(16, "mypack:textures/enchantments/sharpness.png");

// Remove Efficiency from this machine.
OsmoticEnchanter.removeEnchantment(32);
```

Place scripts in the normal `scripts` folder. Thaumic Tinkerer must be installed; this integration is optional.

## Enchantments and research

`setEnchantment(id, baseCost, icon, research)` adds or replaces the entire Osmotic entry, including all levels up to the enchantment's normal maximum. The enchantment ID must already be registered by Minecraft or another mod. This does not create new enchantment effects or change their availability in other machines.

The research argument is optional. Omitting it, or passing `""`, makes the enchantment available without an additional research requirement:

```zenscript
OsmoticEnchanter.setEnchantment(16, "ordo 10", "ttinkerer:textures/enchants/sharpness.png");
OsmoticEnchanter.setResearch(16, "");
```

A nonempty research key requires the player's completion of that research. Unknown keys remain locked, so check spelling. Eligibility is checked on the server when selecting an enchantment and again when starting the job. Normal item applicability, enchantment incompatibilities and maximum levels still apply. Enchantments must have a minimum level of 1 and a maximum no higher than 32767.

`setLevelCost`, `setResearch` and `setIcon` require an existing Osmotic entry. `removeEnchantment` removes all its levels; removing an already absent entry is harmless. Removal affects this machine only and does not strip enchantments from existing items.

## Vis costs

Costs use comma-separated aspect tags and positive whole vis amounts, such as `"ordo 10, aer 5"`. The native enchanter consumes only the six standard primals: `aer`, `terra`, `ignis`, `aqua`, `ordo`, and `perditio`. Compound aspects and custom primals are rejected rather than displayed as costs the machine cannot charge. Use `""` for an explicitly free enchantment.

`setEnchantment` follows Thaumic Tinkerer's native scaling, separately for each aspect:

`floor(baseCost × level × (1 + 0.2 × level))`

For a base cost of 10, levels I through V cost **12, 28, 48, 72 and 100**. The base argument is therefore not the exact cost of level I. Costs are the totals for the selected level, not cumulative payments for all preceding levels.

`setLevelCost(id, level, cost)` replaces the exact cost for that level without scaling it. The native wand payment and discount behavior remains in effect. Individual input and resulting per-level aspect amounts must not exceed 1,000,000; definitions exceeding this are rejected before changing the registry.

## Icons and interface

Icons are PNG resource locations, for example `mypack:textures/enchantments/sharpness.png`. Supply this file as `assets/mypack/textures/enchantments/sharpness.png` in a resource pack installed on each client, or use an existing mod texture. A square 16×16 image matches the native icon size; the entire image is displayed. The server does not distribute image files.

The stock GUI now pages through eligible enchantments in numeric ID order, 16 per page. Arrow buttons and a page indicator appear below the wand slot when more than one page is needed. Research, item applicability and incompatibilities continue to filter the list.

The native start symbol stays visible above the grid, beside the vis bars. Its position follows the number of visible enchantment rows. It is dimmed until an enchantment is selected and the inserted wand can pay the whole job; hovering explains what to do or shows the missing vis. While enchanting, it displays the native progress symbol and cannot be clicked again.

Enchanter tooltips draw above NEI's item panel, so overlapping entries do not obscure them.

## Starting and interrupting enchanting

Starting requires a compatible wand containing enough vis for all selected enchantments. This is checked on the server as well as in the GUI, using the wand's native discounts and the same rounding as each individual vis payment. The wand slot's normal restrictions still apply. Even an explicitly free recipe requires a compatible wand.

Removing or replacing the wand immediately cancels the active job, clears its progress, and plays Thaumcraft's node-destruction sound. Vis already consumed is not refunded. The item remains unenchanted, and valid enchantment selections remain available to retry. Recharging and reinserting a small wand cannot continue a partially paid job, even if it is removed and returned within the same tick.

Removing or replacing the item being enchanted also immediately cancels the job and plays the sound; its selection is cleared. Closing the GUI, saving, or unloading the chunk does not itself cancel a job while both items remain in place.

## Reloads and active jobs

Changes support MineTweaker reload undo. Removing a script definition and reloading restores the previous entry, including its costs, icon and research requirement.

Idle selections refresh against current definitions. Removed entries are cleared safely; changed costs update the displayed total. Starting a job rechecks research, so selecting an enchantment before a script changes its requirement does not bypass the new requirement.

Jobs already in progress retain their accepted enchantments, total cost and vis progress, including through world saves. Editing or removing their Osmotic definitions does not reprice or cancel them midway. Once finished, later selections use the new definitions. This assumes the underlying enchantment remains registered; malformed saved selections or missing enchantment types are cancelled safely without deleting the item.
