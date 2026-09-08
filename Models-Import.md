# Models: Import a Custom Model

Put edited or entirely new geometry back into a DAT, re-skinned onto the skeleton
that's already in there.

```bash
xi mesh import ROM/7/97
```

With no model argument it picks up whatever you exported for that DAT
(`exports/mesh/rom/7/97/*.fbx`, then `.glb`). Or name it:

```bash
xi mesh import ROM/7/97 model.fbx
```

## Fixing common problems

```bash
xi mesh import ROM/7/97 model.fbx --rotate-y -90     # facing is wrong
xi mesh import ROM/7/97 model.fbx --scale 2.0        # too small / too large
xi mesh import ROM/7/97 model.fbx --single-sided     # don't emit back-faces
```

Default is double-sided so thin surfaces like flags aren't culled from behind.

## In Blender / C4D

1. Open the exported `.glb` (Blender) or `.fbx` (C4D).
2. **Keep the armature.** New geometry gets re-skinned onto the existing bones.
3. Bind your mesh to a bone. Binding everything to `bone0000` gives you a rigid
   static object, which is fine for props.
4. Model at the skeleton's scale — it's small, around 5 units. Or scale the whole rig
   up and let auto-alignment correct it.
5. Materials: to reuse an existing DAT texture, name the material to match its 16-char
   name. To add a new texture, just texture and UV normally — it gets baked in.

## What changes, what doesn't

| | |
|---|---|
| **Rewritten** | Mesh sections, plus any new texture sections |
| **Untouched** | Skeleton and animations |

A `<dat>.base` backup is kept on first run and every later run rebuilds from it — so
re-running is safe, and restoring `.base` undoes everything.

## "Loads in AltanaView, crashes in game"

Almost always one of the engine constraints the importer handles for you: the 64-byte
mesh header, the 128-triangle draw-call cap, or the per-section vertex limit. If
you're seeing this with a DAT this tool wrote, that's a bug worth reporting.

## Budget

Large meshes are split across multiple sections automatically — vertex indices are
16-bit, so one section tops out around a few thousand verts. The import prints a
before/after comparison of file size, sections, vertices, draws and triangles. Watch
it.

## Next

* [Custom Mesh End-to-End](Models-Custom-Mesh-End-to-End)
* [Import a Gear Model](Gear-Import)
