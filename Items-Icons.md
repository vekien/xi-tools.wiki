# Items: Edit an Item Icon

Item icons are **32×32 bitmaps stored inside the item's own record**, not in a shared
sprite sheet.

## Export one

```bash
xi ui items icon export 12345
xi ui items icon export 12345 -o sword.png
xi ui items icon export 12345 --bmp -o sword.bmp
```

| Option | Meaning |
|---|---|
| `-o`, `--output` | Output path. Default `item_<id>.png` next to the DAT |
| `--bmp` | Save as BMP instead of PNG |

## Edit and put it back

```bash
xi ui items icon import 12345 my_icon.png --dry-run
xi ui items icon import 12345 my_icon.png
```

**Your PNG is resized to 32×32.** Draw at 32×32 to control exactly what the player sees;
anything larger gets downscaled for you.

## Finding the item id

```bash
xi ui items search "Excalibur"
```

See [Find items](Items-Find-Items).

## What it does under the hood

Locates the right DAT, decrypts the record, replaces the bitmap at offset `0x284`,
re-encrypts, and writes to the output directory. Item records are encrypted — which is
why you can't just open the DAT and swap a bitmap.

## This is not the UI sprite sheets

Two different things, easy to confuse:

| You want | Use |
|---|---|
| An **item's** inventory icon | This page |
| Job icons, category icons, HUD art | [Edit UI graphics](UI-Edit-Graphics) — `ROM/280/15.DAT` and friends |
| Status effect icons | [Edit UI graphics](UI-Edit-Graphics) — `ROM/119/57.DAT` |

## Next

* [Find items](Items-Find-Items)
* [Edit an item](Items-Edit-an-Item)
