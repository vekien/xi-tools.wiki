# Diagnostics: Find and Trace DATs

## Which zone is this DAT?

```bash
xi misc trace ROM/108/41.DAT
xi misc trace "D:\...\FINAL FANTASY XI\ROM/108/41.DAT"
```

Finds which zone id(s) a DAT path is registered as. The reverse of looking a zone up by
name.

Useful when you've found an interesting file and have no idea what it belongs to.

## DATs nothing points at

```bash
xi misc orphans
xi misc orphans --name 41.DAT
xi misc orphans --min-size 0 --limit 50
```

Lists ROM DATs on disk that **no table entry resolves to**.

| Option | Default | Meaning |
|---|---|---|
| `--min-size N` | ~1,000,000 | Skip DATs smaller than this. The default filters for zone-sized files |
| `--name TEXT` | — | Only DATs whose filename matches |
| `--limit N` | — | Max rows |

Orphans are usually one of two things: content the client shipped but never registered
(cut zones), or leftovers from your own experiments. `--min-size 0` shows everything.

## What did the server cut?

```bash
xi misc scan
xi misc scan --json
xi misc scan --status cut_named
```

Scans every zone id and classifies it against the server's zone list.

| Status | Meaning |
|---|---|
| `live` | Both sides have it |
| **`cut_named`** | The server has a placeholder, the client has **named geometry** |
| **`cut_unnamed`** | Beta/dev content with no official name |
| `lsb_only` | Server-side only |

`cut_named` is the interesting bucket — zones with real geometry that aren't in use.
`--status` is repeatable.

## Open a zone in the editor

```bash
xi misc preview 245
xi misc preview 245 --no-open
```

Opens the level editor pre-selected to that zone, instead of scrolling the picker.
Needs [`xi bridge`](Zones-Level-Editor) running.

| Option | Default |
|---|---|
| `--host` | `localhost` |
| `--port` | `8777` |
| `--no-open` | Print the URL, don't launch a browser |

## Next

* [Zone recovery](Diagnostics-Zone-Recovery)
* [Inspect the tables](FTable-Inspect)
