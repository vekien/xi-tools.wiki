# Zones: Create a New Zone

Custom zones are stamped from a **template bundle** — a snapshot of an existing custom
zone.

```bash
xi zone new --template a3f9c2 --name "My Snow Zone"
```

`--template` is **required** and takes the 6-character bundle id.

## Options

| Option | Description |
|---|---|
| `--template ID` | Bundle to stamp from. **Required** |
| `--name NAME` | Zone name |
| `--zone-id N` | Force a zone id. Custom zones are **400+** |
| `--sky DAT` | Splice atmosphere from another DAT |
| `--model-dat DAT` | Override the model DAT |
| `--spawn X,Y,Z` | Spawn point |
| `--apply-db` / `--no-apply-db` | Write the database rows |
| `--server-scripts` / `--no-server-scripts` | Write the server Lua scaffolding. Default on |
| `--dry-run` | Show the plan, write nothing |

## Make your own template

```bash
xi zone make-template 401 --label "Snow Template"
```

Prints a bundle id. Bundles live under `<workspaces-repo-root>/templates/<id>/` —
`zone.dat` plus optional event / dialog / NPC DATs, metadata, and a database snapshot.

| Option | Description |
|---|---|
| `--label TEXT` | Shown in the editor's New Zone dropdown |
| `--from-pristine` | Snapshot the untouched `.base` backup instead of your edited DAT |

**The source must be a custom zone (id ≥ 400).** To template a retail zone, duplicate
it first, then run `make-template` on the copy.

## Outdoor zones must start from an outdoor zone

The client only treats a zone as outdoor when it was **built from a real outdoor zone**.
An indoor husk gets treated as indoor and the sky is skipped — even with identical
atmosphere bytes.

Splicing a sky into an indoor-sourced template with `--sky` makes it appear in the
**editor** (which draws sky by mesh name) but **not in game**. `make-template` warns
when the source has no sky subtree.

So: outdoor zone → outdoor template. There's no shortcut.

## Server scaffolding on its own

```bash
xi zone scaffold-server --zone-id 403
xi zone scaffold-server --dry-run
```

Writes the server-side Lua a custom zone needs. `xi zone new` does this by default;
this is for fixing up a zone that skipped it.

## Then

```bash
xi zone import-collision ROM10/1/4 hull.obj --floor --terrain 1   # walkable surface
xi zone footsteps ROM10/1/4 --from ROM/1/41                       # footstep sounds
xi zone navmesh ROM10/1/4                                         # server pathfinding
xi zone package --zone 403                                        # ship it
```

## Next

* [Package a zone](Zones-Package)
* [Collision mesh](Zones-Collision)
