# Items: Create New Items

```bash
xi ui items custom inject new_items.json --dry-run
xi ui items custom inject new_items.json
```

Every type supports it:

```bash
xi ui items general inject
xi ui items consumable inject
xi ui items puppet inject
xi ui items armor inject
xi ui items weapon inject
xi ui items custom inject
```

`inject` adds **brand-new** items into free slots. (`import` only patches existing ones —
see [Edit an item](Items-Edit-an-Item).)

## The JSON

An array. Each entry needs at minimum a `name`; numeric fields default to zero.

```json
[
  { "name": "My Sword", "level": 75,
    "jobs_list": ["WAR", "PLD"],
    "flags_decoded": ["rare", "ex"],
    "dmg": 50, "delay": 240 }
]
```

`jobs_list` and `flags_decoded` are converted to their numeric forms for you.

## Where they land

Free slots — records with an **empty name** — are filled in order, in the **first DAT of
that type's group**.

The command prints the ids it used:

```
Injected 3 item(s) at IDs [30721, 30722, 30723]
```

**It errors if there aren't enough free slots.** Dry-run first.

## Use the custom range

| Type | ID range |
|---|---|
| `custom` | **30720–57343** |
| general | 0–4095 |
| consumable | 4096–8191 |
| puppet | 8192–8703 |
| armor | 10240–28671 |
| weapon | 16384–23039 |

`custom` is the range set aside for server-added items. Injecting into `weapon` or
`armor` consumes free retail slots, which a game update may reclaim.

## `new` is not implemented

```bash
xi ui items general new
xi ui items consumable new
xi ui items puppet new
xi ui items armor new
xi ui items weapon new
xi ui items custom new
```

Every one of those raises `Error: Not yet implemented.` The interactive wizard is a stub
on all six types — use `inject` with a JSON file instead.

## The server still needs to know

Injecting the client record makes the item **display** correctly — name, icon, stats in
the tooltip. Actually granting or spawning it is server-side work in your item database.

## Next

* [Edit an item](Items-Edit-an-Item)
* [Item icons](Items-Icons) — give it artwork
