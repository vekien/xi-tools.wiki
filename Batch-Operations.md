# Batch Operations

Fixed operations run across every zone or every DAT. All of them take a while.

## Every zone to GLB + FBX

```bash
xi batch zone_fbx
xi batch zone_fbx --workers 8
xi batch zone_fbx --filter jeuno --limit 3
```

`zone export --fbx --collision` for all of them. Each zone lands in its normal
`exports/zone/<rom path>/<stem>/` folder as `<stem>.glb`, `<stem>.fbx` and
`<stem>.collision.obj`.

`--workers 8` runs 8 zones — and 8 Blenders — at once. Watch your RAM.

## Every placement list

```bash
xi batch zone_object_list_dump
xi batch zone_object_list_dump -o exports/zone-data --max-footprint 6
```

One JSON per zone, in `objects_<ROM>_<FOLDER>_<DAT>.json`. Same document as the
per-zone object list, plus the zone's name and id.

Good input for anything that needs to search across zones — "which zones use this mesh".

## Icons for every asset

```bash
xi batch zone_asset_icons
```

Renders a PNG (or WebP) for **every unique mesh across all zones** — objects, walls,
floors, terrain — de-duped globally by content hash, auto-classified into categories, and
rendered through Blender as an orthographic 3/4 view on transparent background.

This is the big one. It builds an asset library for the editor's browser.

```bash
xi batch pack_sprites
```

Then packs those icons into chunked sprite sheets so a browser can load them fast.
Reads the manifest `zone_asset_icons` produced, resizes to `--tile`, and writes sheets of
`--cols` × rows (500 icons/sheet by default). The manifest is updated in place.

Run them in that order — `pack_sprites` needs the manifest.

## Section-type profile of every DAT

```bash
xi batch dat_header_dump
```

One JSON keyed by ROM-relative path.

**Why it exists:** almost every DAT opens with a `Directory` wrapper section, so the
first header tells you nothing about the content. This walks the whole section chain and
records the real profile — which is how you find "every DAT containing type 0x2A".

## Audio

```bash
xi batch audio_music
xi batch audio_sfx
```

Covered in [Export everything](Audio-Export-Everything).

## Shared options

Most batch commands take `-o/--output-dir`, `-w/--workers`, `--filter`, `--limit` and
`--skip-existing`. Check `--help` per command — they vary.

`--skip-existing` makes a run resumable, which matters when it's thousands of files.

## Next

* [Export everything (audio)](Audio-Export-Everything)
* [Export a zone](Zones-Export)
