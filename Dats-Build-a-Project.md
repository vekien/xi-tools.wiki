# Dats: Build a Project

```bash
xi dats build --project gyokko_mask --dry-run    # always this first
xi dats build --project gyokko_mask
```

A build writes the DATs and patches their file ids **directly into the base install**
(`FFXI_DIR`).

## Always dry-run first

```bash
xi dats build --project gyokko_mask --dry-run
```

Prints the full per-DAT placement plan — every race for gear — and any file id
collisions, without touching disk.

There is **no** separate `plan` command. This is it.

## Why the base install, not the pivot

The base install is the only place custom file ids can register — an override pack
can't overlay the root lookup table. After a successful build, if a pivot folder is
configured, its custom region is synced from the base so sizes stay identical and the
new file ids resolve through the overlay.

You don't do anything for that. It's automatic.

## Build only part of it

```bash
xi dats build --project gyokko_mask --only gear.gyokko_mask.head
xi dats build --project gyokko_mask --verbose
```

## Prerequisites

The base install's tables **must already be expanded** for what you're placing:

```bash
xi ftable expand entity     # for entity / NPC content
xi ftable expand gear       # for gear
```

The wizard's opening step reports expansion status. See
[Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs).

## What got built

```bash
xi dats changelog --project gyokko_mask
```

A table of each action's recorded result — model id, file id, DAT path. Results are
recorded **inline in the manifest**, so `projects/gyokko_mask.json` is self-describing.
There's no side changelog file.

## Read the manifest

```bash
xi dats json
xi dats json projects/gyokko_mask.json --output normalized.json
```

Prints the normalized manifest — useful for checking what an action actually resolved to.

## Undo

```bash
xi dats undo gyokko_mask
xi dats undo gyokko_mask --keep-json
```

Deletes the placed DATs, clears their file id entries, and removes the manifest.
`--keep-json` keeps the manifest so you can rebuild later.

Each table is backed up once to `<name>.base` before its first patch, recoverable with
`xi ftable reset`.

## Two trees, don't confuse them

| Path | Role |
|---|---|
| `FFXI_DIR` | Where builds actually land — mesh, entity, gear, mount DATs plus table patches |
| `projects/resources/` | Source tree you commit — GLBs, PNGs, change sets |
| `projects/ffxi/`, `projects/ffxi-hd/` | **Zone actions only** — package output trees |
| `projects/packages/` | Zip output |
| `projects/<name>.json` | The manifest |

## Next

* [Package for Distribution](Dats-Package-for-Distribution)
