# Server Tools

Talking to the server side from the same CLI.

## Is it running?

```bash
xi server status
```

Which FFXI server processes are currently up.

## Query the database

```bash
xi server db "SELECT charname, pos_zone FROM chars LIMIT 10"
xi server db --json "SELECT * FROM zone_settings WHERE zoneid=230"
xi server db --csv "SELECT * FROM zone_settings"
xi server db "UPDATE chars SET pos_zone=230 WHERE charname='Josh'"
```

| Option | Meaning |
|---|---|
| `--json` | Output as a JSON array |
| `--csv` | Output as CSV |
| `--host`, `--port` | Host and port. Default: from `network.lua`, port 3306 |
| `-u`, `--user` | DB user. Default `root` |
| `-p`, `--password` | DB password |
| `--database`, `--db` | Schema. Default: from `network.lua`, else `xidb` |

**Connection details come from your server checkout's `network.lua`** by default, via
`XI_SERVER_DIR` in `.env`. You normally don't pass any of the override flags.

It runs whatever SQL you give it, including `UPDATE` and `DELETE`. There's no
confirmation step. Test a `SELECT` first.

## Bake the offline NPC list

```bash
xi server npc-snapshot
```

Rebuilds the bundled `npc_list` snapshot **from a server checkout's SQL dump** — not
from a live connection. That snapshot is what the level editor falls back to when no
database is reachable.

Run it after changing NPCs so the editor sees them offline.

## Where the database is used elsewhere

| Command | Uses the DB for |
|---|---|
| [`xi zone package`](Zones-Package) | Zone names, for the `scripts/zones/<name>/` lookup |
| [`xi zone new`](Zones-New-Zone) | Applying zone migrations |
| [`xi mv update`](Model-Viewer-Lists) | Rebuilding the zone→music map |
| [`xi entity look`](Gear-Search) | Resolving an NPC id to its look blob |

Most degrade gracefully without a database — `zone package` skips the Lua folders with a
note, `entity look` still decodes a raw look string.

## Next

* [Model viewer lists](Model-Viewer-Lists)
* [Package a zone](Zones-Package)
