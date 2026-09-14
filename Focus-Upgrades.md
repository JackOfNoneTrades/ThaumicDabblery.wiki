> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Focus upgrades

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
