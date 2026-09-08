# Dats: The New Wizard

For when you **already have built DAT files** and just want them placed at new model
ids. No mesh export, no GLB rebuild.

```bash
xi dats new
```

Or skip the name prompt:

```bash
xi dats new --project gyokko_mask
```

## What it asks, in order

### 1. Target check (no input)

It reports every live target and whether the lookup tables are expanded:

```
Pivot overlay (FFXI_PIVOT_DIR): ...\DATs\<your-overlay>
  FTABLE: 423,152 entries
    ✓ Mounts: file_ids up to 102,768
    ✓ Entity models: custom band from file_id 113,239
    ✓ Gear: window 4095 -> needs 423,152 file_ids
```

A warning here means the wizard will **refuse** that content type. Go run
[Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs) first.

### 2. Project name

```
Enter name: gyokko_mask
```

Type-ahead autocompletes against existing projects. Writes
`projects/gyokko_mask.json`.

**Picking an existing project preloads its defaults** — slot, model id, source folder,
destination. Re-running is how you tweak, not how you duplicate.

### 3. Content type

```
What type of content is being added?
  1) Gear
  2) Mounts
  3) Entity (NPC / Monster / Object)
  4) NPC (costume: race + gear + weapons)
Enter number: 1
```

| Choice | Page |
|---|---|
| Gear | [Add Custom Gear](Dats-Add-Custom-Gear) |
| Mounts | [Add a Mount](Dats-Add-a-Mount) |
| Entity | [Add a Custom Entity](Dats-Add-a-Custom-Entity) |
| NPC costume | [Bake an NPC Costume](Dats-Bake-an-NPC-Costume) |

### 4. Type-specific questions

Covered on the four pages above.

### 5. Build now?

```
>> Would you like to build this project now? [Y/n]: y
```

Yes runs the build immediately. No leaves you the manifest to build later with
`xi dats build --project gyokko_mask`.

## Recommended model ids

| Content | Use | Why |
|---|---|---|
| Entity | **15,000+** (often 20,000 as a buffer) | Retail tops out ~11,241 |
| Gear | **3,000+** per race and slot | Retail per-slot tops out ~1,196 |
| Mount | **39-62** | Menu-visible range. 63 is occupied |

## Notes

* The manifest is **self-describing** — results are recorded inline on each action, so
  `projects/<name>.json` tells you exactly where everything landed.
* Re-running overwrites the same action key. No duplicates.

## Next

* [Build a Project](Dats-Build-a-Project)
* [Package for Distribution](Dats-Package-for-Distribution)
