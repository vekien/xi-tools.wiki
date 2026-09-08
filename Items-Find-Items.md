# Items: Find Items

Item definitions — names, stats, jobs, flags, icons — live in item DATs, split by type.

## Search everything

```bash
xi ui items search "Excalibur"
xi ui items search "sword" --as-json
xi ui items search "Excalibur" --exact
```

Searches every item DAT and gives you the item id, which is what the other commands
take.

## Search one type

```bash
xi ui items weapon search "sword"
xi ui items armor search "coat" --as-json
```

Faster, and avoids matches from other categories.

## The six types

| Type | ID range | Holds |
|---|---|---|
| `general` | 0–4095 | General items |
| `consumable` | 4096–8191 | Food, medicine |
| `puppet` | 8192–8703 | Automaton parts |
| `armor` | 10240–28671 | Armour |
| `weapon` | 16384–23039 | Weapons |
| `custom` | 30720–57343 | Custom server items |

There's also `mount`, which delegates to the [mount commands](Mounts-How-They-Work) —
same behaviour, reachable from either group:

```bash
xi ui items mount list
xi ui items mount search chocobo
xi ui items mount export 50
xi ui items mount export-all
xi ui items mount import
xi ui items mount inject
```

## Dump everything

```bash
xi ui items export
xi ui items export --no-icons
xi ui items export --split
```

Default lands in `exports/ui/items/all.json`.

| Option | Meaning |
|---|---|
| `-o`, `--output` | Output path. Ignored with `--split` |
| `--no-icons` | Omit the icon bitmap data — **much** smaller |
| `--split` | One JSON per group instead of one big file |

`--no-icons` is worth using by default; the bitmaps dominate the file size.

## Dump one type

```bash
xi ui items armor export
xi ui items armor export -o armor.json --no-icons
```

Lands in `exports/ui/items/armor.json` by default.

## The full record

```bash
xi ui items armor json
xi ui items armor json --icons
xi ui items armor json --header-bytes 0
```

`json` is the deeper dump — it includes `header_hex`, the first 64 raw decrypted record
bytes, which surfaces **fields that aren't decoded yet**. Set `--header-bytes 0` to omit
it, or raise it if you're reverse-engineering a field.

## Next

* [Item icons](Items-Icons)
* [Edit an item](Items-Edit-an-Item)
* [Create items](Items-Create-Items)
