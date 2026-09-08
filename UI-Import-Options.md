# UI Import Options

Flags for `xi ui tex si` beyond the basic import.

## The long-form commands

`sx` and `si` are shortcuts that derive the working folder from the DAT path. The
long forms take it explicitly:

```bash
xi ui tex list ROM/119/50.DAT
xi ui tex export ROM/119/50.DAT --output-dir exports/ui/50
xi ui tex import ROM/119/50.DAT exports/ui/50
```

`--format` and `--all-themes` exist **only** on `si`, not on `import`.

## Write to a different DAT

```bash
xi ui tex si ROM/119/50.DAT --output-dat ROM/119/50_mod.DAT
```

Leaves the original alone. Good for A/B testing.

## Import textures, don't touch layout

```bash
xi ui tex si ROM/119/50.DAT --no-resize
```

Swaps the pixels and leaves every sprite source rect exactly as it was. Use it when
your PNGs are the same size as the originals and you've hand-tuned rects you don't
want recalculated.

## Fix a DAT with broken sprite rects

```bash
xi ui tex si ROM/119/50.DAT --repair-rects
```

Rebuilds **every** rect from a reference. This is a recovery tool, not part of the
normal flow — reach for it when a DAT arrived already inconsistent (enlarged by
another tool, or by an older version of this one) and sprites render cropped or
scattered.

Pick the reference explicitly if the built-in sheet isn't right:

```bash
xi ui tex si ROM/119/50.DAT --repair-rects --reference "path/to/pristine/50.DAT"
```

Order of fallback: built-in sheet → `--reference DAT` → `<dat>.base`.

## Choose the compression

```bash
xi ui tex si ROM/119/50.DAT --format auto     # default — matches what was extracted
xi ui tex si ROM/119/50.DAT --format dxt1
xi ui tex si ROM/119/50.DAT --format dxt3
```

Leave it on `auto`. **`dxt5` renders as flat grey in the client** — don't use it.

## Target one edited DAT at another install

```bash
xi ui tex si ROM/119/50.DAT --ffxi "D:\path\to\DATs\catseyexi"
```

Overrides `FFXI_DIR` for this one command. Handy for editing the pivot copy.

## Rebuild the reference sheet

```bash
xi ui gen-sheet ROM/119/50.DAT ROM/119/51.DAT ROM/280/15.DAT
```

Regenerates the sprite-geometry reference from **pristine retail** DATs. Only do
this pointed at a genuinely untouched install — everything `--repair-rects` does is
only as good as this sheet.

## Next

* [Edit UI Graphics](UI-Edit-Graphics) — the basic loop
* [Import in HD](UI-Import-In-HD)
