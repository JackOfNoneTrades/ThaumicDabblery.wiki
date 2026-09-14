> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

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
