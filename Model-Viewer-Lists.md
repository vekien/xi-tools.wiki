# Model Viewer Lists

The model viewer loads JSON catalogues rather than decoding DATs in the browser. These
two commands rebuild them.

## Append missing entries

```bash
xi mv update
xi mv update --only gear,music
xi mv update --dry-run --only sfx,zone-music
```

Writes to `mv/lists`.

**Append-only.** Curated names, labels and groupings are never rewritten — so running it
after a client update adds what's new without undoing hand-editing.

| Target | Source | Adds |
|---|---|---|
| `gear` | FFXiMain race tables + FTABLE | Missing gear model ids per race/slot |
| `music` | the sound trees | Unnamed music tracks |
| `sfx` | the sound trees | Unnamed sound-effect folders |
| `zone-music` | `zone_settings` SQL | Full rebuild of the zone→BGM map |
| `effects` | spell / ability / weapon-skill animation → file id | Missing VFX DATs |
| `images` | DAT section scan | Missing map, UI and cutscene art |
| `npcs` | model id → file id → DAT | Missing entity models |
| `file-ids` | reverse FTABLE/VTABLE | `fileId` on every row |

`zone-music` is the exception — it's a **full rebuild** from SQL, not an append.

VFX file ids come from `offset + animation`: spells `2800`, job abilities `4412`, weapon
skills `4912`.

## Bake the database tables

```bash
xi mv database
xi mv database --only armor,weapons --lang en
```

Writes `mv/db/<table>.<lang>.json` plus a manifest.

This exists so the viewer's Database page doesn't have to decode the **12–20 MB item
DATs** in the browser.

## When to run these

After anything that adds content the viewer should see — new gear, new entity models, a
client update, or a zone-music change. Neither is needed for normal DAT editing.

`--dry-run` on `mv update` shows what would be appended.

## Next

* [Server tools](Server-Tools)
* [Find items](Items-Find-Items)
