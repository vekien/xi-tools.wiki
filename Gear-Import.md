# Gear: Import a Gear Model

Push an edited GLB back into a gear model DAT.

```bash
xi gear import HumeMale body 0 edited.glb
```

**GLB only.** If you're working in FBX, convert in Blender first.

## Fixing common problems

```bash
xi gear import Mithra hands 5 hands.glb --single-sided
xi gear import Galka main 1 sword.glb --scale 0.5
xi gear import HumeMale body 0 body.glb --rotate-y -90
```

| Flag | Use when |
|---|---|
| `--single-sided` | You don't want reversed back-faces (default is double-sided) |
| `--scale N` | Model came out too big or too small |
| `--rotate-y DEG` | Facing is wrong |
| `--mesh-name NAME` | Overriding the target mesh section name |

## Typical loop

```bash
xi gear export HumeMale body 0
# edit exports/gear/.../*.glb in Blender
xi gear import HumeMale body 0 hume_body_edited.glb
```

## Recolour in place

```bash
xi gear edit HumeMale body 0
```

Edits a gear model's textures **in place** under `FFXI_DIR`, keeping a one-time `.bak`.
Every item sharing that model id gets the new look — no addon needed, but the original
and the edit can't coexist.

To mint a **new** model id and leave the original intact, use the package route below.

## Apply a particle-editor config

```bash
xi gear import-json ridill_config.json
xi gear import-json my_weapon.json --overlay /path/to/DATs/ffxi-hd
```

Builds a modified weapon DAT straight into the XIPivot overlay. No table changes and no
gear setup required.

## Replacing vs adding

This **replaces** an existing gear model in place. That's fine for reskinning
something, but it overwrites gear every player can see.

To add gear at a **new** model id instead — leaving retail alone — use the package
route:

* [Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs) first, then
* [Add Custom Gear](Dats-Add-Custom-Gear)

## Notes

* The same engine constraints from [Import a Custom Model](Models-Import) apply — the
  importer handles them, but the 128-triangle draw cap and vertex limits are real.
* Keep the armature and bone names in your edited file.

## Next

* [Add Custom Gear](Dats-Add-Custom-Gear)
