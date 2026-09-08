# Audio: Find Where a Sound Is Used

Two directions: what does *this DAT* play, and where is *this sound* played.

## What a DAT references

```bash
xi audio refs ROM/1/41
```

Lists the sounds a DAT references, as JSON. Works on any DAT that carries sound
references — a zone, an NPC, a spell effect.

Use it when you want to know what a specific thing sounds like, or which sound to
replace to change it.

## Where a sound is used, everywhere

```bash
xi audio scan
```

Walks **every** DAT and reports where each sound is used, plus what that DAT actually is
— zone, NPC, spell, gear, and so on. Output is JSON.

This is the reverse lookup: you have `se019001` and want to know what plays it.

It's a full sweep of the game's DATs, so it isn't quick. Run it once and keep the JSON.

## Typical use

```bash
# what does this zone play?
xi audio refs ROM/1/41 > jeuno_sounds.json

# what is se019001, and who uses it?
xi audio json --type sfx se019001
xi audio scan > usage.json
```

## Related

Footstep sounds aren't referenced this way — they come from the terrain id on collision
faces. See [Footstep sounds](Zones-Footsteps).

## Next

* [Import a sound](Audio-Import-a-Sound)
* [Browse and export](Audio-Browse-and-Export)
