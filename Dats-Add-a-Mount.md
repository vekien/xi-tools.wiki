# Dats: Add a Mount

Mounts fit inside the retail file id range, so they need **no table expansion** — this
is the easiest custom content type to add.

```bash
xi dats new
```

Pick **Mounts**.

## What it asks

```
Enter path: projects/resources/mount/cyakko.DAT
Enter ROM folder: rom10/40
Enter Mount ID: 50
>> Add key item [Y/n]: y
```

| Question | Answer |
|---|---|
| Source DAT | Your prebuilt mount model |
| Destination DAT | Where it lands in the ROM tree |
| Mount ID | **39-62**. These are menu-visible. **63 is occupied** |
| Key item | Optional — EN/JP name and description |

## What one action produces

More than just a model:

* The model DAT, placed
* Name and help text (EN and JP)
* The key item `d_msg` override, if you added one
* A **server snippet** emitted to `dats/server/`

That last one is the bit people miss — the client half alone won't give players the
mount.

## The manifest action

```json
{
  "id": "mount.cyakko",
  "type": "mount",
  "op": "inject",
  "target": {"mount_id": 50, "model_dat": "auto"},
  "resources": {"model_dat": "model.DAT"},
  "text": {"name_en": "Cyakko", "key_item_name_en": "Cyakko Companion"},
  "server": {"emit": true}
}
```

You don't write this by hand — the wizard does. It's here so you can read what it
wrote.

## Build

```bash
xi dats build --project cyakko --dry-run
xi dats build --project cyakko
```

## Next

* [Build a Project](Dats-Build-a-Project)
* [Package for Distribution](Dats-Package-for-Distribution)
