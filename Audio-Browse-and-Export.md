# Audio: Browse and Export

FFXI music is `.bgw`, sound effects are `.spw`. Both decode to WAV.

## Browse

```bash
xi audio json --type music
xi audio json --type music music10
xi audio json --type sfx se019
xi audio search se002
```

The trailing name is a **substring filter** on the filename. Each result carries id,
format, channels, sample rate, whether it loops, duration, and a label — music gets its
real title, sound effects get the game's own category name.

`xi audio search` is the same catalogue with a default result limit.

## Export to WAV

```bash
xi audio export --type music music10
xi audio export --type sfx se019
```

Lands in `exports/audio/music/` or `exports/audio/sfx/`.

Files are named after the sanitised track title, flat in the output directory. Pass
`--numbered` to mirror the source tree instead.

## One specific file

```bash
xi audio info   ".../sound/win/se/se002/se002060.spw"
xi audio decode ".../sound/win/se/se002/se002060.spw" --out out/
```

`info` prints type, format, channels, sample rate, duration and loop point without
decoding anything.

## Sound roots

```bash
xi audio json --type music music10 --root sound
```

There are 7 sound roots. `--root` limits to one; the default searches all of them.

## ATRAC3 needs vgmstream

ADPCM and PCM decode in pure Python, byte-for-byte identical to vgmstream. **ATRAC3 —
about 36% of the music — needs `vgmstream-cli`.**

It's auto-detected from `$XI_VGMSTREAM`, then your `PATH`, then a known install
location. Without it, ATRAC3 files are skipped and clearly reported; everything else
still works.

`duration_sec` is `null` for ATRAC3 — its block fields don't map to a frame count.

## Next

* [Export everything](Audio-Export-Everything)
* [Find where a sound is used](Audio-Find-Sound-Usage)
