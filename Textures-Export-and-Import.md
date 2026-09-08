# Textures: Export and Import

Textures from **any** DAT — zone, model, effect. Not the UI container format.

| You want | Use |
|---|---|
| Any DAT's textures | This page — `xi tex` |
| UI sheets (title, HUD, window skins) | [Edit UI graphics](UI-Edit-Graphics) — `xi ui tex` |
| A model's textures | They come out with [`mesh export`](Models-Export) |

## Export

```bash
xi tex export ROM/1/41
xi tex export ROM/1/41 --out /tmp/jeuno_tex
xi tex export ROM/1/41 stone wall_
```

Extra arguments filter by name or prefix, so `wall_` grabs every texture starting that
way. Default output is `exports/tex/<rom>/`.

## Import

```bash
xi tex import ROM/1/41
xi tex import ROM/1/41 stone.png wall_01.png
xi tex import ROM/1/41 --dir /tmp/edited
```

**With no PNG arguments it imports every PNG** in `exports/tex/<rom>/` — so the normal
loop is export, edit in place, import.

PNGs are matched to their texture **by name**, so keep the filenames.

## List what's in there

```bash
xi tex json ROM/1/41
xi tex json ROM/1/41 --output tex.json
```

Texture sections as JSON — names, formats, sizes — without extracting anything.

## Alpha

FFXI stores alpha at half scale. `xi tex` does **not** apply the ×2 brightening that
`mesh export` and `zone export` do, so exported PNGs will look more transparent than the
in-game result. That's the raw data — it round-trips correctly.

## Next

* [Convert DDS and PNG](Textures-Convert)
* [Edit UI graphics](UI-Edit-Graphics)
