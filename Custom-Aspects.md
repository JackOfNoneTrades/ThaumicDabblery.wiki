> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Custom aspects

Create new primal or compound aspects and edit existing compound recipes using startup ZenScript files in `config/thaumicdabblery/aspects/`.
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
letter. Colors accept `0x000000` through `0xFFFFFF`. Each compound aspect must have exactly two components; using the same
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
research. Replacing or removing existing aspect identities is not supported. Registration does not
add spell effects. With Gadomancy installed, use [Aura Pylon scripts](Aura-Pylon) to assign potion effects to the new
aspect. Addons that maintain their own fixed aspect lists may need separate compatibility work.

Duplicate IDs and component pairs are rejected, including reversed pairs. **Magic Bees already adds `tempus`
using Ordo + Vacuos**: use its existing aspect instead of the definition above when that integration is enabled.
Invalid definitions stop startup with details in `minetweaker.log` and the normal game log, before a world loads;
the definition batch is validated before any of its aspects are registered.

Install identical startup definitions on the client and server; MineTweaker's normal script synchronization does
not distribute these files or their images. Changes require restarting both. `/mt reload` still reloads ordinary
item/recipe/research scripts, but never removes or recreates custom aspects, even if their definition file was
edited or removed. Do not rename/remove aspect IDs used by an existing world: stored essentia and player research
reference those IDs. Back up the world before making such changes.


## Scan-gated compound aspects

To require scanning before a player can discover a custom compound aspect, add a final `true` argument to
`CustomAspects.register`. Omitting it or passing `false` keeps normal discovery behavior.

```zenscript
// config/thaumicdabblery/aspects/dementia.zs
import mods.thaumcraft.CustomAspects;

CustomAspects.register(
    "dementia", 0x72558A, "mypack:textures/aspects/dementia.png",
    "cognitio", "perditio", "Dementia", true
);
```

Choose a component pair that is not already used by another aspect in your pack. Assign Dementia to an obtainable
item in an ordinary script, for example:

```zenscript
// scripts/dementia.zs
mods.thaumcraft.Aspects.set(<minecraft:paper>, "dementia 4");
```

Until that player successfully scans an item containing Dementia, research-table combinations are refused with a
message. Neither personal research points nor table bonus points are spent. Other normal Thaumcraft knowledge APIs
cannot reveal it either. After discovery, combining and other point sources work normally, even if the player
spends all their Dementia points. The aspect keeps its component recipe and normal essentia decomposition. This gates research knowledge; it does not
prevent producing or using its essentia in recipes.

The usual scan prerequisites still apply: the player must know the compound's parents, and unknown compounds
elsewhere on the seed item can block the entire scan. Block/item scans and dropped-item scans qualify; mob and aura-node
scans do not unlock it. Previously scanned items can be scanned again to reveal an unknown gated aspect.
Discovery is per player, survives saving/loading, and synchronizes to clients. Existing saved discovery is retained.
Changing this startup option requires restarting both client and server. As with hidden primals, mods that directly
edit Thaumcraft's knowledge maps can bypass the gate.

## Primal aspects

Use `registerPrimal(tag, color, image, description, hiddenUntilScanned)` in the same startup directory:

```zenscript
import mods.thaumcraft.CustomAspects;

CustomAspects.registerPrimal(
    "umbra", 0x554477, "mypack:textures/aspects/umbra.png",
    "Shadow, Secrecy", true
);
```

A primal has no components and cannot be broken down by the centrifuge. It can be a component of new or edited
compound aspects. Color, icon and localization work as described above. Both client and server need identical
startup definitions, in the same file order.

`hiddenUntilScanned=true` keeps the primal unknown until the player successfully scans an item containing it.
Block/item scans and scans of dropped item entities qualify; scanning mobs or aura nodes does not unlock it.
Initial aspect grants, knowledge fragments, mana beans and deconstruction cannot reveal it beforehand through
Thaumcraft's normal knowledge APIs. After discovery, ordinary research-point sources work normally. Discovery
is per player, synchronizes to clients and persists even after the player spends all its research points.
Already-saved knowledge is retained when loading a world.

Assign the aspect to a seed item in an ordinary `scripts/*.zs` file:

```zenscript
mods.thaumcraft.Aspects.set(<minecraft:clock>, "umbra 4");
```

Keep that seed item scannable: an unknown compound on the same item can block the scan if its parents are still
unknown. A failed scan grants no discovery. If the seed item was already scanned before its aspect values changed,
it can be scanned again to discover the new hidden primal. With `hiddenUntilScanned=false`, the primal is available
without a scan, including to existing players; existing players start with zero points unless another source grants
some. The setting controls discovery, not whether the aspect exists in the registry or in world generation. It does not
prevent storing or consuming its vis before discovery.
Third-party mods that directly edit Thaumcraft's knowledge maps can bypass the normal API gate.

These are genuine vis types. Wands can store and spend them, and energized nodes can produce their vis from
appropriate aspect contents. Native systems that enumerate all primals, such as mana pods, primordial pearls and
random node generation, can include them. All-primal passive wand charging also sees them. No new shard blocks,
shard metadata variants or other six-element item variants are created automatically.

Dabblery keeps its new primals out of the automatic costs of native wand and sceptre recipes. Explicit scripted
arcane recipes can require them. The arcane workbench shows extra costs on additional pages: click the `Vis` page
label to advance, or right-click it to go back. Undiscovered primal costs use a question mark; their names are also
concealed in wand/vis-amulet tooltips and the wand HUD until discovered. Other mods' recipe viewers may still expose registry data.

Thaumcraft's vis-effect packets support at most **128 total primal aspects**, including the original six and any
other addons' primals. Registration rejects batches exceeding that limit.

## Edit existing compound recipes

Use `setComponents(aspect, firstComponent, secondComponent)` in a startup script:

```zenscript
import mods.thaumcraft.CustomAspects;

// Requires the umbra primal defined above.
CustomAspects.setComponents("tenebrae", "umbra", "lux");
```

This changes the existing aspect object rather than replacing its identity. It changes its research-table
combination, research-note connections, scanning prerequisites, centrifuge outputs, crucible decay and primal
breakdown. It does not replace item aspect assignments or automatically rewrite other crafting recipes.
Previously discovered aspects remain known, but changing connections can make existing research notes unsolvable.

All registrations and edits are validated as one batch before being applied. Forward references are allowed, and
a component pair freed by an edit can be reused by another definition in the same batch. Every final pair must be
unambiguous for managed aspects, including reversed pairs. Editing the same aspect twice, unknown IDs and changing
a primal into a compound are rejected. The graph may be at most 256 levels deep.

**Cycles are not supported.** Both direct self-references and indirect loops through new or existing aspects are
rejected before any changes are applied. Disconnected acyclic networks rooted in new primals are supported; a
scannable seed item can provide their discovery entry point.

Recipe edits require restarting both client and server. `/mt reload` does not apply or undo them. Removing an edit
and restarting restores the components supplied by the original mod. Pack authors control balance and progression;
back up existing worlds before restructuring aspect recipes.
