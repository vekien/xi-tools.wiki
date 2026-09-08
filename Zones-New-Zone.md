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

## Build from a designer manifest

```bash
xi zone build-from-manifest build_manifest.json
```

Assembles a custom zone DAT from a Godot designer's `build_manifest.json` — pulls each
placed object's mesh from its source biome zone and injects mesh, textures and a
registered placement into the base template, written in place.

`--biome` / `--size` (matching the Godot designer) give a clean, walkable, only-your-stuff
plot. The walkable grid **is** the floor, so floor tiles aren't rendered unless you pass
`--render-tiles`.

## Prototype zones

A pre-production zone stores placements at a different record size than the retail client
reads, so most objects render missing or misplaced:

```bash
xi zone patch-proto ROM/0/41
```

Safe to re-run — an already-converted zone is skipped. See
[Recover a cut zone](Diagnostics-Zone-Recovery).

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
