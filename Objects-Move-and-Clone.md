# Objects: Move and Clone

## Move one placement

```bash
xi object set-placement ROM/1/41 block03 --pos -8.8 0 -7.7 --rot 0 1.04 0
```

| Option | Description |
|---|---|
| `--pos X Y Z` | New FFXI-space position. **Required** |
| `--rot RX RY RZ` | Rotation in radians. Default `0 0 0` |
| `--scale SX SY SZ` | Default `1 1 1` |

## Duplicate an existing mesh

```bash
xi object clone ROM/1/41 gaitou01 --pos -5 0 -5
xi object clone ROM/1/41 gaitou01 --pos -5 0 -5 --count 4
```

| Option | Description |
|---|---|
| `--pos X Y Z` | Where the new copy goes. **Required** |
| `--count N` | Add N copies, all at `--pos`. Default `1` |

`--count` stacks them all in the same spot — nudge them apart afterwards with
`set-placement`, or in the editor.

## Repoint a slot at a different mesh

```bash
xi object swap-placement ROM/1/41 600 gaitou01 --pos -18.96 0 -3.74 --rot 3.142 1.044 3.142
```

Takes a placement **index** rather than a name, and points it at another mesh in place.
Same `--pos` / `--rot` / `--scale` options as `set-placement`.

This is how you place a mesh that was imported without `--pos`.

## Finding names and indexes

```bash
xi zone json ROM/1/41 --objects
```

Every placement with its name, index and full transform.

## Cheap vs expensive

`set-placement`, `swap-placement` and `delete` edit records that already exist — counts
and offsets stay valid, so they're cheap and safe to re-run.

`clone` **adds** a placement, which means registering a new object index across four
visibility structures. Still handled for you, but it's the heavier operation. See
[Add a prop](Objects-Add-a-Prop).

## Next

* [Replace and delete objects](Objects-Replace-and-Delete)
* [Apply editor changes](Zones-Editor-Changes) — easier for bulk placement work
