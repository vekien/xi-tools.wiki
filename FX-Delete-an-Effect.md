# FX: Delete an Effect

```bash
xi fx delete ROM/1/41 grid
xi fx delete ROM/1/41 tki awa grid
xi fx delete ROM/1/41 tki --dry-run
```

Always `--dry-run` first — names match by **prefix**, so `tki` takes out `tki1` through
`tki5` in one go. That's usually what you want, but confirm it.

## Delete a whole group

```bash
xi fx delete-group "ROM\1\41.DAT" xfd0 --dry-run
xi fx delete-group "ROM\1\41.DAT" xfd0
```

Name any member and the whole group goes.

## Removing a fountain

The Lower Jeuno fountain is several effects, not one:

```bash
xi fx delete ROM/1/41 tki awa grid
```

Spray, bubbles, water surface. Run `xi fx list ROM/1/41` first and read the labels —
a visible thing in the world is usually a set.

## What deleting actually does

The `0x05` section is spliced out entirely. Any orphan mesh it placed stops being drawn,
because nothing else references it.

That's the reverse of the invisibility problem in
[What are effects?](FX-What-Are-Effects) — geometry with no placement record exists only
through its effect, so removing the effect removes the geometry from the world.

## Undo

Restore `<dat>.base`, or:

```bash
xi zone reset ROM/1/41
```

## Next

* [Copy an effect](FX-Copy-an-Effect)
* [Export an effect](FX-Export-an-Effect)
