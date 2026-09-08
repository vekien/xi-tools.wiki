# Mounts: Replace a Model

Swap the model an **existing** mount uses.

```bash
xi mount import 50 --dat ROM10/10/1.DAT
xi mount import 50 --dat mymount.DAT --name "Cyakko" --name-jp "..."
xi mount import 50 --dat mymount.DAT --dry-run
```

| Option | Description |
|---|---|
| `<id>` | Mount id |
| `--dat FILE` | The model DAT |
| `--name` / `--name-jp` | Also retitle the mount |
| `--force` | Required for retail ids **0–38** |
| `--dry-run` | Preview without writing |

## Where `--dat` looks

Tried in order:

1. As given — absolute or relative to your working directory
2. As a ROM-relative path under `FFXI_DIR` (e.g. `ROM10/10/1.DAT`)
3. The output mirror

**A DAT already in the ROM tree is registered in place** — no copy. An external file is
copied to `ROM10/100/<id>.DAT`.

## Retail ids are guarded

Ids 0–38 are retail mounts and refuse to be overwritten without `--force`. That guard
exists because there's no undo beyond restoring the DAT and the string tables.

Custom ids 39+ overwrite freely.

## This replaces, it doesn't create

`mount import` points an existing slot at a different model. To create a **new** mount —
model, EN/JP names and help, key item in the right category, and the server grant — use
the package wizard:

```bash
xi dats new
```

See [Add a mount](Dats-Add-a-Mount).

## Rebuild from a manifest

If the mount is already a project action:

```bash
xi dats build projects/update.json --only mount.cyakko
```

This keeps the existing id and key item rather than moving to the next free slot. Pass
the help and key-item description flags too if those need preserving — **omitted
descriptions are written blank**.

## Next

* [Delete a mount](Mounts-Delete)
* [How mounts work](Mounts-How-They-Work)
