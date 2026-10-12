# Brazier recipes

Use `mods.witchery.Brazier` to edit or remove existing Witchery 0.24.1 effects, copy an effect into a new recipe, or add custom mob summoning. Supports both CurseForge and GTNH ModTweaker. WitcheryExtras is not required.

```zenscript
import mods.witchery.Brazier;

Brazier.setItems("builtin:spectre",
    [<minecraft:bone>, <minecraft:rotten_flesh>, <minecraft:ghast_tear>]);
Brazier.setBurnTicks("builtin:spectre", 600);
Brazier.setPowerPerTick("builtin:spectre", 0.5);
Brazier.setInBook("builtin:poltergeist", true);
```

## Built-in effects

| ID | Effect | Base duration | Altar power per working tick |
| --- | --- | --- | --- |
| `builtin:spectre` | Summon Spectre | 600 ticks | 1 |
| `builtin:banshee` | Summon Banshee | 600 ticks | 1 |
| `builtin:poltergeist` | Summon Poltergeist; normally hidden from the book | 900 ticks | 1 |
| `builtin:smoke` | Graveyard Mist | 6,000 ticks | 1 |
| `builtin:strong` | Anguish of the Dead: strength aura | 6,000 ticks | 1 |
| `builtin:tough` | Fortification of the Corpse: resistance aura | 6,000 ticks | 1 |
| `builtin:invisible` | Deathly Veil: invisibility aura | 12,000 ticks | 1 |
| `builtin:wilting` | Drain Growth: drains crops and heals nearby undead | 1,200 ticks, extended by draining crops | 0 |

There are 20 ticks per second at normal server speed. Native summoning effects execute at completion; other effects run during the burn. Copies and edits retain native behavior, including native aura ranges and potion levels, the chance of an extra poltergeist during native summoning, and wilting's crop-driven extensions. Setting wilting's burn time changes its base duration.

## Copying an effect

```zenscript
Brazier.copyRecipe("custom:war_incense", "builtin:strong");
Brazier.setItems("custom:war_incense",
    [<minecraft:blaze_powder>, <minecraft:redstone>, <minecraft:coal>]);
Brazier.setBurnTicks("custom:war_incense", 2400);
Brazier.setPowerPerTick("custom:war_incense", 0);
Brazier.setBookText("custom:war_incense",
    "War Incense", "Strengthens creatures near the brazier.");
```

`copyRecipe(newId, sourceId)` creates an independent snapshot of the source's settings and effect. Later edits or removal of the source do not alter the copy. It can also copy a custom summoning recipe. Book visibility is copied too; use `setInBook(id, true)` to show a copy of a hidden recipe.

New IDs must start with `custom:` followed by letters, digits, underscores, dots, slashes or hyphens. The latest matching addition takes priority over earlier custom or built-in recipes. Setters retain the existing priority. Insufficient power pauses the selected effect rather than selecting another recipe.

## Custom summoning

```zenscript
// ID, three ingredients, entity registry name, burn ticks, optional entity NBT
Brazier.addSummoningRecipe("custom:guardian",
    [<minecraft:bone>, <minecraft:iron_ingot>, <minecraft:diamond>],
    "Skeleton", 600,
    {CustomName: "Crypt Guardian", PersistenceRequired: 1});

// The final NBT argument can be omitted.
Brazier.addSummoningRecipe("custom:pig",
    [<minecraft:carrot>, <minecraft:potato>, <minecraft:apple>],
    "Pig", 200);

Brazier.setPowerPerTick("custom:guardian", 0.5);
Brazier.setBookText("custom:guardian",
    "Crypt Guardian", "Calls a guardian when the offerings finish burning.");
```

One mob is summoned when burning completes. New summoning recipes default to one altar power per working tick and are visible in the burning book. Unlike native spirit summoning, these recipes do not add a random poltergeist.

Use registered living mob names. Players and nonliving entities are unsupported. Normal mob initialization runs first, then the supplied NBT is applied. Entity identity, UUID, position, motion, rotation, dimension and riding data cannot be overridden. Other data such as names, persistence and equipment can be supplied.

The summon searches for space at most three blocks horizontally from the brazier and one to three blocks above it, checking the mob's actual bounds. Leave room for the creature. If there is no free space, another mod rejects the spawn, or the entity fails to initialize, the completed offerings are still consumed and an error is written to the server log. It does not repeatedly retry or spawn the mob inside solid blocks.

## Ingredients, power and the book

Every edited or custom recipe requires exactly **three single ingredients**, in any order. Repeated items need separate ingredient slots. Exact item metadata is supported; input NBT requirements, stack multipliers, ore dictionary entries, wildcard metadata and transformations are rejected. Flint and steel, water buckets and ordinary water bottles are reserved for controlling the brazier and cannot be ingredients.

Ignition, redstone activation and extinguishing retain the native controls. All three offerings are consumed on completion. Native invalid-recipe burning can also destroy offerings; take care when removing a recipe from an already lit brazier.

`setBurnTicks` accepts positive integers. `setPowerPerTick` accepts finite nonnegative values. Zero removes the altar requirement. Power is consumed on each working tick; power loss pauses both progress and the effect. Extinguishing clears progress and any duration extension.

`setBookText(id, title, description)` accepts literal text. Keep it short enough for a Witchery book page. `setInBook(id, false)` hides the recipe without disabling it. Edited and custom entries show their current ingredients, base duration and power drain in **Witchcraft: Conjuration & Fetishes**, Witchery's native burning book. This integration does not add a Brazier NEI handler.

## Removing, listing and reloading

```zenscript
Brazier.removeRecipe("builtin:smoke");
Brazier.removeRecipe("custom:pig");
Brazier.dump();
```

`/mt witcheryBrazier` and `Brazier.dump();` list recipe IDs, ingredients, effects, durations, power costs and visibility in `minetweaker.log`.

Script actions are undoable. Removing lines and reloading restores the previous recipes. Identical definitions preserve progress across reload and save/load; changed ingredients, effect, duration, power or entity NBT reset progress and stored extensions. Book-only changes preserve progress. Previously spent power is not refunded. An older save without a recipe signature starts a fresh burn once.

Install scripts on the server; MineTweaker synchronizes them to clients. Single-player scripts belong in the instance's `scripts` directory. Set `features.witcherybrazier.enabled=false` and reload scripts to disable this integration. Invalid changes log an error without applying a partial recipe edit.
