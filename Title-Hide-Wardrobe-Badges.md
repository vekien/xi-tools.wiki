# Title: Hide the Wardrobe Badges

The "Wardrobe 3-8" badges on the character-select screen are two separate things: the
**icons** (sprites on the `wardrb` texture) and the **digits** (owned by `font`, which
isn't a texture in this DAT). `xi title sprite --owner wardrb` only reaches the icons,
so it leaves the numbers floating.

One command does both:

```bash
set DAT50=D:\cexi\catseyexi-client\Ashita\polplugins\DATs\catseyexi\ROM\119\50.dat

xi title wardrobe %DAT50% --hide
```

## List them first

```bash
xi title wardrobe %DAT50%
```

## Hide only one half

```bash
xi title wardrobe %DAT50% --hide --no-digits    # icons only
xi title wardrobe %DAT50% --hide --no-icons     # digits only
```

## Notes

* This edits layout destination quads — no DLL patch, no font swap.
* Restore from `<dat>.base` to undo.

## Next

* [Move the Logo](Title-Move-the-Logo)
