# Zones: Footstep Sounds

Footstep sounds come from the **terrain id** on each collision face. A custom zone with
no footstep data is silent to walk on.

## Copy it from another zone

```bash
xi zone footsteps ROM10/1/4 --from ROM/1/41
```

| Option | Description |
|---|---|
| `<target_dat>` | The zone to write to |
| `--from DAT` | Donor zone to copy footstep data from. **Required** |
| `--terrain N` | Force a single terrain id instead of copying the mapping |
| `--replace` | Replace existing footstep data rather than merging |
| `--dry-run` | Report what would be copied without writing |

Pick a donor whose surfaces match what you're building — a stone town for a paved zone,
a grassland for an outdoor one.

## Set it at collision-import time

If you're authoring collision from scratch, the terrain id is already an option there:

```bash
xi zone import-collision ROM10/1/4 hull.obj --floor --terrain 1
```

Or per-face, by naming materials `col_floor_<terrain>` / `col_wall_<terrain>` in your
DCC. See [Collision mesh](Zones-Collision).

## Terrain ids

`0`–`10`. Each maps to a surface sound set. Copy from a zone that already sounds right
rather than guessing — `xi zone footsteps --from` exists precisely so you don't have to
work out the table.

## Next

* [Collision mesh](Zones-Collision)
* [Server navmesh](Zones-Navmesh)
