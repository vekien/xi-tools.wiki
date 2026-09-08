# Zones: Package a Zone

A working custom zone is spread across more places than the ROM10 DAT people expect,
and every one is load-bearing. Ship a subset and it breaks in a way that reads like a
client bug.

```bash
xi zone package --zone 403 --dry-run
xi zone package --zone 403
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `--zone ID` | all registered | Zone id to include. Repeatable |
| `--min-id N` | `400` | Lowest id to auto-include when `--zone` isn't given |
| `--out PATH` | `exports/packages/custom-zones.zip` | Output archive |
| `--server-dir DIR` | `XI_SERVER_DIR` | Server checkout, for the Lua |
| `--dry-run` | off | Print what would be packaged |

Zones are discovered from the custom file table, not a hard-coded list. A registered
zone whose model DAT is missing is reported and skipped.

## What goes in

| Path | Why it matters |
|---|---|
| `ROM10/<sub>/<slot>.DAT` … `<slot+3>.DAT` | The zone model plus its event, dialog and NPC companions |
| `ROM10/FTABLE10.DAT`, `VTABLE10.DAT` (game folder) | The file-id registration |
| `ROM10/FTABLE10.DAT`, `VTABLE10.DAT` (**every** Ashita override tree) | The override tree **shadows** the game folder. Stale tables here and the zone is simply absent |
| `server/scripts/commands/zone.lua` | The `!zone <id>` row. Without it you land at `0,0,0` — underground, since FFXI's +Y points down |
| `server/scripts/zones/<name>/**` | `IDs.lua` and `Zone.lua`. The map server errors on a custom zone with no `IDs.lua` |
| `manifest.json`, `README.txt` | Generated, for whoever installs it |

## The mistake that costs people hours

**Ship the Ashita table copies together with the game-folder copies.** Replacing one
without the other is the single most common way a custom zone "disappears".

## Installing

Copy `client/` over the client root — the folder containing both `Game/` and `Ashita/`
— and `server/` over the server checkout.

## Not included

Database rows (`zone_settings`, `zone_weather`). Generate those with
[`xi zone new`](Zones-New-Zone) on the target server, or copy the workspace
`zone-migration.sql`.

## Next

* [Create a new zone](Zones-New-Zone)
* [Reset or delete a zone](Zones-Reset-and-Delete)
