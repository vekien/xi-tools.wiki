# Dialog: How It Works

Every line an NPC says lives in a **dialog DAT**, one per zone. The event bytecode
doesn't contain text — it holds an index, and prints whatever is at that index.

```
event bytecode:  print_msg 118
dialog DAT:      [118] = "Well met, adventurer."
```

That split is why you can change what an NPC says without touching a single opcode.

## One per zone, per language

A zone is four consecutive DATs — geometry, event, **dialog**, NPC. The dialog DAT is
the third.

Japanese and English are **separate tables**. Editing the EN table doesn't touch JP.

## You can pass a zone id

Every `event dialogue` command takes a DAT — but a bare number is resolved to that
zone's dialog DAT for you:

```bash
xi event dialogue info 245          # zone id, resolved automatically
xi event dialogue info ROM/2/49     # or the DAT path
```

## Entries are indexed, not named

There's no key or label — just position. Index `118` means the 119th entry. So the
workflow is always **find the index first**, then act on it:

```bash
xi event dialogue search 245 "adventurer"    # -> index
xi event dialogue edit 245 --index 118 --text "..."
```

See [Find dialog lines](Dialog-Find-Lines).

## Text is encoded, not plain

Lines are stored in FFXI's own encoding with control codes for newlines, continue
prompts and substitutions. The tooling decodes and re-encodes for you — you write
escapes:

| Escape | Meaning |
|---|---|
| `\n` | Newline |
| `\v` | Continue prompt (the ▼) |
| `\\` | A literal backslash |
| `{player}` | The player's name |
| `{npc}` | The speaking NPC's name |
| `{auto:N}` | Auto-translate entry N |

## Undo

```bash
xi event dialogue reset 245
xi event dialogue reset 245 --full
```

Plain `reset` restores the dialog DAT. `--full` also resets the zone's **event** DAT —
needed to fully undo a `dialogue new`, which writes both.

## Next

* [Find dialog lines](Dialog-Find-Lines)
* [Edit a line](Dialog-Edit-a-Line)
* [Add new dialogue](Events-Author-Dialogue)
