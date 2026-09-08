# Zones: Export Zone Objects

Pull a zone's props out as a reusable asset library — one file per mesh instead of one
combined zone.

```bash
xi zone export ROM/1/41 --objects
```

Writes `exports/zone/rom/1/41/41_objects/t_obj05.glb`, `tower_a1.glb`, and so on.

## Just the useful ones

```bash
xi zone export ROM/1/41 --objects --fbx --no-sky --no-vfx
```

`--no-sky` and `--no-vfx` decide which meshes get written, same filtering as a normal
export.

## What you get

Each object is written in **local space at the origin** — its raw geometry, not its
world placements — with textures embedded and the same `ffxi_root_correction`
orientation as a full export.

That's what makes them reusable: drop one into another zone with
[`object import`](Objects-Add-a-Prop).

## `--fbx` is slow here

Blender is spawned **once per object**. A full zone is hundreds of meshes. Progress
prints per object, but expect to wait — or leave `--fbx` off and convert only the ones
you need.

## Just one object

```bash
xi object export ROM/1/41 block03
xi object export ROM/1/41 hasi --fbx
```

Faster, and it's what you want when you already know the mesh name. Find names with
`xi zone json ROM/1/41 --objects`.

## Next

* [Add a prop to a zone](Objects-Add-a-Prop)
* [Export a zone](Zones-Export)
