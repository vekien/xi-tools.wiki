# Dats: Bake an NPC Costume

How to bake an NPC costume using the `xi dats` wizard.

A costume is a race wearing gear, baked into a single entity DAT from the game's own
data. Unlike the other content types, there's no prebuilt DAT to point at — the wizard
makes one.

**Prerequisite:** [Expand Model and Gear IDs](FFXiMain-Expand-Model-and-Gear-IDs) —
the baked NPC is placed at a custom **entity** model id.

```bash
xi dats new
```

Pick **NPC (costume: race + gear + weapons)**.

## The fast way: paste a look string

```
>> Do you have a Look String? (paste it to auto-fill race, face and gear) [y/N]: y
Paste the look string (40 hex chars) []: 01000d0822112221223122412251da6200701780
```

```
✓ Decoded look:
   ElvaanMale
     face  13
     head  ROM/...
     body  ROM/...
     hands ROM/...
     legs  ROM/...
     feet  ROM/...
     main  ROM/...
```

Race, face, every worn slot and both weapons, filled in from one paste. It's a
20-byte blob — 40 hex characters, no spaces.

**Where to get one:** the `look` column of `npc_list` in the server database. Any
existing NPC's appearance can be copied this way.

A bad paste doesn't kill the wizard — it offers to try another.

## The manual way

```
Which race?
  1) Hume
  2) Elvaan
  3) Tarutaru
  4) Mithra
  5) Galka
Enter number: 2

Which gender?
  1) Male
  2) Female
Enter number: 1

Enter face code or DAT: 13

>> Now we'll build the gear — skip any to use the naked base parts, or type "b" to open a file browser.

Enter DAT path for: HEAD  [Enter to skip]
Enter DAT path for: BODY  [Enter to skip]
Enter DAT path for: HANDS [Enter to skip]
Enter DAT path for: LEGS  [Enter to skip]
Enter DAT path for: FEET  [Enter to skip]

>> Add a main weapon? [y/N]: y
>> Add a sub weapon? [y/N]: n
```

Skip any armour slot to use the race's naked base part. Type `b` at a slot prompt to
open a file browser instead of typing a path.

With both weapons set, it asks:

```
>> Dual wield? [y/N]:
```

## Then it bakes

```
>> Baking the NPC DAT …
✓ Baked 1,284,096 bytes -> projects/custom/my_npc.dat
```

The result is a single self-contained entity DAT — the same shape as retail costume
NPCs like `ROM/261/56`. It contains the race skeleton, every gear mesh, textures,
walk / idle / run locomotion, face animations, and the info block.

Everything is pulled from the game's own data: race skeleton and locomotion from the
race-config DAT, face and gear meshes through the gear tables. Model id `0` in any
slot means the naked base part.

## Then it becomes an entity

From here it's the [entity flow](Dats-Add-a-Custom-Entity) — destination DAT and model
id — with the baked DAT as the source.

```
Enter ROM folder: rom10/30
Enter Model ID: 20000
```

## Limits

* The **weapon mesh** is included. Weapon-typed battle and weapon-skill motions are
  not yet — that's a planned follow-up.
* A warning about missing locomotion clips is worth reading, not ignoring.

## Registering it in a zone

Baking and placing the model is the client half. Making it appear in a zone is
server-side — the editor's **Custom NPCs** browser, or the custom-npc registry.

## Decoding a look without the wizard

```bash
xi entity look 01000d0822112221223122412251da6200701780 --resolve
xi entity look 17531170 --json
```

An NPC id gets looked up in `npc_list`; a 40-char look needs no database.

To assemble one into a single rigged GLB for viewing:

```bash
xi gear character 01000d0822112221223122412251da6200701780 -o out/
```

## Next

* [Add a Custom Entity](Dats-Add-a-Custom-Entity)
* [Build a Project](Dats-Build-a-Project)
