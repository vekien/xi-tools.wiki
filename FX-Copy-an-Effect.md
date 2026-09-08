# FX: Copy an Effect

Duplicate an effect in the same DAT, or transplant one from another zone — dependencies
included.

## Same DAT

```bash
xi fx copy ROM/1/41 tki5 --offset 6 0 0
```

## From another zone

```bash
xi fx copy ROM/1/41 lb09 --from ROM/0/60 --at-pos -20.7 -2 5.2 --name fir0
```

That's a Castle Zvahl wall torch dropped into Lower Jeuno. `--from` brings the effect's
mesh, textures and sub-effects with it — that's what makes cross-DAT copying work at
all, since effects reference everything by name.

## Options

| Option | Description |
|---|---|
| `<dat>` | Destination DAT |
| `<src>` | FourCC of the effect to copy |
| `--from SRC_DAT` | Copy from another DAT, bringing its dependencies |
| `--name NEW` | FourCC for the copy. Auto-derived if omitted (`tki5` → `tki6`) |
| `--replace E` | Overwrite effect `E`'s slot — the copy inherits its spawn behaviour |
| `--pos X Y Z` / `--at-pos X Y Z` | Absolute position |
| `--at REF` | Place at an existing effect (FourCC) or placed object (mesh id) |
| `--offset DX DY DZ` | Nudge from the source, `--at`, or `--pos` |

## Place it relative to something

```bash
xi fx copy ROM/1/41 lb09 --from ROM/0/60 --at funsui --offset 0 -2 0 --name fir0
```

`--at` takes an existing effect or a placed object by name, so you don't have to look up
coordinates. `--offset 0 -2 0` then lifts it two units — remember `−Y` is up.

## Inherit an existing effect's behaviour

```bash
xi fx copy ROM/1/41 a133 --from ROM/0/73 --replace grid
```

`--replace` overwrites a slot rather than adding one, and the copy takes over that
slot's spawn behaviour. Useful when the thing you're replacing is already triggered
correctly.

## Copy a whole group

Some effects only work as a set. Copy the lot by naming any member:

```bash
xi fx copy-group "ROM\1\41.DAT" fd04 --from "ROM2\0\27.DAT" --pos -17.0274 -2.8627 6.7949
```

Same `--from` / `--pos` / `--at` / `--offset` options. Copies are renamed
systematically — an `x` prefix marks a cross-zone copy, then the role from the original
FourCC, then an index that increments if taken.

## Next

* [Delete an effect](FX-Delete-an-Effect)
* [Edit an effect](FX-Edit-an-Effect)
