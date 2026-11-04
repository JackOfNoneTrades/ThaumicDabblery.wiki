> [!IMPORTANT]

For visual placement, parent editing and properties, see the [Thaumonomicon editor](Thaumonomicon-Editor).
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Thaumcraft research edits

Thaumic Dabblery makes ModTweaker's existing research movement and removal operations safe. Moving a non-virtual
research onto an occupied position is rejected with a descriptive MineTweaker error instead of losing the entry.
Removing research detaches every occurrence of its key from parent, hidden-parent, and sibling links, including
duplicate references. Tab removal waits until script and editor moves have been applied: entries moved out
survive, and entries left inside are deleted with the same link cleanup:

```zenscript
mods.thaumcraft.Research.removeTab("TAB_KEY");
```

Links from research on other tabs are cleaned up too. This also applies to `removeResearch` and `orphanResearch`.
Undoing an action during `/mt reload` restores the original link arrays, including their order and duplicates;
removed research and tabs are restored too. Works with GTNH and CurseForge ModTweaker.
This cleanup covers research dependency links; it does not remove recipes or rewrite their research requirements.

`ResearchEditor.removeTab(...)` is a compatibility alias for the same behavior. No special editor command
is needed. See [tab removal and replacement](Thaumonomicon-Editor#removing-tabs-after-editor-changes) for
mixed script/editor examples and remove-then-recreate behavior.

### Individual prerequisites

With Thaumic Dabblery installed, ModTweaker's `addPrereq` sets the visibility of an existing prerequisite
or adds it if absent. The first key is the research being unlocked; the second is its prerequisite.

```zenscript
// Require PARENT to unlock CHILD, without drawing their connection in the normal book.
mods.thaumcraft.Research.addPrereq("CHILD", "PARENT", true);

// Make that same prerequisite visible instead.
mods.thaumcraft.Research.addPrereq("CHILD", "PARENT", false);

// Remove only this prerequisite, whether visible or hidden.
mods.thaumcraft.Research.removePrereq("CHILD", "PARENT");
```

These are alternative operations; if used together, the last call determines the result.
Changing visibility removes the opposite version and leaves one copy of the selected link.
Removal deletes all copies of that prerequisite from both lists. Other prerequisites and sibling links
are preserved. Hiding a connection still requires the parent research; removing it removes that requirement.

The child research must exist when the call runs. Removing a link that is absent does nothing, and can
also clean up a link to a parent that no longer exists. Both operations support `/mt reload`, restoring
the original lists, order and duplicates when the script is removed. Works with CurseForge and GTNH ModTweaker.
In the [editor](Thaumonomicon-Editor), use **Parents...**, select a parent, then **Hidden link** or **Remove parent**.

### Furnace recipe pages

Add a native smelting page to existing or custom research with either GTNH ModTweaker or CurseForge ModTweaker 0.9.6:

```zenscript
// Existing recipe: iron ore -> iron ingot.
mods.thaumcraft.Research.addFurnacePage("MY_RESEARCH", <minecraft:iron_ore>);
```

The second argument is the **furnace input**, unlike other ModTweaker recipe-page methods which take an output.
The research must already exist. Put these calls in ordinary `scripts/*.zs` files.
For a new recipe, register the recipe before adding its page:

```zenscript
furnace.addRecipe(<minecraft:cookie> * 2, <minecraft:bowl>, 0.5);
mods.thaumcraft.Research.addFurnacePage("MY_RESEARCH", <minecraft:bowl>);
```

Each call appends one page using Thaumcraft's existing smelting graphic, item tooltips and recipe links.
Pass a single concrete item stack, with an explicit metadata value if needed. Wildcard metadata and input counts
other than one are rejected. Multiple inputs producing the same output can have separate pages.
This displays an ordinary furnace recipe; it does not make smelting require completed research or display machine
recipes or Infernal Furnace bonus outputs. Furnace matching retains its normal NBT limitations.

Missing research or recipes produce a MineTweaker error without adding a blank page. If later script statements
replace a smelting result, the page's output reference is refreshed after scripts finish. If the recipe is removed,
the affected page is removed with an error. No changes are made to native or other mods' pages.

`/mt reload` undoes and reapplies the page calls. Removing a call removes its page; use the existing
`mods.thaumcraft.Research.clearPages("MY_RESEARCH")` before page calls to rebuild all pages for that research.
Distribute the scripts through your normal client/server MineTweaker setup.

The [complete demo script](https://github.com/JackOfNoneTrades/ThaumicDabblery/blob/master/tests/obfuscated/manual-furnace-pages.zs)
adds a **Furnace Demo** tab with automatically unlocked **Baked Treats** research and the bowl-to-cookies recipe.

### Mystical Construct pages

Append a structure diagram with either GTNH or CurseForge ModTweaker:

```zenscript
import mods.thaumcraft.Research;
import minetweaker.item.IItemStack;

val empty = null as IItemStack;
val stone = <minecraft:stone>;
val layers = [
    // Bottom layer: two rows, three columns.
    [[stone, stone, stone], [stone, stone, stone]],
    // Top layer, with empty cells in the middle.
    [[stone, empty, stone], [stone, empty, stone]]
] as IItemStack[][][];

Research.addConstructPage("MY_RESEARCH", layers);
Research.addConstructPage("MY_RESEARCH", layers, <minecraft:diamond>);
Research.addConstructPage("MY_RESEARCH", layers, <Thaumcraft:WandCasting>, "aer 10, terra 5");
```

Each call appends one page. The research must exist first. These are **display-only diagrams**:
they do not register multiblock detection, portal activation, item consumption or vis payment.
The optional activation item is centered above the structure; hover it for its name and instruction.
Pass `null` for that argument when displaying costs without an activation item. Costs are optional
comma-separated aspect tags and positive amounts, matching other Thaumic Dabblery scripting APIs.

The grid is `layers[layer][row][column]`, with layers supplied **bottom to top**. All layers must
have the same number of rows, and every row must have the same number of columns. Each dimension
can be 1 to 16. Use `null` for empty cells; completely empty structures are rejected.
Cells and activation items must be single item stacks, with metadata and NBT supported.
Wildcard metadata such as `<minecraft:red_flower:*>` cycles through the item's listed variants.
In Minecraft 1.7.10, use `<minecraft:grass>` rather than `grass_block`.

The book displays separated layers with item tooltips, liquid cells and automatic scaling to fit
the page. Large structures become smaller. No blocks or entities are placed in the world, and
Thaumic Horizons is not required. Optional aspect costs appear underneath the diagram.

`/mt reload` undoes and reapplies these pages without duplicating them. Removing a call removes
its page. The usual `Research.clearPages("MY_RESEARCH")` can be used before adding pages to
replace an existing entry's contents. Invalid grids or missing research log a MineTweaker error.

The [portal demo script](https://github.com/JackOfNoneTrades/ThaumicDabblery/blob/master/tests/obfuscated/construct-pages.zs)
adds an automatically unlocked **Construct Demo → Portal Constructs** entry with three pages:
Nether (obsidian and flint and steel), Aether (glowstone and a water bucket), and Twilight Forest
(a flower-bordered water pool and a diamond). These diagrams need neither portal mod installed.

### Cycling recipe pages

Show several recipes on one page, switching once per second, like Thaumcraft's own Balanced Shard page.
Works with GTNH and CurseForge ModTweaker:

```zenscript
import mods.thaumcraft.Research;

Research.addCyclingCraftingPage("MY_RESEARCH", [<Thaumcraft:ItemBaubleBlanks:*>]);
Research.addCyclingArcanePage("MY_RESEARCH", [<Thaumcraft:ItemResource:15>, <Thaumcraft:ItemResource:10>]);
Research.addCyclingCruciblePage("MY_RESEARCH", [<Thaumcraft:ItemShard:6>]);
Research.addCyclingInfusionPage("MY_RESEARCH", [ringOfAer, ringOfIgnis, ringOfAqua]);
```

Each call appends one page showing every recipe of that type whose **output** matches a listed item.
Recipes appear grouped by the order of the list, then in registration order; a recipe matched twice is
shown once. List one item to show all its alternative recipes, or several items for an "elemental"
set of related recipes. Wrap a single item in brackets: `[<minecraft:stick>]`.

- Wildcard metadata (`:*`) matches every variant of the item.
- An item listed with NBT only matches outputs with exactly that NBT. Without NBT, any NBT matches.
- Item counts in the list are ignored.

The research must exist when the call runs. Recipes are collected after **all scripts have finished**,
so page calls may come before or after the recipes they show, including recipes added or removed later
by other scripts. This matters for GTNH CraftTweaker, which adds crafting recipes only after every script
has run. If nothing matches by then, the page is removed with a MineTweaker error; a listed item without
any recipe logs a warning.

The book can only draw ordinary crafting recipes (including MineTweaker recipes and ore-dictionary recipes),
shaped and shapeless arcane recipes, crucible recipes and item infusion recipes. Other recipe classes are
skipped with a warning instead of showing an empty step. Examples are MineTweaker crafting recipes using
`|` alternatives or `<*>`, wand assembly recipes, and Salis Arcana's order-independent Primal Charm recipe.

Clicking an ingredient elsewhere in the book opens a cycling page that makes it, as for single-recipe pages.
Existing links keep priority, except that an item with NBT opens the cycling page listing that exact NBT.
Two cycling pages of different lengths can face each other: each now cycles through all its own recipes.

`/mt reload` undoes and reapplies the pages without duplicates, and `Research.clearPages("MY_RESEARCH")`
can be used first to replace an entry's pages. Pages are rebuilt from synchronized scripts on clients.

The [demo script](https://github.com/JackOfNoneTrades/ThaumicDabblery/blob/master/tests/obfuscated/cycling-pages.zs)
adds an automatically unlocked **Cycling Demo** tab: six elemental rings on one infusion page, the
mundane baubles beside the six Balanced Shard recipes, and native and scripted Primal Charm recipes.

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
