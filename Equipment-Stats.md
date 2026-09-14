> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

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
