# Zones: Export a Zone

Export a whole zone — geometry, placements and textures — to GLB, and optionally FBX.

```bash
xi zone export ROM/1/41
```

Output lands in `exports/zone/rom/1/41/`.

## Export to FBX

```bash
xi zone export ROM/1/41 --fbx
```

For Cinema 4D, Maya, or anything that can't open GLB. Needs Blender configured
(`BLENDER_PATH`).

**Import always expects GLB.** FBX is an export-only convenience — see
[Import a zone](Zones-Import).

## Cheat sheet

| Term | Means |
|---|---|
| **placement** | One placed instance: mesh id + position + rotation + scale |
| **mesh / chunk** | The geometry itself. One mesh can be placed many times |
| **`ffxi_root_correction`** | The node everything sits under. Flips the zone upright |
| **unplaced_skybox** | Catch-all node for meshes with no placement — sky, VFX, dead geometry |

FFXI's **Y axis points down**, and it's left-handed. The correction node fixes both so
the zone looks right in your DCC. Keep objects under it — anything dragged to the scene
root is skipped on import.

## What gets filtered out by default

The export defaults to **what the client actually draws**. Three classes are dropped:

| Flag | Adds back |
|---|---|
| `--with-collision-proxies` | Collision-only placements — invisible walls (`hitwall_*`, `hit_*`). Retail has 15,835; Ru'Aun is 45% proxies |
| `--with-far-lod` | Far stand-in copies (`m_`/`lnd_`) of geometry the zone also places in detail. Exporting both puts the cheap copy inside the good one |
| `--no-subareas` | *Removes* shop and inn interiors, which are included by default |

If a zone looks like it has invisible junk stacked in it, you turned one of the first
two on.

## Trim it down

```bash
xi zone export ROM/1/41 --no-sky              # drop skybox and celestial meshes
xi zone export ROM/1/41 --no-vfx              # drop unplaced VFX and dead geometry
xi zone export ROM/1/41 --no-sky --no-vfx     # only placed world geometry
```

## All options

| Flag | Effect |
|---|---|
| `--fbx` | Also write a texture-embedded FBX via Blender |
| `--no-sky` | Omit skybox / celestial chunks |
| `--no-vfx` | Omit every unplaced non-sky mesh |
| `--objects` | One file per mesh instead of one combined zone — see [Export zone objects](Zones-Export-Objects) |
| `--collision` | Also dump the player-collision mesh — see [Collision mesh](Zones-Collision) |
| `--json` | Also write `<stem>.zone.json`: every placement, mesh list, textures, sounds, companion DATs |
| `--base` | Export from the pristine original instead of your edited DAT |
| `--raw` | Omit the orientation-correction node. View-only, not re-importable |
| `--right-handed` | Bake the handedness flip into geometry — for Godot / Unreal, which drop negative node scale |
| `--alpha-scale N` | Multiply texture alpha. Default `2.0` |
| `--with-collision-proxies` | Include invisible collision-only placements |
| `--with-far-lod` | Include far stand-in copies |
| `--no-subareas` | Drop shop / inn interiors |

## Textures look 50% transparent

FFXI stores alpha at half scale — `0x80`, not `0xFF`, means fully opaque, and the game
doubles it at draw time. The exporter bakes that ×2 in by default so PNGs match the
in-game look. Pass `--alpha-scale 1.0` for the raw values.

## Requirements

* `FFXiMain.dll` must be present at `FFXI_DIR` — the mesh decryption key tables are read
  out of it.
* Blender only for `--fbx`.

## Next

* [Export zone objects](Zones-Export-Objects)
* [Import a zone](Zones-Import)
* [Collision mesh](Zones-Collision)
