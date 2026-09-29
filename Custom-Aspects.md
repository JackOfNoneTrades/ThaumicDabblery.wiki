> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Custom aspects

Create new **compound** aspects using startup ZenScript files in `config/thaumicdabblery/aspects/`.
Both GTNH ModTweaker and CurseForge ModTweaker 0.9.6 are supported. This feature is enabled by default through
`features.customAspects.enabled`; changing that setting requires a full restart.

For example, save this as `config/thaumicdabblery/aspects/time.zs`:

```zenscript
import mods.thaumcraft.CustomAspects;

// tempus is the id and displays as Tempus
CustomAspects.register(
    "tempus",
    0xB68CFF,
    "mypack:textures/aspects/tempus.png",
    "ordo",
    "vacuos",
    "Time, Moment, Eternity"
);
```

Arguments are the aspect ID, RGB color, icon resource location, first component ID, second component ID, and
description. IDs are normalized to lowercase and must be 1–64 letters, digits or underscores, starting with a
letter. Colors accept `0x000000` through `0xFFFFFF`. Each aspect must have exactly two components; using the same
aspect twice is allowed. Components may be existing aspects or custom aspects defined elsewhere in this directory,
including later files. Cyclic definitions are rejected.

Supply a 32×32 PNG for the icon. The example resource location corresponds to
`assets/mypack/textures/aspects/tempus.png` in an enabled client resource pack; a resource-loader mod can supply
the same resource. Existing mod textures also work, for example `thaumcraft:textures/aspects/ordo.png`.
The script references an image; it does not download or generate one. A missing image displays Minecraft's
missing texture. The description is fallback text; a `tc.aspect.tempus` translation in a language file or through
`game.setLocalization` overrides it. Language files survive resource reloads; if Minecraft clears a
`game.setLocalization` override during a resource reload, the startup description remains available and `/mt reload`
reapplies the override. The description does not create special gameplay powers.

Definitions are read once during mod initialization, before ordinary MineTweaker scripts compile. Only `.zs` files
directly inside the directory are loaded, in filename order. This early pass exposes `CustomAspects` and ordinary
ZenScript expressions, variables, functions and imports, but **not** item/aspect brackets, recipes, `game`, or other
MineTweaker operations. Use string IDs for components. Startup files do not share variables with ordinary scripts.
Existing addon components must already be registered when the early pass runs.

After restarting, use normal scripts in `scripts/` to assign the new aspect to items, recipes or research:

```zenscript
// brackets work on the first startup too
val time = <aspect:tempus>;

// give clocks four tempus
mods.thaumcraft.Aspects.set(<minecraft:clock>, "tempus 4");

// an optional english description override
game.setLocalization("en_US", "tc.aspect.tempus", "Time, Moment, Eternity");
```
In order to add a hint message to the Thaumometer when the aspect is still unknown, use something like this
```
// Displays for the aspect with the ID tempus "To understand this you need to study [the passage of time]"
game.setLocalization("en_US", "tc.aspect.help.tempus", "the passage of time");
```

These are real aspects: normal research-table combinations, discovery, essentia containers and centrifuge
decomposition use their registered components. Registration alone does not assign item values or add recipes or
research. New primal aspects and replacement/removal of existing aspects are not supported. Registration does not
add spell effects. With Gadomancy installed, use [Aura Pylon scripts](Aura-Pylon) to assign potion effects to the new
aspect. Addons that maintain their own fixed aspect lists may need separate compatibility work.

Duplicate IDs and component pairs are rejected, including reversed pairs. **Magic Bees already adds `tempus`
using Ordo + Vacuos**: use its existing aspect instead of the definition above when that integration is enabled.
Invalid definitions stop startup with details in `minetweaker.log` and the normal game log, before a world loads;
the definition batch is validated before any of its aspects are registered.

Install identical startup definitions on the client and server; MineTweaker's normal script synchronization does
not distribute these files or their images. Changes require restarting both. `/mt reload` still reloads ordinary
item/recipe/research scripts, but never removes or recreates custom aspects—even if their definition file was
edited or removed. Do not rename/remove aspect IDs used by an existing world: stored essentia and player research
reference those IDs. Back up the world before making such changes.
