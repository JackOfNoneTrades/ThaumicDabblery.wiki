# Witchery rite requirements

Edit the requirements of existing Witchery 0.24.1 circle rites with either CurseForge or GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.Rites;
```

Run `/mt witcheryRites` to list registered rite IDs, names, offerings, initial power, circles and conditions in `minetweaker.log`. `Rites.dump();` produces the same list from a script. Several variants can share a name, so use the ID rather than the translated name.

Each setter replaces only its named requirement. Other requirements, the rite's effect, ID, book position, visibility and special stone-handling rules remain intact. Later calls to the same setter take precedence. Removing a call and reloading scripts restores its previous setting. The native Circle Magic book uses the edited offerings and circle diagrams.

For example, native rite **3** charges an attuned stone. This changes its requirements while retaining that output:

```zenscript
Rites.setItems(3, [<minecraft:diamond>]);
Rites.setOptionalItems(3, [<minecraft:cookie>]);
Rites.setLivingSacrifices(3, ["Pig"]);
Rites.setCircles(3, ["small white"]);
Rites.setPower(3, 500);
Rites.setTime(3, "night");
Rites.setWeather(3, "thunderstorm");
Rites.setOverworldOnly(3, true);
```

## Offerings

```zenscript
Rites.setItems(riteId, [<minecraft:diamond>, <minecraft:emerald>]);
Rites.setOptionalItems(riteId, [<minecraft:cookie>]);
Rites.setLivingSacrifices(riteId, ["Pig", "Pig", "Cow"]);
```

- `setItems` replaces mandatory item offerings.
- `setOptionalItems` replaces optional offerings, which are consumed if present but are not needed to complete the rite.
- `setLivingSacrifices` requires one mob per entry. Use Minecraft entity registry names, such as `Pig` or `Witchery.Owl`. Native matching also accepts subclasses of the selected mob. Players are not supported.
- An empty array removes that category: `Rites.setLivingSacrifices(riteId, []);`.

Item offerings follow Witchery's native behavior. Supply one item per array entry, with exact metadata. Stack multipliers, wildcard metadata and tagged script items are rejected instead of silently ignored. To require two diamonds, list the diamond twice and offer them as separate dropped stacks or in separate grasspers. Native item matching does not compare arbitrary NBT; Witchery's own special handling of bound items, potions and ritual knives still applies.

Living sacrifices are checked during execution. A missing mob aborts the rite using Witchery's normal refund behavior; it does not prevent activation. Earlier sacrifices or altar power may already have been consumed.

## Circles

```zenscript
Rites.setCircles(riteId, ["small white", "large infernal"]);
Rites.setCircles(riteId, []); // No surrounding circles required
```

Each string contains a size and chalk type:

| Size | Glyphs |
| --- | --- |
| `small` | 16 |
| `medium` | 28 |
| `large` | 40 |

Chalk types are `white`, `otherwhere` and `infernal`. At most one ring of each size is possible. These are Witchery's existing ring layouts, with matching native book diagrams. Arbitrary shapes and mixed-chalk rings are not supported. The central heart glyph is still used to start the rite.

## Initial altar power

```zenscript
Rites.setPower(riteId, 1000);
Rites.setPower(riteId, 0); // Remove the initial altar-power offering
```

Power must be finite and nonnegative. This replaces the rite's initial power offerings with one charge, preserving the first existing offering's native timing. A newly added power offering uses the native 20-tick timing.

Some effects, such as protective circles, consume additional upkeep power in their own effect code. This setter leaves that upkeep unchanged. Setting the initial cost to zero does not make such effects free to maintain.

## Conditions

```zenscript
Rites.setTime(riteId, "any");         // any, day, night
Rites.setWeather(riteId, "any");      // any, rain, thunderstorm
Rites.setOverworldOnly(riteId, false);
```

`rain` also permits thunderstorms. `any` removes that condition. `setOverworldOnly(false)` removes Witchery's general Overworld restriction; it does not override restrictions built into individual effects or Witchery's general ban on rites in the spirit world.

Effect-specific checks, such as a required coven, target, bound item or unobstructed summoning space, remain part of the native effect. Removing an item that the effect itself needs can prevent that effect from working. Witchery declares a `DESTROYS_CIRCLE` trait but never reads it, so there is no misleading setter for it here.

## Reload and configuration

Install the scripts on the server; MineTweaker synchronizes them to connected clients. Single-player scripts belong in the instance's `scripts` directory. Scripts should be changed between rites: an already queued rite retains its prepared steps.

`features.witcheryrites.enabled` controls this integration and defaults to `true`. Reload scripts after changing it. Invalid definitions log an error without applying a partial edit; later script lines can still run.

Rites are still selected by Witchery's native ingredient matcher and registry order. Keep mandatory offerings distinctive. Giving several rites identical offerings can make them compete for the same inputs; removing all mandatory items can make a rite eligible on every activation.

This integration edits existing rites. See [Witches' Oven recipes](Witchery-Oven), [Witches' Cauldron recipes](Witchery-Cauldron), [Witches' Kettle recipes](Witchery-Kettle), [Witches' Distillery recipes](Witchery-Distillery), [Spinning Wheel recipes](Witchery-Spinning-Wheel) and [Brazier recipes](Witchery-Brazier) for crafting and burning customization. New rite effects are a separate feature.
