# UI: Layout Positions

Four inspect-and-patch tools for position data outside the title screen.

For the login screen use [Move the main menu](Title-Move-the-Main-Menu) — that's a
different, better-mapped command.

## Menu and element positions

```bash
xi ui layout menu-pos
xi ui layout menu-pos --menu play --x 456 --y 128
xi ui layout menu-pos --menu play --elem 0 --x 21 --y 5
xi ui layout menu-pos --all
xi ui layout menu-pos --menu play --x 456 --dry-run
```

Defaults to `ROM/0/1.DAT`. With no patching options it prints current positions.

`--menu` takes a 4-char section tag (`polw`, `play`) and is **required when patching**.

## Value curves — `damv`

```bash
xi ui layout damv-pos ROM/0/27.DAT --all-points
xi ui layout damv-pos ROM/0/27.DAT --curve m0py
xi ui layout damv-pos ROM/0/27.DAT --curve m0py --point 1 --time 0.5 --value 12.0 --dry-run
```

For `ROM/0/27.DAT`. Curve names hint at what they drive — `m0py` / `c0py` look
position-like, while `sx` / `sy` / `rz` / `ca` look like scale, rotation and
alpha/colour.

## Keyframes — `sel_`

```bash
xi ui layout sel-pos ROM/0/24.DAT --all-keys
xi ui layout sel-pos ROM/0/24.DAT --record s100
xi ui layout sel-pos ROM/0/24.DAT --record s100 --key 0 --x 1.0 --y 2.0 --dry-run
```

For the small character-select files `ROM/0/24`, `25`, `26`. Edits the first three
float32 values of a keyframe.

## Numeric tables — `mnc2`

```bash
xi ui layout mnc2-pos ROM/118/114.DAT
xi ui layout mnc2-pos ROM/118/114.DAT --block mgc_ --records
xi ui layout mnc2-pos ROM/118/114.DAT --block comm --records --raw
```

**The default x/y/w/h listing is a heuristic scan with many false positives.** Use
`--records` with `--block mgc_` or `--block comm` to see decoded fixed-size records
instead of guesses.

Blocks: `mnc2`, `mgc_`, `comm`, `mon_`, `levc`, `all`.

## All four are exploratory

These are inspect-and-poke tools for areas that aren't fully mapped. Every one takes
`--dry-run` — use it, and keep the `.base` backup.

## Next

* [Move the main menu](Title-Move-the-Main-Menu) — the mapped equivalent
* [Edit UI graphics](UI-Edit-Graphics)
