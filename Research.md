> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Thaumcraft research edits

Thaumic Dabblery makes ModTweaker's existing research movement and removal operations safe. Moving a non-virtual
research onto an occupied position is rejected with a descriptive MineTweaker error instead of losing the entry.
Removing research also detaches its key from parent, hidden-parent, and sibling links so the Thaumonomicon remains
usable. Undoing the action during a script reload restores both the research and its links.

### Research tab appearance

The display name, background, and icon of any existing Thaumonomicon category can be replaced without removing or
recreating the category:

```zenscript
// Apply this replacement regardless of the active language.
mods.thaumcraft.ResearchTabs.setName("BASICS", "Fundamentals");

// Or replace the name only when a specific language is active.
mods.thaumcraft.ResearchTabs.setName("BASICS", "en_US", "Fundamentals");

mods.thaumcraft.ResearchTabs.setBackground(
    "BASICS",
    "examplemod",
    "textures/gui/research_background.png"
);
mods.thaumcraft.ResearchTabs.setIcon(
    "BASICS",
    "examplemod",
    "textures/gui/research_icon.png"
);
```

The first argument is the category ID, not its translated display name. Texture arguments are a resource domain and
path; the referenced PNG must be supplied by a client-side mod or resource pack. Categories must already exist when
the calls run, so place an `addTab` call before its appearance setters when creating a new category. Do not call
ModTweaker's `addTab` for an already registered category as an overwrite workaround.

All three setters are undoable. Removing a call and running `/mt reload` restores the name, background, or icon that
was present before the script changed it. In a dedicated pack, distribute the script and its texture assets to the
clients because the Thaumonomicon is rendered client-side.

### Research tab order

Existing Thaumonomicon categories can be moved to the front in a specific order:

```zenscript
mods.thaumcraft.ResearchTabs.setOrder(["ALCHEMY", "BASICS", "ARTIFICE"]);
```

Categories named in the array appear first, in the given order. Categories not named in the array retain their
relative order afterward, so listing every tab is optional. Categories may be named before their ModTweaker `addTab`
calls; missing categories are skipped until they are registered, then moved into their requested positions
automatically. Empty arrays and duplicate category IDs are rejected.

The order is reload-safe and is reapplied after TC4Tweaks sorts its own tab list, making the scripted order
authoritative when both features are present. Reloading also safely skips stale ModTweaker page actions whose tab or
research has already been removed. Removing the call and running `/mt reload` restores the previous order. Distribute
the script to clients because the Thaumonomicon is rendered client-side.

### Research scan gates

Research can be hidden until the player completes one or more Thaumometer scans. Every `require...` call adds an
independent requirement, so calls for the same research key are combined with **AND**.

```zenscript
// BONEBOW is revealed only after scanning both a bow and a bone.
mods.thaumcraft.ResearchScanGates.requireItem("BONEBOW", <minecraft:bow>);
mods.thaumcraft.ResearchScanGates.requireItem("BONEBOW", <minecraft:bone>);

// MIRROR is revealed only after scanning an Enderman and an ender pearl.
mods.thaumcraft.ResearchScanGates.requireEntity("MIRROR", "Enderman");
mods.thaumcraft.ResearchScanGates.requireItem("MIRROR", <minecraft:ender_pearl>);

// Wildcards work too: any planks AND a cow.
mods.thaumcraft.ResearchScanGates.requireItem("TINYGLASSES", <minecraft:planks:*>);
mods.thaumcraft.ResearchScanGates.requireEntity("TINYGLASSES", "Cow");
```

Use `requireAnyItem` or `requireAnyEntity` to make one requirement accept alternatives. Alternatives within that one
call are combined with **OR**, while separate calls are still combined with **AND**.

```zenscript
// (red wool OR blue wool) AND (Cow OR Mooshroom)
mods.thaumcraft.ResearchScanGates.requireAnyItem(
    "BANNERS",
    [<minecraft:wool:14>, <minecraft:wool:11>]
);
mods.thaumcraft.ResearchScanGates.requireAnyEntity(
    "BANNERS",
    ["Cow", "MushroomCow"]
);
```

Clear every scripted requirement for an entry without deleting or recreating the research:

```zenscript
mods.thaumcraft.ResearchScanGates.clear("BANNERS");
```

While a gate is active, it replaces that entry's native item, entity, and aspect discovery triggers and hides it until
all gate requirements are met. Clearing or undoing the gate restores its original triggers and visibility flags.
Progress is stored per player, and a target scanned before a gate was installed may be scanned once more to recover
the missing requirement without awarding aspects twice. Entities still need registered Thaumcraft aspects to be
valid scan targets. Fully qualified calls such as the examples require no import. In a dedicated pack, distribute the
gate scripts to both client and server; the client copy is needed to recognize recovery scans of previously scanned
targets.

Please note that certain tomfoolery regarding the research being automatically hidden and lines not connecting properly
are courtesy of base Thaumcraft and therefore probably wont be patched.
