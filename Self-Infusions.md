> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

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

For mob upgrades and transformations, see [creature infusion recipes](Creature-Infusions).
