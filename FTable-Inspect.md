# FTABLE: Inspect the Tables

The lookup tables map a **file id** to a DAT on disk. These commands read them.

For the normal setup path see
[Expand model & gear IDs](FFXiMain-Expand-Model-and-Gear-IDs) — you rarely need these.

## Resolve one id

```bash
xi ftable lookup --file-id 113239
```

## Dump to JSON

```bash
xi ftable json
xi ftable json --rom 1
xi ftable json --range 0-200
xi ftable json --header lobb
xi ftable json --tables
xi ftable json --models
```

Writes to `exports/ftable/`.

| Option | Meaning |
|---|---|
| `--rom N` | One ROM table. `1` = base, `2`–`9` = expansions. Default: all |
| `--range MIN-MAX` | Restrict to a file-id range |
| `--header AAAA` | Filter by the DAT's 4-byte header, e.g. `lobb`. **Forces a header read per file** — slow |
| `--tables` | Table-size summary instead of entries |
| `--models` | Model-id mapping |

## What's occupied

```bash
xi ftable range-scan
xi ftable range-scan --max-entries 200000
```

Scans for occupied file-id blocks. This is how the retail layout was mapped, and how you
find a genuinely free band.

Default scans 109,701 entries — retail's extent.

## Diff two installs

```bash
xi ftable compare "C:\path\to\install-a" "C:\path\to\install-b"
```

Loads every table pair under each folder and reports what one side has that the other
doesn't, **plus entries that resolve to different DATs on each side**.

That second category is the useful one — it catches a pivot overlay that has drifted
from the base install.

## Table sizes

```bash
xi ftable tables
```

Every table's size. **Check here first if the client crashes on load** — a size mismatch
between any two tables is the usual cause. See
[How XI Tools works](How-XI-Tools-Works#the-pivot-problem).

## Next

* [Register and delete entries](FTable-Register-and-Delete)
* [Expand model & gear IDs](FFXiMain-Expand-Model-and-Gear-IDs)
