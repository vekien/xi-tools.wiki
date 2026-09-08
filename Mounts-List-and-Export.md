# Mounts: List and Export

## What's in each slot

```bash
xi mount json
xi mount json --all
xi mount list
xi mount search chocobo
```

`json` enumerates ids **0–63** — id, EN/JP name, key-item id, file-id, ROM DAT, and
whether the slot is occupied or free. `--all` goes to 255.

That "free" column is what you want before picking an id for a new mount. See
[How they work](Mounts-How-They-Work) for why 39–62 is the safe band.

## Dump one mount's full record

```bash
xi mount export 50
```

Gives you the whole thing as JSON:

* EN and JP name
* EN and JP help text
* EN and JP key-item name and description
* file-id and the resolved ROM DAT

Useful as a template — export a retail mount to see exactly what fields a complete
record has before authoring your own.

## Get the model out

A mount model is an entity-style DAT, so the normal model tooling works on it once you
know the path:

```bash
xi mount export 12                    # find the DAT path
xi mesh export ROM/…/….DAT --fbx      # then export it like any model
```

See [Export a model](Models-Export).

## Next

* [Replace a mount model](Mounts-Replace-a-Model)
* [Delete a mount](Mounts-Delete)
* [Add a mount](Dats-Add-a-Mount)
