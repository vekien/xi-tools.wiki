# Dats: Add Custom Gear

Place prebuilt gear DATs at new model ids, so retail gear stays untouched.

**Prerequisite:** [Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs).
Custom gear needs both the expanded tables *and* the `gear-patch` DLL edit.

```bash
xi dats new
```

Pick **Gear**.

## Point it at a folder

Not a file — a folder of gear DATs. It auto-detects each file's race and slot:

```
Found 5 .DAT Files:
- Elvaan Male - hands - 100 - Loxley Hands.DAT
- Elvaan Male - feet  - 110 - Loxley Feet.DAT
- Elvaan Male - head  - 100 - Loxley Helm.DAT
- Elvaan Male - body  - 100 - Loxley Body.DAT
- Elvaan Male - legs  - 100 - Loxley Legs.DAT
>> Are these correct? [Y/n]: y
```

## How it detects race and slot

Filename first — an explicit rename always wins:

* **Race** from a filename prefix: `hm`, `hf`, `em`, `ef`, `tm`, `tf`, `m`, `g`
  (case-insensitive). Otherwise from the race code inside the DAT.
* **Slot** from a slot word anywhere in the filename (`Loxley Hands.DAT`, `helm`,
  `boots`). Otherwise from the slot digit FFXI puts ahead of the race code in the
  model header.

**Weapons don't carry that digit**, so main / sub / ranged fall back to asking you.

If nothing is detectable it asks once, for all of them.

## A folder can hold anything

| Layout | Result |
|---|---|
| One race, many slots | A full set |
| One slot, many races | A per-race pack |
| Any mix | One manifest action per slot |

All placed in one pass.

**A bare `t` or `taru` DAT binds to both Taru genders automatically** — they share one
skeleton — each getting its own destination file and file id.

## Destination and model id

```
Enter ROM folder: rom10/20
Enter Model ID: 3000
```

* Filenames are auto-numbered into the first free consecutive block, one block per
  slot.
* **One model id is shared by the whole set.** Each slot has its own file id window, so
  a set can sit at the same id in every slot. That's the point.
* Recommend `3000+`.

## Freeing slots again

The free-block finder scans both the base install and the pivot folder — so deleting a
project's DATs from the live install frees those slots for reuse.

## Build

```bash
xi dats build --project loxley --dry-run    # preview every per-race placement
xi dats build --project loxley
```

`--dry-run` prints the full plan and any file id collisions without touching disk.

## Next

* [Build a Project](Dats-Build-a-Project)
* [Package for Distribution](Dats-Package-for-Distribution)
