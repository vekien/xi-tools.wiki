# Spells: Find and Edit

Spell and ability names plus their metadata, from the `mgc_` DAT.

## Search

```bash
xi ui spells search "Cure"
xi ui spells search "Fire" --exact
xi ui spells search "Mighty Strikes" --abilities
xi ui spells search "Cure" --as-json
```

| Option | Meaning |
|---|---|
| `--abilities` | Search abilities instead of spells |
| `--exact` | Exact name match |
| `--lang [en\|jp]` | Default `en` |
| `--as-json` | JSON output |

## Export

```bash
xi ui spells export -o spells.json
xi ui spells export --abilities -o abilities.json
xi ui spells export --lang jp
```

Default output is stdout.

## Import — read this before editing

```bash
xi ui spells import edits.json --dry-run
xi ui spells import edits.json
```

**Only some fields can be written back.** The record is partly encrypted, and the cipher
isn't cracked.

| Writable | Not writable |
|---|---|
| `mp_cost` | `element` |
| `unknown_46` | `magic_type` |
| `unknown_48` | job levels |
| `unknown_4a` | anything else behind the cipher |

Editing a non-writable field in the JSON does nothing. Don't take a silent success as
proof the change landed — check in game.

## Renaming a spell

The **name** lives in the string tables, not here:

```bash
xi ui strings search "Cure" --category Spell_Names
xi ui strings export Spell_Names -o spell_names.json
xi ui strings import Spell_Names spell_names.json
```

See [Strings](Strings-Find-and-Edit).

## Spell visuals

The particles a spell throws are a different system again — generators resolved through
the animation id. See [What are effects?](FX-What-Are-Effects).

## Next

* [Strings](Strings-Find-and-Edit)
* [What are effects?](FX-What-Are-Effects)
