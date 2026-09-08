# Events: Add an NPC

Register a name so the client shows something when a player targets a new NPC id.

## See what's taken

```bash
xi event npc list 245
```

Count, id range, gaps, and the next free id.

## Add one

```bash
xi event npc add 245 "Specialization Master" --gap 10 --dry-run
xi event npc add 245 "Specialization Master" --gap 10
```

`--gap` leaves room after the new id so later additions don't force a renumber. Worth
using — the table is positional.

## This is the name table only

`npc add` gives the id a **name**. It does not:

* spawn the NPC — that's server-side
* give it a model — see [Bake an NPC costume](Dats-Bake-an-NPC-Costume)
* give it anything to say — see [Add new dialogue](Events-Author-Dialogue)

The full chain for a new talking NPC:

```bash
xi event npc list 245                                   # find a free id
xi event npc add 245 "Specialization Master" --gap 10   # name it
xi event dialogue actors 245                            # confirm the actor id
xi event dialogue new 245 --json lines.json --actor 0x…  # give it dialogue
```

Then register it server-side and give it a model.

## Related

The zone's actor list from the other direction:

```bash
xi event explain 245 --list
xi event dialogue actors 245
```

## Next

* [Add new dialogue](Events-Author-Dialogue)
* [Read an event](Events-Read-an-Event)
