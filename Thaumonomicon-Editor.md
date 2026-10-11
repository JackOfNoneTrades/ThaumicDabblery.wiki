# Thaumonomicon editor

Edit the stock Thaumonomicon map in place to arrange an existing research tree and save the changes as MineTweaker scripts. The book keeps its normal tabs, background, research icons and frames; edit mode adds a toolbar, selection highlights and context menus. Requires MineTweaker and either CurseForge or GTNH ModTweaker.

## Entering and leaving edit mode

Run `/td edit` (or `/thaumicdabblery edit`) in a single-player world, then open the Thaumonomicon. The command toggles a state, so the book does not need to be open when you run it. Like the other `/td` commands, it requires cheats.

Alternatively, assign **Toggle Thaumonomicon Edit Mode (book only)** under **Controls > Thaumic Dabblery**. This binding is unbound by default and only works inside the Thaumonomicon. It also works while viewing a research page.

Closing the book keeps edit mode enabled for the next opening. **Done**, the bound key inside the editor, or `/td edit` switches it off. Disconnecting also switches it off. Editing is refused on dedicated servers, remote multiplayer connections and worlds shared over LAN.

All research and tabs are visible in the editor, including undiscovered, hidden and lost entries and tabs behind research gates. Editing does not discover research, complete it, or award or spend research points.

## Moving and selecting

- **Left-click** selects an entry. **Left-drag** moves it on the research grid. A preview shows the destination and coordinates; one completed drag is one undo step.
- Occupied destinations turn red and reject the drop. Use **Swap positions with...** to exchange entries.
- Drag empty space to pan. The mouse wheel scrolls the map vertically; scrolling over the tabs switches between tab pages. The toolbar also shows page arrows when needed.
- **Right-click** an entry to open its context menu. Its name and internal research key identify the selected entry. When entries overlap, **Entries at this position...** lets you select one of them.
- **Escape** cancels the current drag, menu or target selection. Otherwise it closes the book.

## Context menu

**Parents...** lists normal and hidden prerequisite links. Choose **Add parent...**, then click a research entry. You can switch tabs to pick a parent from another tab, then drag empty space to pan to entries outside the current view. Select an existing parent in the list to replace it, remove it, or toggle **Hidden link**. Hidden prerequisite links appear dashed in the editor. Self-links, duplicate additions and new prerequisite cycles are rejected; unrelated existing parents remain intact.

For ordinary scripts, `Research.addPrereq` can also change an existing link's visibility, and `Research.removePrereq`
removes a single prerequisite. See [individual prerequisites](Research#individual-prerequisites).

**Move to tab...** dims the research canvas and asks you to select a destination tab. Clicking a tab moves the entry and focuses it there. It keeps its coordinates if possible, otherwise it uses the nearest free grid ring.

**Swap positions with...** lets you select another entry, including on another tab. Drag empty space to pan while choosing the target. Both entries exchange their positions and tabs in one undo step. Their keys, pages, properties and relationships stay with their respective entries.

**Properties...** offers independent checkboxes for **Lost**, **Hidden**, **Secondary**, **Round**, **Spiky**, **Virtual**, **AutoUnlock** and **Concealed**. Round and Spiky can be enabled together. These apply the corresponding Thaumcraft flags; Hidden is distinct from Concealed, and neither Hidden nor Lost creates scan triggers. The editor keeps such entries visible, with `L` and `H` badges. `V` marks virtual entries.

**Virtual** removes the entry from the normal research map while keeping the research registered. It remains
visible and editable in the editor. Turning Virtual off uses a nearby free spot if its current position is
occupied by non-virtual research. The flag and any resulting move are saved and undone together.

**Concealed** toggles Thaumcraft's separate Concealed flag. It can be enabled or cleared independently
of Hidden, including on entries that were originally concealed. Changes support undo/redo and script reloads:

```zenscript
ResearchEditor.flag("RESEARCH_KEY", "Concealed", true);
```

Use `false` to clear it. Concealed entries remain editable in edit mode.

**AutoUnlock** automatically completes this research when Thaumcraft loads a player, even if its prerequisites
are incomplete. This is not an "unlock when parents are completed" setting. Changing the checkbox only edits
the research definition; rejoin the world for automatic completion to take effect. It supports undo/redo and saves:

```zenscript
ResearchEditor.flag("RESEARCH_KEY", "AutoUnlock", true);
```

Use `false` to disable it. Turning it off does not immediately remove the current player's completion.
Thaumcraft normally omits AutoUnlock entries from saved completion data and grants them again on load, so an
entry may become incomplete after disabling the flag and rejoining. Attached forbidden knowledge also applies
when Thaumcraft grants the research; native Thaumcraft can award that warp again on subsequent loads.

**Properties... → Forbidden knowledge** opens a number field for the warp amount attached to this research.
Enter a non-negative whole number and choose **Apply** (or press Enter); **0** clears the amount.
**Cancel** or Escape discards the input. This changes the research's warp value without changing any player's
existing warp or research completion. It supports undo/redo and saves one final
`ResearchEditor.warp("RESEARCH_KEY", amount);` call, applied after ordinary scripts.

**Delete research** immediately removes the entry and every incoming parent, hidden-parent and sibling link, including duplicates. Children remain in the tree. Recipe research requirements are unchanged. Use Undo to restore the entry and its original links.

## Undo, redo and saving

The toolbar has **Undo** and **Redo** buttons, with action descriptions on hover. Shortcuts are **Ctrl/Cmd+Z**, **Ctrl/Cmd+Shift+Z**, and **Ctrl+Y**. A new edit clears redo. The last 100 changes remain available until you disconnect or reload scripts; closing the book preserves them. Panning and switching tabs do not add history entries.

Every completed edit, undo and redo saves automatically to:

```text
scripts/thaumicdabblery_research_editor.zs
```

This file applies to the entire local modpack, across worlds. Keep it with the pack's other scripts.

The file describes the final differences from the ordinary mod and script definitions:

- Moving the same entry repeatedly produces one move definition.
- Returning an entry or flag to its original state removes that override.
- Reparenting repeatedly produces one final parent list.
- Deleting an entry replaces its earlier move and property edits with a deletion.
- Undo and redo also update the file.

`mods.thaumicdabblery.ResearchEditor` declarations in regular scripts are collected and applied together after
ordinary script operations finish. They become the editor's baseline. Declarations in
`scripts/thaumicdabblery_research_editor.zs` apply afterward as editable overrides, regardless of alphabetical
file ordering. Each batch supports occupied-position swaps. Both layers are reapplied on startup and script reload;
reopening the editor continues editing the same final layout. Deferred tab removals run after both layers,
as described below.

To finish one batch and start another:

1. Close the editor and move the completed `ResearchEditor.*` calls into a regular `.zs` script. Keep the
   `import mods.thaumicdabblery.ResearchEditor;` line in that script if the calls use the short name.
2. Clear the moved declarations from `thaumicdabblery_research_editor.zs`. It can be completely empty.
3. Reload scripts, then reopen the editor.

The exported changes now belong to the baseline and will not reappear in the managed file. New changes to an
exported property save only its new override; returning to the exported value removes that override. Undo affects
new editor changes, while the regular script stays untouched. Keep both halves of a position swap in the same
batch so each batch describes a valid layout.

The toolbar shows **Saved** after a successful write. If saving fails, the change is not applied. Writes replace the file atomically. If another program changes or deletes the file after scripts load, the editor refuses to overwrite it: close the book, resolve the external changes, and reload scripts before continuing. The editor does not rewrite other script files.

If the editor shows **Save failed**, the edit was not applied. File-system errors show a short message in the book;
the full exception, paths and underlying reason are recorded in `logs/fml-client-latest.log`. A changing
`.research-editor-<number>.tmp` filename is the temporary file used for safe saving, not a research ID.
Older snapshots could leave script files open after reload, preventing Windows from replacing the editor script
until the handle was released. Update to a snapshot containing the script-sync handle fix.


## Removing tabs after editor changes

Use the ordinary ModTweaker command:

```zenscript
import mods.thaumcraft.Research;
import mods.thaumicdabblery.ResearchEditor;

ResearchEditor.move("RESEARCH_TO_KEEP", "DESTINATION_TAB", 4, 2);
Research.removeTab("OLD_TAB");
```

**Research moved out survives; research left inside is deleted.** Tab removal waits until research edits
from both regular scripts and the managed editor file have been applied. The removal call can appear
before or after the moves. Incoming parent, hidden-parent and sibling links to deleted entries are cleaned up.
Removing an already missing tab does nothing.

You can keep `Research.removeTab("OLD_TAB");` in a regular script while keeping the moves in
`thaumicdabblery_research_editor.zs`. Editor saves retain the moves needed to preserve those entries,
without copying the regular script's tab removal into the managed file. Removing the declarations and
reloading restores the original tab, research and links.

`ResearchEditor.removeTab(...)` remains a compatibility alias with the same behavior. New editor saves
write `mods.thaumcraft.Research.removeTab(...)`; existing scripts do not need to be rewritten.

### Removing and recreating a tab

If a script calls `Research.addTab` after requesting removal of the same tab, the replacement tab survives.
New research added to it is kept. Old research is deleted unless an editor move explicitly preserves it;
the old and new tabs are treated separately even though they share a key. A move to the replacement tab
itself can also preserve an old entry. If a new research reuses an old research key, edits target the new entry.
A subsequent `removeTab` call requests removal of the replacement too.

Tab removal now finishes at the end of script loading. Scripts that inspect categories midway through loading
can still see tabs awaiting removal. No editor mode or configuration switch is required for this behavior.

If an ordinary `Research.removeResearch` call deletes an entry, obsolete editor declarations for that entry
are skipped with a warning instead of rejecting unrelated edits. References to it in editor parent lists are
also dropped. Unknown research keys, including typos, still produce errors. The next successful editor save
leaves obsolete declarations out of the managed file; regular scripts are never rewritten.
