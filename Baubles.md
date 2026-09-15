> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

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

Both Witching Gadgets layouts are supported: GTNH (1.8.49/1.8.51-GTNH), and the original 1.1.10 and
KryptonCaptain 1.2.9 releases with Traveller's Gear 1.16.6. The mod detects the layout and selects its hooks
accordingly. Both GTNH and CurseForge ModTweaker work with either layout.

Item metadata can differ between releases: the sniper ring is `WitchingGadgets:item.WG_Baubles:5`
in KryptonCaptain 1.2.9, but `:6` in original/GTNH WG. Use the item from your installed version in scripts.

- Double-jump charms and haste vambraces are found in any Baubles slot.
- Sniper-ring zoom and the bow movement bonus work from any slot; this also corrects WG's old title-item metadata check.
- Cloak effects and storage work with moved cloaks and kamas. Storage GUI selection distinguishes cloaks from kamas.
- Vis consumption checks amulets throughout the expanded inventory.
- Equipped focus-pouch containers search all slots. Storage updates synchronize the actual pouch/cloak object,
  without copying its contents over a different same-metadata item in the belt slot or the player's hand.
- Raven cloak/kama glide toggles send the actual equipped slot, including the client keybind path.

On original/KryptonCaptain WG, use **Traveller's Gear's active-abilities wheel** for moved cloak/kama
storage, spectral activation and raven glide toggles. Native Traveller's Gear equipment remains functional;
these scripts only change Baubles slot assignments, not Traveller's Gear slots. Loose cloaks gain the
callbacks needed to retain their effects when scripted into bauble slots. Their native Traveller's Gear
placement remains available. Expanded-slot ability/event IDs no longer overlap Traveller's Gear's inventory IDs.

Legacy WG does not automatically create the GTNH fork's extra Baubles slots. To use slots beyond the default
amulet/ring/ring/belt, configure Baubles Expanded's `manualSlotSelection` and `slotTypeOverrides` in `Baubles.cfg`.
Enable `showUnusedSlots` if needed to display slot types with no natively registered items. This compatibility
does not change your slot layout automatically or require Traveller's Gear for the GTNH WG build.

This feature makes items wearable, not automatically useful or visibly rendered on a new body part.
Ordinary items gain no armor protection, bauble effects, or worn model just from their slot assignment.
For example, existing Vis discount scripting can separately give wearable dirt a benefit.
Other addons may hardcode particular slots, and native effects using shared attribute IDs may not stack when
multiple copies are worn. Those behaviors are not universally rewritten by this feature.
