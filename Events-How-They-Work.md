# Events: How They Work

Events are the system behind cutscenes, NPC dialogue, menu prompts and scripted scene
action — camera moves, doors, NPC animation.

## The flow

```
player talks to an NPC   (server: "run event N on actor A")
      |
      v
Event DAT     per-actor blocks of bytecode. Each actor has a list of
      |       (eventId -> scene entry point). The VM moves the camera,
      |       animates entities, opens doors, and...
      +-- prints dialogue --> string tables
      +-- pops a menu     --> dialogue + option flags
      +-- ends, hands control back
```

## Four DATs per zone

A zone is four consecutive files:

| Slot | Contents |
|---|---|
| +0 | Zone geometry |
| +1 | **Event bytecode** — the scripts |
| +2 | **Dialog strings** |
| +3 | **NPC entities** — the actors the bytecode references |

## Resolving them from a zone id

For base-ROM zones (`zone_id < 0x100`):

| DAT | file_id |
|---|---|
| Model | `0x64 + zone_id` |
| Event | `5820 + zone_id` |
| Dialog | `6420 + zone_id` |
| NPC | `6720 + zone_id` |

For expansion zones (`zone_id ≥ 0x100`), everything hangs off the model id: event is
`model + 1100`, dialog `model + 1700`, NPC `model + 2600`.

```bash
xi ftable lookup --file-id 6063
```

These formulas are verified against the live client tables — it's how zone resolution
works.

## What the tooling can do

| Task | Status |
|---|---|
| Read any retail event as annotated disassembly | Works |
| Decompile an event to JSON | Works |
| Recompile that JSON **byte-exact** | Works — proven across all 293 retail zones |
| Author brand-new dialogue events | Works |
| Author arbitrary new cutscenes | Partial — see [Cutscenes](Cutscenes-How-They-Work) |

## A note on sources

The opcode set and behaviour come from Atom0s's **XiEvents**, reverse-engineered from
the real `FFXiMain.dll` — that's the trustworthy tier.

On-disk struct layouts from third-party parsers are reliable to the extent they
round-trip real bytes. Anything from a fan-made client's *runtime behaviour* (camera
spline maths, task frameworks) is a plausible model, not ground truth.

Where the repo docs mark something unverified, it's unverified.

## Next

* [Read an event](Events-Read-an-Event)
* [Author dialogue](Events-Author-Dialogue)
