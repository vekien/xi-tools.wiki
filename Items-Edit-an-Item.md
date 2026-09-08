# Items: Edit an Item

Change an existing item's name, stats, jobs or flags.

## The loop

```bash
xi ui items weapon export -o weapons.json --no-icons
# edit weapons.json
xi ui items weapon import weapons.json --dry-run
xi ui items weapon import weapons.json
```

`import` takes the same format `export` produces.

## Only what you change gets written

**Fields absent from an entry are left untouched.** So you can cut the JSON down to just
the items and fields you care about rather than round-tripping thousands of records.

Two convenience fields:

| Field | Rebuilds |
|---|---|
| `jobs_list` | `jobs` — e.g. `["WAR","PLD"]` |
| `flags_decoded` | `flags` — e.g. `["rare","ex"]` |

Write the readable form and the numeric form is regenerated for you.

## Per type

Every type takes the same six commands — `export`, `import`, `inject`, `json`, `search`
and `new`. Export:

```bash
xi ui items general export
xi ui items consumable export
xi ui items puppet export
xi ui items armor export
xi ui items weapon export
xi ui items custom export
```

Import the edits back:

```bash
xi ui items general import
xi ui items consumable import
xi ui items puppet import
xi ui items armor import
xi ui items weapon import
xi ui items custom import
```

Search within one type:

```bash
xi ui items general search
xi ui items consumable search
xi ui items puppet search
xi ui items armor search
xi ui items weapon search
xi ui items custom search
```

The deeper per-type dump, including undecoded header bytes:

```bash
xi ui items general json
xi ui items consumable json
xi ui items puppet json
xi ui items armor json
xi ui items weapon json
xi ui items custom json
```

## A minimal edit file

```json
[
  { "id": 16535, "name": "Excalibur", "level": 75,
    "jobs_list": ["PLD"], "flags_decoded": ["rare", "ex"],
    "dmg": 60, "delay": 240 }
]
```

## Always dry-run

```bash
xi ui items weapon import weapons.json --dry-run
```

Prints `Would patch N item(s).` — check the count matches what you expect before
writing.

## Editing vs adding

`import` **patches existing** records. It won't create anything new.

To add items, see [Create items](Items-Create-Items).

## Next

* [Create items](Items-Create-Items)
* [Item icons](Items-Icons)
