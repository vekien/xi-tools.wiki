# Dialog: Find Lines

Everything is indexed by position, so step one is always finding the index.

## Search by text

```bash
xi event dialogue search 245 "adventurer"
xi event dialogue search 245 "Well met" --limit 0
xi event dialogue search 245 "^The .*gate" --regex
xi event dialogue search 245 "Moogle" -s
```

| Option | Meaning |
|---|---|
| `--regex` | Treat the query as a regular expression |
| `-s`, `--case-sensitive` | Case-sensitive match |
| `--limit N` | Max matches. `0` = all |

Prints the index alongside the text — that index is what
[edit](Dialog-Edit-a-Line) takes.

## How big is this table?

```bash
xi event dialogue info 245
```

Entry count plus an opcode histogram, without dumping everything.

## Dump the lot

```bash
xi event dialogue export 245
xi event dialogue export 245 --preview
xi event dialogue export 245 --json | jq '.'
```

| Option | Meaning |
|---|---|
| `-o`, `--output FILE` | JSON path. Default `exports/event/dialogue/<rom>/<stem>.json` |
| `--json` | JSON to stdout instead of a file — for piping |
| `--preview` | Human-readable listing instead of JSON |
| `--grep TEXT` | Only entries containing TEXT, case-insensitive |
| `--index N` | Only this entry. Repeatable |
| `--prompts-only` | Only entries with a continue-prompt code |
| `--limit N` | Cap entries. `0` = no cap |

`--preview` is the quickest way to eyeball a zone's text. `--prompts-only` finds the
multi-box conversations.

## Who says it

```bash
xi event dialogue actors 245
xi event dialogue actors 245 --limit 0
```

Lists the zone's actors and their NPC ids. You need one of these ids to
[author new dialogue](Events-Author-Dialogue).

For the other direction — which events an actor owns, and which message each prints —
use [Read an event](Events-Read-an-Event):

```bash
xi event explain 245 --list
xi event explain 245 Laityn
```

The disassembly resolves message ids as `→ msg N`, so you can go from a line of
dialogue to the event that prints it.

## Next

* [Edit a line](Dialog-Edit-a-Line)
* [Add new dialogue](Events-Author-Dialogue)
