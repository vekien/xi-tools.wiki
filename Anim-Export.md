# Anim: Export an Animation

Get a skeleton and an animation track into Blender.

```bash
xi anim export rom9/25/40.dat --anim idl
```

Writes to `exports/anim/rom/9/25/40/40_idl/` — a `.gltf`, its `.bin`, and the mesh
textures as PNGs.

## Add an FBX

```bash
xi anim export rom9/25/40.dat --anim idl --fbx
```

Baked through Blender, textures included. For Cinema 4D and Maya.

## Geometry only

```bash
xi anim export rom9/25/40.dat --anim idl --no-tex
```

## See the body while you animate

```bash
xi anim export rom9/25/40.dat --anim idl --mesh
```

Bare `--mesh` dresses the rig in the race's naked body. Or specify a look — gear
model ids for face, head, body, hands, legs, feet:

```bash
xi anim export rom9/25/40.dat --anim idl --mesh 0,0,5
```

Omitted trailing slots default to model 0, so that's a naked body wearing body-piece
model 5.

Without `--mesh` you get the bare bone rig, which is still a valid armature.

## Race detection

PC motion files are race-specific and the race is worked out from the DAT id — you
don't pass it. Monster and NPC DATs carry their own skeleton and need nothing.

If a DAT's race can't be detected, the export errors rather than guessing:

```bash
xi anim export <dat> --anim idl --race HumeFemale
xi anim export <dat> --anim idl --skeleton-dat path/to/skeleton.DAT
```

## Emotes: drop the digit

```bash
xi anim export rom/37/13 --anim poi
```

A **digit-less** name merges every part of the emote — lower body, upper body, and
the waist from the sibling file — into one full-body clip animating all 97 joints.
That's what you want for emotes: animate the whole body in one file, and
`anim import poi` splits it back across the parts.

A numbered name (`--anim poi1`) exports just that one part.

## Editing in Blender

* **Keep the bone names** (`bone0000`...) and the hierarchy. Import matches by name.
* **Keyframe the bones**, not the mesh. Any mesh follows via skin weights.
* On glTF export, `+Y Up` and "export animation" are the correct defaults.
* Animation is baked at **30 fps**.

## Bulk export

```bash
xi anim export --race HumeMale --category emote
```

Omit the DAT entirely to export every track for every race. Scope with `--race` and
`--category`. Texture-free by design — otherwise it would write a PNG per track
across roughly 180,000 tracks.

Categories: `movement, emote, dance, action, fishing, battle, dwMain, dwOff,
weaponSkill, weaponSkillExt`.

## Next

* [Import an Animation](Anim-Import)
* [Layered Blend Animation](Anim-Layered-Blend)
