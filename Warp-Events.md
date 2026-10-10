# Custom warp events

Register command-driven warp events in ordinary `scripts/*.zs` files. Supports both GTNH and
CurseForge ModTweaker.

```zenscript
import mods.thaumcraft.WarpEvents;

WarpEvents.register("weakness", 50, 100, [
    "effect @w 18 99 4",
    "playsound mob.endermen.stare @w ~ ~ ~"
], "Your strength slips away...");

WarpEvents.register("strong_weakness", 101, 1000, [
    "effect @w 18 120 6"
]);
```

`register(name, minWarp, maxWarp, commands, message)` takes a unique, case-sensitive name, an inclusive
warp range, a non-empty array of commands and an **optional** message. The four-argument form
continues to work unchanged. The message is literal text, shown once to the affected player
before the commands, using Thaumcraft's dark-purple italic warp-message style. Omit it or pass
`null`, `""` or whitespace to stay silent. This also applies when manually triggering an event.
Names accept letters, digits, `_`, `.`, `:` and `-`.
The minimum must be non-negative and the maximum must be at least the minimum. Duplicate names
are rejected; the earlier definition remains active. Invalid definitions log a MineTweaker error.

The range uses **permanent + normal + temporary warp + equipped warping gear**, before Thaumcraft
reduces and caps its random event severity. It can exceed 100. Equipped warp includes held items,
armor and baubles, including [scripted warping gear](Equipment-Stats).

## Commands

Commands use Minecraft 1.7.10 command-block syntax. A leading `/` is optional. Each array entry
contains one command, and commands execute in order on the server.

- `@w` as a standalone argument is replaced with the affected player's name. It is not a selector
  with filters. Only whitespace-delimited `@w` tokens are expanded; embedded forms such as
  `@w[r=5]` or `"@w"` are not supported.
- `~` coordinates and ordinary selectors use the player's current position and dimension. If an
  earlier command teleports the player, later commands use the new location. Normal 1.7.10
  command-specific coordinate behavior still applies.
- Commands have permission level 2, like a command block. The player does not need operator
  permissions, and no command block needs to be placed or enabled on the server.
- Potion amplifiers are zero-based: `effect @w 18 99 4` gives Weakness V for 99 seconds.
- Routine vanilla command feedback and Thaumcraft research/aspect/warp command success messages
  are suppressed. Explicit messages such as `tellraw` still display. Other mods may send their
  own messages directly to players.
- Failed commands log the event name, target player and command. Later commands still run;
  earlier effects are not rolled back. Custom events cannot recursively trigger other custom events.

For example:

```zenscript
WarpEvents.register("visitor", 75, 200, [
    "summon Zombie ~2 ~ ~ {CustomName:Visitor}",
    "playsound mob.endermen.stare @w ~ ~ ~"
]);

WarpEvents.register("revelation", 80, 150, [
    "thaumcraft research @w MY_RESEARCH"
]);
```

## Natural triggering

Thaumcraft normally checks every 2,000 player ticks, roughly 100 seconds. A check is not a
guaranteed event: its native warp activity counter and random chance still apply. Warp Ward and
Thaumcraft's disabled-warp setting suppress custom events too. Salis Arcana's option to suppress
creative-mode warp events remains effective.

The server config category `features.customwarpevents` contains:

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Allow custom events and their testing command. |
| `customEventChance` | `0.25` | Chance, from 0 to 1, to select a custom event after a successful native warp check. |

One eligible custom event is chosen uniformly at random. Otherwise Thaumcraft proceeds with its
native event selection, which can also produce no visible effect. No eligible custom event means
native behavior is retained. Adding definitions does not increase the frequency of warp checks.
Setting the chance to 0 disables natural custom events while leaving manual testing available;
setting it to 1 always selects a custom event when one is eligible.

Custom events replace only the selected native effect. Native counter decay, temporary warp
decay, synchronization and Bath Salts/Eldritch research progression still happen. Commands run
after that bookkeeping finishes.

`/mt reload` removes and reapplies registrations without duplicating them. Removing a definition
removes that event from future selections. Existing potion effects, spawned mobs and other
consequences of earlier commands remain.

## Testing

```text
/td warp list
/td warp trigger weakness
/td warp trigger weakness PlayerName
```

Requires operator permission level 2 or single-player cheats. The console must specify an online
player. Event names and player names have tab completion; `/thaumicdabblery` is an alias for `/td`.

The trigger runs that event immediately, bypassing its warp range, activity counter, natural
chance and Warp Ward. It does not run native warp bookkeeping or change warp on its own; the
scripted commands can still do so. The command reports successful commands and directs failures
to the server log. Disabling the feature with `enabled=false` also disables manual triggering.
