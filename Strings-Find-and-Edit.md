# Strings: Find and Edit UI Text

Menu labels, spell names, key item names, titles, quest text — the `d_msg` string tables.

## What tables exist

```bash
xi ui strings list
```

Every known category. You need a category name for the other commands.

## Search

```bash
xi ui strings search "Cure"
xi ui strings search "Sandy" --category Quests_SandOria
xi ui strings search "Fire" --category Spell_Names --exact
xi ui strings search "Cure" --json
```

| Option | Meaning |
|---|---|
| `-c`, `--category` | Limit to one category. Default: all |
| `--lang [en\|jp]` | Language variant. Default `en` |
| `--exact` | Exact match instead of substring |
| `--json` | JSON output |

Searching all categories is the quickest way to find where a piece of text lives.

## Export a table

```bash
xi ui strings export Spell_Names
xi ui strings export Key_Items --lang jp -o key_items_jp.json
xi ui strings export Titles --no-empty
```

| Option | Meaning |
|---|---|
| `--lang [en\|jp]` | Default `en` |
| `-o`, `--output` | Output path. Default: stdout |
| `--no-empty` | Skip empty/null entries |

## Edit and import

```bash
xi ui strings import Spell_Names edits.json --dry-run
xi ui strings import Key_Items ki_edits.json --lang en
```

The JSON is an array of `{ "id": …, "text": … }` — exactly what `export` produces.

**Only entries present in the JSON are updated**; every other block is left untouched.
So trim the file down to the lines you're changing.

## EN and JP are separate

`--lang` picks the table. Editing `en` does not touch `jp`. If you want both changed,
run it twice.

## This is not zone dialogue

| You want | Use |
|---|---|
| Spell names, key items, menu labels, titles | This page |
| What an NPC says in a zone | [Dialog](Dialog-How-It-Works) |
| Spell metadata — MP cost etc. | [Spells](Spells-Find-and-Edit) |

## Next

* [Spells and abilities](Spells-Find-and-Edit)
* [Dialog](Dialog-How-It-Works)
