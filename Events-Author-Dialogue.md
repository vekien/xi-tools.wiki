# Events: Author Dialogue

Make an NPC say something new — inject the lines and synthesize an event that prints
them.

## Find the actor

```bash
xi event dialogue actors 245
```

Gives you the NPC's server id, which you need for the next step.

## Author the event

```bash
xi event dialogue new 245 --json lines.json --actor 0x010F5022
```

Writes the dialogue lines **and** the event that prints them, byte-exact, then prints
the new event id.

`lines.json` is a list of the lines you want spoken.

## The other dialogue commands

```bash
xi event dialogue export 245        # dump the zone's strings
xi event dialogue search 245 "..."  # find a line
xi event dialogue info 245          # table info
xi event dialogue edit 245          # change an existing line
xi event dialogue reset 245         # restore the table
```

`search` is the one to reach for most — retail zones have hundreds of strings and the
ids mean nothing on their own.

## Finding a free NPC id

```bash
xi event npc list 243
xi event npc add 243 "Specialization Master" --gap 10 --dry-run
```

`npc list` shows ids, gaps and the next free id. `npc add` registers a name so the
bytecode has something to reference. `--gap` leaves room after it.

## Check your work

```bash
xi event explain 245 --list
xi event explain 245 <actor> --event <new id>
```

Read back the event you just authored. Dialogue ids resolve as `→ msg N`, so you can
confirm the right lines are wired up.

## What this does and doesn't cover

**Does:** dialogue lines, and an event that prints them. That's the common case — a new
NPC that says things.

**Doesn't:** camera work, entity animation, doors, menus. For those you're editing an
existing event ([decompile and recompile](Events-Decompile-and-Recompile)) or authoring
a full cutscene ([Cutscenes](Events-Cutscenes)).

## Next

* [Cutscenes](Events-Cutscenes)
* [Decompile and recompile](Events-Decompile-and-Recompile)
