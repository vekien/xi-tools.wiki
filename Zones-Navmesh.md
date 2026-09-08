# Zones: Server Navmesh

The `.nav` is what the **map server** pathfinds mobs, NPCs and trusts on. It's a
separate artifact from the client collision mesh that blocks the player — but both come
from the same triangle soup, so a navmesh built here picks up your collision edits
automatically.

## Build it

```bash
xi zone navmesh ROM/1/41
```

Writes `exports/zone/rom/1/41/41.nav`. It reads your **edited** DAT.

## Validate it

```bash
xi zone navmesh-info exports/zone/rom/1/41/41.nav
```

Works on stock server meshes too, so you can compare yours against one that's known
good.

## Install it

Copy to the server as `navmeshes/<ZoneName>.nav` — e.g. `Lower_Jeuno.nav`. The name
must match the server's zone name, not the DAT path.

## Options

| Flag | Default | Effect |
|---|---|---|
| `--output PATH` | `exports/zone/<rom>/<stem>.nav` | Where to write |
| `--agent-radius` | `0.3` | Agent radius in yalms. `0.3` is the stock mob profile; ~`0.7` for player-movement-style meshes |
| `--agent-max-climb` | `0.5` | Max step height the agent can traverse |
| `--cell-size` | `0.40` | Voxel cell size |
| `--tile-size` | `256` | Tile size in cells — world size is `cell-size × tile-size` |

The defaults match the stock server navmeshes. Change them only if you know why.

## One-time setup

The navmesh builder is a native library that has to be compiled once:

```sh
cd misc/tools/xi-navmesh
cmake -B build
cmake --build build --config Release
```

Needs a C++ toolchain and CMake 3.15+. `xi zone navmesh` finds the result
automatically. `build/` is gitignored, so rebuild after pulling changes to the native
sources.

## Rebuild after collision changes

Collision edits don't update the navmesh. If you added blockers or replaced the hull,
re-run `xi zone navmesh` or mobs will path straight through your new walls.

## Next

* [Collision mesh](Zones-Collision)
* [Package a zone](Zones-Package)
