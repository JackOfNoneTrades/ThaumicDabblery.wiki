# Debug commands

## Complete all item and entity scans

```text
/td scanall
/td scanall PlayerName
```

`/thaumicdabblery` is the full command name. Requires operator permission level 2, or cheats in singleplayer. Omit the player name to apply it to yourself. The server console must specify an online player.

The command:

- Marks all items, blocks and entities as scanned, including item metadata and entity variants.
- Discovers every registered aspect, including concealed custom primals, with **zero additional research points**. Existing points stay unchanged.
- Reveals hidden/lost research with native item, entity or aspect scan triggers, and satisfies Thaumic Dabblery's scripted scan gates.
- Makes item aspects available in scan tooltips and fills the Thaumonomicon's aspect source lists in the background.

Research revealed by scanning still needs to be completed normally. Nodes and other phenomena keep their normal scan behavior. This does not spawn entities, simulate individual scans or send a popup for every discovery.

Changes apply only to the selected player and persist across reconnects and restarts. A compact saved marker covers all item/entity scan identities, including variants encountered later. Rerun the command after adding new aspect definitions or scan-gate requirements. Repeating it does not award points.

The Thaumonomicon source lists use Thaumcraft's item catalog, so variants absent from that catalog cannot be listed even though they count as scanned. Large packs may take a while to fill the lists; an open aspect page updates as items are indexed.

Works with GTNH and CurseForge ModTweaker. The command itself does not require MineTweaker or ModTweaker.

## Toggle Thaumonomicon edit mode

```text
/td edit
```

Toggles editing for the next time you open the Thaumonomicon. Requires MineTweaker, ModTweaker and a single-player world with cheats. Refused on servers and in worlds shared over LAN. See [Thaumonomicon editor](Thaumonomicon-Editor) for the controls and generated script file.

## Trigger a custom warp event

```text
/td warp list
/td warp trigger weakness [player]
```

Lists registered custom events or runs one immediately for yourself or a named online player.
Requires permission level 2; the console must specify a player. Triggering bypasses natural warp
checks without changing warp by itself. Commands inside the event still take effect normally.
See [Custom warp events](Warp-Events) for scripting and configuration.
