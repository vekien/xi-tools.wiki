# Events: Read an Event

## Who's in this zone

```bash
xi event explain 243 --list
```

The zone's actors: id, name, and their event ids.

## Read one NPC's events

```bash
xi event explain 243 Laityn
xi event explain 243 0x010F3054 --event 10003
xi event explain 235 Isakoth --event 26
xi event explain "Port San d'Oria" "Bonanza Moogle" -o bonanza.txt
```

Annotated disassembly. Zone and actor can both be named or given as ids.

Without `--event` you get every event on that actor; with it, just the one.

## What the annotation gives you

Operand references are **resolved**, not left as raw numbers:

* dialogue ids show as `→ msg N`
* zone loads show as `→ zone N Name`

That's the difference between reading an event and decoding one by hand.

## Find every use of an opcode

```bash
xi event survey --op 0x71 --sub 0x12
xi event survey --op 0x71 --sub 0x12 -o input.txt
```

Sweeps every zone. This is how you work out what an unfamiliar opcode does — find all
its uses and look at what they have in common.

## The zone's entity-name table

```bash
xi event npc list 243
```

Ids, gaps, and the next free id. Read this before adding an NPC.

```bash
xi event npc add 243 "Specialization Master" --gap 10 --dry-run
xi event npc add 243 "Specialization Master" --gap 10
```

`--gap` leaves room after the new id so later additions don't have to renumber.

## Pre-flight a change

```bash
xi event lint 243 0x010F3075 --event 10196
```

Checks before you compile.

## Next

* [Decompile and recompile](Events-Decompile-and-Recompile)
* [Author dialogue](Events-Author-Dialogue)
