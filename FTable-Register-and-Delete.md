# FTABLE: Register and Delete Entries

Direct table surgery. Most content should go through
[the dats wizard](Dats-The-New-Wizard), which does this for you and records what it did.

## Register a file id

```bash
xi ftable set --file-id 118239 --subdir 30 --file 0 --dry-run
xi ftable set --file-id 118239 --subdir 30 --file 0
xi ftable set --modelid 20000 --subdir 30 --file 0
```

Points a file id at `ROM{N}/<subdir>/<file>.DAT`.

| Option | Meaning |
|---|---|
| `--file-id N` | Raw file id to register |
| `--modelid N` | Entity model id — `file_id = modelid + 98239` |
| `--rom N` | ROM version byte. `1` = base `ROM/`, N = `ROM{N}/`. Default **10** |
| `--subdir N` | Folder number under the ROM, 0–511. **Required** |
| `--file N` | File number within the folder, 0–127. **Required** |
| `--no-base` | Overlay only; leave the base tables untouched |
| `--dry-run` | Show the plan without writing |

**By default it writes both tables**: the base `FTABLE.DAT`/`VTABLE.DAT` — the master the
client reads at file-open — *and* the `ROM{N}` overlay, both with version byte N. Use
`--no-base` for the overlay only.

## The DAT must already exist

The tables store **only a pointer**. If nothing is physically at
`ROM{N}/<subdir>/<file>.DAT`, the client fails to load that file id.

Put the file there first, then register it.

## Delete entries

```bash
xi ftable delete --file-id 118239 --dry-run
xi ftable delete --file-id 118239
xi ftable delete --modelid 20000
```

| Option | Meaning |
|---|---|
| `--file-id N` | One or more file ids |
| `--modelid N` | One or more model ids, converted via `+98239` |
| `--dry-run` | Show what would go without writing |

Zeroes entries **in the custom ROM**. Zero means unused, and the client ignores it.

## Prefer the managed path

| Task | Better command |
|---|---|
| Place custom content | [`xi dats new`](Dats-The-New-Wizard) then `build` |
| Remove a project | [`xi dats undo <project>`](Dats-Build-a-Project) |
| Grow the tables | [`xi ftable expand`](FFXiMain-Expand-Model-and-Gear-IDs) |
| Revert everything | `xi ftable reset` |

Those record what they did. Hand-registering leaves nothing behind to tell the next
person — or you in six months — what a file id is for.

## After any table change

```bash
xi ftable tables
```

Every table the client loads must be the **same size** or it crashes on load.

## Next

* [Inspect the tables](FTable-Inspect)
* [The dats wizard](Dats-The-New-Wizard)
