# Objects: Add a Prop to a Zone

Add a brand-new mesh and place it.

```bash
xi object import ROM/1/41 gaitou01.glb --name gaitou01 --pos -8.804 0 -7.735 --rot 3.142 1.044 3.142
```

## Get something to place

```bash
xi object export ROM/1/41 gaitou01          # from this zone
xi object export ROM/2/30 lamp_a --fbx      # or another zone — cross-zone works
```

Or pull a whole library out with
[`zone export --objects`](Zones-Export-Objects).

## Options

| Option | Description |
|---|---|
| `<dat>` | Zone DAT or ROM-relative spec |
| `<source>` | `.glb`, a raw `.zone2e` section, or an extensionless export path |
| `--name N` | Mesh name in the DAT. Auto-prefixed `xi_` and auto-numbered if taken |
| `--pos X Y Z` | FFXI-space position. **Omit to import the mesh without placing it** |
| `--rot RX RY RZ` | Rotation in **radians**. Default `0 0 0` |
| `--scale SX SY SZ` | Default `1 1 1` |
| `--draw-distance D` | Distance cull threshold. Default `1000` (visible far) |
| `--shade S` | Brightness multiplier on vertex colours. `1.0` is neutral |
| `--ao` / `--no-ao` | Bake ambient-occlusion self-shadow into vertex colour. Default off |
| `--ao-floor F` | Darkest AO multiplier for fully occluded verts |
| `--no-alpha` | Force the injected texture fully opaque |
| `--two-sided` | Disable back-face culling — for planes and foliage cards |
| `--raw` | Source is a `.zone2e` raw section, not a GLB |

## Rotations are radians

`3.142 1.044 3.142` is the upright pose FFXI lamps and props use. That's roughly
`180° 60° 180°`. Multiply degrees by `0.01745` if you're converting.

## Mesh only, place later

```bash
xi object import ROM/1/41 lamp.glb
```

Omit `--pos` and the mesh goes in unplaced. Place it afterwards with
[`swap-placement`](Objects-Move-and-Clone) or in the editor.

## Why adding costs more than moving

A new placement appends an object index that has to be registered across **four**
separate visibility structures, or the object renders wrong or vanishes depending on
camera angle. `object import` and `object clone` do all four.

Editing an existing placement (`set-placement`, `swap-placement`, `delete`, `replace`)
is cheap by comparison — counts and offsets stay valid.

## Next

* [Move and clone objects](Objects-Move-and-Clone)
* [Replace and delete objects](Objects-Replace-and-Delete)
