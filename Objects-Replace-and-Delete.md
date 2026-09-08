# Objects: Replace and Delete

## Replace a mesh's geometry

```bash
xi object export ROM/1/41 block03
# edit exports/object/rom/1/41/block03/block03.glb in Blender
xi object replace ROM/1/41 block03 block03_edited.glb
```

Any topology — the replacement doesn't have to match the original vertex count. Every
placement that references this mesh picks up the new geometry.

## Delete a placement

```bash
xi object delete ROM/1/41 hasi
xi object delete ROM/1/41 hasi block03 my_npc
xi object delete ROM/1/41 hasi --dry-run
```

Takes one or more names. Always `--dry-run` first.

**It blanks rather than removes.** The placement's mesh id is cleared so the engine
skips it; the object count stays the same. That keeps every offset and index valid,
which is why deleting is safe and re-runnable.

## List what's in there

```bash
xi object json ROM/1/41
xi zone json ROM/1/41 --objects
xi zone json ROM/1/41 --objects --output placements.json
```

`xi object json` and `xi zone json --objects` give the same placement records from the
two command groups.

## Undo

```bash
xi zone reset ROM/1/41
```

Restores the zone from its `.base` backup, discarding every object edit.

Object edits **layer** — re-running stacks more changes — so `reset` is the clean way
to start over rather than trying to reverse them one at a time.

## Next

* [Add a prop to a zone](Objects-Add-a-Prop)
* [Reset or delete a zone](Zones-Reset-and-Delete)
