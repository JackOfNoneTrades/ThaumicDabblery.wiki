> [!IMPORTANT]
> Some features documented here may only be available in **snapshot builds**. Check the [releases](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for your version.

# Champion mobs

Configure `features.championmobs` in `config/thaumicdabblery.cfg`. **`applyCustomRules` controls customization,
not champion spawning.** Leave it `false` (the default) for Thaumcraft's normal champion behavior. Set it to `true`
to apply the eligibility lists and chance settings below.
It is controlled by the server (including the integrated server in singleplayer) and requires no ZenScript.
Both GTNH and original CurseForge ModTweaker are compatible; the champion feature itself does not depend on either.

Example: keep Thaumcraft/addon eligibility, add creepers to the random pool at a 5% base chance, and always
make newly checked withers champions:

```properties
features {
    championmobs {
        B:applyCustomRules=true
        S:mode=whitelist
        B:includeExistingWhitelist=true
        D:baseChancePercent=5.0
        S:entities <
            Creeper
         >
        S:alwaysChampions <
            WitherBoss
         >
    }
}
```

Edit the existing section; do not add a second `features` block to a generated config. Restart after editing the
file. In-game config changes also apply to subsequent checks, not to mobs already checked.
The former `enabled` key is removed without migration; set `applyCustomRules=true` to apply your custom rules.

## Eligibility

- `whitelist`: allow the IDs in `entities`. With `includeExistingWhitelist=true`, also retain Thaumcraft's and
  addons' existing whitelist entries. Turn it off for a strict list containing only your explicit entries.
- `blacklist`: allow every structurally supported mob except the IDs in `entities`. This is not limited to the
  original pool. `includeExistingWhitelist` has no effect in this mode.
- `alwaysChampions`: guarantee champion conversion on the mob's first check, even if excluded by `entities`.
  This bypasses the random roll, minimum-health threshold and Thaumcraft's `champion_mobs` switch. It does not
  bypass the supported-entity/required-attribute checks or Minecraft's normal spawning/despawning rules.

Entries are exact, case-sensitive **1.7.10 entity registry IDs**, such as `Zombie`, `Creeper`, `WitherBoss`,
or `Thaumcraft.Taintacle`. They are not item IDs or translated mob names. Unknown and unsupported entries
produce warnings in the game log at server startup/config reload. Surrounding whitespace is ignored.

Explicit entries do not include subclasses: `Zombie` does not also select `PigZombie`. The optional existing
Thaumcraft whitelist retains its native inheritance, so its zombie/spider entries include pig zombies/cave spiders.
Variants sharing an entity ID, such as ordinary and wither skeletons, cannot be separated by these lists.

## Chance and effects

`baseChancePercent` accepts 0–100, including fractions such as `0.5`. The default is 1.0. Native mob-specific
weight bonuses and environmental adjustments are retained, and the final chance is clamped to 0–100:

- Easy difficulty subtracts 2 percentage points; Hard adds 2.
- Spooky, Nether or End biomes add 2 points (once, not once per biome tag).
- The Outer Lands adds 3 points; certain dangerous maze rooms add another 10.
- With Thaumcraft's `champion_mobs=false`, its reduced-chance rules remain: subtract 2, no Hard bonus, biome
  bonus of 1, dangerous-room bonus of 3, and no ordinary mob-weight bonus. This is **not** a complete disable.

Consequently, a base chance of 0 may still produce champions where bonuses apply, and 100 may be reduced by
difficulty. Use `alwaysChampions` for a real guarantee. Random conversions retain the minimum **10 base health
points (five hearts)**; guaranteed entries bypass it. `applyCustomRules=false` restores the original Thaumcraft logic,
not a world-wide ban on champions.

Thaumcraft still selects the champion modifier, buffs, names, particles and drops. TC4Tweaks' champion stat
settings remain effective. Creepers retain Thaumcraft's restriction to the **Bold** speed modifier.
This feature does not choose specific modifiers or turn arbitrary entities into custom bosses.

## Limits and existing mobs

Only mobs derived from Minecraft's `EntityMob` class are supported. This includes creepers and withers, but
**not slimes, magma cubes, ghasts or the Ender Dragon**. Modded mobs must also expose the required health,
attack-damage and movement-speed attributes. Custom attack systems may not use all native champion effects.

Thaumcraft checks mobs when they join the world, not exclusively during natural spawning; newly created mobs
from eggs, commands or spawners can qualify too. Its saved checked/champion marker prevents rerolls on chunk
reload and avoids applying buffs twice. Existing ordinary mobs are not upgraded retroactively, and existing
champions are not stripped when excluded later. This also means a strict whitelist can prevent *new*
Thaumcraft bosses from becoming champions unless you retain their original eligibility or explicitly allow them.
