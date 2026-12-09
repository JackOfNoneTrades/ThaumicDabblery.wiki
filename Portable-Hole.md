> [!IMPORTANT]
> This wiki documents ongoing development. Some features may only be available in **snapshot (pre-release) builds**, not the latest stable release.
> Check the [release notes and downloads](https://github.com/JackOfNoneTrades/ThaumicDabblery/releases) for the build you are using. If a documented import or operation is missing, check your **Thaumic Dabblery** version first; updating MineTweaker or ModTweaker alone will not add it.
> For normal play, use the mod jar without a `-dev` or `-sources` suffix.

[← Documentation](Documentation)

## Portable Hole aiming

Thaumic Dabblery adjusts where the Portable Hole focus opens in two situations Thaumcraft handles poorly. This works
automatically, without scripts.

- **Inside a block:** when your eyes are inside a solid block, for example after a hole closes around you, Thaumcraft
  opens the hole behind you: looking up digs down. The hole now starts at the block you are in and opens in the
  direction you look. The main axis of your view decides: up, down, or the horizontal direction you face.
- **Inside or through an open hole:** Thaumcraft stops at the open hole itself and spends vis without opening
  anything. The focus now aims through open hole blocks at the next solid block within reach, so you can open a
  side passage from inside a tunnel or extend a tunnel by aiming down it. If nothing can be opened within reach,
  no vis is spent.

Aiming at a solid block from outside works exactly as before. Hole size, depth, duration, costs, upgrades and the
blocks a hole may pass through are unchanged.

To restore Thaumcraft's behavior, set this in `config/thaumicdabblery.cfg`, or disable
**Portable Hole Aiming > Enabled** in the mod's config screen:

```properties
features {
    portableholeaim {
        B:enabled=false
    }
}
```

The default is `true`. Use the same setting on the server and clients; a server without Thaumic Dabblery uses
Thaumcraft's behavior.
