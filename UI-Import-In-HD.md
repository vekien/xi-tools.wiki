# Import UI Graphics in HD

Keep a bigger PNG at its own resolution instead of letting it be squashed back to
vanilla size.

## Cheat sheet

| Thing | Means |
|---|---|
| **src** | The rectangle cut **out of the texture** — `src W,H @ (X,Y)` in the output |
| **dest** | The quad it's drawn into **on screen** |
| **Upscale** | dest bigger than src. The vanilla default, and why UI art looks soft |
| **`--hd`** | Keep the big texture **and** scale its src rects to match |

Two things must change together — the texture *and* its src rects. Change only the
texture and the rect still names the old extent, so the sprite renders **cropped to
its top-left corner**. That's the failure mode with every other tool.

## Why a flag is needed

UI sprites are drawn **magnified** — an expansion banner is a 240x48 slice of the
texture stretched across roughly 375x74 real pixels. A normal import fits the PNG down
to the size the DAT already holds, so the upscale stays.

`--hd` keeps the larger texture *and* scales its sprite rectangles to match, turning
that upscale into a downsample. Sharper, at the same on-screen size.

## Everything in the DAT

```bash
xi ui tex si ROM/119/50.DAT --hd
```

## Only certain textures

```bash
xi ui tex si %DAT50% --hd-only 20logo,ex1us
```

Comma-separated texture names. `--hd-only` implies `--hd`, so you don't pass both.
Anything not listed takes the normal fit-to-vanilla path.

## What you'll see

```
hd: ex1us 256x256 -> 512x512 (chunk 65632 -> 262240)
layout: ex1us src 240x48@(0,0)   -> 480x96@(0,0)
layout: ex1us src 240x48@(0,48)  -> 480x96@(0,96)
```

The `layout:` lines are the important half — that's the sprite rects being scaled
with the texture. Without them a bigger texture renders **cropped to its top-left
corner**, which is what happens if you enlarge a texture with any other tool.

## Notes

* Export at 2× or 4× and edit at that size. Don't upscale a vanilla PNG and expect
  it to help — you need real detail.
* This was the single biggest quality win available on these textures.
* Sizes stay powers of two.

## Next

* [Import Options](UI-Import-Options) — `--repair-rects` if a DAT is already broken
