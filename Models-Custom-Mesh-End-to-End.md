# Models: Custom Mesh End-to-End

Take a retail model, replace its geometry with your own, and ship it as a rebuildable
project.

Three commands.

## 1. Export

```bash
xi mesh export ROM/351/102 --split-tex --fbx
```

Writes the editable model plus a `102_schema.json` next to it — that's a ready-made
project action, not just metadata.

`--split-tex` unmirrors the skin so each side of the model gets its own texture space
(see [Export a Model](Models-Export)). Drop it if you want the vanilla mirrored UVs.

Edit the mesh in Blender or C4D. Keep the armature and the bone names.

## 2. Prepare a project

```bash
xi dats prepare exports/mesh/rom/351/102/102_schema.json --project battle_worn_byakko --replace
```

Writes `projects/battle_worn_byakko.json`, and copies your GLB and textures into
`projects/resources/` so the project rebuilds from Git.

## 3. Build

```bash
xi dats build battle_worn_byakko
```

Writes the DAT and patches the lookup table.

## Why bother with a project

Running `xi mesh import` directly is fine for experimenting. The project route gives
you:

* A committed source tree — the GLB and PNGs live in `projects/resources/`
* A rebuildable result — anyone with the repo gets the same DAT
* A distributable zip — `xi dats package battle_worn_byakko`
* A clean undo — `xi dats undo battle_worn_byakko`

## Preview first

```bash
xi dats build battle_worn_byakko --dry-run
```

Prints the full placement plan and any file id collisions without touching disk.

## Next

* [Build a Project](Dats-Build-a-Project)
* [Package for Distribution](Dats-Package-for-Distribution)
* [Import a Custom Model](Models-Import) — the direct route
