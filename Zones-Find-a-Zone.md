# Zones: Find a Zone

Zones are addressed by their DAT path. These commands turn a name into one.

## Search by name

```bash
xi zone search jeuno
```

## List every zone

```bash
xi zone json
xi zone json --search sarutabaruta
xi zone json --rooms          # include unnamed room DATs
xi zone json --dev            # include dev / prototype maps
xi zone json --output web/leveleditor/zones.json
```

```json
[
  { "id": 245, "name": "Lower Jeuno", "path": "game/ROM/1/41.DAT" }
]
```

This is built live from the client's name table and the merged file tables, so it
follows your install rather than a static list. Around 294 named zones resolve on a
current client.

## Inspect one zone

```bash
xi zone json ROM/1/41 --objects     # every placement record
xi zone json ROM/1/41 --fx          # the zone's VFX generators
xi zone json ROM/1/41 --tree        # raw section tree
```

`xi zone list` and `xi zone tree ROM/1/41 [--weat]` still work and give a formatted
listing, but they are **hidden legacy commands** — prefer `zone json` and `zone search`.

## Zone companions

A zone is four consecutive DATs. `ROM/1/41` is Lower Jeuno's **model**; the next three
slots are its event, dialog and NPC data.

| Slot | Holds |
|---|---|
| +0 | Zone geometry (what these pages edit) |
| +1 | Event bytecode |
| +2 | Dialog strings |
| +3 | NPC placements |

`xi zone export --json` records the companion paths for the zone you exported.

## Custom zone ids

Custom zones start at **400**. Ids below that are retail.

## Next

* [Export a zone](Zones-Export)
* [Create a new zone](Zones-New-Zone)
