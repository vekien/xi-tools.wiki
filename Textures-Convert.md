# Textures: Convert DDS and PNG

Standalone conversion, no DAT involved.

```bash
xi utils dds2png input.dds output.png
xi utils png2dds input.png output.dds
```

Handles DXT1, DXT3 and DXT5. `png2dds` shells out to `texconv`.

## Whole folders

Both take **a file or a directory** on each side. Point both at directories and every
file is converted with matching basenames:

```bash
xi utils dds2png exports/ui/119/50/ /tmp/pngs/
xi utils png2dds /tmp/pngs/ exports/ui/119/50/
```

## Getting the DDS format right

A PNG carries no compression format, so `png2dds` has to be told which to write:

```bash
xi utils png2dds icon.png icon.dds --format dxt3
xi utils png2dds icon.png icon.dds --match-source original.dds
```

**If the output DDS already exists and you pass neither, it reuses that file's format
automatically.** That's the common case — you exported a DDS, edited the PNG, and are
writing back over it.

In directory mode `--match-source` can be a single DDS or a directory of DDS files with
matching basenames.

Get the format wrong and the texture still imports, but renders wrong — flat grey is the
classic symptom of DXT5 where DXT3 was expected.

### All `png2dds` options

| Option | Default | Meaning |
|---|---|---|
| `--format [auto\|dxt1\|dxt3\|dxt5]` | `auto` | `auto` picks from the PNG's alpha usage |
| `--alpha-mode [auto\|opaque\|cutout\|sharp\|smooth]` | `auto` | Override the auto choice: cutout→DXT1, sharp→DXT3, smooth→DXT5 |
| `--mipmaps N` | `1` | Mip level count. `1` = single top-level image |
| `--gamma-convert` | off | Let texconv gamma-convert sRGB input to linear |
| `--match-source FILE` | — | Read a DDS and reuse its format |
| `--texconv PATH` | `<XI_TOOLS_DIR>/misc/texconv.exe` | Which texconv to use |

**Leave `--gamma-convert` off.** It's off by default so texel bytes pass through
unchanged — turn it on and an editor-saved PNG re-imports visibly darker.

## When you need this

Most of the time you don't — `xi ui tex sx`/`si` and `xi tex export`/`import` handle
conversion for you.

Reach for these when you're working with loose files: preparing art outside the export
folder, batch-converting a set someone sent you, or inspecting a DDS.

## Requires texconv

`png2dds` needs `texconv.exe`. It defaults to `<XI_TOOLS_DIR>\misc\texconv.exe`; override
with `TEXCONV_PATH` in `.env`. See [How XI Tools works](How-XI-Tools-Works).

## Next

* [Export and import textures](Textures-Export-and-Import)
* [Edit UI graphics](UI-Edit-Graphics)
