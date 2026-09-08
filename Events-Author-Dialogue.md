# Dialog: Add New Dialogue

Give an NPC something new to say. This writes the lines **and** an event that prints
them.

## 1. Find the actor

```bash
xi event dialogue actors 245
```

You need the NPC's server entity id.

## 2. Write the lines

`lines.json` is just an array:

```json
["Well met, {player}.", "I have been waiting for you.", "Take this."]
```

## 3. Author it

```bash
xi event dialogue new 245 --json lines.json --actor 0x010F5022 --dry-run
xi event dialogue new 245 --json lines.json --actor 0x010F5022
```

It prints the new event id.

| Option | Meaning |
|---|---|
| `--json FILE` | Array of dialogue lines. **Required** |
| `--actor ID` | Owning NPC's server entity id, hex `0x…` or decimal. **Required** |
| `--paged` | All lines in **one** box that pages (▼), instead of one box per line |
| `--event-id N` | Force an event id. Default: next free id on that actor |
| `--dry-run` | Show what would be written without writing |

**`--paged` is the one to know.** Without it each line is its own dialogue box; with it
you get a single box the player pages through. Retail uses both — pick per scene.

## 4. Check it

```bash
xi event explain 245 --list
xi event explain 245 <actor> --event <new id>
```

Message ids resolve as `→ msg N`, so you can confirm the right lines are wired up.

## Escapes and tokens

Same as [editing a line](Dialog-Edit-a-Line) — `\n`, `\v`, `\\`, `{player}`, `{npc}`,
`{auto:N}`.

## Undo

```bash
xi event dialogue reset 245 --full
```

**`--full` is required here.** `dialogue new` writes both the dialog DAT and the event
DAT; a plain `reset` only restores the dialog side and leaves an orphan event.

## A new NPC needs a name first

If you're adding dialogue to an id that doesn't exist yet, register it:

```bash
xi event npc list 245
xi event npc add 245 "Specialization Master" --gap 10
```

See [Add an NPC](Events-Add-an-NPC).

## What this covers

**Does:** dialogue lines plus an event that prints them — a new NPC that talks.

**Doesn't:** camera work, entity animation, doors, menus. Those mean editing an existing
event ([decompile and recompile](Events-Decompile-and-Recompile)) or a full
[cutscene](Cutscenes-How-They-Work).

## Next

* [Edit a line](Dialog-Edit-a-Line)
* [Add an NPC](Events-Add-an-NPC)
