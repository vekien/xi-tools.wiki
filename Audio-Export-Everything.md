# Audio: Export Everything

Bulk decode, with a catalogue for browsing.

```bash
xi batch audio_music
xi batch audio_sfx
xi batch audio_sfx -w 8 --skip-existing --filter se002
```

Output:

```
exports/music/<root>/<stem>.wav        + catalog.json
exports/sfx/<root>/seNNN/<stem>.wav    + catalog.json
```

Batch output **mirrors the source tree** under a per-root subfolder, so nothing
collides. (`audio export` is different — it names files by title, flat.)

## It's parallel and resumable

| Option | Meaning |
|---|---|
| `-w / --workers` | Parallel workers, scaled to your CPU by default |
| `--skip-existing` | Skip already-decoded files — makes it resumable |
| `-f / --filter` | Substring filter |
| `--limit` | Cap the number of files |
| `-o / --output-dir` | Where to write |
| `--loops` / `--no-loops` | Whether to honour loop points |
| `--vgmstream PATH` | Point at a specific vgmstream binary |
| `--native-only` | Skip ATRAC3 rather than shelling out |
| `--catalog` / `--no-catalog` | Whether to write `catalog.json` |

There are around **12,000 sound effects**, so the parallelism matters. Run it once with
`--skip-existing` and you can stop and resume freely.

## catalog.json

Written for a browser or viewer to consume — files grouped by the game's own categories.

* **SFX** grouped by `seNNN` folder category: Spell Sounds, Combat Sounds, Skillchain,
  Weapon Skill Effects, Footstep Effects, Monster SFX, and so on.
* **Music** grouped by sound root, each track carrying its title.

```jsonc
{
  "kind": "sfx",
  "count": 11862,
  "group_count": 60,
  "formats": { "ADPCM": 9700, "PCM": 1141, "ATRAC3": 1006, "unparseable": 15 },
  "groups": [
    { "key": "se019", "label": "Skillchain Sounds", "count": 14,
      "files": [
        { "id": 19001, "file": "se019001", "root": "sound",
          "wav": "sound/se019/se019001.wav",
          "src": "sound/se019/se019001.spw",
          "category": "Skillchain Sounds",
          "format": "ADPCM", "channels": 1, "sample_rate": 48000,
          "duration": 3.312, "looped": false } ] }
  ]
}
```

Every record carries the relative `.wav` path the batch wrote, so a viewer loads audio
and metadata together.

## Next

* [Find where a sound is used](Audio-Find-Sound-Usage)
* [Browse and export](Audio-Browse-and-Export)
