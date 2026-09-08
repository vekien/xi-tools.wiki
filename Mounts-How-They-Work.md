# Mounts: How They Work

Read this before adding or editing one — the id you pick has consequences.

## The one-line version

The client finds a mount's model by flat arithmetic:

```
file_id = 0x019131 + mountId
```

A mount is **owned** — and therefore shown in the menu — when its **key item
`3072 + mountId`** is set.

## The limits

| Limit | Value | Why |
|---|---|---|
| Retail mounts | **39** (ids 0–38) | What ships |
| Model table slots | **64** (ids 0–63) | Deliberately reserved |
| Menu cap | **64** | The ownership bitmask is 8 bytes |
| Model / ridable cap | **255** | The id is a `uint8` |

**Use ids 39–62 for custom mounts.** Anything ≤ 63 needs no client patch. Id 63 is
occupied.

Above 63 you'd need to patch `FFXiMain.dll`, because the mount menu packet carries a
64-bit mask. The model would still load — it just couldn't appear in the menu.

## The menu only shows owned mounts

Empty and unnamed slots never appear, which is why a 64-slot table with 39 mounts in it
doesn't show 25 blanks. It also means adding a mount and not granting its key item looks
exactly like the mount not existing.

## A complete mount is more than a model

Six string DATs, in EN/JP pairs:

| Resource | Notes |
|---|---|
| **Model** | `0x019131 + id`. Language-independent |
| **Mount name** | The menu label. Sequential — index = mount id |
| **Mount help text** | Sequential |
| **Key-item name + description** | Marker-keyed and XOR-encoded |

The name and help tables being **sequential** means adding id 50 grows them to 51
entries, with 39–49 as empty filler. Harmless — the menu only shows owned mounts.

## Key items land in the Mounts category automatically

Key items are filed into menu categories by **physical order in the table**, not by id
range — the menu walks the table and treats separator rows as category footers. So a
mount key item has to sit immediately *before* the Mounts separator to show up under
Key Items ▸ Mounts.

The tooling handles that: mount key-item blocks are inserted into the Mounts section,
with the numeric id unchanged. Nothing for you to do.

Verified on the project custom mount — id 50, key item 3122, EN and JP blocks each
present once and sitting immediately before the Mounts separator.

## Next

* [List and export mounts](Mounts-List-and-Export)
* [Add a mount](Dats-Add-a-Mount) — the wizard, for a brand-new one
* [Replace a mount model](Mounts-Replace-a-Model)
