Revived Corpse Effigies inside a Thaumic Horizons vat display a player's skin after that player binds to the Soul Beacon above it. Unrevived effigies keep their original texture until revival completes. This works automatically, without scripts.

- If you are bound to that beacon, you see your own skin. Multiple players sharing a beacon each see themselves.
- Other viewers see the skin of the most recent player to bind to the beacon, provided that player is still bound there. Binding elsewhere clears that saved skin from the old beacon and its effigy when the vat next ticks, including after its chunk reloads. Other players still bound to the old beacon continue to see themselves.
- The appearance is saved with the beacon and vat, survives world reloads, and stays on the body during self-infusion after the beacon is removed.
- Consuming or destroying the body clears its saved appearance. A new effigy can inherit the beacon's last bound profile only while that player's binding still points there.

Skin loading happens in the background. Until a skin is available, the normal effigy texture is shown. The renderer uses available player textures, including modern skin layouts and slim arms when supplied by the client's skin system. Minecraft 1.7.10's normal skin-format limitations still apply to its downloads.

Existing beacons have no saved last-binder profile. A player already bound to one can still see their own skin; bind again to record an appearance for other viewers. Loose Corpse Effigy items keep the effigy texture.

This is cosmetic: it does not change who can resurrect through the beacon, reserve a body for one player, or change infusions. Install Thaumic Dabblery on both the server and clients to save and synchronize the appearance. MineTweaker and ModTweaker are not needed for this feature.

Revival completion sparkles are synchronized to nearby clients, including on dedicated servers. Essentia bubbles appear when essentia enters the vat; they are not a continuous revival animation.

## Proportions

Corpse Effigies, in vats and as items, are drawn with normal player proportions. Thaumic Horizons draws them
with a child's oversized head. To restore that look, set this in your **client's** `config/thaumicdabblery.cfg`,
or disable **Client Visuals > Adult Effigy Proportions** in the mod's config screen:

```properties
client {
    B:adultEffigyProportions=false
}
```

The default is `true`. This is a local visual preference and is not controlled by the server.
