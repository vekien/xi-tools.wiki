# Zones: Apply Editor Changes

The GUI route. Edit visually in
[xi-zone-editor](https://github.com/vekien/xi-zone-editor), export a change-set, apply
it.

## 1. Start the backend

```bash
xi bridge
xi bridge --host 127.0.0.1 --port 8777 --idle-secs 90
```

WebSocket at `ws://HOST:PORT/ws`. It exits on its own after `--idle-secs` with no
clients connected.

## 2. Edit in the browser

Move, rotate, scale, copy/paste, delete. Then **Changes ▸ Export JSON** →
`zone-changes.json`.

## 3. Apply it

```bash
xi zone import-json zone-changes.json
```

## Why use this over a DCC

| | Editor | DCC round-trip |
|---|---|---|
| Move / rotate / scale a prop | Yes | Yes |
| Duplicate and place | Yes | Yes |
| Delete | Yes | Yes, with `--prune` |
| Edit actual **geometry** | No | Yes |

The editor is faster for placement work and can't mangle your axis frame. Use
[zone import](Zones-Import) when you need to change the meshes themselves.

## Feeding it into a package

A change-set can be committed as a project resource and rebuilt:

```bash
xi dats prepare workspaces/foo/zone-changes.json projects/update.json --target ROM10/2/0.DAT
xi dats build projects/update.json --dry-run
xi dats build projects/update.json
```

That's the route to a distributable zone edit rather than a local one. See
[Build a project](Dats-Build-a-Project).

## Undo

```bash
xi zone reset ROM/1/41
```

`reset` undoes editor change-sets like any other edit.

## Next

* [Import a zone](Zones-Import)
* [Reset or delete a zone](Zones-Reset-and-Delete)
