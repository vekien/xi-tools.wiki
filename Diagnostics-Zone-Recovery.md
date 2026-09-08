# Diagnostics: Recover a Cut Zone

Turning a zone the client has geometry for, but the server doesn't use, into a working
zone.

## 1. Find one

```bash
xi misc scan --status cut_named
```

`cut_named` means the client has **named geometry** and the server only has a
placeholder. Those are the recoverable ones. See
[Find and trace DATs](Diagnostics-Find-DATs).

## 2. Scaffold the server side

```bash
xi misc stage 42 --name "Den of Rancor"
xi misc stage 42 --name "Den of Rancor" --apply
```

**Dry run by default** — everything is printed, nothing is written.

| Option | Meaning |
|---|---|
| `--name TEXT` | Human name. Also used for the folder and enum. **Required** |
| `--apply` | Write the Lua skeleton to disk |

**SQL is never auto-applied.** It's printed for you to run when you're ready — even with
`--apply`.

## 3. Prototype zones need a conversion

```bash
xi zone patch-proto ROM/0/41
```

Pre-production zones store placements at a different record size than the retail client
reads, so most objects render missing or misplaced. This rewrites them.

Geometry, collision and every other section are untouched, and it's safe to re-run — an
already-converted zone is skipped.

## 4. Navmesh

The normal path is [`xi zone navmesh`](Zones-Navmesh). If you need the intermediate OBJ
— for the external NavMesh Builder or a RecastDemo build:

```bash
xi misc navmesh-prep ROM/1/41
xi misc navmesh-prep ROM/1/41 --profile player
```

Calls `zone export` if there's no cached GLB, then converts to OBJ with world-space
transforms applied, plus a `recipe.txt`. Profiles: `mob` (default) or `player`.

Baking the OBJ to `.nav` is then manual. `xi zone navmesh` does the whole thing natively
— prefer it unless you specifically need the OBJ.

## 5. Check it in the editor

```bash
xi bridge
xi misc preview 42
```

## Related

Building a zone from scratch instead of recovering one:
[Create a new zone](Zones-New-Zone).

## Next

* [Find and trace DATs](Diagnostics-Find-DATs)
* [Server navmesh](Zones-Navmesh)
