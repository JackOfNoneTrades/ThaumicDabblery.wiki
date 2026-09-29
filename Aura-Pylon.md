> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Gadomancy Aura Pylon effects

Add potion effects to any registered aspect, including [custom aspects](Custom-Aspects), or replace an aspect's
existing Gadomancy Aura Pylon behavior. Gadomancy and ModTweaker are required. Both GTNH ModTweaker and CurseForge
ModTweaker 0.9.6 are supported. The feature is enabled by default through `features.auraPylon.enabled`.

Put these calls in ordinary `scripts/*.zs` files, **not** in `config/thaumicdabblery/aspects/`.

### Add or replace effects

```zenscript
import mods.gadomancy.AuraPylon;

// Replace Aqua's entire native behavior with water breathing for players.
AuraPylon.clear("aqua");
AuraPylon.add("aqua", "players", 13);

// Multiple definitions can give the same aspect more effects or targets.
AuraPylon.add("aqua", "players", 16);       // Night vision
AuraPylon.add("aqua", "entity:Squid", 13);  // Water breathing for squid

// Without clear(), native behavior is retained alongside the new rule.
AuraPylon.add("exanimis", "undead", 12);    // Fire resistance
```

Use aspect tags such as `aqua` and `exanimis`, rather than localized names or `<aspect:...>` brackets. Tags are
trimmed and normalized to lowercase. The aspect must already exist when ordinary scripts load.

Each `add` call appends a rule. Exact duplicate rules are ignored; different rules that overlap can both add
duration. Minecraft still merges effects with the same potion ID into one active effect on each entity.
Appending preserves native entity and block effects, including their original ranges and update intervals.

`clear(aspect)` removes **all** of the aspect's native behavior and any preceding scripted rules. This includes
non-potion behavior: clearing Exanimis also stops its native brainy-zombie spawning. Later `add` calls build a new
set of effects. `remove(aspect)` is an alias for `clear(aspect)`.

### Targets

| Target | Affected entities |
| --- | --- |
| `"players"` | Players |
| `"living"` | All living entities, including players |
| `"undead"` | Living entities that Minecraft identifies as undead |
| `"entity:Cow"` | Only entities with the registered ID `Cow` |
| `"entity:Zombie"` | Only entities with the registered ID `Zombie` |

The `entity:` selector accepts a registered living entity ID, including IDs supplied by other mods. IDs are
case-sensitive and must match the entity registry exactly. An exact entity selector does not include other entity
IDs merely because their classes inherit from the selected entity's class. Group names are also case-sensitive.
Unknown IDs and nonliving entities are rejected.

### Duration, strength and range

The short form uses these defaults:

```zenscript
AuraPylon.add("aqua", "players", 13);

// Equivalent full form — use one of these calls, not both.
AuraPylon.add("aqua", "players", 13, 0, 10, 1200, 4, 8.0);
```

| Argument | Default | Meaning |
| --- | ---: | --- |
| `aspect` | Required | Registered aspect tag |
| `target` | Required | One of the selectors above |
| `potionId` | Required | Registered numeric potion ID |
| `amplifier` | `0` | Zero-based strength: `0` is level I, `1` is level II; accepted range is 0–127 |
| `addedTicks` | `10` | Duration added on each application; must be positive |
| `maxTicks` | `1200` | Duration cap; must be at least `addedTicks` |
| `intervalTicks` | `4` | Ticks between applications; must be positive |
| `range` | `8.0` | Expansion in blocks around the pylon's box; must be greater than 0 and at most 64 |

Use either the three-argument form or all eight arguments. At the normal tick rate, 20 ticks equal one second.
Each rule keeps its own interval and range. Gadomancy searches a box around the pylon, rather than a sphere.

Effects accumulate duration using Gadomancy's normal potion behavior: an application adds `addedTicks` to the
current duration only when the full increment fits under `maxTicks`. Duration continues to count down normally
between applications. The cap does not shorten an already longer effect.

Potion IDs must be registered in the running pack. Instant effects such as instant health and instant damage are
not supported. Normal Minecraft potion immunity and merging rules still apply; for example, undead entities reject
regeneration even though Gadomancy's native Exanimis behavior attempts to apply it.

### Remove scripted rules

```zenscript
import mods.gadomancy.AuraPylon;

AuraPylon.add("aqua", "players", 16);
AuraPylon.add("aqua", "entity:Cow", 16);

// Remove every scripted Aqua/player/night-vision rule, retaining the cow rule.
AuraPylon.removeCustom("aqua", "players", 16);

// Alternatively, remove everything for the aspect, including native behavior.
AuraPylon.remove("aqua");
```

`removeCustom(aspect, target, potionId)` matches all three arguments and removes matching scripted rules regardless
of their strength, duration, interval or range. It cannot remove an individual potion from native Gadomancy behavior;
use `clear` followed by `add` to define the desired replacement.

### Custom aspects and descriptions

First register the aspect using the [custom-aspect startup scripts](Custom-Aspects), then restart. For example, if
`tempus` is registered, an ordinary script can give it Speed II:

```zenscript
import mods.gadomancy.AuraPylon;

AuraPylon.add("tempus", "players", 1, 1, 10, 1200, 4, 8.0);
```

The integration creates missing aura-research entries and synchronizes newly discovered effects to clients.
Players still need Gadomancy's Aura Effects research and knowledge of the aspect, and must be near an active pylon
within the applicable effect range. The target selector controls potion recipients, not which nearby players can
discover the effect.

Descriptions are not generated from the rules. Supply a translation in the client resource pack's
`assets/gadomancy/lang/en_US.lang`, for example:

```properties
gadomancy.aura.effect.tempus=Accelerates nearby players, granting Speed II.
```

Use the same key pattern to update a native aspect's description after redefining it. Custom aspect startup files
and resource-pack assets must be installed as described in the [custom-aspects guide](Custom-Aspects); ordinary
MineTweaker script synchronization does not distribute those files.

### Reloads and existing worlds

Aura Pylon rules support `/mt reload`. Removing the calls from a script and reloading restores the original native
behavior. Disabling `features.auraPylon.enabled` restores native behavior; re-enabling it restores the scripted rules.
Changing a custom aspect's startup definition still requires restarting both client and server.

Clearing or removing rules stops future applications. Existing potion effects expire normally, and previous block
changes or spawned entities remain. Gadomancy's native Lux spawn-suppression cache can take up to 16 ticks to expire.
Essentia consumption remains controlled by Gadomancy, even when an aspect's effects have been cleared. Gadomancy's
`auraPylonBlacklist` also applies to scripted effects.

### Verified compatibility

The following combinations passed dedicated-server and integrated-client checks using the production, obfuscated
mod jar on Forge 1.7.10-10.13.4.1614, Thaumcraft 4.2.3.5, CraftTweaker 3.4.8 and UniMixins 0.3.1:

| ModTweaker | Gadomancy | TC4Tweaks |
| --- | --- | --- |
| GTNH 0.14.0 | Original 1.0.7.3 | Absent |
| CurseForge 0.9.6 | GTNH 1.5.16 | Absent |
| GTNH 0.14.0 | GTNH 1.5.16 | 1.5.47 |
| CurseForge 0.9.6 | Original 1.0.7.3 | 1.5.47 |

Checks covered potion targeting, custom aspects, replacement/removal, reloads, saved-world restarts and research.
Separate dedicated-server/client connections also verified live effects, research synchronization and localization
with GTNH ModTweaker/original Gadomancy and CurseForge ModTweaker/GTNH Gadomancy. Original MineTweaker3 itself was
not tested; both ModTweaker variants ran on CraftTweaker 3.4.8.
