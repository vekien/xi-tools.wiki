# Title: Change the Opening Zone

The login screen isn't a still image — it flies real in-game zones as a live 3D
background. All of it lives in `ROM/0/23.DAT`: 22 zone segments, each with its own
camera routes and weather.

## See what's there

```bash
xi title list
```

```
  #    offset  zone  name                    weather  cameras
 12  0x00fdac   106  North Gustaberg               5  cgu0 cgu1 cgu2 cgu3 ...
```

## Section 12 is the opening screen

The client always plays **section 12** first on a fresh launch, whatever zone it
holds. North Gustaberg was never special — the slot is.

```bash
xi title set-zone 12 115
```

```
section 12 @0x00fdac: 106 (North Gustaberg) -> 115 (West Sarutabaruta)
  cameras to re-aim: cgu0 cgu1 cgu2 ...
```

## Then re-aim the cameras

**A zone swap alone is not enough.** Camera routes are absolute world positions
authored for the old zone, so your shot starts underground or outside the map.

```bash
xi title aim 12
```

That's the quick auto pass. For hand control, export, edit, import:

```bash
xi title camera export --section 12
# edit eye / look on each keyframe in exports/title/camera.json
xi title camera import
```

For everything at once — cameras, timing and the UI inventory — use the full export:

```bash
xi title export data.json
xi title export data.json --section 12
xi title import data.json
xi title import data.json --timing
```

`title export` writes `exports/title/data.json`; `title import` reads it back. Add
`--timing` to also write the timing records. `title camera export/import` is the slim
cameras-only pair.

Each keyframe:

```json
{ "t": 0.0, "eye": [717.7, -6.6, 412.9], "look": [684.5, -6.7, 375.5],
  "focal": 350.0, "fov_deg": 57.496 }
```

**FFXI's Y axis points down** — a smaller Y is higher up.

## Other segments

Everything after the first screen is picked at runtime, and that picker isn't in the
file, so it can't be controlled from the DAT side. You can still change *which zones
are in the pool* by setting other sections.

## Useful extras

```bash
xi title timeline                # shot list per segment, in play order
xi title weather --section 12    # fog colour and range
xi title swap-sections 4 12      # exchange two whole segments
```

## Gotcha

A camera track's keyframe count **can't grow** — import refuses rather than truncate.
For a longer flight, author across several consecutive tracks of the same family.
That's how vanilla does long moves.

## Next

* [Move the Logo](Title-Move-the-Logo)
