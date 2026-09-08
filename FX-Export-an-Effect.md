# FX: Export an Effect

Pull one effect out as a bundle — its 3D mesh, material and texture, plus the decoded
parameters.

```bash
xi fx export ROM/1/41 tki5
xi fx export ROM/1/41 lt37 --out /tmp/lamp_light
```

| Argument | Description |
|---|---|
| `<dat>` | DAT path or ROM spec |
| `<effect>` | FourCC of the effect |
| `--out DIR` | Output directory. Default `exports/fx/<rom>/<effect>/` |

## Why this is the only way to see some geometry

Effect meshes usually have **no placement record**, so `xi zone export` skips them
entirely. If a thing is visible in game but missing from your zone GLB, it's an effect —
export it here.

## Just the numbers

```bash
xi fx json ROM/1/41 --opcodes --output fountain_full.json
```

Decoded parameters for every effect in the DAT, including raw opcode sub-sections. Use
this when you're working out what a parameter does rather than looking at the mesh.

## Next

* [What are effects?](FX-What-Are-Effects)
* [Edit an effect](FX-Edit-an-Effect)
