# Zones: Collision Mesh

The collision mesh is what blocks the **player**. It's separate geometry from what you
see — a triangle soup stored alongside the zone.

Not to be confused with the **server navmesh**, which is what mobs pathfind on. Both
derive from the same source. See [Server navmesh](Zones-Navmesh).

## Export it

```bash
xi zone export ROM/1/41 --collision
```

Writes `<stem>.collision.obj` + `.mtl` + `.collision.json`, in the same frame as the
zone GLB so it overlays cleanly.

## Add new blockers

```bash
xi zone import ROM/1/41 --add-collision blocker.obj
```

Author the blocker geometry in your DCC in the same frame as the export, save as OBJ.

| Option | Default | Meaning |
|---|---|---|
| `--scale F` | `1.0` | Multiply OBJ coordinates. Use `0.1` or `0.01` if the DCC exported in the wrong unit |
| `--camera-block` | off | Block the camera too. Default is camera-transparent, like FFXI's own invisible blockers |

`--add-collision` **layers on the current DAT** — re-running appends again.

## Replace the whole collision

```bash
xi zone import-collision ROM10/1/4 4.collision.obj
xi zone import-collision ROM10/1/4 hull.obj --floor --terrain 1
xi zone import-collision ROM10/1/4 extra.obj --append --camera-block
xi zone import-collision ROM10/1/4 hull.obj --compact-buckets --dry-run
```

**Replace is the default** — the existing collision is removed and your OBJ becomes the
whole soup. That's what a fully custom zone wants.

| Option | Default | Meaning |
|---|---|---|
| `--replace` / `--append` | replace | Rebuild from the OBJ, or layer on top |
| `--wall` / `--floor` | wall | What to flag faces whose material isn't `col_wall_*` / `col_floor_*` |
| `--terrain N` | `0` | Terrain id (0-10) for faces with no `col_*_<terrain>` material — picks the footstep sound |
| `--scale F` | `1.0` | Multiply OBJ coordinates |
| `--camera-block` | off | Block the camera as well |
| `--compact-buckets` | off | For dense meshes — bake cost tracks triangle count, not area |
| `--dry-run` | off | Report without writing |

## Material naming

Faces are typed by material name: `col_wall_<terrain>` or `col_floor_<terrain>`.
Anything unlabelled falls back to the `--wall` / `--floor` and `--terrain` defaults.

The terrain id is what picks the footstep sound — see [Footstep sounds](Zones-Footsteps).

## Combining with a GLB import

```bash
xi zone import ROM/1/41 edited.glb --add-collision blocker.obj
```

Run them together. Collision runs **after** the GLB path, so this works in one shot —
whereas a GLB import on its own resets from `.base` and would wipe earlier collision.

## Next

* [Server navmesh](Zones-Navmesh) — rebuild it after changing collision
* [Footstep sounds](Zones-Footsteps)
