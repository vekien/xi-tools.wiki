# Edit UI Graphics

Pull the textures out of a UI DAT as PNGs, edit them, put them back.

## Cheat sheet

| Thing | Rule |
|---|---|
| **Texture size** | Fixed by the game's layout, **not** by your PNG. Import resamples to fit |
| **A bigger PNG** | Gets squashed back down — unless you pass `--hd` |
| **Sprite rects** | The region of the texture actually drawn. `--hd` scales them with it |
| **Alpha** | Stored at half scale. `sx` brightens it for editing, import undoes that |

A UI texture is a sheet; sprites cut rectangles out of it. Resizing the sheet without
resizing those rectangles renders the sprite cropped to its top-left corner — which is
why [`--hd`](UI-Import-In-HD) exists.

## The loop

```bash
xi ui tex sx ROM/119/50.DAT
```

Writes both `.dds` and `.png` files to `exports/ui/119/50/`.

Edit the **PNGs** in that folder. Keep the filenames.

```bash
xi ui tex si ROM/119/50.DAT
```

Rebuilds your edited PNGs back to DDS and imports them into the DAT.

`sx` = simple extract, `si` = simple import. The export folder is derived
from the DAT path, so you never pass it.

## Useful DATs

| DAT | What's in it |
|---|---|
| `ROM/119/50.DAT` | Title screen — logo, expansion banners, wardrobe badges |
| `ROM/119/51.DAT` | Character creation |
| `ROM/119/57.DAT` | Status effect icons |
| `ROM/280/15.DAT` | Menu icons — jobs, item categories |
| `ROM/118/111.DAT` | Main in-game HUD sheet — gauge, compass, item slots, fonts |
| `ROM/0/2.DAT` | Lobby — PlayOnline / FFXI logo |
| `ROM/0/14.DAT` … `ROM/0/21.DAT` | The 8 window skins |

## Just looking?

```bash
xi ui tex export ROM/119/50.DAT --list
```

Prints the texture list without writing anything.

## Gotchas

**Your PNG gets resized.** Textures are fitted to the size the game expects, taken
from the reference sheet — not from your PNG. A 2048px `titlwin` comes back as 1024.
To keep the bigger one, see [Import in HD](UI-Import-In-HD).

**Alpha looks washed out.** FFXI stores alpha at half scale; `sx` brightens it so it
looks right while you edit. Pass `--raw-alpha` if you need the untouched values.

**Nothing changed in game.** You edited the base install but the client reads the
pivot folder. See [Before You Start](Before-You-Start).

## Next

* [Import in HD](UI-Import-In-HD) — go past vanilla resolution
* [Import Options](UI-Import-Options) — the other `si` flags
* [Reskin All Window Themes](UI-Reskin-All-Window-Themes)
