# Models: Search for a Model

Find which DAT holds a model, by model id, file id, or path fragment.

```bash
xi model search 25005
```

Prints matching entries as JSON — model id, file id and DAT path.

## Save it

```bash
xi model search 25005 --output found.json
```

## Dump everything

```bash
xi model json
```

Every registered entity model (monsters, NPCs, zone objects) in one file. Big, but
grep-able.

## The id you actually need

Two numbers get confused constantly:

| Number | What it is |
|---|---|
| **model id** | What the server and `npc_list` use |
| **file id** | The index into FFXI's lookup table that resolves to a DAT |

For entities they're related by a fixed offset:

```
file_id = model_id + 98239
```

Search accepts either — it matches against model ids, file ids and DAT paths.

## Going the other way

```bash
xi ftable lookup --file-id 113239
```

Resolves any file id straight to its DAT path and header bytes.

## Notes

Monster, NPC and zone-object models share the same id space and the same DAT format.
The only place the distinction exists is the server database and zone scripts.

## Next

* [Export a Model](Models-Export)
* [Import a Custom Model](Models-Import)
