# Dialog: Edit a Line

Change what an existing line says. The event that prints it is untouched.

```bash
xi event dialogue edit 245 --index 118 --text "Well met, adventurer." --dry-run
xi event dialogue edit 245 --index 118 --text "Well met, adventurer."
```

| Option | Meaning |
|---|---|
| `--index N` | Entry to replace. **Required** |
| `--text TEXT` | New text. **Required** |
| `--dry-run` | Show the change without writing |

Find the index first — see [Find dialog lines](Dialog-Find-Lines).

## Writing the text

| Escape | Gives you |
|---|---|
| `\n` | Newline |
| `\v` | Continue prompt (▼) — splits into another box |
| `\\` | A literal backslash |
| `{player}` | The player's name |
| `{npc}` | The speaking NPC's name |
| `{auto:N}` | Auto-translate entry N |

```bash
xi event dialogue edit 245 --index 118 \
  --text "Well met, {player}.\nI have been waiting.\vDo you have it?"
```

That's two boxes: the first with two lines, then a prompt, then the third line.

## The DAT is rebuilt

`edit` rebuilds the whole dialog DAT around the new text, so the replacement doesn't
have to be the same length as what it replaces.

## Undo

```bash
xi event dialogue reset 245 --dry-run
xi event dialogue reset 245
```

Restores the dialog DAT to pristine, discarding every `edit`.

**If you also ran `dialogue new`**, plain `reset` isn't enough — that writes the event
DAT too:

```bash
xi event dialogue reset 245 --full
```

## Editing vs adding

`edit` replaces text at an existing index. It doesn't create new entries, and it doesn't
make an NPC say something they weren't already scripted to say.

To give an NPC a new thing to say, you need dialogue **and** an event to print it — see
[Add new dialogue](Events-Author-Dialogue).

## Next

* [Add new dialogue](Events-Author-Dialogue)
* [How dialog works](Dialog-How-It-Works)
