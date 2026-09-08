# FX: What Are Effects?

Fountain spray, lamp glow, fire, smoke, bubbles, sky clouds, point lights. FFXI calls
them **generators**.

## The four things worth knowing

**Effects live inside the DAT**, not in separate files. They're sections of type `0x05`,
sitting alongside the zone's geometry, placements and textures. Lower Jeuno carries
around 300 of them.

**Each has a 4-character name** (a FourCC) — `tki5`, `lt37`, `grid`. It references its
mesh, textures and sub-effects **by name**, never by offset. That's what makes copying
them across DATs possible.

**They're unencrypted.** Unlike zone meshes and placements, `0x05` sections are plain
bytes — listing and editing are direct, with no cipher and no reimport step.

**`−Y` is UP.** FFXI world space is Y-down. The Lower Jeuno fountain jets sit at
`y = −7.2`; a positive `y` buries an effect underground. To raise something, make `y`
*more negative*.

That last one only bites here. Zone export and import handle the flip through the
correction node — editing raw effect positions does not.

## List what's in a DAT

```bash
xi fx json ROM/1/41
xi fx json ROM/1/41 --output exports/fx/rom_1_41.json
xi fx json ROM/1/41 --opcodes --output fountain_full.json
```

`--opcodes` also decodes each effect's raw opcode sub-sections — much bigger output, for
when you're reverse-engineering rather than editing.

`xi zone json ROM/1/41 --fx` gives the same dump from the zone group.

`xi fx list ROM/1/41` and `xi fx dump ROM/1/41 tki5` give a formatted listing and a
single-effect dump. Both still work but are **hidden legacy commands** — `fx json` is the
supported one.

## Names are labelled for you

`fx json` annotates each effect with a human label from a curated registry. It matches
on, best first:

| Signal | Example |
|---|---|
| Exact name | `grid` = water surface |
| The mesh it places | anything placing `ligh` is a light, `rnp#` a lamp post, `clod` a cloud |
| The texture it references | for mesh-less sprite effects — anything using the `fire` texture is fire |
| Name prefix | `lt*` light, `pl*` point light, `cld*` cloud, `sun`/`moon`/`star` sky |

A trailing `?` means tentative. `(unidentified)` means no match yet — the registry is
`src/xi/fx/fx_library.json` and takes new entries with no code change.

## Why some geometry only exists as an effect

The meshes effects place are often **orphan meshes with no placement record**. They show
up only through their effect — and they're **invisible in `xi zone export`**.

That's why the fountain puddle never appears in the exported GLB.

## Undo

Editing keeps a `<dat>.base` backup. Restore it, or run `xi zone reset`.

## Next

* [Edit an effect](FX-Edit-an-Effect)
* [Copy an effect](FX-Copy-an-Effect)
