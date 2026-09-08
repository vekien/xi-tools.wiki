# Audio: Import a Sound

```bash
xi audio import mysound.wav
xi audio install mysound.wav
```

## The important limitation

**Sound effects only.** `import` encodes to `.spw`, the sfx format.

Music encoding (`.bgw`) exists as a library function but is **not exposed on the CLI**.
There's no `xi audio import --type music`.

## import vs install

| Command | What it does |
|---|---|
| `xi audio import FILE` | Encode to a custom `.spw` |
| `xi audio install FILE` | Convert **and place** it under `win/se/seNNN/seNNNNNN.spw` |

`install` is the one that puts the file where the game will find it. `import` just does
the conversion.

## Finding a slot

```bash
xi audio json --type sfx se019
```

Browse the category you want your sound to live in — the `seNNN` folder is the game's
own grouping (Skillchain Sounds, Combat Sounds, Footstep Effects, and so on), so putting
a sound in a sensible folder matters for anything that walks the category.

## Check it worked

```bash
xi audio info ".../sound/win/se/se019/se019099.spw"
xi audio decode ".../sound/win/se/se019/se019099.spw" --out out/
```

Decode it back and listen. If the round trip sounds wrong, the source format is the
first thing to check.

## Next

* [Find where a sound is used](Audio-Find-Sound-Usage)
* [Browse and export](Audio-Browse-and-Export)
