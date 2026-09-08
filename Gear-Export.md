# Gear: Export a Gear Model

Same pipeline as [Export a Model](Models-Export) — the binary format is identical.
The only difference is how you address it: race, slot, model id instead of a DAT path.

```bash
xi gear export HumeMale body 0
```

Model 0 is the race's base body mesh, so that's the naked Hume Male torso.

## More examples

```bash
xi gear export Mithra hands 5 --no-fbx
xi gear export Galka main 1 --output /tmp/galka_sword
```

FBX is **on by default** here (unlike `xi mesh export`). Pass `--no-fbx` to skip the
Blender round trip and get just the GLB.

## Output

```
exports/gear/rom/<sub>/<file>/
  *.glb              Blender, three.js
  *.fbx              C4D, Maya — texture embedded
  *.png              Texture sheets
  *.json             Sidecar — race, slot, model id, sections
  *_schema.json      Ready-made project action to re-inject the edited GLB
```

That `*_schema.json` is what [`xi dats prepare`](Models-Custom-Mesh-End-to-End)
consumes. It's written by default.

## Paint the two sides differently

```bash
xi gear export HumeMale body 0 --split-tex
```

Gear meshes are mirrored down the middle — both halves share UVs, so a detail painted
on the left appears on the right. `--split-tex` doubles the texture into a stacked
2-up atlas (top = non-mirror side, bottom = mirror side) and remaps UVs so each half
gets its own copy.

## Races and slots

`HumeMale` `HumeFemale` `ElvaanMale` `ElvaanFemale` `TaruMale` `TaruFemale` `Mithra`
`Galka`

`face` `head` `body` `hands` `legs` `feet` `main` `sub` `ranged`

## Don't know the model id?

```bash
xi gear search coat --slot body
```

See [Search for Gear](Gear-Search).

## Next

* [Import a Gear Model](Gear-Import)
* [Add Custom Gear](Dats-Add-Custom-Gear)
