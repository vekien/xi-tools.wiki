# Reskin All Window Themes at Once

The 8 selectable window skins live in `ROM/0/14.DAT` through `ROM/0/21.DAT`. They
share the same four texture names and differ only in colour — so you can edit one and
push it to all eight.

## Steps

```bash
xi ui tex sx "ROM\0\21.DAT"
```

Edit the PNGs in `exports/ui/0/21/`:

| Texture | Size | Role |
|---|---|---|
| `newtex` | 128×128 | The window fill |
| `corner` | 32×32 | Corner piece |
| `hfr1` | 32×32 | Horizontal border |
| `vfr1` | 32×32 | Vertical border |

They're 9-sliced, so those four tiles stretch to any window size.

```bash
xi ui tex si "ROM\0\21.DAT" --all-themes
```

Writes your edited art into **all 8 DATs**, matching textures by name (each DAT
stores them in a different order, so name matching is what makes this safe).

## Ship it as a theme

```bash
xi launcher ui-themes "Midnight"
xi launcher ui-themes "Midnight" --no-zip --force
```

Packages the current 8 skin DATs into `launcher/ui-themes/<NAME>/ROM/0/` and zips it,
ready to release as a variation. `--no-zip` skips the archive; `--force` overwrites an
existing name.

## Notes

* `--all-themes` only works on the `ROM/0/14`–`ROM/0/21` set. Anywhere else it errors.
* It overwrites all 8 skins — the player's theme picker will show your design eight
  times. Not undoable without the `.base` files.
* To keep 8 distinct designs, skip the flag and do each DAT on its own.

## Next

* [Edit UI Graphics](UI-Edit-Graphics)
