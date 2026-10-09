Control the appearance of creatures inside Thaumic Horizons vats with ordinary `scripts/*.zs` files. Supports CurseForge and GTNH ModTweaker.

```zenscript
import mods.thaumichorizons.Vat;

Vat.setTracking("Zombie", "head");
Vat.setTracking("Slime", "body");
Vat.setTracking("Pig", "none");
Vat.setTracking("effigy", "head");

// Default control item is a Thaumcraft Zombie Brain.
Vat.setRotationItem(<minecraft:diamond>);
```

Entity names are exact registered IDs. The special name `"effigy"` applies to growing and ready Corpse Effigies, including bodies undergoing self-infusion. Player entities in vats are excluded.

- `head`: the body stays facing its base direction; the head follows the nearest player within range.
- `body`: the whole creature turns toward the nearest player.
- `none`: no automatic tracking. Frame controls still work.

Creatures without a rule retain their usual appearance. Targets are chosen on the server so all viewers see the same movement. A head-only rule cannot make a creature look directly behind itself, and models without an independently animated head may require body mode. Some custom mob renderers may need additional support.

The extended overload is:

```zenscript
// entity, mode, range in blocks, max head yaw, max head pitch, degrees per tick
Vat.setTracking("effigy", "head", 16, 60, 30, 6);
```

Defaults are `8, 60, 30, 6`. Range must be 0.1 to 64; both head limits must be 0 to 85 degrees; speed must be 0.1 to 180 degrees per tick. Movement is interpolated smoothly. When no player is in range, the creature returns to its base facing with its head centered.

## Item frame controls

Sneak-right-click an outer side of the assembled vat to attach an item frame, then put the configured control item in it. The default is `<Thaumcraft:ItemZombieBrain>`. Both the wooden casing and glass sides support frames.

An unrotated item makes the creature face outward toward that side of the vat. Each right-click turns its base facing another 90 degrees. Minecraft 1.7.10 frames have four positions; the creature stays upright.

A frame overrides body tracking. Head tracking can still look around the frame's fixed direction. If several eligible frames are attached, the most recently adjusted one wins. The selected frame is saved. Removing its item or breaking the frame falls back to another eligible frame, or restores scripted behavior if none remain.

The item is not consumed. Matching uses item ID and metadata, ignoring stack size and NBT; wildcard metadata is supported. Use `Vat.setRotationItem(null)` to disable frame controls. Removing a script and reloading restores earlier settings, including the default Zombie Brain.

These controls only change rendering inside the vat. They do not run the creature's AI, alter infusion eligibility, or overwrite the released creature's orientation. Corpse Effigy skins and Soul Beacon binding continue to work normally.
